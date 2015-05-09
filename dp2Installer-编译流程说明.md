### dp2Installer 编译流程说明

1) 先要 Build 好 dp2Library dp2Kernel dp2OPAC 模块；

2) 打开一个 Command Prompt 窗口，cd 进入到 dp2Installer 子目录；

3) 执行 copykernel.bat 命令。它会从 ..\dp2kernel 目录中复制必要的二进制文件到 kernel_app 目录中，并创建或更新 kernel_app.zip 和 kernel_data.zip 文件；

4) 执行 copylibrary.bat 命令。它会从 ..\dp2library 目录中复制必要的二进制文件到 library_app 目录中，并创建或更新 library_app.zip 和 library_data.zip 文件；

5) 执行 copyopac.bat 命令。它会从 ..\dp2OPAC 目录中复制必要的二进制文件，和 aspx 文件等到 opac_app 目录中，并创建或更新 opac_app.zip、opac_data.zip 和 opac_style.zip 文件；

用 Windows 资源管理器打开 dp2Installer 子目录。可以看到下列子目录已经被压缩为同名的 .zip 文件：
* `kernel_app`
* `kernel_data`
* `library_app`
* `library_data`
* `opac_app`
* `opac_data`
* `opac_style`

每次更新这些 .zip 文件的时候，可以根据具体情况只更新其中一些 .zip 文件。例如，只修改过 dp2library 相关的程序功能，则只需要执行 copylibrary.bat 即可；只修改过 dp2kernel 的程序或数据目录文件，则只需要执行 copykernel.bat 即可。以此类推。

6) 此时可以 Build dp2Installer 模块了。