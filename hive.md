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
**执行顺序**    
**(from join————where group————select distinct————order limit)**：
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
**左表id比右表多**      
*上面的语句是**先join，再where**——无null————**join后的新表行数小于左表**    
（where b.p_month in ('M08')限制了b.p_month一定不是null）；     

*下面的语句是先where，**再join**——有null——————**join后的新表行数等于左表**；     
```
select
a.。。,
b.。。
from 表1 a
left join 表2 b
on (a.id=b.id)
where b.p_month in ('M08');

=================================

select
a.。。,
b.。。
from 表1 a
left join 
(select * from 表2 where p_month in ('M08')) b
on (a.id=b.id);
```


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






