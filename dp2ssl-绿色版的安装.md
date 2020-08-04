
绿色版具有如下特点：

可以由普通 Windows 用户和 Administrator 用户(Windows Service 的 LocalSystem 身份)来启动。而 ClickOnce 难以被后者启动；
可以由 dp2ssl 具有的远程管理界面进行重启。包括自动升级后重启新版本。为了便于远程维护用户书柜系统，目前确定用户书柜上使用的的dp2SSL都要用绿色版。

日常自动升级；
安装时加入当前 Windows 用户的 startup 组，当 Windows 操作系统重启后进入桌面时 dp2ssl 可以自动启动；
适应某些不适合 ClickOnce 安装的场合。

绿色版安装步骤
dp2ssl 绿色版的安装操作步骤：

用浏览器下载 http://dp2003.com/dp2ssl/v1/greensetup.exe 文件到本地。(注：dev 版地址为 http://dp2003.com/dp2ssl/v1_dev/greensetup.exe)
启动 greensetup.exe，程序会自动安装好绿色版。安装过程将把可执行程序复制到 c:\dp2ssl 子目录。(注：这一步不确定是否要先在电脑上安装 .NET Core 3.1 的 Runtime 模块。greensetup 是用 .NET Core 3.1 开发的)
.NET Core 3.1 的 Runtime 在这里下载：
https://dotnet.microsoft.com/download/dotnet-core/3.1
选择页面右侧的“Desktop Runtime 3.1.5”下载。(它包含了 .NET Core Runtime，不需再下载后者)

如果当前电脑以前曾经安装过 dp2ssl 的 ClickOnce 版本，则安装绿色 dp2ssl 过程中，会自动把原先版本在 Windows 当前用户目录下的 dp2ssl 子目录(称为用户文件夹)复制到 c:\programdata\dp2\dp2ssl 下，并且会在原先用户文件夹中创建一个 userDirectoryMask.txt 的文件，这个文件的作用是当 dp2ssl ClickOnce 版本启动的时候探测到它的存在，会警告并退出。

意思就是说当 dp2ssl 绿色版装好以后，原先的 ClickOnce 版本就不允许再继续使用了。建议用户卸载掉 ClickOnce 版本的 dp2ssl。卸载 ClickOnce 版本的时候，不会删除原先的用户文件夹。

注意后面为 dp2ssl 进行数据备份的时候，数据已经存储在 c:\programdata\dp2\dp2ssl 这个新位置了。

绿色版自动升级原理
绿色版的 c:\dp2ssl 目录中有两个可执行文件，greensetup.exe 和 dp2ssl.exe。安装为桌面创建的“dp2SSL 自助借还(绿色)”快捷方式，和当前 Windows 用户 startup 命令组里面的快捷方式，都是指向 greensetup.exe 的。

greensetup.exe 每次启动的时候，会进行如下检查：

如果 install_state.txt 文件中的状态信息表明此前成功下载了 app.zip 和 data.zip 但尚未来得及展开，则展开它们，然后启动 dp2ssl.exe。(注：dp2ssl.exe 本身在启动状态，是无法展开两个 .zip 文件到 c:\dp2ssl 目录的，所以当 dp2ssl 自身进行了 .zip 文件的下载以后，只能借助别的程序来展开 .zip 文件)
其它情况，会直接启动 dp2ssl.exe
(注：当 dp2ssl 第一次进行绿色安装的时候，greensetup.exe 是会自动下载 .zip 文件和进行安装的。和以上描述的安装后的日常启动过程有所不同)

平时 greensetup.exe 并不负责直接下载 .zip 文件，dp2ssl.exe 负责每隔一段时间自动探测 dp2003.com 服务器上是否出现了新版本，如果有新版本则下载两个 .zip 文件，然后书架界面上会出现黄色底色的文字提醒重启以后可以使用新版本。这两个 .exe 是这样分工配合的。

如果 greensetup.exe 本身更新了，dp2ssl.exe 也能探测到并自动下载到 c:\dp2ssl 目录。