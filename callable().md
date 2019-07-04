### 参考
[菜鸟教程](https://www.runoob.com/python/python-func-callable.html)

### 描述
callable() 函数用于**检查一个对象是否是可调用的**。    
如果返回**True**，object 仍然**可能调用失败**；     
但如果返回 **False**，**调用对象 object绝对不会成功**。    

对于**函数**、**方法**、**lambda函式**、 **类**以及**实现了\_\_call__ 方法的类实例**, 它都返回 True。    

### 语法
`callable(object)`


### 实例

```
>>>**callable(0)**
False

>>>**callable("runoob")**
False
 
>>> **def add(a, b):**
...     return a + b
>>> **callable(add) **            # 函数返回 True
True

>>> **class A: **                
...     def method(self):
...             return 0
>>>**callable(A)**               # 类返回 True
True

>>> a = A()
>>> **callable(a) **              # 类实例没有实现 __call__, 返回 False
False

>>> class B:
...     def __call__(self):
...             return 0
>>> callable(B)
True
>>> b = B()
>>> **callable(b) **              #类实例实现 __call__, 返回 True
True
```