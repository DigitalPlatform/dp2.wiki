早期的RfidTool和dp2内务加工RFID标签只是将册记录的PII字段单向写到RFID标签里面，没有对PII和UID建立双向关系。

为了便于盘点时分析比对数据，需要对单向加工的标签建立PII和UID双向对照关系。

Rfid Tool  1.0.9.0以上的版本在加工标签的时候会自动建立双向关联,加工后不需要批处理。可以在**关闭Rfid Tool后**从用户文件夹直接拷贝uid.txt文档即可。

点菜单【帮助】-【打开用户文件夹】，找到UID.txt存放是位置。然后关闭RfidTool,这时加工标签或者批处理中所创建的UID-UII关系就会保存到用户文件夹下的uid.txt文件中。

uid.txt中除了UID和PII之外，还包含标签的OI(OI.PII组成UII)

**UID.txt是盘点必需的文件，要妥善保管**。

将Rfid Tool中生成的uid.txt对照表直接导入盘点系统中，就可以在盘点系统本地形成对照关系（SIP2盘点下盘点），或者将对照关系上传到dp2library服务器（直连dp2library服务器下盘点）。从而加快后续的盘点速度。
