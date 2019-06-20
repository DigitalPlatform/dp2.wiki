### **一、新书册登记RFID标签加工**

### **准备工作**

1. 安装 dp2-RFID中心 模块，可参考：[RFID中心的安装和配置](https://github.com/DigitalPlatform/dp2/wiki/RFID%E4%B8%AD%E5%BF%83%E7%9A%84%E5%AE%89%E8%A3%85%E5%92%8C%E9%85%8D%E7%BD%AE)中的第一章节。

2. 将 RFID 读写器插在电脑上，如果读写器是首次使用，需要在dp2-RFID中心 通过菜单 帮助/恢复读写器初始值。可参考：[RFID中心的安装和配置](https://github.com/DigitalPlatform/dp2/wiki/RFID%E4%B8%AD%E5%BF%83%E7%9A%84%E5%AE%89%E8%A3%85%E5%92%8C%E9%85%8D%E7%BD%AE)中的第二章节。

3. 升级dp2Library服务器，若有的用户单位图书馆需要机构代码，就要配置好图书馆机构代码。可参考：[RFID中心的安装和配置](https://github.com/DigitalPlatform/dp2/wiki/RFID%E4%B8%AD%E5%BF%83%E7%9A%84%E5%AE%89%E8%A3%85%E5%92%8C%E9%85%8D%E7%BD%AE)中的第三章节。

4. 升级dp2内务，如果是首次使用RFID功能，需要在参数配置界面配置 RFID读卡器接口URL。可参考：[RFID中心的安装和配置](https://github.com/DigitalPlatform/dp2/wiki/RFID%E4%B8%AD%E5%BF%83%E7%9A%84%E5%AE%89%E8%A3%85%E5%92%8C%E9%85%8D%E7%BD%AE)中的第三章节。

5. 提前把册条码和空白标签贴在图书上。

### **操作步骤**

1. 将RFID读写器连接电脑，启动 RFID 中心， 启动内务，登录dp2服务器。

2. 点击内务菜单 常用窗口/种册窗，点击工具栏上的 【设置】 按钮，在一般册登记对话框里，设置好本批登记册的缺省值 ，例如册类型，馆藏地，索取号宏变量等。

3. 在内务书目查询窗或者种册窗根据书目ISBN或者书目名检索，在种册窗下方的册属性页，右键新增册记录，也可以点击窗口最下方 登记 按钮。






















### **二、已有图书RFID标签加工**