**作废，参见https://jihulab.com/DigitalPlatform/dp2doc/-/issues/118#note_2876180**

有些用户由于服务器无法连外网，不能采用clickonce方式安装dp2installer，也无法对dp2installer进行连网升级。要用新版本时，只能更新离线安装包。更新步骤如下
***
### 1.备份OPAC虚拟目录(OPAC定制用户使用此步骤)
进入C:\inetpub\wwwroot\文件夹下，将dp2OPAC文件夹拷贝到软盘或者U盘中进行临时备份。

### 2.安装新的dp2installer。

1）将桌面的dp2installer快捷方式删除掉。

2）然后将新的压缩包解压至保存dp2installer的路径下，解压完成后，将dp2installer文件夹重命名为dp2installer+当日日期。（例：dp2installer_20210622），打开dp2installer文件夹，找到dp2Installer.exe文件，右击发送到桌面快捷方式，然后双击桌面的dp2installer打开软件。

3）收到提示“当前有模块可以更新，是否更新”，选择更新。

4）更新完成后，打开OPAC的虚拟目录，在C:\inetpub\wwwroot\文件夹下，将dp2OPAC文件夹删除。把原来的备份的dp2OPAC文件夹粘贴在C:\inetpub\wwwroot\文件夹下。(OPAC定制用户使用此步骤)

5）在IIS管理器页面的应用程序池，找到dp2OPAC，右击选择回收。(OPAC定制用户使用此步骤)
