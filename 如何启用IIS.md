启用Windows的IIS服务器，主要是为了部署dp2OPAC系统。
### Windows server 2016 下如何启用
配置此电脑服务器/添加角色和功能/服务器选择/web服务器（IIS）/web服务器/应用程序开发/.NET Extensibility 4.6；ASP.NET 4.6
2016上面没有找到.net4.7的开发包，所以需要重新下载安装


### Windows Server 2012 下如何启用
进入【服务器管理器】界面-点右上角【管理】-【添加角色和功能】-从左侧【选择服务器角色】下点【服务器角色】（如果无法直接点【服务器角色】，就先点【服务器选择】，这是【服务器角色】可用，再点它）-勾选【Web服务器(IIS)】,同时确保子菜单中【应用程序开发】下属的勾选【.NET Extensibility 4.7】、【ASP.NET 4.7】处于勾选状态。


### Windows Server 2008 下如何启用
进入服务器管理器页面—选择操作—添加角色—下一步,勾选web服务器（IIS）点击下一步—下一步，角色服务页面勾选应用程序开发下的“ASP.NET”、“.NET扩展性”、“ASP”、“ISAPI扩展”、“ISAPI筛选器”，然后下一步—点击安装，安装完成后关闭。

### Win10 家庭中文版下如何启用
【控制面板】-【程序】-【程序与功能】-点击左上方【 启用或关闭windows功能】，勾选【Internet Information Services】，同时勾选【万维网服务】-【应用程序开发】下面的【.NET Extensibility 4.7】、【ASP.NET 4.7】、ISAPI扩展、ISAPI筛选器

**有些电脑上是【.NET Extensibility 4.6】，与4.7.2是兼容的版本。**

安装IIS是为后续部署OPAC做准备，对于dp2系统来说，NET.Framework有4.6或者4.7版本就够了。

如果服务器还需要安装其他系统，可能需要同时装上NET.Framework 3.5>

Windows Server 2016下如何启用IIS,**有关net framework 3.5相关的功能都不勾选才能安装成功。**

https://jingyan.baidu.com/article/91f5db1b10b2a31c7f05e320.html

https://www.cnblogs.com/yanglang/p/11056924.html