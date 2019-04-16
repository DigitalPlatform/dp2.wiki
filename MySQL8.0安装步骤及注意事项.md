MySQL安装步骤


### 1. 软件下载
MySQL下载地址：https://dev.mysql.com/downloads/mysql/

在网页下方点击 'Go to Download Page"，在弹出的页面下方有两个可供下载的文件，一个是(mysql-installer-web-community-8.0.12.0.msl),表示是在网页上直接安装。另外一个是（mysql-installer-community-8.0.12.0.msl），表示下载到本机后在安装。

在弹出的新页面点击选择最下方的 No thanks,just start my download.然后弹出窗口，选择 运行或者保存到本地安装。


### 2.软件安装
  1）点击运行后，在弹出的安装界面，首先在License Agreement界面，勾选I accept the license terms，点击next。
 
  2）然后在Choosing a Setup Type 页面，选择Custom，然后点击next.

3）在Select Products and Features页面，按照下图选择MySQL Servers 8.0.12 -X64,然后点击next.

 <img src='http://dp2003.com/img/zj/MySQL09.png' width='480px'/>
   
若系统中未安装VC++2015,安装选项中会提示,此时点击Execult执行安装即可

4）在path conflicts 界面下，可以根据磁盘容量的情况自行选择安装在c盘或者其他盘。点击next。

5）在点击两个NEXT后，到了Group Replication后，根据下图选择第一个选项Standalone MySQL Server/Classic MySQL Replication.然后点击下一步

 <img src='http://dp2003.com/img/zj/MySQL16.png' width='480px'/>

 6）在Type and Networking 界面，按照下图所示同时勾选中TCP/IP和Named Pipe（如果不勾选TCT/IP，在MySQL8.0版本安装会导致后期卡住。
如果启用了TCP/IP选项，要使MySQL仅允许本机访问，加强安全性。）。

 7）为了系统更加安全，注意不勾选Open Windows Firewall ports for network access.这样能阻止外来的 TCP/IP 访问。如果安装中选中了，则会给防火墙的入站规则中增加允许3306端口，在安装完成之后可以在防火墙入站规则禁止 TCP 3306 端口入站。


 <img src='http://dp2003.com/img/zj/MySQL17.png' width='480px'/>

8）在Authentication Method页面下，按照下图选择第二项 Use Legacy Authentication Method（Retain MySQL 5.X compatibility），点击Next下一步。
（如果此项选择第一项 Use Strong Password Encrption For Authentication,在安装到后面的时候会在 Apple Configuration 下出现"starting Server错误。）



 <img src='http://dp2003.com/img/zj/my-18-1.png' width='480px'/>

在Accounts and Roles 页面下，设置密码，点击Next。



在Windows Service页面下，默认缺省不做修改。一路点击Next，直到安装结束。

 <img src='http://dp2003.com/img/zj/MySQL20.png' width='480px'/>


### 3.设置一些必要参数。

1）由于在安装的时候选择网络的时候是name pipe通道（优点是安全和访问速度快），所以需要设置一些参数以确保正常运行。


2）打开安装目录D:\ProgramData\MySQL\MySQL Server 8.0，windows系统默认将C:\"ProgramData文件夹设置为隐藏,需设置显示隐藏文件才能找到此文件夹.打开文件my.ini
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

3）修改my.ini配置完毕后，在windows服务下，需要重新启动一下MySQL服务。

4）在dp2installer，创建dp2kernel实例，SQL服务器名地址应该填：（```127.0.0.1;pipe=MYSQL;protocol=NamedPipe```），正常通过SQL连接验证，配置dp2kernel成功。
