启用Windows的IIS服务器，主要是为了部署dp2OPAC系统。

### Windows Server 2012 下如何启用
进入【服务器管理器】界面-点右上角【管理】-【添加角色和功能】-从左侧【选择服务器角色】下点【服务器角色】（如果无法直接点【服务器角色】，就先点【服务器选择】，这是【服务器角色】可用，再点它）-勾选【Web服务器(IIS)】,同时确保子菜单中【应用程序开发】下属的勾选【.NET Extensibility 3.5】、【.NET Extensibility 4.7】、【ASP.NET 3.5】、【ASP.NET 4.7】处于勾选状态。

### Win10 家庭中文版下如何启用
【控制面板】-【程序】-【程序与功能】-点击左上方【 启用或关闭windows功能】，勾选【Internet Information Services】，同时勾选【万维网服务】-【应用程序开发】下面的【.NET Extensibility 3.5】、【.NET Extensibility 4.7】、【ASP.NET 3.5】、【ASP.NET 4.7】、ISAPI扩展、ISAPI筛选器
