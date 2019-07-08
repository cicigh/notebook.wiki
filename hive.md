### sql查询逻辑执行顺序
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
执行顺序：
```
```



### group by & order by执行顺序
* group by要用原始字段
* order by要用新字段
* 与代码执行顺序有关
```
select
    month(create_dt) as mon,
    count(distinct order_id) as total_order_num
from **.****
where create_dt >= '2018-08-01'
group by month(create_dt)
order by mon asc
```

### left join
* 参考：[left join](http://www.w3school.com.cn/sql/sql_join_left.asp)





