hive -e & hive -f

* hive -f 后面指定的是一个文件，然后文件里面直接写sql    
* hive -e 后面是直接用双引号拼接hivesql，然后就可以执行命令。   

### hive -e的缺点：   
比如：小数点是一个比较特殊的符号，所以前面要加上两个反斜杠来代表这是一个单纯的小数点（.）      
**hive -e** "要执行的sql"，双引号里面用2个反斜杠会有些冲突           
```
如果要使用 \\ ，就要替换成\\\\      
select split(split(split(url,'/')[size(split(url,'/'))-1],'\\.')[0],'~')[0]    
需要替换成     
select split(split(split(url,'/')[size(split(url,'/'))-1],'\\\\.')[0],'~')[0]    
```
因为**hive -f**没有使用到双引号，应该是把这个文本直接传入到hive的类当中，所以没有这样的问题 

### hive-e注意点：
hive -e 后面命令 &sql里面的路径等，一个要用单引号另一个用双引号

### 使用示例：
本地文件写入hive：
`hive -e "load data local inpath '/home/。。/sample1.csv' overwrite into table 库1.表1;"`