本文介绍 library.xml 文件中 script 元素内的脚本配置方法


## ItemCanBorrow()

早期版本里，本函数的类型是这样的：
```
	public bool ItemCanBorrow(
		bool bRenew,
		Account account, 
		XmlDocument itemdom,
		out string strMessageText)
```

新版本继续兼容这种类型。但新版本提供了新的类型，能更好地参考读者记录信息：

```
	public bool ItemCanBorrow(
		bool bRenew,
		Account account, 
                XmlDocument readerdom,  // 这是新增加的参数
		XmlDocument itemdom,
		out string strMessageText)
```

## ItemCanReturn()

早期版本里，本函数的类型是这样的：
```
	public bool ItemCanReturn(Account account, 
		XmlDocument itemdom,
		out string strMessageText)
```

新版本继续兼容这种类型。但新版本提供了新的类型，能更好地参考读者记录信息：
```
	public bool ItemCanReturn(Account account, 
                XmlDocument readerdom,  // 这是新增加的参数
		XmlDocument itemdom,
		out string strMessageText)
```
