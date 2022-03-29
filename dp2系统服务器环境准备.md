## 1. 操作系统
1）操作系统安装最低要求为Windows Server 2008 R2（64位）或以上版本，建议安装Windows Server 2012标准版（或数据中心版）。  
   为了确保服务器能够正常运行，并且支持预期的年限，还要同步确认内存、CPU、磁盘空间大小等是否满足要求。
2）如果操作系统是win7 需要下载win7 的SP1资源包。

3）安装所有的Windows更新补丁包，可选更新也装上。    
4）启用防火墙。  
   以上两步是确保服务器安全性必不可少的步骤。

5）打开ping功能。打开ping功能的目的，是为了便于用户使用过程中出现问题时可以用前端电脑ping服务器，以确认前端和服务器之间的连接状态。
具体操作参考：https://github.com/DigitalPlatform/dp2/issues/390   

## 2. 启用windows的IIS组件
IIS全称“Internet Information Services”, IIS组件是一种Web(网页)服务组件。如果要部署OPAC系统，需要提前启用windows的IIS组件。
参考：[[如何启用IIS]]

## 3. 启用windows的MSMQ组件
如果部署公众号模块，那么要启用windows的MSMQ组件。MSMQ消息队列用于dp2系统给微信公众号传递业务消息。
参考：[[如何启用MSMQ组件]]

## 4. 检查电脑上.NET Framework版本是否达到4.7.2  
如何检查.NET版本参考：https://github.com/DigitalPlatform/dp2/issues/294  。windows server 2008R的操作系统需要先具备两个证书后才能安装4.7.2，相关说明也在文档里面。

dp2 installer安装时会自动检查并安装.NET framework 4.7.2。如果自动安装不成功，再考虑手动安装 https://github.com/DigitalPlatform/dp2/issues/329。   

## 5 安装底层数据库软件
dp2系统支持MS SQL Server、Oracle、MySQL、SQLite等数据库底层。   
如果用户单位有正版授权许可的MS SQL Server或Oracle，可以优先作为底层数据库。SQLite一般用于单机版服务器。    
   
数字平台缺省安装MySQL社区版。MySQL安装步骤请参考 [MySQL8.0安装步骤及注意事项](https://github.com/DigitalPlatform/dp2/wiki/MySQL8.0%E5%AE%89%E8%A3%85%E6%AD%A5%E9%AA%A4%E5%8F%8A%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A1%B9)。

底层数据库软件必须提前安装，后面部署系统安装dp2kernel是在数据库具备的前提下安装的。

## 6 安装MongoDB数据库

MongoDB数据库主要用于存储访问日志，访问计数，出纳历史，书目摘要等。MongoDB数据库也要提前安装，后面部署系统安装dp2Library时需要用到。

详细安装步骤请参考 [MongoDB安装步骤](https://github.com/DigitalPlatform/dp2/wiki/MongoDB安装步骤)
