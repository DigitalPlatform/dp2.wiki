单机版服务器安装完毕后，也可以为单机版安装OPAC。没有安装OPAC时，在单机版服务器上点击【维护】-【打开浏览器访问 dp2OPAC】命令，系统会提示“dp2 OPAC尚未安装”。

安装OPAC步骤：

点击【维护】-【安装dp2 OPAC】，系统开始安装，完毕后提示“dp2 OPAC安装完成”。
出现提示框【本机可以使用 http://localhost:8081/dp20PAC 】访问
如提示【supervisor密码为空，本次dp2 OPAC不启动】
需要去dp2内务下，添加supervisor密码。
修改路径：dp2内务菜单【常用窗口】-【修改密码窗】-选择工作人员-用户名填写supervisor-添加密码
重新启动dp2Library XE V3。
然后点击【维护】-【打开浏览器访问 dp2OPAC】，看看可否正常访问。
如果不行，点击【维护】-【重新安装 dp2OPAC数据目录和应用程序目录】命令。

**以上安装完毕之后，重启单机版服务器。**
然后在浏览器里输入单机版OPAC的URL后面加上一段“/searchbiblio.aspx”。
比如，OPAC本身URL为:http://localhost:8081/dp2OPAC， 输入为:http://localhost:8081/dp2OPAC/searchbiblio.aspx

## 单机版服务器模块升级之后

先将单机版服务器升级，然后退出，电脑重启后在浏览器里输入单机版OPAC的URL地址，后面要加上一段“/searchbiblio.aspx”

如果点击【维护】-【打开浏览器访问 dp2OPAC】命令不能正常访问OPAC,请按照以下步骤操作：

1) 首先升级 dp2libraryxe 到最新版本；
2) 在 dp2libraryxe 中，执行“工具/注册 dp2OPAC 为 WebApp”
3) 在 dp2libraryxe 中，执行“工具/启动 IIS Express”

以后每当遇到这种情况，可以执行一下【工具】-【启动 IIS Express】

【工具】菜单里面的几个命令都比较原始一点，这些命令很多都会让 IIS Express 停止运行，所以最后要用“启动 IIS Express”启动一下。

重新启动 Windows，重新启动 dp2libraryxe，其实也是起到了这个作用

