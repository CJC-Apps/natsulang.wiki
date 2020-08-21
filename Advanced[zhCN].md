# Natsulang高级操作
Natsulang特地保留了一个`eval`接口，用这个接口，你可以直接与Python对线。

如果你需要使用这些操作，请先[学习Python](https://www.runoob.com/python3)。

## `eval`接口的用途
Natsulang中的`eval`和Python的`eval`功能相同，都是计算字符串中代码运行的结果。比如：`eval("1+2")`会返回3。

除此之外，`eval`还可以指向Python中的一个函数。比如：`eval("print")`会返回`print`函数。这大大增强了`eval`的功能。

Python中有一个`exec`函数，这个函数的功能是执行一个字符串中的代码，如下面的代码：
```py
exec("for i in range(100): print(i)")
```
会输出0到99之间所有的数。为了安全起见，Natsulang并没有提供`exec`接口，但是你可以用`eval("exec")`来自定义一个`exec`接口。

有了这个接口之后，你就可以更直接地和Python对线了。

## 面向对象
Natsulang中没有提供`class`功能，但是由于你已经有了一个`exec`接口，你也可以直接开始面向对象了。
```
{
    exec = eval("exec");
    exec("""
class Natsulang:
    Author = 'Natsukmoe'
    def DownloadPage(self):
        return 'https://github.com/CJC-Apps/natsulang'
""");
    Natsulang = eval("Natsulang");
    x = Natsulang();
}The author of natsulang is: {x.Author}
The download page of natsulang is: {x.DownloadPage()}
```
这段代码的输出为
```
The author of natsulang is: Natsukmoe
The download page of natsulang is: https://github.com/CJC-Apps/natsulang
```
这只是一个最简单的示例，你还可以用`class`制作更复杂的类。