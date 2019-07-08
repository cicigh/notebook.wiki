## sql查询逻辑执行顺序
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



