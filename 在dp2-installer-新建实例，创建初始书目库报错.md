## 测试情况

1. 在dp2 installer 创建实例，dp2kernel 和dp2library 实例名：Z39.50，  创建初始书目是报错
“创建初始书目库的过程报错: 初始化数据 中文图书 时发生错误：建索引出错”
2. 重新配dp2library实例，dp2kernel实例名Z39.50不变，dp2library实例名改为：Z3950，创建初始书目是报同样错。
3. 重新创建实例，dp2kernel和dp2library实例名改为：Z3950，创建初始书目成功。

结果：在dp2 installer 创建实例时，其实例名不能含有“.”之类的符号。