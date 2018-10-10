### （一、单机版不需要MongoDB功能，日志自动写入到普通日志库）

1.安装单机版服务器。

2.给单机版library数据目录下的library.xml的元素  `<object writeGetResOperLog="false" /> `修改为`<object writeGetResOperLog="true" /> `   （配置完成后，要重启一下library服务。单机版退出xe，重启）

3.给单机版OPAC的opac.xml根元素下配置参数<searchLog enable="hitcount,log" />，这样使得记录对象访问日志。(注意配置完成后，回收一下IIS的OPAC应用池）。

4.在dp2内务，给一条书目下创建一个对象1.docx，并且创建856字段，对象和856字段不设置任何权限。

5.在OPAC界面中，搜索到该书目，在浏览界面，下载对象1.docx，正常下载到本地。

6.在dp2内务，打开菜单下的 功能/系统维护/日志窗 ，选择今天的日志，装载日志记录后，日志记录到普通库。（如果按ctrl，提示尚未启用日志）。

### （一、标准版如果不安装MongoDB,日志写入到普通库。如果安装了MongoDB,日志则写入到MongoDB库）

1.