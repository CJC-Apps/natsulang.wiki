# Natsulang Basic Operations
## File
The filename extension of Natsulang is `.ntl`. It is recommended to use Sublime Text 3 to edit Natsulang files. I'm asking someone to make a `sublime-syntax` for me.

There is a interactor inside Natsulang. Type `natsulang -s` in the terminal to use it.

## Text output
In Natsulang, if you want to output some fixed text, you only need to write the text in the program, like below:
```
Hello, World!
```
This code will output `Hello, World!`.

## Coding
You can use big parantheses to embed code in your program. The sentences in the code are splitted with semicolon(`;`) and will be executed from begin to the end. The result of the last sentence will be outputted. For example, the program below:
```
{1+2}
```
will output `3`, and the program below:
```
{a,b=map(int,input().split());a+b}
```
will let you input two numbers `a` and `b` then calculate `a+b`.

Note, since Natsulang is based on Python3, you can use most of the functions inside Python3 in Natsulang. `map(int,input().split())` can read multiple numbers in a line and split them by space. The defination of variables in Natsulang is also like python, just assign.

If you don't want this code block to make any output, you can add a semicolon(`;`) just before the end, like below:
```
{a=1;b=2;}{a+b}
```
This will output `3`. The first code block will not make any output.