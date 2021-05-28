本文档整理了dp2内务各项功能需要的基础权限，为图书馆不同业务范围的工作人员账户配置合适的权限的时候，可以参考文档。

***
* 登录后进入内务：listdbfroms,getsystemparameter
***
* 书目查询：searchbiblio
* 获取书目：searchbiblio,getbiblioinfo
* 获取对象：searchbiblio,getbiblioinfo,getres
* 获取册记录：searchbiblio,getbiblioinfo,getres,getiteminfo
***
* 新建/修改/删除书目：getres,searchbiblio,getbiblioinfo,setbiblioinfo
***
* 新建/修改/删除 册：searchbiblio,getbiblioinfo,getiteminfo,setiteminfo(或setentities)

* 实体(册)查询：searchbiblio,getbiblioinfo,getiteminfo,searchitem

* 读者查询：searchreader

* 获取读者：searchreader,getreaderinfo

* 新建/修改/删除 读者：searchreader,getreaderinfo,setreaderinfo

* 借书：getreaderinfo,getbibliosummary,borrow

* 还书：getreaderinfo,getbibliosummary,return

* 交费：getreaderinfo,amerce

* 撤消交费：getbibliosummary,getreaderinfo,search,getrecord,amerceundo

* 典藏移交：getiteminfo(或getentities),searchitem,search,getbibliosummary,getbiblioinfo,setiteminfo(或 setentities),setbiblioinfo

* 导入ISO2709文件：setbiblioinfo

* 打印标签：searchitem,getiteminfo(或getentities)

* 打印财产账(图书)：getbibliosummary,getbiblioinfo,getiteminfo(或setentities),getorderinfo,searchitem, search

* 打印读者簿：searchreader,getreaderinfo

* 查看通道：getchannelinfo

* 查看日志：getoperlog

***
* 评注查询：getbibliosummary,searchcomment

* 获取评注记录：getbibliosummary,getbiblioinfo,searchcomment,getcommentinfo

***
* 创建/修改/删除 对象：searchbiblio,getbiblioinfo,setbiblioinfo,getres,writeobject
创建对象：searchbiblio,getbiblioinfo,setbiblioinfo,getres,writeobject
修改对象：searchbiblio,getbiblioinfo,setbiblioinfo,writeobject
删除对象：searchbiblio,getbiblioinfo,setbiblioinfo,getres,writeobject

***
* 订购查询：getbibliosummary,searchorder

* 获取订购记录：searchbiblio,getbiblioinfo,getres,getiteminfo,getorderinfo

* 创建/修改/删除 图书订购记录：getbibliosummary,setorderinfo(或setorders)

* 打印图书订单：searchbiblio,getbiblioinfo,getorderinfo,searchorder,getbibliosummary,setorderinfo(或setorders)

* 图书验收：searchbiblio,getorderinfo,getbiblioinfo,searchorder,searchitem,setorderinfo(或setorders),setiteminfo(或 setentities)

* 打印图书验收单：getbibliosummary,getbiblioinfo,getiteminfo,searchitem,searchorder,getorderinfo
getbibliosummary,getbiblioinfo,searchitem,getiteminfo

* 打印图书催询单：getorderinfo,getbibliosummary,getbiblioinfo,searchbiblio(或searchauthority)

***
* 创建/修改/删除 期刊订购记录：getbibliosummary,searchbiblio,getbiblioinfo,getorderinfo,setorderinfo(或setorders)

* 打印期刊订单：getbibliosummary,searchbiblio,getbiblioinfo,getorderinfo,setorderinfo(或setorders)

* 创建期行：searchbiblio,getbiblioinfo,getsystemparameter,getissueinfo,getorderinfo,setissueinfo(或setissues)

* 期刊记到：searchbiblio,getbiblioinfo,getsystemparameter,getissueinfo,getorderinfo,searchitem, setissueinfo(或setissues),setiteminfo(或setentities）

* 打印期刊验收单：getiteminfo,getbibliosummary,getbiblioinfo,searchitem,searchissue,getissueinfo, searchorder,getorderinfo

* 打印期刊催询单：searchbiblio,getbibliosummary,getbiblioinfo,getorderinfo,searchissue,getissueinfo

* 期刊合订：searchbiblio,getbibliosummary,getbiblioinfo,getorderinfo,searchissue,getissueinfo,getiteminfo,searchitem,setissueinfo(或setissues)

* 打印装订单：getbibliosummary,getbiblioinfo,searchitem,getiteminfo(或getentities)

*** 
* 观察工作人员帐户：getuser

* 新建/修改/删除 工作人员账户
新建工作人员账户：getuser,newuser
修改工作人员账户：getuser,changeuser 
删除工作人员账户：getuser,deleteuser

* 新建/修改/删除 书目库：managedatabase

* 初始化数据库：managedatabase

* 刷新数据库定义：managedatabase

* 观察数据库定义：listdbfroms,getsystemparameter

* 新建/修改/删除 读者库：managedatabase

* 新增/修改/删除 馆藏地：setsystemparameter

* 新增/修改/删除 排架体系：setsystemparameter

* 修改脚本函数：setsystemparameter

* 配置值列表：setsystemparameter

* 配置流通权限：setsystemparameter

* 配置开馆日志
新增开馆日历：getcalendar,newcalendar
修改开馆日历：getcalendar,changecalendar
删除开馆日历：getcalendar,deletecalendar

* 大备份：batchtask,download（最新版本只需要backup权限）

* 日志备份：managedatabase,download（最新版本只需要backup权限）

* 修改内核配置文件：managedatabase,getres

* 重建检索点 任务：batchtask

* 其它批处理任务：batchtask

* 在opac进入管理界面查看系统日志：manageopac（权限列表中没有，需要手动配置）

***
统计窗
* 报表窗: searchitem、searchreader、(searchbiblio或searchauthority)、getoperlog、getuser
    上传报表：upload或managedatabase