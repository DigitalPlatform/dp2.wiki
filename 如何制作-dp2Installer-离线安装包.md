1.首先需要在本地安装 dp2Installer，并更新到最新版本。

2.在电脑桌面上新建一个文件夹，命名为`dp2Installer`。

3.启动 dp2Installer，依次点击`帮助`-`打开 dp2Installer 数据文件夹`，全选该文件夹下所有扩展名为`*.zip`的文件，并复制粘贴到桌面上已创建的`dp2Installer`文件夹中。

**扩展名为`*.zip`的文件** 目前包括：

`kernel_app.zip`

`kernel_data.zip`

`library_app.zip`

`library_data.zip`

`opac_app.zip`

`opac_data.zip`

`opac_style.zip`

`zserver_app.zip`

`zserver_data.zip`

4.回到 dp2Installer 窗口，依次点击`帮助`-`打开 dp2Installer 程序文件夹`，全选该文件夹下所有扩展名为`*.dll`，`*.exe`和`*.config`的文件，复制粘贴到桌面上已创建的`dp2Installer`文件夹中。
需要注意x64，x86 这两个文件夹也需要复制。因为里面包含有dll文件

5.用户收到安装包后需要在装有服务器的电脑上来使用。解压缩后点击其中的.exe执行文件即可。

**单机版服务器安装离线包的制作过程与上雷同。**

用户在使用过程中，通过内务前端访问服务器时，由于内务只能探测到 ClickOnce 方式安装的单机版，进入内务后系统会提示“服务器尚未安装”，用户只需要点击【否】即可。

### 另外， 新版本的单机版制作绿色安装包便捷方式：

新版本的单机版制作绿色安装包也可以采用【帮助】-【创建绿色更新包】来直接制作。“绿色更新包”是包含了 dp2libraryxe 数据文件夹和程序文件夹里面的文件，可用于更新版本。用户可以用 U 盘等方式把这个 dp2libraryxe_update.zip 文件拷贝下来，然后带到需要升级的电脑上，去给绿色安装方式的 dp2libraryxe 进行升级。

详情参考[文档](https://github.com/DigitalPlatform/dp2/issues/877)