# 写在前面：
对Metal技术感兴趣的同学，可以关注我的专题:[Metal专辑](https://www.jianshu.com/c/ac17a2f93445)<br>
也可以关注我个人的简书账号：[张芳涛](https://www.jianshu.com/u/2d441a5445ed)<br>
所有的代码存储的Github地址是：[Metal](https://github.com/zhangfangtaozft/Metal)<br>

# Metal framework介绍
在[WWDC 2014](https://developer.apple.com/videos/play/wwdc2014/603/) iOS和`WWDC 2015`上发布的[Metal](https://developer.apple.com/metal/) framework也适用于`OS X`和`tvOS`。 `Metal`是用于编程计算机中图形处理单元`（GPU）`的界面。 使用`Metal`的主要优点如下：

* 提供对`GPU`最低的访问开销，因此可以减少通常由其他框架中的`CPU`和`GPU`之间的数据传输所导致的性能方面的瓶颈。

* 与`OpenGL`相比，提供最多10倍的绘制调用次数(性能更强悍)。 然而，`Metal`不像`OpenGL`那样是跨平台的，所以它不能代替`OpenGL`。

* 还允许运行具有与`CUDA`或`OpenCL`等类似技术相媲美的性能水平的计算应用程序。

* 有一个自定义着色器语言(shader language)，允许着色器预编译，以便在运行时更快速。

* 具有专门针对这些平台的内置内存和资源管理。
# MAC电脑客户端相关技术实现
`Metal`是不允许在模拟器上运行的，而且即使在真机上也需要真机设备的芯片是`A7`以后的`CPU`芯片。所以这里用的是电脑的程序来演示（不过，因为我也是边翻译，边学习，所以，我会在后面给大家提供手机的相关代码的，这一点请大家放心）。

![](https://upload-images.jianshu.io/upload_images/661949-bbb8f4bc26ca2484.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

接下来，转到`ViewController.swift`并为我们刚刚创建的标签创建一个`IBOutlet`。 `OSX`平台下面的演示代码如下：
    
    import Cocoa
    class ViewController: NSViewController {
    @IBOutlet weak var label: NSTextField!  
    override func viewDidLoad() {
        super.viewDidLoad()
        let devices = MTLCopyAllDevices()
        guard let _ = devices.first else {
            fatalError("Your GPU does not support Metal!")
        }
        label.stringValue = "Your system has the following GPU(s):\n"
        for device in devices {
            label.stringValue += "\(device.name!)\n"
        }
       }
     }

* 具体的代码地址：[Ch01-OSX](https://github.com/zhangfangtaozft/Metal/tree/master/Ch01-OSX "Ch01-OSX")

我们来看看上面的代码。 首先，我们需要导入`Metal`，因为我们调用属于`Metal`框架的`MTLCopyAllDevices（）`函数。 但是，由于`Cocoa`已经导入了`Metal`和`AppKit`框架，它允许我们使用`NSViewController`类，所以我们不需要为`Metal`添加另一条导入线。

然后，在`viewDidLoad（）`内部就是所有功能发生的地方。 我们通过调用`MTLCopyAllDevices（）`来创建一个`Metal`设备，然后我们简单地查询它的名称，以便我们可以将它显示为标签文本。 请注意，`MTLCopyAllDevices（）`仅在OS X中可用。对于`iOS / tvOS`设备，请使用`MTLCreateSystemDefaultDevice（）`。 设备是`GPU`的抽象，为我们提供了一些方法和属性，例如上面使用的名称。

如果您运行该项目，您应该能够看到以下输出：

 ![](https://upload-images.jianshu.io/upload_images/661949-ddf4803398ffdff5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

# iOS设备相关技术实现
上面是在`OSX`平台下面的相关代码，下面介绍在`iOS`系统下面相关效果的实现:

`iOS`设备上的先关代码实现如下：

    import UIKit

    class ViewController: UIViewController {
        @IBOutlet weak var label: UILabel!
        override func viewDidLoad() {
        super.viewDidLoad()
        guard  let device = MTLCreateSystemDefaultDevice() else {
            fatalError("Your GPU does not support Metal!")
        }
        label.text = "Your system has the following GPU(s):\n" + "\(device.name)\n"
    }
}

下面是执行的结果：
![一定要用真机测试](https://upload-images.jianshu.io/upload_images/661949-3c4d8fce4071bd49.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/300)

*` iOS`平台相关代码：[Ch01-iOS](https://github.com/zhangfangtaozft/Metal/tree/master/Ch01-iOS "Ch01-iOS")

# TVOS相关技术实现

下面是`TvOS`平台下面的实现：

实现代码：

    
    import UIKit

    class ViewController: UIViewController {
    @IBOutlet weak var label: UILabel!
    override func viewDidLoad() {
        super.viewDidLoad()
        guard  let device = MTLCreateSystemDefaultDevice() else {
            fatalError("Your GPU does not support Metal!")
        }
        label.text = "Your system has the following GPU(s):\n" + "\(device.name)\n"
     }
    }
效果图：

![这个也必须用真机测试](https://upload-images.jianshu.io/upload_images/661949-ee986a74ae8210cf.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/300)

* `TvOS`平台相关代码：[Ch01-TvOS](https://github.com/zhangfangtaozft/Metal/tree/master/Ch01-TvOS "Ch01-TvOS")
