# About Natsulang
## Why it was developed
The inspiration of Natsulang is from a strange idea.

The representative work of CJC Apps, CJCMCG, is a powerful MIDI counter (it can even decompress archives like `.zip` and read the content). Like other MIDI counters, you can make your own counter pattern. The original functions of the pattern is useful for most of the users.

One day, I thought, if you can make scripts in CJCMCG, that will be nice. Before CJCMCG, a repo called [Zenith-MIDI](https://github.com/arduano/Zenith-MIDI) had had a script function. This is a MIDI video renderer. You can make your own video style in it. This function is nice but a bit difficult. You need to learn how to use C# and some Zenith-MIDI APIs. CJCMCG also need this function, but, being a ultra-light counter generator, I can't bear a ultra-large function, and I don't want the new pattern and the old pattern differ a lot.

After thinking about it, I found a suitable solution. After several days of developing, with the support of CJCMCG's developer [hccdy](https://github.com/hccdy), Natsulang and the newest CJCMCG entered the testing phase at the same time. This strange idea came true (The first counter generated with CJCMCG is in [this video](https://www.bilibili.com/video/BV1sC4y187rn)).

## Features
Natsulang is a language based on Python, so most of the grammars in Natsulang is similar to Python.

Apart from CJCMCG, Natsulang has much more use. Maybe for some functions you need to write several lines of code in C++ or C#, but you only need to write only a sentence in Natsulang. Like the program below, this program can judge if the input number has exactly two digits, `1` if yes and `0` if no:
```
{s=int(input());if(10<=s&&s<=99)(1)(0)}
```
Maybe you can't understand, but you can learn the tutorials from the next page.

Python is not a compact language, you can't remove a lot of spaces, tabs and new lines, but Natsulang is compact. Except for spaces in strings and after `func`, you can remove all spaces.

To see some interesting Natsulang programs, you can watch [this video](https://www.bilibili.com/video/BV1Q64y1c7pU).

## How to run
First, you need to download Python 3 and install. If you're using Windows, you need to add Python 3 to Path.

For Unix-based operating systems, download the `natsulang` file and put it into Path directories like `/usr/local/bin`.

For Windows, download the `natsulang` file to your user directory, and use `python natsulang` in the terminal (if the current directory is your user directory). We are looking for how to add it on `PyPI`.