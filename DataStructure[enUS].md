# Natsulang Data Structures
Natsulang supports all data structures in Python, including `list`, `set`, `dict`, `tuple` and `str`.

## `list`
`list` is the most basic data structure. In both Natsulang and Python, you can initialize a `list` like below:
```py
a=[1,2,3,4]
```
You can use all functions in Python about `list` in Natsulang, such as `append`. The way to access one element in `list` is the same as in Python, like `a[1]`. `slice` is also avaliable.

## `set` and `dict`
The way to initialize `set` and `dict` is the same as in Python, like below:
```py
s={1,2,3,4}
d={1:2,3:4}
```
You can use all functions in Python about `set` and `dict` in Natsulang, such as `clear`.

**Note: Natsulang doesn't support `a in s`. If you want to use this, please use `{a}.issubset(s)`. This will be solved later.**

## `tuple`
To initialize a `tuple`, you can use:
```py
s=(1,2,3,4)
```
Note that in `a,b=map(int,input().split())` in previous programs, the function of `map` is to convert a `list` to a `tuple`.

## `str`
Being a text-processing language, it is nessesary to write how to use `str`. Like in Python, you can use single quote, double quote or three quotes to represent a `str`, like:
`'abcd'` `"abcd"`
```
"""This is a
multi-line
string"""
```
```
'''This is a
multi-line
string'''
```
Someone may think that Natsulang doesn't need a `str`, but when you're making a complex program, a `str` is also nessesary. Like the "平安经生成器" that uses `str`:
```
初生平安，满月平安，百天平安{s="";for(i:range(1,121))(s+="，"+str(i)+"岁平安");s}。
```

Now natsulang doesn't support f-string, it will be added later.