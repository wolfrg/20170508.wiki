python字符串操作：

strip()去除字符首尾的空白，默认为空格，返回一个去除空白的新的字符串


20180114
函数：
函数参数*和**的区别：

**传递的是字典，key：vlaue形式

*args = list of arguments - as positional arguments
**kwargs = dictionary - whose keys become separate keyword arguments and the values become values of these arguments.

def counter(num):
    ...:     count =num
    ...:     def incr():
    ...:         count += 1
    ...:         return count
    ...:     return incr
    ...: if __name__=="__main__":
    ...:     a = counter(1)
    ...:     for i in range(10):
    ...:         print a()



def counter(num):
    ...:     count =[num]
    ...:     def incr():
    ...:         count[0] += 1
    ...:         return count[0]
    ...:     return incr
    ...: if __name__=="__main__":
    ...:     a = counter(1)
    ...:     for i in range(10):
    ...:         print a()




生成器的概念
首先明确，生成器是一种迭代器，是一种用普通的函数语法定义的迭代器。生成器由两部分组成：生成器的函数和生成器的迭代器。生成器的函数是用def语句定义的，包含yield的部分，生成器的迭代器是这个函数返回的部分。两部分合起来叫做生成器。生成器必须是可迭代的。
生成器是如何工作的
生成器的用处











