## 1. 操作系统
1）操作系统安装最低要求为Windows Server 2008 R2（64位）或以上版本，建议安装Windows Server 2012标准版（或数据中心版）。    
2）安装所有的Windows更新补丁包，可选更新也装上。    
3）启用防火墙。    
4）打开ping功能。   
具体操作参考：https://github.com/DigitalPlatform/dp2/issues/390   

## 2. 启用windows的IIS组件
如果部署OPAC系统，那么要提前启用windows的IIS组件。
参考：https://github.com/DigitalPlatform/dp2/issues/393

## 3. 启用windows的MSMQ组件
如果部署公众号模块，那么要启用windows的MSMQ组件。MSMQ消息队列用于dp2系统给微信公众号传递业务消息。
https://github.com/DigitalPlatform/dp2/issues/92

## 4. 检查电脑上.NET Framework版本是否达到4.7.2  
如何检查.NET版本参考：https://github.com/DigitalPlatform/dp2/issues/294  
dp2 installer安装时会自动检查并安装.NET framework 4.7.2。如果自动安装不成功，再考虑手动安装 https://github.com/DigitalPlatform/dp2/issues/329。   

## 5 安装底层数据库软件
dp2系统支持MS SQL Server、Oracle、MySQL、SQLite等数据库底层。   
如果用户单位有正版授权许可的MS SQL Server或Oracle，可以优先作为底层数据库。SQLite一般用于单机版服务器。    
   
数字平台缺省安装MySQL社区版。MySQL安装步骤请参考 https://github.com/DigitalPlatform/dp2/wiki/MySQL8.0安装步骤及注意事项。   
   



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