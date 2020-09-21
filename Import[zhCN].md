# Natsulang导入库
Natsulang内置了一个import函数，可以用此导入Python的库。

导入方式如下（以`random`库为例）：
```
random=import("random")
```
然后如果需要调用这个库中的函数，你可以用以下方式（还是以`random`为例）：
```
random.randint(1,10)
```
用这种方式，你可以调用Python中所有的库，包括用pip安装的库。

## 导入内置库

目前Natsulang有两个内置库：`math`和`cmath`，分别对应python中的`math`和`cmath`库，作用分别是处理实数域下的数学函数和复数域下的数学函数。

对于一个内置库，你可以用`@name@`的形式导入。