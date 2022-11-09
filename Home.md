# REPL Buddy
_Kickin' it like it's 1994!_

The wiki is here to give you more insight into using REPL Buddy to enhance your MicroPython microcontroller experience. Here you will find tips for getting your boot.py set up for using REPL Buddy.

>See the [README](https://github.com/DavesCodeMusings/repl-buddy/blob/main/README.md) if you're not sure what REPL Buddy is.

## Starting REPL Buddy when the system boots
```
from repl_buddy import *
```

That's it. Add the single line shown above and you'll have access to all the REPL Buddy functions every time you boot the microcontroller.

## Customizing your terminal with ansi.py
ansi.py comes along with repl_buddy.py and gives you the ability to customize your terminal. Here's how to use it:

```
from ansi.py import ANSI
terminal = ANSI()
```

Now you can:

* Set a retro color scheme: `terminal.color = (ANSI.GREEN, ANSI.BLACK)`
* Make it bold: `terminal.style = ANSI.BOLD`
* Make it dim: `terminal.style = ANSI.DIM`
* Move the cursor to the middle of the screen: `terminal.cursor = (12,40)`
* Find the cursor position: `terminal.cursor`
* Clear the screen: `terminal.clear()`
* Reset everything: `terminal.reset()`
