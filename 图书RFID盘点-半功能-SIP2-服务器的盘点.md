半功能 SIP2 服务器的意思是，服务器只提供一个接口ItemInfo() API用于盘点系统获取数据（但其 ItemInfo() API 不能识别机构代码请求参数），不提供接口（ ItemStatusUpdate() API）用于盘点后结果的上传。

由于半功能SIP2服务器的盘点结果只能存储在盘点电脑上，所以一般建议用户**固定在同一台电脑上盘点**。**如果要更换盘点电脑，需要先将原来盘点电脑上的盘点数据全部拷贝到新电脑上。**

### 半功能 SIP2 服务器盘点的完整流程：

**准备阶段**：准备盘点电脑与高频盘点仪-连通电脑与高频盘点仪-安装dp2ssl绿色版和Rfid中心并进行参数配置-将UID->PII对照表导入dp2ssl用户文件夹（UID->PII对照表必须为txt文档，并且）

**盘点阶段**：

***

## 盘点相关的设备和软件
盘点所涉及到的设备有：RFID高频盘点仪；可以移动的电脑（带蓝牙）；

用于盘点的电脑要求：win10正版操作系统，补丁完整。内存8G以上，无阻碍dp2系统运行的第三方软件。

盘点所涉及的软件有：dp2ssl绿色版；RFID中心（目前用的都是测试版）

## 一、盘点前的准备
1.需要先将RFID高频盘点仪与盘点的电脑的蓝牙相连，并通过r-tool工具确认盘点仪工作正常。

在windows-【设置】-【设备】中配置。具体连接过程详见[RFID高频点检仪的使用](https://github.com/DigitalPlatform/dp2/issues/757)第三章节“3.PC配置工具使用”。

2.确保盘点中所涉及的层架标已经完成了加工。如何加工层架标请参考[相关文档](https://github.com/DigitalPlatform/dp2/issues/759)

3.dp2SSL绿色版的安装详见[文档](https://github.com/DigitalPlatform/dp2/wiki/dp2ssl-%E7%BB%BF%E8%89%B2%E7%89%88%E7%9A%84%E5%AE%89%E8%A3%85)。
测试版Rfid中心安装地址：https://dp2003.com/rfidcenter/v1_dev/publish.htm

4.对于半功能的 SIP2 服务器，需要先在盘点的电脑上dp2ssl的用户文件夹中配置inventory.xml 文件，并在 dp2ssl 设置对话框中，配置 SIP2 服务器信息以及机构代码。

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
在dp2ssl【系统参数】属性页，在【SIP2服务器】下，需要配置：

【地址和端口号】中，IP地址和端口号之间用英文冒号分隔。

【用户名】和【密码】需要配置存在于SIP2服务器中的用户名和密码。

【编码方式】一栏保持系统默认的“utf-8”格式。

【机构代码】一栏配置SIP2服务器中所配置的Rfid标签所属的机构代码。如果SIP2服务器上没有配置机构代码，这里需要按照Rfid国家标准配置一个恰当的机构代码,以验证所盘到的标签中机构代码是否一致。

注：

1.OI是一个单独的SIP2接口，半功能SIP2服务器可能有几种情况：没有OI接口，无法进行服务器端机构代码验证。如果dp2ssl中不配置机构代码，盘点过程中无法校验对照表中的机构代码，只要盘点仪所识别的标签中PII与服务器上的PII对应，即判断通过

如果SIP2服务器有OI端口，但服务器上没有配置OI,

在【全局】下，设置【功能类型】为“盘点”。

配置完后，点关闭【系统参数】属性页，并退出dp2ssl,然后重新进入。

SIP2服务器都配置好后，盘点模块上不会显示服务器的名称。

### 导入UID-PII对照表
在dp2ssl中，点击【盘点】，进入【主菜单】。点【维护】-【导入UIC->PII对照表】，将预先准备好的uid.txt导入dp2ssl。

UIC->PII对照表是一个用来存放UID与UII(标签机构代码+PII)对照关系的.txt文本文件。

导入完成后，系统提示：导入完成。共处理条目x个，新建本地库记录x个，修改本地库记录x个，删除本地库记录x个。

**dp2ssl导入UIC->UII对照表的过程，是一个按照UID查重并追加记录的过程**。

如果同一个对照表中包含多条记录的UID和UII完全相同，系统只会导入一条记录；

如果同一个对照表中包含多条记录的UID完全相同，且UII不完全相同，系统在将所有记录导入之后，发现这些记录中有UID重复的，系统会从前往后删掉UID重复的记录。对于UID相同的记录只会保留最后一条。系统所报的删除本地库记录数量就是指的导入过程中系统判断UID重复并删除的这些记录。

uid.txt导入dp2ssl后，数据进入dp2ssl用户文件夹中的inventory_items.db数据库中。

如果本次导入对照表之前，就已经导过对照表到数据库中，在本次导入的过程中，系统会将数据库中已有的记录和当前导入的数据同时进行UID查重处理。系统到后后所报的修改本地库记录数量，就是导入过程中，系统识别到数据库中已有数据的UID与本次导入的重复了，并将数据的UII修改为本次导入数据中对应的UII的记录数量。

**inventory_items.db数据库只能通过DB Browser (SQLite)软件开查看内容。**如何查看数据库中的记录，请参考相关文档介绍。





