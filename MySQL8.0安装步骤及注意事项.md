MySQL安装步骤


1. 软件下载
MySQL下载地址：https://dev.mysql.com/downloads/mysql/

在网页下方点击 'Go to Download Page"，在弹出的页面下方有两个可供下载的文件，一个是(mysql-installer-web-community-8.0.12.0.msl),表示是在网页上直接安装。另外一个是（mysql-installer-community-8.0.12.0.msl），表示下载到本机后在安装。

在弹出的新页面点击选择最下方的 No thanks,just start my download.然后弹出窗口，选择 运行或者保存到本地安装。


2.软件安装
  点击运行后，在弹出的安装界面，首先在License Agreement界面，勾选I accept the license terms，点击next。
  然后在Choosing a Setup Type 页面，选择Custom，然后点击next.

<img src='http://dp2003.com/img/zj/02.png' width='480px'/>

 <img src='http://dp2003.com/img/zj/MySQL03.png' width='480px'/>

 <img src='http://dp2003.com/img/zj/MySQL04.png' width='480px'/>

 <img src='http://dp2003.com/img/zj/MySQL05.png' width='480px'/>

2．软件安装

 <img src='http://dp2003.com/img/zj/MySQL06.png' width='480px'/>

 <img src='http://dp2003.com/img/zj/MySQL07.png' width='480px'/>

 <img src='http://dp2003.com/img/zj/MySQL09.png' width='480px'/>

3.配置安装目录
 
可自行决定安装到c盘或者其他分区盘，建议装在空间较大的盘

 <img src='http://dp2003.com/img/zj/MySQL12-2.png' width='480px'/>

 <img src='http://dp2003.com/img/zj/MySQL13.png' width='480px'/>

 <img src='http://dp2003.com/img/zj/MySQL15.png' width='480px'/>

 <img src='http://dp2003.com/img/zj/MySQL16.png' width='480px'/>

 <img src='http://dp2003.com/img/zj/MySQL17.png' width='480px'/>

（注意此处按照上图勾选参数，如未勾选TCP/IP选项，在8.0下可能会导致安装后期卡住）

 <img src='http://dp2003.com/img/zj/MySQL18.png' width='480px'/>


 <img src='http://dp2003.com/img/zj/MySQL19-2.png' width='480px'/>


 <img src='http://dp2003.com/img/zj/MySQL20.png' width='480px'/>


 <img src='http://dp2003.com/img/zj/MySQL21.png' width='480px'/>


 <img src='http://dp2003.com/img/zj/MySQL22.png' width='480px'/>


 <img src='http://dp2003.com/img/zj/MySQL23.png' width='480px'/>


 <img src='http://dp2003.com/img/zj/MySQL24.png' width='480px'/>


到此，MySQL安装结束。

4.设置一些必要参数。

由于在安装的时候选择网络的时候是name pipe通道（优点是安全和访问速度快），所以需要设置一些参数以确保正常运行。


打开安装目录D:\ProgramData\MySQL\MySQL Server 8.0，打开文件my.ini
将文件内的这些代码

将文件内：
```
# The following options will be read by the MySQL Server. Make sure that
# you have installed the server correctly (see above) so it reads this 
# file.
#
# server_type=3
[mysqld]
# The next three options are mutually exclusive to SERVER_PORT below.
# skip-networking
enable-named-pipe
# shared-memory
# shared-memory-base-name=MYSQL
# The Pipe the MySQL Server will use
socket=mysql=MYSQL
# The TCP/IP Port the MySQL Server will listen on
port=3306
```
修改为

```
# The following options will be read by the MySQL Server. Make sure that
# you have installed the server correctly (see above) so it reads this 
# file.
#
# server_type=3
[mysqld]

# The next three options are mutually exclusive to SERVER_PORT below.
skip-networking
enable-named-pipe
# shared-memory

# shared-memory-base-name=MYSQL

# The Pipe the MySQL Server will use
socket=MYSQL

# The TCP/IP Port the MySQL Server will listen on
# port=3306
```

（注：在dp2install第一次设置dp2kernel 配置实例的时候，SQL服务器名地址应该填：```127.0.0.1;pipe=MYSQL;protocol=NamedPipe```）
