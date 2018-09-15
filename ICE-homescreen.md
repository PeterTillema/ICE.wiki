When you start ICE, you might see something like this:

![ICE homescreen](icehomescreen.png)

A few notes are important to help you compiling your program. With `[UP]` and `[DOWN]` you can select a program which you want to compile. If you selected one, you can press either `[ENTER]` or `[Y=]` to start compiling. However, this is a standalone program which you can't debug. That's why the button "Debug" is for. If you press `[WINDOW]` at the homescreen, ICE will create a debug appvar as well, which you can use in the [ICE debugger](https://github.com/PeterTillema/ICEdebugger). The ICE debugger appvar is distributed with ICE itself, as well as the ICE hooks appvar. If you press `[GRAPH]` at the ICE homescreen, you quit ICE.

When you compiled a program, you either will be greeted by an error message, or the message that it compiled successfully, as well as the output program name and size, like this:

![ICE compiled homescreen](icecompiled.png)

Here you can see a few buttons which might be interesting. First, the "Run" button. If you press `[Y=]` right after compiling, you can run the compiled program immediately; you don't need to select it from the homescreen. You can also compile a second program with "Back" if you press the `[WINDOW]` key. Lastly, the "Quit" button stayed from the homescreen, and will quit ICE immediately.