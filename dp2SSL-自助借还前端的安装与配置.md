安装 dp2SSL-自助借还 系统前需要提前安装好 dp2-RFID 中心，连接好 RFID 读写器，可参照：[RFID中心的安装和配置](https://github.com/DigitalPlatform/dp2/wiki/RFID%E4%B8%AD%E5%BF%83%E7%9A%84%E5%AE%89%E8%A3%85%E5%92%8C%E9%85%8D%E7%BD%AE) 的第一章节。


***


### 一、**dp2SSL的安装**

### **安装步骤**

1）dp2SSL 在线安装地址：https://dp2003.com/dp2SSL/v1/publish.htm ， 用户可点击安装地址进入浏览器 dp2SSL-自助借还 安装页面，页面提示系统必备组件是：Microsoft .NET Framework 4.7.2 (x86 和 x64)，点击 【安装】 按钮，系统会先将setup.exe安装程序下载到本地，用户双击打开该文件，系统弹出 【dp2SSL 安装程序】对话框，里面会有对Microsoft.NET Framework 4.7.2的说明。用户点击【接受】按钮，系统自动安装Microsoft.NET Framework 4.7.2。

  安装完毕后弹出【应用程序安装-安全警告】，用户点击【安装】，系统开始安装 dp2SSL-自助借还，下面绿色的进度条显示了安装进度，安装过程需要几分钟。

  如果在上述过程中系统自动下载Microsoft.NET Framework 4.7.2不成功，RFID 中心将无法正常安装。用户也可以手动下载。下载地址：https://github.com/DigitalPlatform/dp2/issues/121 。 下载完后再回到 dp2SSL-自助借还 安装地址继续安装。

2）安装完系统弹出全屏 dp2SSL-自助借还 系统，界面中间出现几个不同颜色块：借书、还书、续借、设置、版本号和错误信息。

  首次安装 dp2SSL 会有错误信息块，点击 错误信息，界面最上方提示错误信息：RFID 中心 URL 尚未配置（因此无法从 RFID 读写器读取信息）。

  点击主界面按钮，点击 设置，输入锁屏密码（），

  

3）升级，