## 问题描述

1. 电脑开机时，Windows进行更新，等待很长时间后，更新完成，电脑开机正常。

2. 启动单机版服务器，弹出对话框提示 `无法启动应用程序，请与程序运营商联系`。
<img src='https://user-images.githubusercontent.com/50062943/64580119-c212d200-d3b7-11e9-8fc5-913747155a14.png' windth='100px'/>

3. 采用重新启动电脑，卸载后重新下载软件都不能解决问题。

## 解决办法

1. 在电脑开始菜单打开【运行】，输入“regedit”，点【确定】。打开【注册表编辑器】，找到下面路径
`HKEY_CURRENT_USER\Software\Classes\Software\Microsoft\Windows\CurrentVersion\Deployment\SideBySide`

2. 将SideBySide文件删除。注意，删除后这个文件夹下面的文件都需要重新安装，所有删除前先确认所有文件是否可以直接删除。

3. 删除SideBySide文件后，重新下载安装dp2libraryxe，安装成功，可以正常使用。