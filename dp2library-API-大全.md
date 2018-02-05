
## SearchReader() -- 检索读者库


### 检索和获得读者指纹信息

先用 API SearchReader() 进行检索，获得一个结果集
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
若返回 -1 表示检索过程出错。若返回 0 则表示没有任何命中结果。返回其他值表示命中记录条数。

然后用 API GetSearchResult() 获得结果集中的命中记录。

```
                long lHitCount = lRet;

                long lStart = 0;
                long lCount = lHitCount;
                DigitalPlatform.LibraryClient.localhost.Record[] searchresults = null;

                for (; ; )
                {
                    lRet = Channel.GetSearchResult(
                        stop,
                        "resultset1",   // 结果集名
                        lStart,         // 起点偏移
                        lCount,         // 本次希望获取的记录条数
                        "id,cols,format:cfgs/browse_fingerprint"
                        "zh",
                        out searchresults,
                        out strError);
                    if (lRet == -1 || lRet == 0)
                        return -1;

                    // 此时 searchresults 数组里面就是返回的命中记录。处理它们。

                    lStart += searchresults.Length;
                    lCount -= searchresults.Length;
                    if (lStart >= lHitCount || lCount <= 0)
                        break;
                }
```
