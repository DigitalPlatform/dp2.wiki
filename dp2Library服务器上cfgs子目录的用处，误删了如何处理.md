dp2Library服务器上的cfgs子目录用于存放各种显示格式的配置文件和服务器端常用的一些配置文件，其上的配置一般不会去更改。

误删了dp2Library服务器上的cfgs子目录后，可以先确认最近的大备份是什么日期，大备份到当前日期之间有没有对cfgs子目录中的配置文件做过修改。确认没有修改过，可以将这份大备份中的.bak文件采用“恢复空服务器”的方式恢复到本地服务器（可以是单机版，也可以是标准版），具体恢复步骤详见文档：[如何用大备份恢复系统](https://github.com/DigitalPlatform/dp2/wiki/%E5%A6%82%E4%BD%95%E7%94%A8%E5%A4%A7%E5%A4%87%E4%BB%BD%E6%81%A2%E5%A4%8D%E7%B3%BB%E7%BB%9F)

大备份恢复后，在数据文件中找到【library_data】子目录下的【cfgs】子目录，拷贝到需要的服务器的【library_data】子目录下就可以了。

标准版服务器【library_data】子目录路径：dp2Installer安装使用工具上点【dp2Library】-【打开数据文件夹】-选择需要的实例-进入【library_data】。

单击版服务器【library_data】子目录路径：单机版服务器-点【帮助】-【用户文件夹】-【library_data】。