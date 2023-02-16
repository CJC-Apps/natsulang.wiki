# Natsulang Functions
This is not the main part of Natsulang, so I'll just give a brief explanation.

Define a function like this:
```
func name(variables)(...)
```
where `name` is the name of the function, and `variables` are the variables of the function. To call the function, you just need to write `name(variables)`.

Note that the function defining sentence always returns `None`, and the function calling sentence can return the value.

## Examples
Below is a function that generates random number from `0` to `n-1`:
```
{func random(n)(return import("random").randint(0,n-1));random(10)}
```

This code can output a random number from `0` to `9`, such as `2`.

**Note that you must add a `return` if you want the function to return a value. Otherwise it will return `None`.**