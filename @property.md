
参考：    
[使用@property](https://www.liaoxuefeng.com/wiki/1016959663602400/1017502538658208)    
[Python内置函数(51)——property](https://www.cnblogs.com/sesshoumaru/p/6053198.html)

```
class C:
    def __init__(self):
        self._x = '_x in C'

    @property
    def x(self):
        return self._x

    @x.setter
    def x(self, value):
        self._x = value

    @x.deleter
    def x(self):
        del self._x



> 如果 c 是 C 的实例化
> c.x 将触发 getter
> c.x = value 将触发 setter 
> del c.x 触发 deleter。


>>> c = C()
>>> c.x # 调用 getx
'_x in C'

>>> c.x = 'x had changed' # 调用 setx
>>> c.x # 调用 getx
'x had changed'

>>> del c.x  # 调用 delx
>>> c.x # 调用 getx
Traceback (most recent call last):
  File "<pyshell#34>", line 1, in <module>
    c.x
  File "<pyshell#28>", line 6, in getx
    return self._x
AttributeError: 'C' object has no attribute '_x'
```
--------------------------------------------------------------------------------
### 直接把类的属性暴露出去（self.score，暴露属性）
在绑定属性时，如果我们直接把属性暴露出去，  
虽然写起来很简单，  
但是，没办法检查参数，导致可以把成绩随便改：   
```
s = Student()  
s.score = 9999
``` 

这显然不合逻辑。

> 优点：直接用属性这种简单的方式访问类的变量    
> 缺点：没办法检查参数
--------------------------------------------------------------------------------
### 通过set_score()方法和get_score()方法来设置成绩和获取成绩（self._score，不暴露属性）

为了限制score的范围，    
可以通过一个set_score()方法来设置成绩，   
再通过一个get_score()来获取成绩，    
这样，在set_score()方法里，就可以检查参数：
```   
class Student(object):

    def get_score(self):
        return self._score  

    def set_score(self, value):
        if not isinstance(value, int):
            raise ValueError('score must be an integer!')
        if value < 0 or value > 100:
            raise ValueError('score must between 0 ~ 100!')
        self._score = value
```
现在，对任意的Student实例进行操作，就不能随心所欲地设置score了：
```
s = Student()
s.set_score(60) # ok!
s.get_score() # 60
s.set_score(9999)

> Traceback (most recent call last):
>   ...
> ValueError: score must between 0 ~ 100!
```

但是，上面的调用方法又略显复杂，没有直接用属性这么直接简单。

> 优点：可以进行参数检查  
> 缺点：调用方法复杂，没有直接用属性这么简单
--------------------------------------------------------------------------------
### @property
有没有既能检查参数，又可以用类似属性这样简单的方式来访问类的变量呢？    
对于追求完美的Python程序员来说，这是必须要做到的！    
还记得装饰器（decorator）可以给函数动态加上功能吗？    
对于类的方法，装饰器一样起作用。    
**Python内置的@property装饰器就是负责把一个方法变成属性调用的**：        
```
class Student(object):

    @property
    def score(self):
        return self._score

    @score.setter
    def score(self, value):
        if not isinstance(value, int):
            raise ValueError('score must be an integer!')
        if value < 0 or value > 100:
            raise ValueError('score must between 0 ~ 100!')
        self._score = value
```

> 优点：既可以直接用属性访问类的变量，又能检查参数  
--------------------------------------------------------------------------------
### 使用@property
@property的实现比较复杂，我们先考察如何使用。    
**把一个getter方法变成属性**，**只需要加上@property就可以了**，    
此时，**@property本身又创建了另一个装饰器@score.setter，负责把一个setter方法变成属性赋值**，    
于是，我们就拥有一个**可控的属性操作**：  
```    
s = Student()
s.score = 60 # OK，实际转化为s.set_score(60)
s.score # OK，实际转化为s.get_score()
60
s.score = 9999

Traceback (most recent call last):
  ...
ValueError: score must between 0 ~ 100!
```

> 注意到这个神奇的**@property**，    
> 我们在对实例属性操作的时候，     
> 就知道**该属性很可能不是直接暴露的**，      
> 而是通过getter和setter方法来实现的。     
--------------------------------------------------------------------------------
### 定义只读属性    
**只定义getter方法，不定义setter方法**————就是一个只读属性：

```
class Student(object):

    @property
    def birth(self):
        return self._birth

    @birth.setter
    def birth(self, value):
        self._birth = value

    @property
    def age(self):
        return 2014 - self._birth
```

**birth**————是**可读写属性**，    
**age**————就是一个**只读属性**————因为age可以根据birth和当前时间计算出来。

> **@property广泛应用在类的定义中，**    
> **可以让调用者写出简短的代码，**    
> **同时保证对参数进行必要的检查，**    
> **这样，程序运行时就减少了出错的可能性。**    



--------------------------------------------------------------------------------


### Python __builtin__模块:python内建函数    
```
class property(object):
    """
    property(fget=None, fset=None, fdel=None, doc=None) -> property attribute
    
    fget is a function to be used for getting an attribute value, and likewise
    fset is a function for setting, and fdel a function for del'ing, an
    attribute.  Typical use is to define a managed attribute x:
    
    class C(object):
        def getx(self): return self._x
        def setx(self, value): self._x = value
        def delx(self): del self._x
        x = property(getx, setx, delx, "I'm the 'x' property.")
    
    Decorators make defining new properties or modifying existing ones easy:
    
    class C(object):
        @property
        def x(self):
            "I am the 'x' property."
            return self._x
        @x.setter
        def x(self, value):
            self._x = value
        @x.deleter
        def x(self):
            del self._x
    """
    def deleter(self, *args, **kwargs): # real signature unknown
        """ Descriptor to change the deleter on a property. """
        pass

    def getter(self, *args, **kwargs): # real signature unknown
        """ Descriptor to change the getter on a property. """
        pass

    def setter(self, *args, **kwargs): # real signature unknown
        """ Descriptor to change the setter on a property. """
        pass

    def __delete__(self, obj): # real signature unknown; restored from __doc__
        """ descr.__delete__(obj) """
        pass

    def __getattribute__(self, name): # real signature unknown; restored from __doc__
        """ x.__getattribute__('name') <==> x.name """
        pass

    def __get__(self, obj, type=None): # real signature unknown; restored from __doc__
        """ descr.__get__(obj[, type]) -> value """
        pass

    def __init__(self, fget=None, fset=None, fdel=None, doc=None): # known special case of property.__init__
        """
        property(fget=None, fset=None, fdel=None, doc=None) -> property attribute
        
        fget is a function to be used for getting an attribute value, and likewise
        fset is a function for setting, and fdel a function for del'ing, an
        attribute.  Typical use is to define a managed attribute x:
        
        class C(object):
            def getx(self): return self._x
            def setx(self, value): self._x = value
            def delx(self): del self._x
            x = property(getx, setx, delx, "I'm the 'x' property.")
        
        Decorators make defining new properties or modifying existing ones easy:
        
        class C(object):
            @property
            def x(self):
                "I am the 'x' property."
                return self._x
            @x.setter
            def x(self, value):
                self._x = value
            @x.deleter
            def x(self):
                del self._x
        
        # (copied from class doc)
        """
        pass

    @staticmethod # known case of __new__
    def __new__(S, *more): # real signature unknown; restored from __doc__
        """ T.__new__(S, ...) -> a new object with type S, a subtype of T """
        pass

    def __set__(self, obj, value): # real signature unknown; restored from __doc__
        """ descr.__set__(obj, value) """
        pass

    fdel = property(lambda self: object(), lambda self, v: None, lambda self: None)  # default

    fget = property(lambda self: object(), lambda self, v: None, lambda self: None)  # default

    fset = property(lambda self: object(), lambda self, v: None, lambda self: None)  # default

```
