
## SearchReader() -- 检索读者库


### 检索和获得读者指纹信息

```
                long lRet = Channel.SearchReader(stop,
strReaderDbName,  // 读者库名
"",             // 检索词
-1,             // 最大命中数
"指纹时间戳",    // 检索途径名称
"left",         // 匹配方式
"zh",           // 语种
"resultset1",   // 结果集名
"", // strOutputStyle
out strError);
```