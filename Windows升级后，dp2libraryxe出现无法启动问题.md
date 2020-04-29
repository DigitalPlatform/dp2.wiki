## 问题描述

1. 电脑开机时，Windows进行更新，等待很长时间后，更新完成，电脑开机正常。

2. 启动单机版服务器，弹出对话框提示 `无法启动应用程序，请与程序运营商联系`。

3. 采用重新启动电脑，卸载后重新下载软件都不能解决问题。

## 解决办法

1. 在电脑开始菜单打开【运行】，输入“regedit”，点【确定】。打开【注册表编辑器】，找到下面路径
`HKEY_CURRENT_USER\Software\Classes\Software\Microsoft\Windows\CurrentVersion\Deployment\SideBySide`

2. 将SideBySide整个节点删除。删除先备份相关dp2实例的数据目录。

3. 删除SideBySide节点后，重新下载安装dp2libraryxe，安装成功，可以正常使用。如需安装其它dp2软件，也需要先卸载再重装。