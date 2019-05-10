ryh注：
分成2步：先从mongodb官网下载.msi文件，并进行安装。这个.msi安装的过程很粗糙，并没有包含配置数据目录和注册Windows Service的步骤。

然后用dp2Installer里面的安装mongodb功能来完成配置和安装，

在library.xml设置对应的访问参数（通过library实例的设置按钮进行设置即可）放在dp2library实例安装的地方。
   
下面的几个图片显示不出来，步骤描述尽量用文字写清楚，可以不加图片，特殊必要的地方再加图片。   

*** 

## 1.MongoDB下载和安装

### 下载地址：
https://www.mongodb.com/download-center?jmp=nav#community 
在打开的窗口下，检查一下操作系统版是否对应，点击DOWNLOAD图标。
目前公司测试过的4.0.9。

### 安装软件

下载完成后双击下载文件，在Welcome to the MongoDB 4.0.9 2008R2Plus SSL(64 bit) Setup Wizard界面点击next按钮,
在End-User License Agreement页面勾选 I accept the terms in the License  Agreement，点击next按钮，到了Choose Setup Type界面，点击custom按钮，在Custom Setup页面点击Browse...按钮可以根据硬盘空间自定义选择安装在C盘或者其他盘，选择完路径之后，点击next按钮

 在Service Configuration页面下，按照默认参数不做修改，然后点击next下一步

<img src='http://dp2003.com/img/zj/MongoDB09.png' width='480px'/>

**到了Install MongoDB Compass界面，一定要把下图 Install MongoDB Compasss这个勾选项去掉，否则安装将花费大量时间安装，**

<img src='http://dp2003.com/img/zj/mongodb110.png' width='480px'/>

点击next下一步后，在Ready to install MongoDB 4.0.9 2008R2Plus SSL(64 bit)页面下点击install,按照提示直到MongoDB安装成功结束,点击finish按钮。


## 2.MongoDB配置
打开刚刚保存的MongoDB安装路径，打开目录bin文件下的mongod.cfg文件，参数如下：
 
bindIp默认为127.0.0.1,   port默认为27017。不必修改（如果不是这个默认值，bindlp需要修改为127.0.0.1，port修改为27017）。
