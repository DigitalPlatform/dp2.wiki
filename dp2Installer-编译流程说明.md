### dp2Installer 编译流程说明

1) 先要 Build 好 dp2Library dp2Kernel dp2OPAC 模块；

2) 打开一个 Command Prompt 窗口，cd 进入到 dp2Installer 子目录；

3) 执行 copybin.bat 命令。它会从 dp2library 和 dp2kernel 目录中复制必要的二进制文件；

4) 执行 copyopac.bat 命令。它会从 dp2OPAC 目录中复制必要的二进制文件，和 aspx 文件等；

5) 用 Windows 资源管理器打开 dp2Installer 子目录。分别将下列子目录压缩为 .zip 文件：
* `kernel_app`
* `kernel_data`
* `library_app`
* `library_data`
* `opac_app`
* `opac_data`
* `opac_style`

在资源管理器上点上述子目录名，然后用上下文菜单的“发送到 .zip文件”功能，可以在 dp2Installer 子目录中创建好和子目录名同名的 .zip 文件。如果 .zip 文件在操作前已经存在，需要先删除它们。

每次更新这些 .zip 文件的时候，可以根据具体情况只更新其中一些 .zip 文件。例如，只修改过 dp2library 相关的程序功能，则只需要更新 library_data.zip 即可；只修改过 dp2library 的数据目录文件，则只需要更新 library_data.zip 即可。以此类推。

6) 此时可以 Build dp2Installer 模块了。