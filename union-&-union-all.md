参考：    
https://www.cnblogs.com/xiyouzhi/p/9712551.html     
https://blog.csdn.net/liuguangfudan/article/details/78623074

* **UNION**用于联合多个select语句的结果集，合并为一个独立的结果集，结果集**去重**。     
* **UNION ALL**也是用于联合多个select语句的结果集。但是**不能消除重复行**。     
这里需要特别注意，每个select语句返回的列的数量和名字必须一样，同时字段类型必须完全匹配，否则会抛出语法错误。      

* union语法     
`select_statement UNION [ALL | DISTINCT] select_statement UNION [ALL | DISTINCT] select_statement …`     

* distinct
使用DISTINCT关键字与使用UNION默认值效果一样，都会删除重复行       
> 在Hive 0.12.0和更低版本中，UNION只能在子查询中使用，例如“SELECT * FROM（select_statement UNION ALL select_statement）unionResult”。          
> 从Hive 0.13.0开始，UNION也可以在顶级查询中使用：例如“select_statement UNION ALL select_statement UNION ALL …”。 （见HIVE-6189）          
> 在Hive 1.2.0之前，仅支持UNION ALL。        
> Hive 1.2.0以后版本可以支持UNION（或UNION DISTINCT）。       

* 例子：
```
字段名称一样，并不是必须完全一样，比如下面这个例子：

例一：字段名完全一样————不会报错

select a,b,c from t1
union all
select a,b,c from t2

例二：字段名前面有表名不一致，其他一致————不会报错

select t1.a,t2.b,t2.c from t1
inner join t2 on t1.a = t2.a
union all
select t3.a,t4.b,t4.c from t3
inner join t4 on t3.a = t4.a


例三：第一个查询第二个字段重命名为k，与第二个查询字段名不一样了————会报错

select a,'' as k,c from t1
union all
select a,b,c from t2

编译错误：SemanticException The abstract syntax tree is null
```





