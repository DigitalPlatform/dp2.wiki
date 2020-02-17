详细参见这个地址 https://yq.aliyun.com/articles/713169

github慢原因：
为了网络安全，等其他因素。Github的CDN被屏蔽了，所以下载/访问速度才会很慢。

1.修改 hosts，我们来通过修改 hosts文件，重定向网站的访问到代理服务器上
系统	hosts文件路径
Window	%systemroot%\system32\drivers\etc\hosts
Mac / Linux	/etc/hosts
用管理员身份打开记事本， 将以下地址添加保存即可完成，注这个github地址是用查ip地址网站查出来的，如果直接使用慢的话，可直接查询。
```
#github
219.76.4.4 github-cloud.s3.amazonaws.com
192.30.253.112 github.com
151.101.185.194 github.global.ssl.fastly.net
```

2.刷新DNS，保存hosts文件后，我们还需要执行一步刷新，使我们的配置可用
运行命令行工具 Win+R → 输入：ipconfig /flushdns→回车


*** 
查询IP地址工具    
https://www.ipaddress.com 可以获取域名所对应的 IP 地址，填写域名后，我们分别测得两个域名所对应的 IP 地址  
```
140.82.113.4 github.com
151.101.185.194 github.global.ssl.fastly.net
```