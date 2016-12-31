### Nav: [(Home)](https://github.com/BtheDestroyer/SpriteTools/wiki) [(Next)](https://github.com/BtheDestroyer/SpriteTools/wiki/Tutorial\)-2.-Getting-Input)

**Note:** This tutorial is specifically geared towards beginners who have little to no programming experience. Because of this, a lot of simple stuff will be explained. These explanations will become more scarce as the tutorial goes on as every section expects the reader to have read everything prior to it, so repetition is not needed.

# 1.0. Before You Start

Make sure you have devkitPro and devkitARM installed. If you do not, download and install it here

Make sure you have the following things installed: [ctrulib](https://github.com/smealum/ctrulib), [citro3d](https://github.com/fincs/citro3d), [sf2d](https://github.com/xerpi/sf2dlib) (sf2d will eventually not be needed, but for now it is)

If one or more of them are not installed, download their code, extract the zip to a folder, open a command prompt in that folder (on Windows: hold shift, right click, click "Open command window here") and then type `make install`

# 1.1. Starting a New Project

First thing's first, you should [download the latest release of SpriteTools](https://github.com/BtheDestroyer/SpriteTools/releases). Download the included `example.zip` and extract it to a folder. It should look something like this:

![Extracted example](https://puu.sh/t6ZWw/e5cea0bb74.png)

Note: If you don't have a good text editor (Notepad++, Geany, Sublime, etc.) it is recommended that you download one.

Now that we've got the folder set up, let's open the `Makefile`. Right now it has default information regarding who made the program and what it is, so let's change that:

![Default Makefile](https://puu.sh/t700Y/1424dce7bc.png)

![Modified Makefile](https://puu.sh/t704f/64f16d1055.png)

If you have an icon for your application, either change the `ICON` field as described in the comment or replace the `icon.48.png` with your own. If you don't have an icon, you can just stick with the default one provided.

Now open the `source` folder and delete the `main.c` file from the template. We will be starting our own project so we won't need this example file.

# 1.2. Starting Your main.c

First, make sure you can see file extensions. In Windows' default browser you can do this by going into View and checking "File name extensions" like this:

![View>File name extensions](https://puu.sh/t70pv/6881bd64ad.png)

Now create a new file and name it `main.c` like this:

![New>Text Document](https://puu.sh/t70v2/5c7ff7b9b8.png)

![Rename it](https://puu.sh/t70mf/abf4669c74.png)

Next, open it in your text editor of choice and type in this code, then save:

```
#include <3ds.h>
#include <spritetools.h>
#include <stdio.h>

int main(void)
{
  return 0;
}

```

This is the base of our program. Including `3ds.h` will

### Nav: [(Home)](https://github.com/BtheDestroyer/SpriteTools/wiki) [(Next)](https://github.com/BtheDestroyer/SpriteTools/wiki/Tutorial\)-2.-Getting-Input)