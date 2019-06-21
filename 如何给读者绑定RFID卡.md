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

1. 将 14443A 读写器连接电脑，启动 RFID 中心, 启动内务。

2. 在内务点击 常用窗口/读者查询窗，输入读者证号或者读者的姓名，检索出读者记录，双击读者记录装载到 读者窗 页面。

3. 点击 更多命令 选择 绑定卡号，打开 绑定卡号 窗，点击 添加 14443A 卡号，打开 选择 ISO 14443A 读者卡窗口。

4. 读写器放一张没有绑定过读者的 14443A 读者卡，在 选择 ISO 14443A 读者卡 窗口选择读者卡，点击 确定 按钮， 在 绑定卡号 窗口左边卡号区域出现添加的读者卡号（UID），点击 确定 按钮，关闭 绑定卡号 窗口，点击 读者窗 页面最下方 保存 按钮，读者证号字段内容已添加新的读者卡号（UID）。

5. 在 读者查询窗 查询读者记录，读者证号字段已添加新的读者卡号。 在RFID工具窗，可以查看已存在读者卡信息。

      **若该IC卡还要绑定其他读者，可重复以上操作。**


***

### **绑定 15693 协议卡**


### **准备工作**

1. 安装 dp2-RFID中心 模块，可参考：[RFID中心的安装和配置](https://github.com/DigitalPlatform/dp2/wiki/RFID%E4%B8%AD%E5%BF%83%E7%9A%84%E5%AE%89%E8%A3%85%E5%92%8C%E9%85%8D%E7%BD%AE)中的第一章节。

2. 将 RFID 读写器插在电脑上，如果读写器是首次使用，需要在dp2-RFID中心 通过菜单 帮助/恢复读写器初始值。可参考：[RFID中心的安装和配置](https://github.com/DigitalPlatform/dp2/wiki/RFID%E4%B8%AD%E5%BF%83%E7%9A%84%E5%AE%89%E8%A3%85%E5%92%8C%E9%85%8D%E7%BD%AE)中的第二章节。

3. 升级dp2Library服务器，若有的用户单位图书馆需要机构代码，就要配置好图书馆机构代码。可参考：[RFID中心的安装和配置](https://github.com/DigitalPlatform/dp2/wiki/RFID%E4%B8%AD%E5%BF%83%E7%9A%84%E5%AE%89%E8%A3%85%E5%92%8C%E9%85%8D%E7%BD%AE)中的第三章节。

4. 升级dp2内务，如果是首次使用RFID功能，需要在参数配置界面配置 RFID读卡器接口URL。可参考：[RFID中心的安装和配置](https://github.com/DigitalPlatform/dp2/wiki/RFID%E4%B8%AD%E5%BF%83%E7%9A%84%E5%AE%89%E8%A3%85%E5%92%8C%E9%85%8D%E7%BD%AE)中的第三章节。

### **操作步骤**

1. 将 15693 读写器连接电脑，启动 RFID 中心，启动内务。

2. 在内务点击 常用窗口/读者查询窗，输入读者证号或者读者的姓名，检索出读者记录，双击读者记录装载到 读者窗 页面。

3. 点击 更多命令 选择 创建 RFID 读者卡（ISO15693），打开 RFID 读者卡 窗。

4. 读写器上方一张空白读者卡，点击右上角的 保存 按钮，打开 选择 RFID 读者卡 窗，点击 确定，提示保存成功。

5. 点击 读者窗 页面最下方 保存 按钮，在RFID工具窗，可以查看已存在读者卡信息的 PII 值为读者证号。


***
完成读者绑定RFID卡后，读者就可以用RFID卡进行借还书操作。可参照：[RFID借还书流程](https://github.com/DigitalPlatform/dp2/wiki/RFID%E5%80%9F%E8%BF%98%E4%B9%A6%E6%B5%81%E7%A8%8B)