我们在QQ或微信发一个URL网址时，如果网址中包括汉字，就不能被认作一个完整的链接，无法直接点击进入网页，如下图中第一部分。

这时需要将汉字部分转义一下，变成这种样子：https://github.com/DigitalPlatform/dp2/wiki/%e6%88%91%e7%88%b1%e5%9b%be%e4%b9%a6%e9%a6%86-%e4%bd%bf%e7%94%a8%e8%af%b4%e6%98%8e ，就会被认作一个完整地址，可以直接点击进入网页了，如下图中第二部分。

![hanzhi1](http://dp2003.com/img/hanzhi1.png)

### 转义工具：
http://dp2003.com/dp2bbs/urlencode.aspx

这个小工具界面可以用来做 UrlEncode。不过它有个问题是，它会把全部字符串做转换，不会避开 http 等不需要转换的部分。后面我们可以考虑一个专门转义 URL 的小工具
