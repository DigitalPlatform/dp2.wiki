

## 1 操作系统
* 1）操作系统安装为Windows Server 2008 R2（64位）或以上版本，建议安装Windows Server 2012标准版（或数据中心版）；
（培训练习的计算机要求：win7以上操作系统，64位）
* 2）安装所有的Windows更新补丁包，可选更新也装上。
* 3）启用防火墙_（在控制面板里面找到Windows Defender防火墙）_
* 4）打开ping功能（win10中的路径：【设置】-【更新和安全】-【windows安全】-【打开windows defender安全中心】-【防火墙和网络保护】-【高级设置】-【入站规则】-【文件和打印机共享（回显请求-ICMPv4-In）】-[常规]-勾选【已启用】，【操作】下选择【允许链接】）。
![image](https://user-images.githubusercontent.com/13568719/53614367-ad899c00-3c14-11e9-981b-0b9624ee7c0a.png)

## 2 启用IIS
* 由于要在IIS服务器上部署dp2OPAC系统，所以提前要把IIS组件启用。

win10中路径：【控制面板】-【程序】-【程序与功能】-点击左上方【 启用或关闭windows功能】，勾选下图中的服务组件。【万维网服务】-【应用程序开发】下面两个选项必须勾选：【.NET Extensibility 3.5】、【.NET Extensibility 4.7】

<img src='http://dp2003.com/img/zj/IIS001.png' width='480px'/>
windows server2012中的路径为:服务器管理器-添加角色-Web服务器(IIS),其中【.NET Extensibility 3.5】、【.NET Extensibility 4.7】在子菜单[应用程序开发]中
![IIS安装界面](http://112.4.71.29:8000/wp-content/uploads/2019/03/2.png)
<img src='http://112.4.71.29:8000/wp-content/uploads/2019/03/2.png'/>


## 3 启用MSMQ组件
* MSMQ消息队列用于dp2系统给微信公众号传递业务消息。

  _**（有两种方法启用MSMQ组件。**_

  _**第一种是在dp2installer程序中，点击菜单下的library/工具/启动MSMQ。**_

  _**第二种是在打开 控制面板/程序与功能，点击左上方的 启用或关闭windows功能，找到microsoft Message Queue,勾选MSMQ的服务组件。）**_


## 4 安装Microsoft .NET Framework
目前[最新版本4.6.2下载地址](https://www.microsoft.com/zh-cn/download/details.aspx?id=53323)

`先装英文版，再装中文版，安装完.Net4.6.2后，会要求重启系统。`

## 5 安装底层数据库软件
dp2系统支持MS SQL Server、Oracle、MySQL、SQLite等数据库底层，我们比较常用 MySQL。

MySQL安装过程请参考 [MySQL安装步骤](https://github.com/DigitalPlatform/dp2/wiki/MySQL8.0安装步骤及注意事项)


注意事项：
* 1）下载最新版本

* 2）MySQL数据目录一般安装到D盘，系统目录酌情考虑c盘或d盘。（如果系统只有一个盘符，则不用考虑此步骤）

* 3）建议安装时选择命名管道方式访问，同时启用TCP。（如果不启用TCP，在安装MYSQL8.0版本过程中，后期安装过程中会卡住）

`后面安装dp2kernel时，访问仅启用命名管道方式MySQL对应的连接字符串`

`127.0.0.1;pipe=MYSQL;protocol=NamedPipe`

如果启用了TCP/IP选项，注意设置后面4），5）两项，使MySQL仅允许本机访问，加强安全性。

* 4）安装中不选Open Fire Wall port，这样也能阻止外来的 TCP/IP 访问。如果安装中选择了，后期在防火墙出站规则中删除。

* 5）给防火墙加了一个入站规则，禁止 TCP 3306 端口入站。

## 6 安装MongoDB数据库

MongoDB数据库主要用于存储访问日志，访问计数，出纳历史，书目摘要等。

详细安装步骤请参考 [MongoDB安装步骤](https://github.com/DigitalPlatform/dp2/wiki/MongoDB安装步骤)

注意事项：
* 1）下载最新版本。

* 2）注意安装到空间大的磁盘，比如D盘。

* 3）mongodb限制只有本机访问。

* 4）防火墙入站规则加禁用mongodb的TCP访问端口27017。

* 5）通过dp2installer设置mongodb。~

dp2installer安装实用工具下载地址
http://dp2003.com/dp2portal/view.aspx?link=opensource.xml

安装好dp2Installer之后，点击菜单“dp2library/工具/安装MongoDB” 来配置MongoDb.

Windows Server 2008R2系统下相关环境部署问题参考：https://github.com/DigitalPlatform/dp2/issues/298