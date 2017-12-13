dp2OPAC 数据目录中的 opac.xml 配置文件，负责 dp2OPAC 的各种参数。下面介绍如何进行配置。

如无特别说明，下面示范代码均为片段代码，处在 opac.xml 整个 XML 结构的根元素下方。

# virtualDatabases 元素 -- 虚拟数据库和数据库配置

是 dp2OPAC 启动时候自动从 dp2Library 中用
```
channel.GetSystemParameter(
                        null,
                        "virtual",
                        "def",
                        out strXml,
                        out strError);
```
获得的。

# biblioDbGroup 元素 -- 书目库配置

是 dp2OPAC 启动时候自动从 dp2Library 中用
```
                        channel.GetSystemParameter(
                        null,
                        "system",
                        "biblioDbGroup",
                        out strXml,
                        out strError);
```
获得的。

# readerDbGroup 元素 -- 读者库配置

是 dp2OPAC 启动时候自动从 dp2Library 中用
```
                            channel.GetSystemParameter(
                            null,
                            "system",
                            "readerDbGroup",
                            out strXml,
                            out strError);
```
获得的。

# browseFormats 元素 -- 浏览格式定义

是 dp2OPAC 启动时候自动从 dp2Library 中用
```
                        channel.GetSystemParameter(
                        null,
                        "opac",
                        "browseformats",
                        out strXml,
                        out strError);
```
获得的。

# arrived 元素 -- 预约到书定义

是 dp2OPAC 启动时候自动从 dp2Library 中用
```
                        channel.GetSystemParameter(
                        null,
                        "system",
                        "arrived",
                        out strXml,
                        out strError);
```
获得的。

# databaseFilter 元素 -- 数据库过滤定义

```
<databaseFilter hide="中文图书,联合目录" />
```

