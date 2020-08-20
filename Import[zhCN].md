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

目前Natsulang还没有内置库，以后更新的时候会添加。

对于一个内置库，你可以用`@name@`的形式导入。