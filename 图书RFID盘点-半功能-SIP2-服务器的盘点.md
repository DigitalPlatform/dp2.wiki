半功能 SIP2 服务器的意思是，服务器只提供一个接口ItemInfo() API用于盘点系统获取数据（但其 ItemInfo() API 不能识别机构代码请求参数），不提供接口（ ItemStatusUpdate() API）用于盘点后结果的上传。

由于半功能SIP2服务器的盘点结果只能存储在盘点电脑上，所以一般建议用户**固定在同一台电脑上盘点**。**如果要更换盘点电脑，需要先将原来盘点电脑上的盘点数据全部拷贝到新电脑上。**

### 半功能 SIP2 服务器盘点的完整流程：

**准备阶段**：准备盘点与高频盘点仪-连通电脑与高频盘点仪-安装dp2ssl绿色版和Rfid中心并进行参数配置-将UID PII文件导入dp2ssl用户文件夹

**盘点阶段**：

***

## 一. 盘点相关的设备和软件
盘点所涉及到的设备有：RFID高频盘点仪；可以移动的电脑（带蓝牙）；

用于盘点的电脑要求：win10正版操作系统，补丁完整。内存8G以上，无阻碍dp2系统运行的第三方软件。

盘点所涉及的软件有：dp2ssl绿色版；RFID中心（目前用的都是测试版）

dp2SSL绿色版的安装详见[文档](https://github.com/DigitalPlatform/dp2/wiki/dp2ssl-%E7%BB%BF%E8%89%B2%E7%89%88%E7%9A%84%E5%AE%89%E8%A3%85)。

## 二、 盘点前的准备
1.需要先将RFID高频盘点仪与盘点的电脑的蓝牙相连，并通过r-tool工具确认盘点仪工作正常。

在windows-【设置】-【设备】中配置。具体连接过程详见[RFID高频点检仪的使用](https://github.com/DigitalPlatform/dp2/issues/757)第三章节“3.PC配置工具使用”。

2.确保盘点中所涉及的层架标已经完成了加工。如何加工层架标请参考[相关文档](https://github.com/DigitalPlatform/dp2/issues/759)

3.对于半功能的 SIP2 服务器，需要先在盘点的电脑上dp2ssl的用户文件夹中配置inventory.xml 文件，并在 dp2ssl 设置对话框中，配置 SIP2 服务器信息以及机构代码。

###  配置inventory.xml 配置文件

dp2ssl 中的盘点功能，其参数需要在用户文件夹的 inventory.xml 文件中配置。

下面是一个 inventory.xml 文件的样例：

```
<?xml version="1.0" encoding="utf-8" ?>
<root>
  <library locationList="保存本库,阅览室,外借库">
  </library>

  <sip localStore="uid,inventory"/>
  <!-- sip/@localStore 属性里面的 uid 表示在本地库里面存储 UID 对照关系，inventory 表示在本地库存储盘点结果(从而也就不把盘点结果写回 SIP 服务器)-->

  <barcodeValidation>
    <validator >
      <entity>
        <range value='0000001-9999999'></range>
      </entity>
      <shelf>
        <range value='0101-0909'></range>
      </shelf>
    </validator>
  </barcodeValidation>
</root>
```

其中，root/library/@locationList 属性负责配置各个**馆藏地的名称（这个馆藏地名称需要到SIP2服务器上确认后照样配置）**。SIP2 协议方式下用到了本参数；

root/sip/@localStore 属性负责配置本地存储特性。属性值为**uid inventory二者的组合(逗号连接)**。uid 表示要在本地库里面存储 UID--> PII 对照关系，inventory 表示要在本地库里面存储盘点结果(这意味着 dp2ssl 不会把盘点结果用 SIP2 协议 API 写回服务器)。

**barcodeValidation 元素定义了条码号校验规则**。

### 配置 SIP2 服务器信息以及机构代码
在dp2ssl【系统参数】属性页，在【SIP2服务器】下，配置【地址和端口号】、【用户名】、【密码】。【地址和端口号】中，IP地址和端口号之间用英文冒号分隔。这里所配置的用户名和密码是存在于SIP2服务器中的用户名和密码。

在【全局】下，设置【功能类型】为“盘点”。

配置完后，点关闭【系统参数】属性页，并退出dp2ssl,然后重新进入。

SIP2服务器都配置好后，盘点模块上不会显示服务器的名称。



