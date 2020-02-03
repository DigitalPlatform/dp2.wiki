### 问题描述：
发现win10的Mircosoft Edge访问Github报“无法安全地连接到此页面 这可能是因为该站点使用过期的或不安全的 TLS 安全设置。如果这种情况持续发生，请与网站的所有者联系。” 如下图

<img src='https://user-images.githubusercontent.com/13568719/68523282-e163a800-02f1-11ea-8270-9f5c0619a9ad.png' width='500px'/>

### 解决办法：
1）按下win+R打开运行，在框中输入：inetcpl.cpl 点击确定打开intetnet 属性；

<img src='https://user-images.githubusercontent.com/13568719/68523314-4a4b2000-02f2-11ea-8b50-9ea68b1dadbf.png' width='400px'/>

2）在【高级】属性页，勾中安全下的使用TLS1.2，最后点确定。如下图

<img src='https://user-images.githubusercontent.com/13568719/68523324-6bac0c00-02f2-11ea-8aa4-8fbf7e144e32.png' width='500px'/>

3）重启Mircosoft Edge，输入github.com，可以正常访问了。