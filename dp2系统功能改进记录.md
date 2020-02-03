2019/12/26
dp2circulation 测试版更新了。实体查询窗导入条码号文件的时候，会自动根据当前内务左上角选择的分馆的条码映射规则进行转换。

2019/12/14
dp2circulation 测试版更新了。实用工具窗里面的“文本行”属性页里面增加了 UID 在十进制和十六进制之间互转的功能


2019/7/9 测试版内务日志窗的浏览列表的上下文菜单，增加了一个导出“写入 RFID 统计信息”到 Excel 的新功能，对应测试issue请查看：
https://github.com/DigitalPlatform/dp2/issues/309测试用例8

2019/4/25 日志恢复功能改进，可以正常显示进度了。
2019/4/20 dp2内务增加了从Z39.50检索数据的功能

2018/11/16 17:27:03 dp2内务最新版册登记窗增加了登录号字段

2018/12/05 21:47:56 最新版 dp2library 和 dp2OPAC 中，可以经过适当配置，让 dp2OPAC 的全体访问者不能检索到书目库中的内部出版物。
https://github.com/DigitalPlatform/dp2/issues/234

2018/11/16 19:05:27 dp2installer更新了，修改了 dp2kernel 里 CacellationToken 用法的地方，使得dp2kernel内存稳定。
https://github.com/DigitalPlatform/dp2/issues/215

2018-11-16 9:30:55 dp2circulation更新了。增加了一个 checkbox，可以为登录号增加随机后缀。另外，也选了一种发生随机字符串的更短的算法

2018/11/13 dp2installer 和 dp2libraryxe 更新了。改进了 dp2 系统中外部电子资源在 856 字段的著录方式，在不设置maps856u序列号的情况下，书目设置一个856字段，通过修改library.xml文件，可以实现一个856字段匹配一个锚点链接；配置maps856u序列号后，书目配置一个856字段，可以通过修改library.xml文件实现一个856字段匹配多个锚点链接。 
https://github.com/DigitalPlatform/dp2/issues/43

2018/11/10 15:41:34 dp2circulation 更新了。改进了批修改册窗，在动作参数对话框，装入后输入焦点自动切换到增加了：册信息编辑器-登录号。方便对现有图书根据册条码登记RFID标签UID。
https://github.com/DigitalPlatform/dp2/issues/205

2018/11/10 15:25:08 dp2installer 和 dp2libraryxe 更新了，解决了dp2OPAC 新书通报刷新缓存的问题。https://github.com/DigitalPlatform/dp2/issues/207

2018/11/07 dp2library 和 dp2libraryxe 更新，打印验收单从总价，总码洋，更改为总验收价，总码洋，总册价https://github.com/DigitalPlatform/dp2/issues/195


2018/10/26 22:06:05 dp2library 和 dp2libraryxe 更新，当查重空间unique 元素检查超过1个时，系统报错和挂起 https://github.com/DigitalPlatform/dp2/issues/179 

2018/10/23 21:46:42 dp2circulation 更新。最新版本消除了种册窗用摄像头(高拍仪)捕获封面图象时的内存泄露问题。https://github.com/DigitalPlatform/dp2/issues/176


2018/10/23 21:41:30 dp2library 和 dp2libraryxe更新， GetBiblioSummary() API 可以用登录号获取书目摘要了。https://github.com/DigitalPlatform/dp2/issues/175 

2018/10/23 dp2library 更新，opac统计报表图实现动态显示年份。用户不必再通过手动更改配置文件来显示最新时间的报表。https://github.com/DigitalPlatform/dp2/issues/167

2018/10/23，dp2libraryxe更新，实现从大备份文件恢复到单机版。https://github.com/DigitalPlatform/dp2/issues/166


