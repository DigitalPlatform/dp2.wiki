dp2Kernel, dp2Library, dp2OPAC这三个服务器的升级是通过dp2Installer工具完成的，在服务器上启动dp2Installer，如果dp2Installer有新版本，会出现更新提示，升级完dp2Installer之后，dp2Installer会负责3个服务器模块的升级。

# 升级dp2Installer

### 一般升级步骤：

1）启动dp2Installer，如果dp2Installer有新版本，会出现更新提示，点【确定】，显示更新dp2 Installer的进度条。

2）dp2Installer更新完成后，Windows弹出提示页面，点【仍要运行】。

3）dp2Installer被打开，弹出提示窗口，列出有新版本的模块，询问是否升级，点【是】。

4）dp2Installer会升级对应的服务器模块，窗口显示升级的过程，升级完成后，显示升级结束以及完成的时间。

5）打开dp2内务连上服务器，访问正常。

【注意】如果在第三步询问是否升级时点了【否】，可以不用重新打开dp2Installer，点【文件】菜单下的【自动升级全部产品】，在弹出的窗口点【是】也可以完成三个服务器的升级。

### 异常处理：

如果没有出现更新提示，请退出dp2Installer，再次启动dp2Installer。如果依然没有出现提示，反复退出启动这样操作几次，直到出现更新提示为止。

如果反复多次，一直没有出现dp2Installer更新提示，那么通过dp2003.com的[ClickOnce安装地址](http://dp2003.com/dp2Installer/v3/publish.htm)重新安装一次dp2Installer，这样即强制升级dp2Installer，dp2Installer升级后会负责3个服务器模块的升级。











