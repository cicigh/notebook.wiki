## sql查询逻辑执行顺序
* [SQL语句执行实例](https://www.jianshu.com/p/ba6c6ef064da)  【包含各中间过程形生成的临时表】
* [SQL语句执行顺序逻辑查询步骤解析](https://www.douban.com/note/200222742/)
```
SELECT 
    DISTINCT <select_list>

FROM <left_table>
<join_type> JOIN <right_table>
ON <join_condition>

WHERE <where_condition>
GROUP BY <group_by_list>
HAVING <having_condition>

ORDER BY <order_by_condition>
LIMIT <limit_number>
```
* **执行顺序**    
* **(from join————where group————select distinct————order limit)**：
```
(7)SELECT 
(8)DISTINCT <select_list>

(1)FROM <left_table>
(3)<join_type> JOIN <right_table>
(2)ON <join_condition>

(4)WHERE <where_condition>
(5)GROUP BY <group_by_list>
(6)HAVING <having_condition>

(9)ORDER BY <order_by_condition>
(10)LIMIT <limit_number>
```

### join：【on & where 执行顺序】
* 参考 [join: on和where的执行顺序](https://www.cnblogs.com/Jessy/p/3525419.html)       
* 数据库在通过连接两张或多张表来返回记录时，都会生成一张中间的临时表，然后再将这张临时表返回给用户。    
* 在使用left join时，on和where条件的区别如下：    
1. **on条件是在生成临时表时使用的条件，它不管on中的条件是否为真，都会返回左边表中的记录**。    
2. **where条件是在临时表生成好后，再对临时表进行过滤的条件**。     
     这时已经没有left join的含义（必须返回左边表的记录）了，**条件不为真的就全部过滤掉**。    

假设有两张表：    

表1：tab2    
id	size    
1	10    
2	20    
3	30    
    
表2：tab2        
size	name    
10	AAA    
20	BBB    
20	CCC    

两条SQL:    
```
1、select * form tab1 left join tab2 on (tab1.size = tab2.size) where tab2.name=’AAA’
2、select * form tab1 left join tab2 on (tab1.size = tab2.size and tab2.name=’AAA’)
```

第一条SQL的过程：    
1、中间表    
**on条件**:    
tab1.size = tab2.size	    
tab1.id	tab1.size	tab2.size	tab2.name    
1	10	10	AAA    
2	20	20	BBB    
2	20	20	CCC    
3	30	(null)	(null)    
	 
2、再对中间表过滤    
where 条件：    
tab2.name=’AAA’	    
tab1.id	tab1.size	tab2.size	tab2.name    
1	10	10	AAA    
 

第二条SQL的过程：    
1、中间表    
**on条件**:    
tab1.size = tab2.size and tab2.name=’AAA’    
(条件不为真也会返回左表中的记录)    	
tab1.id	tab1.size	tab2.size	tab2.name    
1	10	10	AAA    
2	20	(null)	(null)    
3	30	(null)	(null)    
 
**其实以上结果的关键原因就是left join,right join,full join的特殊性**，    
**不管on上的条件是否为真都会返回left或right表中的记录**，    
full则具有left和right的特性的并集。     
而inner join没这个特殊性，则条件放在on中和where中，返回的结果集是相同的。    
 

### join & where 执行顺序
* **左表id比右表多，但是左表一行对应右表好几行（同一个id不同月份数据）**  
    
```
select
a.。。,
b.。。
from 表1 a
left join 表2 b
on (a.id=b.id);
```
> **直接join，不加where限制**    
> 左表一个id在右表中可能对应好几行数据（好几个月份的预测单量数据）    
> **结果集行数大于等于左表行数**    
==================================================================
```
select
a.。。,
b.。。
from 表1 a
left join 表2 b
on (a.id=b.id)
where b.p_month in ('M08');
```
> **先join，再where(右表数据限定在某一个月)**————**因为join后有where限制，结果集行数小于左表**     
> 无null————（where b.p_month in ('M08')限制了b.p_month一定不是null）；    
==================================================================
```
select
a.。。,
b.。。
from 表1 a
left join 
(select * from 表2 where p_month in ('M08')) b
on (a.id=b.id);
```
> 先where(右表数据限定在某一个月)，**再join**————**join后的新表行数等于左表**    
> 有null；     



### group by & order by执行顺序
* group by要用原始字段
* order by要用新字段
* 与代码执行顺序有关（执行顺序：group by————select————order by）
```
select
    month(create_dt) as mon,
    count(distinct order_id) as total_order_num
from **.****
where create_dt >= '2018-08-01'
group by month(create_dt)
order by mon asc
```

## join
* left join :左连接，返回**左表中所有的记录**以及**右表中连接字段相等的记录**。       
* right join :右连接，返回**右表中所有的记录**以及**左表中连接字段相等的记录**。       
* inner join: 内连接，又叫等值连接，只返回**两个表中连接字段相等的行**。       
* full join:外连接，返回两个表中的行：**left join + right join**。       
* cross join:结果是**笛卡尔积**，就是**第一个表的行数乘以第二个表的行数**。  
### left join
* 参考：[left join](http://www.w3school.com.cn/sql/sql_join_left.asp)
* LEFT JOIN 关键字会**从左表那里返回所有的行**，即使在右表中没有匹配的行
* 语法：
```
SELECT column_name(s)
FROM table_name1
LEFT JOIN table_name2 
ON table_name1.column_name=table_name2.column_name
```
* **在某些数据库中,LEFT JOIN称为LEFT OUTER JOIN**
* 例子：
* left join后，**结果行数会大于等于左表**（因为有可能join的时候会有左表一行对应右表多行的情况）
```
"Persons" 表：
Id_P    LastName    FirstName   Address         City
1       Adams       John        Oxford Street   London
2       Bush        George      Fifth Avenue    New York
3       Carter      Thomas      Changan Street  Beijing

"Orders" 表：
Id_O    OrderNo Id_P
1       77895   3
2       44678   3
3       22456   1
4       24562   1
5       34764   65

现在，我们希望列出所有的人，以及他们的定购 - 如果有的话：
SELECT Persons.LastName, Persons.FirstName, Orders.OrderNo
FROM Persons
LEFT JOIN Orders
ON Persons.Id_P=Orders.Id_P
ORDER BY Persons.LastName

结果集：
LastName    FirstName   OrderNo
Adams       John        22456
Adams       John        24562
Carter      Thomas      77895
Carter      Thomas      44678
Bush        George   
```

### full join
**只要其中某个表存在匹配，FULL JOIN 关键字就会返回行**。      
注释：在某些数据库中， **FULL JOIN 称为 FULL OUTER JOIN**     
FULL JOIN 关键字会**从左表 (Persons) 和右表 (Orders) 那里返回所有的行**。     
如果 "Persons" 中的行在表 "Orders" 中没有匹配，或者如果 "Orders" 中的行在表 "Persons" 中没有匹配，这些行同样会列出。     
```
select 
t1.a,
t1.b,
t2.c
from
(select 
1 as a,
2 as b)t1
full JOIN
(select 
2 as a,
3 as c)t2
on t1.a=t2.a;
结果集：
| a | b | c |
|---|---|---|
| 1 | 2 | - | 
|---|---|---|
| - | - | 3 | 


select 
t1.a as a1,
t1.b,
t2.a as a2,
t2.c
from
(select 
1 as a,
2 as b)t1
full JOIN
(select 
2 as a,
3 as c)t2
on t1.a=t2.a
结果集：
| a1 | b | a2 | c |
|----|---|----|---|
| 1  | 2 | -  | - |
|----|---|----|---|
| -  | - | 2  | 3 | 


select 
case when t1.a is not null then t1.a else t2.a end as a,
t1.b,t2.c
from
(select 
1 as a,
2 as b)t1
full JOIN
(select 
2 as a,
3 as c)t2
on t1.a=t2.a;
结果集：
| a | b | c |
|---|---|---|
| 1 | 2 | - | 
|---|---|---|
| 2 | - | 3 |

```
## 代码效率注意点
### join左右表选择
* tableA join tableB， **从A表中拿出一条数据，到B表中进行扫描匹配**。
* 所以**A的行数决定查询次数**，**B表的行数决定扫描范围**。
* 例如A表100条，B表200条，需要100次从A表中取出一条数据到B表中进行200次的比对。

* 相对来说从A表取数据消耗的资源比较多。
* 所以**尽量tableA选择比较小的表**。**同时缩小B表的查询范围**。

* 将数据量小的表放在join的左边，**尽量保证查询中表的大小从左到右是依次增加的**。

### inner join多表连接
* 两种写法都可以     
**并列写法**
```
select a.*,b.*,c.*
from a
inner join b on (a.xx = b.xx)
inner join c on (a.xx =c.xx);
```

**嵌套写法**
```
select tmp.id
from (select a.id from a inner join b on a.id=b.id) tmp
inner join c on tmp.id=c.id;
```

## 字符串连接
* 参考:[字符串连接函数](https://blog.csdn.net/qq_35211818/article/details/78977276)
### concat：将多个字符串连接成一个字符串      
* 语法：**CONCAT(str1,str2,…)**                       
* 返回结果:为**连接参数产生的字符串**。可以有一个或多个参数.——————**如有任何一个参数为NULL ，则返回值为 NULL**。    
```
使用数据表Info作为示例：

SELECT id,name FROM info LIMIT 1;         
id  name         
1   BioCyc 
    
SELECT CONCAT(id, ‘，’, name) AS con FROM info LIMIT 1;      
con            
1,BioCyc     
   
SELECT CONCAT(‘My’, NULL, ‘QL’);    
CONCAT('My', NULL, 'QL')      
NULL                          
``` 
### concat_ws：如何指定参数之间的分隔符【CONCAT With Separator】
* 语法：CONCAT_WS(separator,str1,str2,…)    
**分隔符可以是一个字符串，也可以是其它参数**。    
**如果分隔符为 NULL，则结果为 NULL**。    
函数会忽略任何分隔符参数后的NULL值（**函数会忽略所有的 NULL**）。    
但是CONCAT_WS()不会忽略任何空字符串（**函数不会忽略空字符串**）。    
``` 
SELECT CONCAT_WS('_',id,name) AS con_ws FROM info LIMIT 1;   
con_ws       
1_BioCyc        

SELECT CONCAT_WS(',','First name',NULL,'Last Name');       
CONCAT_WS(',','First name',NULL,'Last Name')        
First name,Last Name                                
``` 

### concat_group：返回一个字符串结果，该结果由分组中的值连接组合而成
* 语法：     
GROUP_CONCAT([DISTINCT] expr [,expr ...]     
[ORDER BY {unsigned_integer | col_name | formula} [ASC | DESC] [,col ...]]     
[SEPARATOR str_val])     

在 MySQL 中，你可以得到表达式结合体的连结值。     
通过使用 DISTINCT 可以排除重复值。     
如果希望对结果中的值进行排序，可以使用 ORDER BY 子句。     

SEPARATOR 是一个字符串值，它被用于插入到结果值中。缺省为一个逗号 (",")，可以通过指定 SEPARATOR "" 完全地移除这个分隔符。       
可以通过变量group_concat_max_len设置一个最大的长度。     
在运行时执行的句法如下： SET [SESSION | GLOBAL] group_concat_max_len = unsigned_integer;     
如果最大长度被设置，结果值被剪切到这个最大长度。     
如果分组的字符过长，可以对系统参数进行设置：SET  @@global.group_concat_max_len=40000; 

``` 
使用表info作为示例：
SELECT locus,id,journal FROM info WHERE locus IN('AB086827','AF040764');   
locus     id  journal                       
AB086827   1  Unpublished                   
AB086827   2  Submitted (20-JUN-2002)       
AF040764  23  Unpublished                   
AF040764  24  Submitted (31-DEC-1997) 

SELECT locus,GROUP_CONCAT(id) FROM info WHERE locus IN('AB086827','AF040764') GROUP BY locus;    
locus     GROUP_CONCAT(id)      
AB086827  1,2                   
AF040764  23,24 

SELECT locus,GROUP_CONCAT(distinct id ORDER BY id DESC SEPARATOR '_') FROM info WHERE locus           IN('AB086827','AF040764') GROUP BY locus;   
locus     GROUP_CONCAT(distinct id ORDER BY id DESC SEPARATOR '_')      
AB086827  2_1                                                           
AF040764  24_23                                                         

SELECT locus,GROUP_CONCAT(concat_ws(', ',id,journal) ORDER BY id DESC SEPARATOR '. ') FROM info WHERE locus IN('AB086827','AF040764') GROUP BY locus;    
locus     GROUP_CONCAT(concat_ws(', ',id,journal) ORDER BY id DESC SEPARATOR '. ')      
AB086827  2, Submitted (20-JUN-2002). 1, Unpublished                                    
AF040764  24, Submitted (31-DEC-1997) . 23, Unpublished        
``` 
    

## hive基础功能
### 查看hive建表语句
**show create table** tablename;      
### 查看hive表结构
**describe**  tablename;      
简写：**desc** tablename;    
### 转义字符
* 竖杠：split(features,'\\|')
* 分号：split(sub_type,’\073’) 
`因为分号是sql的结束符，在hdfs中识别不了，因此需要分号的二进制\073来表示`

### HDFS【Hadoop Distributed File System】
**HDFS全称**hadoop分布式文件系统**，其最主要的作用是作为Hadoop生态中各系统的**存储服务**。     
面对大规模的数据，HDFS 在设计上满足了以下目标：    
* 高度容错性：HDFS可能由成百上千的服务器构成，任何一个组件都可能失效，因此错误检测和快速、自动的恢复时 HDFS 最核心的架构目标。    
* 支持大规模数据集：运行在 HDFS 应用具有很大的数据集，它应该能提供整体上高的数据传输带宽，并能支撑数以千万计的文件。    
* 支持流式读取数据：HDFS 的设计更多的考虑到了数据批处理，而不是用户交互处理，比之数据访问延迟的问题，更关键的是数据访问的高吞吐量。    
* 简单的一致性模型：“一次写入多次读取”的文件访问模型简化了数据一致性的问题，并且是高吞吐量称为可能。    
* 移动计算而非移动数据：一个应用的请求，离它操作的数据越近就越高效，HDFS 提供了将它们自己移动到数据附近的接口。    
* 异构软硬件平台间的可移植性：平台的可移植性，方便用户也方便 HDFS 作为大规模数据应用平台的推广。    


### DATE_ADD()：向日期添加指定的时间间隔。     
`DATE_ADD(date,INTERVAL expr type)`         
```
select '2019-06-20' as predict_date,
date_add('2019-06-20',50) as fact_date,
year(date_add('2019-06-20',50)) as fact_year,
month(date_add('2019-06-20',50)) as fact_month
from bi_dim.dim_city;
```

### DATE_SUB()
函数从日期减去指定的时间间隔      
`DATE_SUB(date,INTERVAL expr type)`     

### substring
```
int(substring(industry_id, 9, (length(industry_id)-8))) as industry_class_id,
int(substring('201906194', 9, (length('201906194')-8))) as industry_class_id,————4
int(substring('2019061912', 9, (length('2019061912')-8))) as industry_class_id2————12
substring(shop_create_time, 1, 10) 
```

### coalesce
将返回传入的参数中第一个非null的值     
```
SELECT COALESCE(NULL, NULL, 1); 
-- Return 1 

SELECT COALESCE(NULL, NULL, NULL, NULL, NULL, NULL, NULL, NULL, 1); 
-- Return 1 

如果传入的参数所有都是null，则返回null，比如 
SELECT COALESCE(NULL, NULL, NULL, NULL); 
-- Return NULL 

这个参数使用的场合为：假如某个字段默认是null，你想其返回的不是null，而是比如0或其他值，可以使用这个函数 
SELECT COALESCE(field_name,0) as value from table;

select coalesce(a,b,c);
参数说明：如果a==null,则选择b；如果b==null,则选择c；如果a!=null,则选择a；如果a b c 都为null ，则返回为null（没意义）。
```

### 简单函数及语法
```
length
min
max
avg
get_json_object(data, '$.order_id')
dt = '${data_dt}'
取匹配的第一条数据：row_number() over(partition by dt order by create_time desc) as rank....where t1.rank = 1;
unix_timestamp(create_time)
udf.get_geo_hash(supplier_lng, supplier_lat, 6) AS supplier_geohash
pmod(datediff(to_date(create_time), '1920-01-01')-3, 7) AS week
hour(create_time) AS hour,
floor(minute(create_time)/15) AS quarter
floor((unix_timestamp(cancel_time) - unix_timestamp(create_time))/60)+1 AS wait_min
AND TYPE IN ('type1','type2') 
ORDER BY RAND()：随机排序，也可用于从一次查询中随机返回一条数据
```
类别均衡sql：
```
Create table 库1.表2 As
select * from 库1.原始表1 where cancel_time_len<=600
union all
select * from 库1.原始表1 where cancel_time_len>600 limit 15000;
```