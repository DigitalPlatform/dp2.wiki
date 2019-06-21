读者RFID卡可以分为两种：一种是绑定 14443A 协议的读者IC卡，这种IC卡可以绑定多个读者，进行借还书操作时，系统会弹出【请选择读者记录】对话框来选择操作。

另一种是绑定 15693 协议的读者卡，这种读者卡只能绑定一个读者。

***
### **绑定 14443A 协议IC卡**


### **准备工作**

1. 安装 dp2-RFID中心 模块，可参考：[RFID中心的安装和配置](https://github.com/DigitalPlatform/dp2/wiki/RFID%E4%B8%AD%E5%BF%83%E7%9A%84%E5%AE%89%E8%A3%85%E5%92%8C%E9%85%8D%E7%BD%AE)中的第一章节。

2. 将 RFID 读写器插在电脑上，如果读写器是首次使用，需要在dp2-RFID中心 通过菜单 帮助/恢复读写器初始值。可参考：[RFID中心的安装和配置](https://github.com/DigitalPlatform/dp2/wiki/RFID%E4%B8%AD%E5%BF%83%E7%9A%84%E5%AE%89%E8%A3%85%E5%92%8C%E9%85%8D%E7%BD%AE)中的第二章节。

3. 升级dp2Library服务器，若有的用户单位图书馆需要机构代码，就要配置好图书馆机构代码。可参考：[RFID中心的安装和配置](https://github.com/DigitalPlatform/dp2/wiki/RFID%E4%B8%AD%E5%BF%83%E7%9A%84%E5%AE%89%E8%A3%85%E5%92%8C%E9%85%8D%E7%BD%AE)中的第三章节。

4. 升级dp2内务，如果是首次使用RFID功能，需要在参数配置界面配置 RFID读卡器接口URL。可参考：[RFID中心的安装和配置](https://github.com/DigitalPlatform/dp2/wiki/RFID%E4%B8%AD%E5%BF%83%E7%9A%84%E5%AE%89%E8%A3%85%E5%92%8C%E9%85%8D%E7%BD%AE)中的第三章节。

### **操作步骤**