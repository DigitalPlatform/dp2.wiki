**装mongodb有很大安全风险，如果用户不熟悉mongodb建议不要自行安装。这是第三方软件，如果用户自行安装的mognodb出现安全问题，数字平台不负责。**

## 1.MongoDB下载和安装

### 下载地址：
在mongodb官网https://www.mongodb.com/download-center/community 下载。   
在打开的界面下，检查自动区配的操作系统版是否正确，点击DOWNLOAD图标。   
目前公司测试过的4.0.9。   

### 安装软件

下载完成后双击运行mongodb安装文件，      
1）在Welcome to the MongoDB 4.0.9 2008R2Plus SSL(64 bit) Setup Wizard界面点击next按钮,   
2）在End-User License Agreement页面勾选 I accept the terms in the License  Agreement，点击next按钮，   
3）到了Choose Setup Type界面，点击custom按钮，在Custom Setup页面点击Browse...按钮可以根据硬盘空间自定义选择安装在C盘或者其他盘，选择完路径之后，点击next按钮，    
4）在Service Configuration页面下，按照默认参数不做修改，然后点击next下一步   
<img src='http://dp2003.com/img/zj/MongoDB09.png' width='480px'/>

5）**到了Install MongoDB Compass界面，一定要把下图 Install MongoDB Compasss这个勾选项去掉，否则安装将花费大量时间安装，**     

<img src='http://dp2003.com/img/zj/mongodb110.png' width='480px'/>

点击next下一步后
6）在Ready to install MongoDB 4.0.9 2008R2Plus SSL(64 bit)页面下点击install,按照提示直到MongoDB安装成功结束,点击finish按钮。   


## 2.MongoDB配置
打开刚刚保存的MongoDB安装路径，打开目录bin文件下的mongod.cfg文件，参数如下：
 
bindIp默认为127.0.0.1,   port默认为27017。

**装mongodb有很大安全风险，需要禁掉相关端口，防止外界访问。如果用户不熟悉建议不要自行安装。**
