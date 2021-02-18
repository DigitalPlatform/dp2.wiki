通过dp2ssl盘点本功能SIP2服务器，盘点的结果都是保存在盘点电脑中的dp2ssl用户文件夹里面，无法上传到服务器。

dp2ssl盘底模块中的导出盘点结果功能，只能导出当前盘点的结果。如果用户想要查看之前盘点的结果，只能借助DB Browser (SQLite)软件来查看数据库中的内容。

***
安装好DB Browser (SQLite)软件后，打开软件，先确认好需要查看的dp2ssl用户文件夹地址。在dp2ssl中点击设置-输入登录密码-【打开用户文件夹】。

在DB Browser (SQLite)软件中，点击【打开数据库】，浏览到dp2ssl用户文件夹地址。选择“inventory_items.db”-【打开】。

inventory_items.db中有四种数据：

Inventory--盘点结果

log-操作动作日志记录，包含扫入的层架标信息和修改图书标签信息

UID-记录UID与PII之间的对照关系。包含提前导入的对照关系和盘点过程产生的对照关系。
