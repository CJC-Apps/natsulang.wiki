# Natsulang Conditions
From this page on, things in Natsulang will be different from in Python. Please read them carefully.

Natsulang is a compact language. When programming in Python, we write `if` sentences like this:
```
if 3<5:
    print("Ahh ♂ That's good!")
else:
    print("What the fxxk?")
```
This program is not so compact. You can't remove some of the spaces in order to make the program running properly. Since code in Natsulang will be embedded into text, too much spaces will not be acceptable.

The following is the Natsulang version of the program:
```
{if(3<5)("Ahh ♂ That's good!")("What the fxxk?")}
```

The output of this code will be `Ahh ♂ That's good!`

Now we will explain how this program works.

## Condition
This is the content in the first pair of brackets after `if`. Being a pair of brackets, it has all the property which brackets have in Natsulang, such as writing multiple sentences in it and return the value of the last sentence. For example, the following program will judge which is larger between `a` and `b`:
```
{if(a,b=map(int,input().split());a<b)("a is less than b")(if(a>b)("a is greater than b")("a is equal to b"))}
```

This program can run properly. If the result of the first bracket is true, then the second bracket will be executed, else the third bracket will be executed. If you don't want to do anything if the condition is not true, you needn't write the last bracket.

**Note: Don't type the second and the third bracket as braces!**

The result of the condition needn't be a bool value. A non-zero number, non-empty string, non-empty array and so on, the result of them are all true.

**The `and`, `or` and `not` in Python are all changed to `&&`, `||` and `!` in Natsulang like C++.**