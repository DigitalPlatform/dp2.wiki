dp2OPAC 数据目录中的 webui.xml 配置文件，负责配置页面外观方面的各种参数。下面介绍如何进行配置。

如无特别说明，下面示范代码均为片段代码，处在 webui.xml 整个 XML 结构的根元素下方。

# libraries 元素 -- 分馆配置

`	<libraries>`
		`<cssMacroTable>`
			`<item name="%backgroundColor%">#8599a9</item>`
		`</cssMacroTable>`
		`<library code="" logoText="城市图书馆">`
			`<cssMacroTable>`
				`<item name="%backgroundColor%">#8599a9</item>`
			`</cssMacroTable>`
		`</library>`
		`<library code="海淀分馆" logoText="海淀分馆">`
			`<cssMacroTable>`
				`<item name="%backgroundColor%">#8599a9</item>`
			`</cssMacroTable>`
		`</library>`
		`<library code="西城分馆" logoText="西城分馆">`
			`<cssMacroTable>`
				`<item name="%backgroundColor%">#8599a9</item>`
			`</cssMacroTable>`
		`</library>`
	`</libraries>`

libraries 元素是个容器元素，其下有若干 library 元素定义分馆，每个 library 元素负责定义一个分馆。
