

dp2Circultion Project 的属性中，

属性页“安全性”，要去掉“启用ClickOnce安全设置”，否则启动 dp2circultion 进行运行或者调试的时候，命令行参数无法传递过去。
属性页“调试”，在“命令行参数”中填写“develop”，这个参数在程序发生未捕获的异常时，将异常抛给 Visual Studio 调试环境。否则就是产品运行状态，这些异常会被捕获，弹出一个对话框提示是否要发给 dp2003.com 服务器。