dp2系统增加Z39.50检索功能后，涉及到服务器和内务前端的升级。这次服务器和内务升级均要求安装.net.framework 4.7.2这个模块。

***

1. 打开内务如果出现有关.net.framework 4.7.2的英文提示，或者打不开内务。均可参考文档处理，文档地址：https://github.com/DigitalPlatform/dp2/issues/380 

2. 服务器升级的处理：https://github.com/DigitalPlatform/dp2/issues/329

3. 此次功能的改进还涉及到内务访问服务器方式的改变。以往内务一般是通过http协议服务器（http协议是加密级别最高的一种方式），现在需要换成其他方式。推荐rest.http或者basic.http方式。详细设置请参考文档。[如何为服务器设置其他协议的访问方式](https://github.com/DigitalPlatform/dp2/issues/381)