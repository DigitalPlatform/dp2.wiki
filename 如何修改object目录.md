在dp2kernel数据目录下的databases.xml文件中增加database/property/object/@dir属性。
```
        <database type="" id="1" localdir="dprms_1_cfgs" dbo="root">
            <property>
                <logicname>
                    <caption lang="zh">中文图书</caption>
                </logicname>
                <datasource>
                </datasource>
                <seed>31</seed>
                <sqlserverdb name="dp2kernel_t1_dprms_1_db" />
                <object dir='C:\dp2\object'/>
            </property>
            ...
        </database>
```

**注意:先今年dp2kernel服务，再修改object目录配置，最后重启dp2kernel服务。**