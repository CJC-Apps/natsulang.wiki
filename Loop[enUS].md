# Natsulang Loops
In this part, two types of loop will be mentioned: `while` and `for`.

## `while` loop
The format of a `while` loop is as below:
```
while(condition)(...)
```

The program will repeatedly execute the contents in the second pair of brackets while `condition` is true. The following code is an example:
```
{i=1;while(i<=100)(print(i);i+=1)}
```

This code can output numbers from 1 to 100. Note that the return value of `while` loop is always `None`, so the brace itself doesn't produce any output.

The most exciting thing comes below. It is well-known that there is a `do-while` in C++, but it is not in Python. In natsulang, you can write your code like below to produce the same effect of `do-while`:
```
while(...;condition)
```

and you don't need to write the second pair of brackets.

In natsulang, where there is a pair of brackets, you can write multiple sentences. The program will execute all these sentences one by one, and it will produce the same return value as the value of the last sentence, as a normal pair of brackets does. So, the following code:
```
{i=1;while(print(i);i<=100)(i+=1)}
```

will output numbers from 1 to 101, because after `i` becomes 101, the program will firstly execute the `print(i)` then judge `i<=100`, so 101 will be printed.


