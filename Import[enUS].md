# Natsulang Import Libraries
Inside Natsulang there is a function `import` to import libraries in Python. You can use this function like below (use `random` as an example):
```
random=import("random")
```

Then you can call functions in this library like in Python.
```
random.randint(1,10)
```

In this way, you can import every libraries in Python, even those installed with pip.

## Import builtin libraries
Currently there are 2 builtin libraries in Natsulang: `math` and `cmath` (`cmath` is for complex number calculations).

You can use `@name@` to import a builtin library.