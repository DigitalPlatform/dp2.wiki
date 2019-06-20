### **一、RFID中心安装**

### **安装步骤**

1）RFID 中心在线安装地址：https://dp2003.com/rfidcenter/v1/publish.htm， 用户可点击安装地址进入浏览器 dp2-RFID 中心安装页面，页面提示系统必备组件是：Microsoft .NET Framework 4.7.2 (x86 和 x64)，点击 【安装】 按钮，系统会先将setup.exe安装程序下载到本地，用户双击打开该文件，系统弹出 【RfidCenter 安装程序】对话框，里面会有对Microsoft.NET Framework 4.7.2的说明。用户点击【接受】按钮，系统自动安装Microsoft.NET Framework 4.7.2。

  安装完毕后弹出【应用程序安装-安全警告】，用户点击【安装】，系统开始安装 RFID 中心，下面绿色的进度条显示了安装进度，安装过程需要几分钟。

  如果在上述过程中系统自动下载Microsoft.NET Framework 4.7.2不成功，RFID 中心将无法正常安装。用户也可以手动下载。下载地址：https://github.com/DigitalPlatform/dp2/issues/121。 下载完后再回到 RFID 中心安装地址继续安装。

2）安装完系统弹出橙色 dp2-RFID 中心 窗口，有灰色块提示：正在初始化 RFID 设备，同时有语音提示：RFID 中心启动，很快窗口会变红色，窗口的【操作历史】属性页记录了：版本号、更新捕获信息，有红色块提示：当前尚未连接读卡器。

3）RFID中心如果需要升级，在 dp2-RFID 中心 窗口的操作历史属性页会提示：**自动更新完成。重启可使用新版本**。点击窗口 文件/退出，再重新打开RFID中心，操作历史 属性页会显示新的版本号。


### **二、RFID读写器**

dp2-RFID中心安装好了，需要连接RFID读写器与dp2内务进行操作。

### **RFID读写器的分类**

1）实验用的高频微功率读写器

2）正式用的馆员工作站平板读写器

3）借还书用的中功率一体机

 目前RFID读写器设备一般是通过USB连接电脑 。微功率读写器直接通过USB电脑供电，中功率的读写器单独供电。

 （一些小读写器出厂设备盘点时蜂鸣，或者前面设置了主动模式模拟键盘输入的话。建议如果RFID读写器是首次使用，请在在dp2-RFID中心 通过菜单 帮助/恢复读写器初始值，将读写器置为被动模式和取消蜂鸣。）

### **三、dp2内务中配置RFID读写器**

1）首先要确认dp2Library服务器为最新版本：dp2Library标准版服务器通过dp2installer升级，单机版服务器dp2libraryxe直接升级。

2）为dp2Library服务器library.xml配置本馆机构代码:打开 dp2Installer,点击菜单：dp2Library/打开数据文件夹，选择相应的配置实例，找到library.xml文件，该根元素下的 rfid 元素，其下用 ownerInstitution 元素定义馆藏地和 RFID 所属机构代码的映射关系。


例1:
```
<rfid>
	<ownerInstitution>
		<item map="/" isil="CN-110108-1-NLC" />
	</ownerInstitution>
</rfid>
```
上面代码定义了总馆模式下馆藏地的映射关系。馆藏地“流通库”、“阅览室”等都会被映射为 `CN-110108-NLC`。

例2:
```
<rfid>
	<ownerInstitution>
		<item map="海淀分馆/" isil="CN-000001-1-HD" />
		<item map="西城分馆/" isil="CN-000001-1-XC"/>
	</ownerInstitution>
</rfid>
```
上面代码定义了分馆模式下的映射关系。馆藏地“海淀分馆/阅览室”会被映射到 `CN-000001-HD`，"西城分馆/流通库"会被映射到 `CN-000001-XC`。都是 ISIL 代码。

**注：如果用户单位还不确定本馆的机构代码，可以先不配置，先加工标签，后面确定的机构代码之后，再重新修改一下标签。**

3）在dp2内务中配置RFID读卡器接口 URL，首先dp2内务也需要升级到最近版本（重新打开内务会自动更新）

  如果没有定义这个 URL，那么内务就不具备 RFID 相关功能，定义了RFID读卡器接口 URL内务才有RFID相关功能，操作如下：
 
  打开内务点菜单 帮助/参数配置，打开【参数配置】对话框，切换到【读卡器】属性页，在 RFID读卡器接口 URL 文本框输入URL，也可以点 设为常用值 按钮，常用值为 ipc://RfidChannel/RfidServer。这个参数是RfidCenter.exe 这个 .NET Remoting Server 的地址，内务使用该地址访问rfidcenter。