有两种方法启用MSMQ组件。


第一种办法：是在打开 控制面板/程序与功能，点击左上方的 启用或关闭windows功能，找到microsoft Message Queue,勾选MSMQ的服务组件。


第二种是在dp2installer程序中，点击菜单dp2library/工具/启动MSMQ。
在dp2install里启动MSMQ成功会显示如下信息
```
*** 开始启用 MSMQ ***
*** 2020/1/10 20:27:15 ***

整个过程耗费的时间可能较长，请耐心等待 ...
1)
C:\WINDOWS\SysNative\dism.exe /NoRestart /Online /Enable-Feature /FeatureName:MSMQ-Container /FeatureName:MSMQ-Server
部署映像服务和管理工具
版本: 10.0.18362.1
映像版本: 10.0.18363.535
启用一个或多个功能
操作成功完成。
*** 结束启用 MSMQ ***
*** 2020/1/10 20:27:28 ***

```

[MSMQ配置说明](https://github.com/DigitalPlatform/dp2/issues/92)