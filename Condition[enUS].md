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

## Return value
Why the program above will output correctly? This is because `if` has a return value. In previous pages, it is mentioned that when the brace ends, it will automatically output the result of the last sentence. So what will happen if the last sentence is an `if`? `if` will also return a value. If the condition is true, then it will return the value of the second bracket, otherwise it will return the value of the third bracket.

There is a famous Ternary-operator `a?b:c` in C++. In python, it is written as `b if a else c`. In natsulang, it is replaced by an `if` sentence, like this:
```
{"a is "+(a,b=map(int,input().split());if(a<b)("less than")(if(a>b)("greater than")("equal to")))+" b"}
```

This program is the same as the previous program, but it is smaller. Note if you want to write an `if` in your sentence, you should add a pair of bracket outside it (like `{1+(if(1<2)(1)(0))+2}`), or it will return an error.

Natsulang doesn't have an `if-elif-else`. Please replace it with `if(a)(...)(if(b)(...)(...))`.

**Note: Don't forget to add a semicolon `;` after a `if` sentence, or a `for` or `while` sentence that will be mentioned later.**