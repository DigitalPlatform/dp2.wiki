ryh注：分成2步：先从mongodb官网下载.msi文件，并进行安装。这个.msi安装的过程很粗糙，并没有包含配置数据目录和注册Windows Service的步骤。然后用dp2Installer里面的安装mongodb功能来完成配置和安装，另外试一下ctrl+安装Mongodb是不是删除Mongodb注册为windows service。

在library.xml设置对应的访问参数（通过library实例的设置按钮进行设置即可）放在dp2library实例安装的地方。
   
下面的几个图片显示不出来，步骤描述尽量用文字写清楚，可以不加图片，特殊必要的地方再加图片。   

*** 


### MongoDB下载地址

1.下载地址：  https://www.mongodb.com/download-center?jmp=nav#community 

点击Community Server,在打开的窗口下系统会自动选择对应的系统版本，按图示点击DOWNLOAD图标。

<img src='http://dp2003.com/img/zj/MongoDB02.png' width='480px'/>


2.安装软件
在安装界面点击2次next,到了Choose Setup Type界面，点击custom可以根据硬盘空间自定义选择安装在C盘或者其他盘。


 在Service Configuration页面下，按照默认参数不做修改，然后点击next下一步


<img src='http://dp2003.com/img/zj/MongoDB09.png' width='480px'/>

**（注意！一定要把下图 Install MongoDB Compasss这个勾选项去掉，否则安装将花费大量时间安装）**

<img src='http://dp2003.com/img/zj/MongoDB11-2.png' width='480px'/>


点击next下一步后，在下一个页面下点击install,按照提示直到结束。

3.到此MongoDB安装完毕。

4.我们最后打开Mongo_data目录（默认安装在c盘根目录下），通过dp2installer来安装MongoDB服务，具体我们可以打开dp2installer,选择菜单下的dp2library/工具/安装MongoDB,就可以自动启用MongoDB服务了，并且在Mongo_data目录下，我们可以查看到mongod.cfg文件打开后的参数如下
 
bindIp默认为127.0.0.1,   port默认为27017。不必修改（如果不是这个默认值，需要修改为图中参数）。

<img src='http://dp2003.com/img/zj/MongoDB16.png' width='480px'/>

<img src='http://dp2003.com/img/zj/MongoDB17.png' width='480px'/>


5.配置dp2library.xml，我们可以在dp2installer里面点击菜单下的dp2library下的配置实例，选中实例，点击修改按钮，进入到 修改一个实例 的窗口。在最下方有一个 配置dp2library.xml 按钮，点击后，就可以选择 自动配置MongoDB参数 了。


<img src='http://dp2003.com/img/zj/my18-2.png' width='480px'/>
