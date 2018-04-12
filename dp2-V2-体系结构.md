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

  dp2 代码地址： https://github.com/DigitalPlatform/dp2

## dp2技术路线
* 基于微软 .NET Framework 平台，用C#语言开发的。
* 采用 C/S(客户/服务器) 与 B/S(浏览器/服务器)混合模式。 C/S例如dp2内务/应用服务器，B/S例如浏览器/dp2OPAC
* 内部数据结构采用XML格式，可扩充性强。
* 系统模块间基于WebService接口技术进行分布，灵活性强，便于二次开发。
* 充分利用参数配置文件和C#脚本文件来定义系统参数和特性。

## dp2体系结构
* 第1层：数据库服务器（MS SQL Server、Oracle、MySQL、SQLite等）
* 第2层：dp2Kernel数据库内核
* 第3层：dp2library图书馆应用服务器，以及一些dp2Kernel数据库内核的前端工具
* 第4层：dp2Circulation内务，dp2Catalog编目，Z39.50服务器，dp2OPAC公共查询服务器