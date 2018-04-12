## 目录
  * dp2 当前版本
  * dp2 技术路线
  * dp2 体系结构
  * 前端设备
  * dp2 部署
    * 服务器负载分配
    * 服务器环境要求
    * 服务器模块部署
    * 前端电脑环境要求
    * dp2内务安装
    * dp2内务访问服务器

## dp2当前版本
* dp2 ：数字平台第二代图书馆集成系统，目前版本是2.0，简称dp2 V2。dp=Digital Platform
* 早之前是dp2 V1版本。

  DT1000/1500（丹诚软件产品）和 dp2 V1都可以方便地升级到dp2 V2，有专门的升级工具。
* 从2015/5/7起dp2采用开源模式持续更新，代码放在github平台，开源协议是Apache License 2.0。


系统基于微软 .NET Framework平台，支持Windows 64位操作系统，并针对Windows 7环境进行了专门优化；

支持MS SQL Server、Oracle、MySQL、SQLite等数据库底层；

采用C/S(客户/服务器)与B/S(浏览器/服务器)混合模式。

dp2Kernel数据库内核构造了一种“逻辑数据库”的环境，dp2Kernel访问底层数据库；

dp2Library图书馆应用服务器实现了图书馆业务的功能，dp2Library访问dp2Kernel；

Z39.50服务器实现了联合编目和Z39.50协议的检索获取功能，Z39.50服务器访问dp2Library;

dp2OPAC公共查询服务器建立了一种以读者为中心的“我的图书馆”环境，dp2OPAC访问dp2Library;

dp2Manager内核管理、dp2RMS资源加工和dp2Batch批处理是数据库内核dp2Kernel的前端模块，分别提供了维护管理数据库的配置文件、加工管理数字资源对象和元数据、批处理导入导出数据记录的功能。

dp2Circulation内务/出纳前端是图书馆应用服务器dp2Library的前端模块，提供了图书馆内部业务管理和读者服务工作的全部功能界面，是图书馆工作人员日常的工作环境。

dp2Catalog编目前端是一个多协议的编目工具软件，这是一个Z39.50前端软件，也是dp2图书馆集成系统的可选编目前端。