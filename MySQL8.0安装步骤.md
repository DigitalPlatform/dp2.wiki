MySQL安装步骤
1 软件下载
MySQL下载地址：https://dev.mysql.com/downloads/mysql/


2．软件安装


3.配置安装目录
 
可自行决定安装到c盘或者其他分区盘，建议装在空间较大的盘


4.产品配置

（注意此处按照上图勾选参数，如未勾选TCP/IP选项，在8.0下可能会导致安装后期卡住）


到此，MySQL安装结束。

4.设置一些必要参数。

由于在安装的时候选择网络的时候是name pipe通道（优点是安全和访问速度快），所以需要设置一些参数以确保正常运行。


打开安装目录D:\ProgramData\MySQL\MySQL Server 8.0，打开文件my.ini
将文件内的这些代码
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
port=3306```

修改成下面的代码

```# The following options will be read by the MySQL Server. Make sure that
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
# port=3306``

dp2kernel在安装实例时服务器名为：127.0.0.1;pipe=MYSQL;protocol=NamedPipe，则安装成功。(同时需确保dp2kernel服务器重启以便生效)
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
修改为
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
# port=3306""
```