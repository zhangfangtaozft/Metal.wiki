# 写在前面：
对Metal技术感兴趣的同学，可以关注我的专题:[Metal专辑](https://www.jianshu.com/c/ac17a2f93445)<br>
也可以关注我个人的简书账号：[张芳涛](https://www.jianshu.com/u/2d441a5445ed)<br>
所有的代码存储的Github地址是：[Metal](https://github.com/zhangfangtaozft/Metal)<br>
# 正文

[MetalKit](https://developer.apple.com/documentation/metalkit)框架在[WWDC 2015](https://developer.apple.com/videos/wwdc2015/)上宣布，它为`Metal`带来了大量改进和新功能。 结识`MTKView`，`NSView / UIView`的子类。 它带有嵌入式`Metal`层，它还管理帧缓冲区及其渲染目标附件，并负责绘制循环。
# OSX平台上相关技术实现
我们来创建一个新的`Cocoa`应用程序（因为`iOS`模拟器不支持`Metal`）。 确保只选择了`Swift`和`Use Storyboards`字段。 接下来，让我们创建一个名为`MetalView.swift`的`NSView`类型的新类。 创建后，转到`Storyboard`并选择视图控制器下的`View`，将其类设置为`Identity Inspector`下的`MetalView`类型，如下图所示：

![](https://upload-images.jianshu.io/upload_images/661949-05495c38ea0e369b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

因为我们不打算使用`View Controller`，所以在`View Controller`下和`Identity Inspector`下执行相同的操作。 还要删除`ViewController.swift`，因为我们不再需要它了。 现在回到`MetalView.swift`并键入`import MetalKit`。 我们可以通过两种方式来准备我们的绘图类：遵循`MTKViewDelegate`协议并实现其`drawInView（:)`方法或子类`MTKView`并覆盖其`drawRect（:)`方法。 我们选择后者，所以继续并将类类型从`NSView`更改为`MTKView`，并创建一个名为`render（）`的新方法，其中包含以下内容：

    func render() {
    let device = MTLCreateSystemDefaultDevice()!
    self.device = device
    let rpd = MTLRenderPassDescriptor()
    let bleen = MTLClearColor(red: 0, green: 0.5, blue: 0.5, alpha: 1)
    rpd.colorAttachments[0].texture = currentDrawable!.texture
    rpd.colorAttachments[0].clearColor = bleen
    rpd.colorAttachments[0].loadAction = .Clear
    let commandQueue = device.newCommandQueue()
    let commandBuffer = commandQueue.commandBuffer()
    let encoder = commandBuffer.renderCommandEncoderWithDescriptor(rpd)
    encoder.endEncoding()
    commandBuffer.presentDrawable(currentDrawable!)
    commandBuffer.commit()
    }

让我们逐行浏览代码。首先，我们创建一个`device`。我们将此`device`设置为我们视图的`device`，否则它将保持`nil`，并会使应用程序崩溃。或者，我们可以在绘制之前修改视图的`drawable`属性。接下来，我们创建一个渲染通道描述符，它允许我们使用当前可绘制纹理作为其主要颜色来配置渲染通道。为了好玩(作者的原话。。。)，我们创建了一个漂亮的颜色`bleen`，它是半蓝和半绿。接下来，我们为该设备创建一个命令队列，并使用队列创建一个命令缓冲区。最后，我们使用命令缓冲区来创建渲染命令编码器来执行绘制调用。对于绘制循环的每次迭代，当从`currentRenderPassDescriptor`查询时，新的`MTLRenderPassDescripto`r对象可用。该对象是基于`currentDrawable`对象创建的。演示文稿不是由`MTKView`处理的，所以我们有责任首先检查`currentRenderPassDescriptor`和`currentDrawable`都不是`nil`，然后再调用视图当前`drawable`上的`presentDrawable（:)`方法。

让我们参考`Metal`文档获取更多细节。 `Metal`框架包含几个对象：
* `device` - 从命令队列中消耗渲染和计算命令的`GPU`的抽象。
* `command queue` - 是命令缓冲区的串行序列，并确定存储的命令将执行的顺序。
* `command buffer` - 存储来自命令编码器的翻译命令。 当缓冲区完成执行命令时，`Metal`会通知应用程序。
* `command encoder` - 将`API`命令转换为`GPU`硬件命令 - 有3种编码器：`render`（用于图形渲染），`compute`（用于数据并行处理）和`blit`（用于资源复制操作）。 现在我们只会看看`render command encoder`(渲染命令编码器)。
* `states` - （如混合和深度）
* `shaders` - （源代码）
* `resources` - （纹理和数据缓冲区）
我们将在本系列的下一集中讨论最后3个对象。 我们现在所关心的是`device`(设备)，`queue`(队列)，`buffer`(缓冲区)和`encoder`(编码器)。 `Render Command Encoder（RCE）`为单个渲染过程生成硬件命令，这意味着将所有渲染发送到单个`framebuffer`(帧缓冲区对象)（一组目标）。 如果需要渲染另一个帧缓冲区（一组目标），则需要创建一个新的`RCE`。 `RCE`为`graphics pipeline`(图形管道)的`vertex`(顶点)和`fragment`(片段)指定状态（我们将在下一集中讨论），它还交错`resources`，`state changes`和`draw calls`。 使用`RCE`的一个巨大优势是没有绘制时间汇编的事实; 该应用程序决定何时进行编译和状态验证，从而为程序员提供了巨大的性能优势。

现在让我们回到我们的代码。 在`drawRect（:)`方法内调用`render（）`方法：

    override func drawRect(dirtyRect: NSRect) {
    super.drawRect(dirtyRect)
    render()
    }
如果你运行这个应用程序，你会看到一个很好的，没有什么特别的，像这样的`bleen-ish`屏幕：

![](https://upload-images.jianshu.io/upload_images/661949-1f608463ab32c4bb.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

* 代码地址：[Ch02-OSX](https://github.com/zhangfangtaozft/Metal/tree/master/Ch02-OSX "Ch02-OSX")

# iOS平台技术实现：
相关代码：

    mport MetalKit

    class MetalView: MTKView {
    required init(coder:NSCoder){
        super.init(coder:coder)
        device = MTLCreateSystemDefaultDevice()
    }
    override func draw(_ rect: CGRect) {
        if let drawable = currentDrawable,
            let rpd = currentRenderPassDescriptor{
            rpd.colorAttachments[0].clearColor = MTLClearColor(red: 0, green: 0.5, blue: 0.5, alpha: 1.0)
            rpd.colorAttachments[0].loadAction = .clear
            let commandBuffer = device!.makeCommandQueue()?.makeCommandBuffer()
            let commandEncoder = commandBuffer?.makeRenderCommandEncoder(descriptor: rpd)
            commandEncoder?.endEncoding()
            commandBuffer?.present(drawable)
            commandBuffer?.commit()
         }
      }
    }

执行效果：

![这个必须在真机上执行](https://upload-images.jianshu.io/upload_images/661949-47b176ce229be264.jpeg?imageMogr2/auto-orient/strip%7CimageView2/2/w/300)

* 代码地址： [Ch02-iOS](https://github.com/zhangfangtaozft/Metal/tree/master/Ch02-iOS "Ch02-iOS")

# TvOS平台下相关技术实现
相关实现代码：

    import MetalKit

    class MetalView: MTKView {
    required init(coder:NSCoder){
        super.init(coder:coder)
        device = MTLCreateSystemDefaultDevice()
    }
    override func draw(_ rect: CGRect) {
        if let drawable = currentDrawable,
            let rpd = currentRenderPassDescriptor{
            rpd.colorAttachments[0].clearColor = MTLClearColor(red: 0, green: 0.5, blue: 0.5, alpha: 1.0)
            rpd.colorAttachments[0].loadAction = .clear
            let commandBuffer = device!.makeCommandQueue()?.makeCommandBuffer()
            let commandEncoder = commandBuffer?.makeRenderCommandEncoder(descriptor: rpd)
            commandEncoder?.endEncoding()
            commandBuffer?.present(drawable)
            commandBuffer?.commit()
        }
      }
    }

实现效果：

![这个也必须使用真机才可以测试](https://upload-images.jianshu.io/upload_images/661949-e3c1a0f69a72bd19.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

代码地址： [Ch02-TvOS](https://github.com/zhangfangtaozft/Metal/tree/master/Ch02-TvOS "Ch02-TvOS")

在下一集中，我们将最终介绍`shaders`(着色器)，讨论加载纹理和管理`model data`(模型数据)。 源代码照常发布在 [Metal](https://github.com/zhangfangtaozft/Metal)上。