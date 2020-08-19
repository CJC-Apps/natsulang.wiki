# Natsulang函数
说实话函数这方面Natsulang做的真的不是特别好，所以我也不详细讲了。

定义一个函数用如下形式：
```
func name(variables)(...)
```
其中`name`是函数的名字，`variables`是函数的参数。调用函数的时候，直接使用`name(variables)`即可调用。

注意，定义函数的语句返回的值是`None`，执行函数的语句的返回值才是函数的结果。

Natsulang的函数中不支持global variables，这个缺陷将会在之后修复。

## 例子
下面是一个生成从0到`n`的一个随机数的函数：
```
{func random(n)(return import("random").randint(0,n-1));random(10)}
```
这段代码会输出一个0到9的随机数，比如我这里输出的就是2。

**注意，函数中如果不加`return`，调用的时候返回值一定是`None`，所以千万别忘记把`return`加上，特别是对于一些已经习惯前面括号末尾作为返回值的人。**