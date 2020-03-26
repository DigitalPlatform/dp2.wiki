有两种方法启用MSMQ组件。

### 第一种办法：手动启动
**winw10系统**：
打开 【控制面板】/【程序与功能】，点击左上方的 【启用或关闭windows功能】，找到【microsoft消息队列MSMQ服务器】,勾选【microsoft消息队列MSMQ服务器核心】。

**server 2012无法手动启动，但可以从以下路径查看是否启动**:
【服务器管理器】-【管理】-【添加角色和功能】-【服务器选择】-【功能】-勾选【消息队列】-勾选【消息队列服务】
<img src='http://dp2003.com:8088/doc/Public/Uploads/2020-03-26/5e7c9e63e4512.png'/>

### 第二种方法：自动启动

推荐采用第一种办法手动启动，自动启动存在启动不成功的现象。

在dp2installer程序中，点击菜单【dp2library】/【工具】/【启动MSMQ】。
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