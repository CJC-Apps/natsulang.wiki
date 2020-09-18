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