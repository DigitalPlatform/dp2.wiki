**装mongodb有很大安全风险，如果用户不熟悉mongodb建议不要自行安装。这是第三方软件，如果用户自行安装的mognodb出现安全问题，数字平台不负责。**

## 1.MongoDB下载和安装

### 下载地址：
在mongodb官网https://www.mongodb.com/download-center/community 下载。   
进入界面后，【OS】一栏为界面自动检查与当前电脑区配的操作系统版信息，需要检查匹配是否正确，如不对，要手动修改为对应类型。

【version】一栏要设置为想要下载的mongodb版本号，目前公司测试过的4.2.10。（mongodb 4.4.1只能安装在win10或者windows server 2016以上的操作系统上）   
曾经发现有的版本安装后无法正常使用，下载时需要避开这些版本。[关于安装MongoDB的问题](https://github.com/DigitalPlatform/dp2/issues/629)

【package】一栏选择“MSI”,这种格式的安装包是有安装向导的，下载后自动安装（如果选择了“zip”格式，下载时间非常长，而且没有安装向导，下文的安装过程描述不适用）。

设置好后，点击【DOWNLOAD】图标，开始下载。

### 安装软件

下载完成后双击运行mongodb安装文件，      
1）出现Welcome安装向导界面，例如显示`在Welcome to the MongoDB 4.0.9 2008R2Plus SSL(64 bit) Setup Wizard`，点击next按钮,   
2）在End-User License Agreement页面勾选，I accept the terms in the License  Agreement，点击next按钮，   
3）在Choose Setup Type界面，点击custom按钮，在Custom Setup页面的location项点击Browse...按钮，根据硬盘空间选择安装位置，例如`D:\Program Files\MongoDB\Server\4.2\`，选择完路径之后，点击next按钮，    
4）在Service Configuration页面，按照默认参数不做修改，检查确认勾中“Insatall MongoD as a Service”，然后点击next下一步   
<img src='http://dp2003.com/img/zj/MongoDB09.png' width='480px'/>

5）**到了Install MongoDB Compass界面，一定要把下面的Install MongoDB Compasss这个勾选项去掉，否则安装将花费大量时间安装，**     
点击next下一步。
<img src='http://dp2003.com/img/zj/mongodb110.png' width='480px'/>

6）在Ready to install MongoDB 4.0.9 2008R2Plus SSL(64 bit)页面，点击Install按钮,按照提示直到MongoDB安装成功结束,点击Finish按钮。   


## 2.MongoDB配置
1）打开刚刚保存的MongoDB安装路径，在目录bin文件下的mongod.cfg文件（用记事本打开），检查参数应如下：
```
# network interfaces
net:
  port: 27017
  bindIp: 127.0.0.1
```
注意关闭文件时不要保存，维持原来的样子。

2）在防火墙中禁掉27017端口。
相关防火墙设置文档：[如何防火墙中增加或禁止 TCP 端口的入站规则](https://github.com/DigitalPlatform/dp2/issues/397)

**装mongodb有很大安全风险，需要禁掉相关端口，防止外界访问。如果用户不熟悉建议不要自行安装。**

MongoDB安装成功后，可以通过【windows管理工具】-【服务】中看到启动了MongoDB Server。
