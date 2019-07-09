
JSON(JavaScript Object Notation) 
是一种轻量级的数据交换格式，易于阅读编写。

loads加载为python;
dumps转存为json；

json.dumps 
将Python对象编码成JSON字符串————dumps:转储
json.loads  
将已编码的JSON字符串解码为Python对象

data = [ { 'a' : 1, 'b' : 2, 'c' : 3, 'd' : 4, 'e' : 5 } ]   # python对象
json = json.dumps(data)
[{"a": 1, "c": 3, "b": 2, "e": 5, "d": 4}]     # json对象

jsonData = '{"a":1,"b":2,"c":3,"d":4,"e":5}';   # json对象
text = json.loads(jsonData)
{u'a ': 1, u'c': 3, u'b': 2, u'e': 5, u'd': 4}    # python对象

json对象特点：
整体是个字符串；
key双引号；


json.dumps(obj, skipkeys=False, ensure_ascii=True, check_circular=True, allow_nan=True, cls=None, indent=None, separators=None, encoding="utf-8", default=None, sort_keys=False, **kw)

使用参数让 JSON 数据格式化输出：
>>> import json
>>> print json.dumps({'a': 'Runoob', 'b': 7}, sort_keys=True, indent=4, separators=(',', ': '))
{
    "a": "Runoob",
    "b": 7
}

sort_keys：按key排序
indent：缩进
separators：分隔符
JSON 语法规则
数据在名称/值对中
数据由逗号分隔
花括号保存对象
方括号保存数组


python类型→json类型：

|  Python  |   JSON  | 
|--------|--------|
|   dict   |   object | 
| list, tuple |   array | 
|   str, unicode   |   string | 
| int, long, float |   number | 
|   True   |   true | 
|   False   |   false | 
|   None   |   null | 




json.loads(s[, encoding[, cls[, object_hook[, parse_float[, parse_int[, parse_constant[, object_pairs_hook[, **kw]]]]]]]])
json 类型转换到 python 的类型对照表：

|  JSON  |   Python  | 
|--------|--------|
|  object  |   dict  | 
|  array  |   list  | 
|  string  |   unicode  | 
|  number (int)  |   int, long  | 
|  number (real)  |   float  | 
|  true  |   True  | 
| false |    False | 
| null |    None | 

