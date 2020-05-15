## 问题描述

1. 电脑开机时，Windows进行更新，等待很长时间后，更新完成，电脑开机正常。

2. 启动软件，弹出对话框提示 `无法启动应用程序，请与程序运营商联系`。

3. 采用重新启动电脑，卸载后重新下载软件都不能解决问题（有时候无法卸载软件）。

## 解决办法

1. 先备份相关dp2实例的数据目录。

2. 在电脑开始菜单打开【运行】，输入“regedit”，点【确定】。打开【注册表编辑器】，找到下面路径
`HKEY_CURRENT_USER\Software\Classes\Software\Microsoft\Windows\CurrentVersion\Deployment\SideBySide`

3. 将SideBySide整个节点删除。

4. 删除SideBySide节点后，就可以卸载原来的软件，再重新下载安装软件，并且软件运行正常。