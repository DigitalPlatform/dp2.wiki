借还书可以通过dp2内务的【快捷出纳窗】扫入读者证和册条形码，也可以通过dp2SSL自助借还前端系统来进行操作。一台电脑可以同时连接多个RFID读写器进行工作。


***

### **一、dp2内务借还书**


### **准备工作**

1. 安装 dp2-RFID中心 模块，可参考：[RFID中心的安装和配置](https://github.com/DigitalPlatform/dp2/wiki/RFID%E4%B8%AD%E5%BF%83%E7%9A%84%E5%AE%89%E8%A3%85%E5%92%8C%E9%85%8D%E7%BD%AE)中的第一章节。

2. 将 RFID 读写器插在电脑上，如果读写器是首次使用，需要在dp2-RFID中心 通过菜单 帮助/恢复读写器初始值。可参考：[RFID中心的安装和配置](https://github.com/DigitalPlatform/dp2/wiki/RFID%E4%B8%AD%E5%BF%83%E7%9A%84%E5%AE%89%E8%A3%85%E5%92%8C%E9%85%8D%E7%BD%AE)中的第二章节。

3. 升级dp2Library服务器，若有的用户单位图书馆需要机构代码，就要配置好图书馆机构代码。可参考：[RFID中心的安装和配置](https://github.com/DigitalPlatform/dp2/wiki/RFID%E4%B8%AD%E5%BF%83%E7%9A%84%E5%AE%89%E8%A3%85%E5%92%8C%E9%85%8D%E7%BD%AE)中的第三章节。

4. 升级dp2内务，如果是首次使用RFID功能，需要在参数配置界面配置 RFID读卡器接口URL。可参考：[RFID中心的安装和配置](https://github.com/DigitalPlatform/dp2/wiki/RFID%E4%B8%AD%E5%BF%83%E7%9A%84%E5%AE%89%E8%A3%85%E5%92%8C%E9%85%8D%E7%BD%AE)中的第三章节。

5. 已为读者绑定RFID读者卡，参考：[如何给读者绑定RFID卡](https://github.com/DigitalPlatform/dp2/wiki/%E5%A6%82%E4%BD%95%E7%BB%99%E8%AF%BB%E8%80%85%E7%BB%91%E5%AE%9ARFID%E5%8D%A1)

### **借书操作步骤**

1. 将读写器连接电脑，启动 RFID 中心, 启动内务，登录dp2服务器。

2. 在内务工具栏上点【借】按钮，打开 快捷出纳窗，系统会将焦点设到条码号输入框，此时 RFID 中心 自动打开sendkey功能，语音提示：RFID发送打开。

3. 读写器放一张读者卡，系统自动把读者卡标签内容以特定形态（例如 15693读者卡是 pii:001,tou:80，14443A读者卡是 uid:92DC9B49,tou:80）发送到输入框，加载读者成功。

4. 然后把带有RFID标签的几本图书放在读写器上，系统自动把标签内容以特定形态（例如 PII:b009,TOU:10）发送到输入框，完成借书。界面输入框下方显示绿颜色，表示借书成功。

### **还书操作步骤**

1. 将读写器连接电脑，启动 RFID 中心, 启动内务，登录dp2服务器。

2. 在内务工具栏上点【还】按钮，打开 快捷出纳窗，系统会将焦点设到条码号输入框，此时 RFID 中心 自动打开sendkey功能，语音提示：RFID发送打开。

3. 然后把带有RFID标签的几本图书放在读写器上，系统自动把标签内容以特定形态（例如 PII:b009,TOU:10）发送到输入框，完成还书。界面输入框下方显示绿颜色，表示借书成功。

***
**很快抽走图书,或者其中一本书没有读取成功，会导致图书卡的EAS标志位没写成功，借还书文本框下面显示紫色条，在图书馆读者借完书出门禁时会有报警提示。**

**此时会弹出 RFID工具窗，有黄色提示块：修改 RFID 标签 EAS 标志位时出错:没有找到 PII 为***的标签 请利用本窗口修正EAS。**

**在 RFID工具窗，工具栏中【自动纠正EAS错误】按钮为选中状态时，再次将图书放到RFID读写器上，会出现黄色提示块：UID为***的标签EAS状态为不正确，已经被自动修正。**


***

### **二、dp2SSL借还书**

### **准备工作**

1. 安装 dp2-RFID中心 模块，可参考：[RFID中心的安装和配置](https://github.com/DigitalPlatform/dp2/wiki/RFID%E4%B8%AD%E5%BF%83%E7%9A%84%E5%AE%89%E8%A3%85%E5%92%8C%E9%85%8D%E7%BD%AE)中的第一章节。

2. 将 RFID 读写器插在电脑上，如果读写器是首次使用，需要在dp2-RFID中心 通过菜单 帮助/恢复读写器初始值。可参考：[RFID中心的安装和配置](https://github.com/DigitalPlatform/dp2/wiki/RFID%E4%B8%AD%E5%BF%83%E7%9A%84%E5%AE%89%E8%A3%85%E5%92%8C%E9%85%8D%E7%BD%AE)中的第二章节。读写器型号要与借还书用的读者卡配套使用，比如 14443A 的读者IC卡要与支持 14443A 协议的读写器一起使用，15693 的高频读者卡要与支持 15693 协议的读卡器一起使用。

3. 升级dp2Library服务器，若有的用户单位图书馆需要机构代码，就要配置好图书馆机构代码。可参考：[RFID中心的安装和配置](https://github.com/DigitalPlatform/dp2/wiki/RFID%E4%B8%AD%E5%BF%83%E7%9A%84%E5%AE%89%E8%A3%85%E5%92%8C%E9%85%8D%E7%BD%AE)中的第三章节。

4. 升级dp2内务，如果是首次使用RFID功能，需要在参数配置界面配置 RFID读卡器接口URL。可参考：[RFID中心的安装和配置](https://github.com/DigitalPlatform/dp2/wiki/RFID%E4%B8%AD%E5%BF%83%E7%9A%84%E5%AE%89%E8%A3%85%E5%92%8C%E9%85%8D%E7%BD%AE)中的第三章节。

5. 已为读者绑定RFID读者卡，参考：[如何给读者绑定RFID卡](https://github.com/DigitalPlatform/dp2/wiki/%E5%A6%82%E4%BD%95%E7%BB%99%E8%AF%BB%E8%80%85%E7%BB%91%E5%AE%9ARFID%E5%8D%A1)。

6. 安装 dp2SSL-自助前端，升级到最近版本，并设置好参数，参考：[dp2SSL的安装与配置](https://github.com/DigitalPlatform/dp2/wiki/dp2SSL%E7%9A%84%E5%AE%89%E8%A3%85%E4%B8%8E%E9%85%8D%E7%BD%AE)。

### **借书操作步骤**

1. 将多协议读写器连接电脑，启动 RFID 中心, 启动 dp2SSL，登录dp2服务器。

2. 点击 dp2SSL 界面的 借书 按钮，在读写器放1张读者IC卡，dp2SSL 界面右侧自动识别出对应的读者身份UID，证条码号，姓名，单位。

   如果不小心放多张读者IC卡，dp2SSL 界面右侧提示：**读卡器上放了多张读者卡。请拿走多余的**。拿走多余的卡，系统就正确识别出一张卡对应的读者。

   若一张读者卡处于注销状态，dp2SSL 界面右侧自动识别出读者，读者显示上没有明显区别，但是借书时失败，在书信息下方提示读者证状态为注销。停借、挂失状态也同样的效果。

   若放一张没找绑定读者的IC卡，dp2SSL 界面右侧提示：没有找到。

3. 在读写器上放图书，dp2SSL 界面左侧显示了图书的信息，点击 借 按钮，提示：借书操作成功。

