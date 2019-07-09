参考：    
https://blog.csdn.net/u012535605/article/details/83857079    
https://www.cnblogs.com/cssdongl/p/8394000.html    

### 一.JSON处理对比    
Hive：`select get_json_object(json, '$.book'); `   
Presto：`select json_extract_scalar(json, '$.book'); `   

> 注意这里Presto中json_extract_scalar返回值是一个string类型,其还有一个函数json_extract是直接返回一个json串，所以使用的时候你得自己知道取的到底是一个什么类型的值.

### 二.列转行对比
Hive：`select student, score from tests lateral view explode(split(scores, ',')) t as score;`     
Presto：`select student, score from tests cross json unnest(split(scores, ',') as t (score);`     
简单的讲就是将scores字段中以逗号隔开的分数列，    
比如80,90,99,80这种单列的值转换成和student列一对多的行的值映射.

### 三.本质区别
* Hive是**把一个查询转化成多个MapReduce任务，然后一个接一个执行**。**执行的中间结果通过对磁盘的读写来同步**。    
* Presto没有使用MapReduce，它是通过一个定制的查询和执行引擎来完成的。它的**所有的查询处理是在内存中**，这也是它的性能很高的一个主要原因。     

### 四.执行速度
presto由于是基于内存的，而hive是在磁盘上读写的，
因此presto比hive快很多，但是由于是基于内存的当多张大表关联操作时易引起内存溢出错误

