## hive数据类型
* 参考：[hive数据类型](https://www.yiibai.com/hive/hive_data_types.html)

### 原始类型：数值型，Boolean，字符串，时间戳。 
    
| 数据类型  |  所占字节 | 开始支持版本  | 示例   | 
|---|---|---|---|
|  TINYINT | 1byte，-128 ~ 127  |   | 10Y|
|  SMALLINT | 2byte，-32,768 ~ 32,767  |   | 10S |
| INT |  4byte,-2,147,483,648 ~ 2,147,483,647 |   | 10 |
|  BIGINT | 8byte,-9,223,372,036,854,775,808 ~ 9,223,372,036,854,775,807  |   | 10L |
|  FLOAT |  4byte单精度浮点数 |   | |
| DOUBLE  | 8byte双精度浮点数  |   | |
|  DECIMAL | 任意精度带符号小数	  |  从Hive0.11.0开始支持 | DECIMAL(4, 2)表示-99.99到99.99，即精度是4，最大保留两位小数|
|  BOOLEAN |  true/false |   |TRUE |
|  STRING |字符串，长度不定   |   | |
| VARCHAR  | 字符串，长度1 to 65355  |  从Hive0.12.0开始支持 | |
|CHAR   | 字符串，固定长度255  |  从Hive0.13.0开始支持 | |
| BINARY  |  存储变长的二进制数据 | 从Hive0.8.0开始支持  | |
| TIMESTAMP  | 时间戳  |  从Hive0.8.0开始支持 | 它支持传统的UNIX时间戳可选纳秒的精度。如格式“YYYY-MM-DD HH:MM:ss.ffffffffff”|
| DATE  | 日期  | 从Hive0.12.0开始支持  |‘2016-07-03’ |


* **float**:单精度浮点型，含字节数为4，32bit，数值范围为-3.4E38~3.4E38（7个有效位）
* **double**:双精度浮点，含字节数为8，64bit数值范围-1.7E308~1.7E308（15个有效位）
* **decimal**:高精度，128bit，不存在精度损失，常用于金融计算。（28个有效位）

* **decimal(a,b)**
> a精度(precision)：指定小数点左边和右边可以存储的十进制数字的最大个数，最大精度38。       
> b(scale)：指定小数点右边可以存储的十进制数字的最大个数。小数位数必须是从 0 到 a之间的值。默认小数位数是 0。

1.关于**数值类型**       
整数默认情况下为INT，如果要声明为其他类型，通过后缀来标识（Y、S、L）。       
小数默认为DOUBLE类型，DECIMAL小数点左边允许的最大位数为38位，直接写DECIMAL默认等同于DECIMAL(10,0)。       
同时任意数值类型都可以隐式转换成更宽的数值类型（不丢精度）或者文本类型。        

2.关于**文本类型**：       
STRING存储变长的文本，对长度没有限制。理论上将STRING可以存储的大小为2GB，但是存储特别大的对象时效率可能受到影响。       
VARCHAR与STRING类似，但是长度上只允许在1-65355之间，超过最大长度会被截断。       
CHAR则用固定长度来存储数据，最大255。        

3.关于**时间和日期类型**       
Hive提供了一些内置函数用于在TIMESTAMP与Unix时间戳（秒）和字符串之间做转换：       
类型转换    	结果       
cast(date as date)	相同的日期。       
cast(timestamp as date)	基于本地时区确定timestamp的年月日作为值返回。       
cast(string as date)	如果字符串的格式为’YYYY-MM-DD’, 则对应的年月日返回。如果字符串不是该格式，则返回NULL。       
cast(date as timestamp)	基于本地时区，返回日期对应午夜时间。       
cast(date as string)	日期被转换为’YYYY-MM-DD’格式的字符串。       

### 复杂类型：array，map，struct，union。

| 类型名称  |  描述  | 语法   | 示例   | 
|---|---|---|---|
|  ARRAY数组 | 一组有序字段，存储同类型数据  | ARRAY< data_type> |  Array(1,2) |
|  MAP映射 | 无序，key-value,key必须为原始类型，value可以是任意类型；同一个映射的键的类型必须相同，值的类型也必须相同| MAP< primitive_type, data_type>| Map(‘a’,1,’b’,2) |   
|  STRUCT结构体 | 一组命名的字段。字段类型可以不同  | STRUCT< col_name : data_type [COMMENT col_comment], …>| Struct(‘a’,1,1,0) |  
|  UNION | -| UNIONTYPE< data_type, data_type, …> |  |   

* 示例	
```
建表语句
Create table complex(
col1 ARRAY<INT>,
Col2 MAP<STRING,INT>,
Col3 STRUCT<a:STRING,b :INT,c:DOUBLE>);

查询语句
Select col1[0],col2[‘b’],col3.c from complex;
```
 
* UNION类型
UNION类型声明语法为UNIONTYPE< data_type,data_type,…>，     
每个UNION类型的值都通过一个整数来表示其类型，这个整数就是索引，从0开始。  
```    
CREATE TABLE union_test(u UNIONTYPE<int, double, array<string>,struct<a:int,b:string>>);  
SELECT u FROM union_test;  
{0:1}  
{1:2.0}  
{2:["three","four"]}  
{3:{"a":5,"b":"five"}}  
{2:["six","seven"]}  
{3:{"a":8,"b":"eight"}}  
{0:9}  
```
在该例子中，union包含四种类型，分别为int、double、array和struct。       
从查询结果来看，第一个冒号前面的数字代表union中某种数据类型，     
比如0代表union的第一个数据类型int，1代表第二个数据类型double，以此类推。     
