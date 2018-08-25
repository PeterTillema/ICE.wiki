Downloading and installing ICE on your calculator is very simple, and requires a few steps:

1. Download the latest stable ICE from the [Cemetech Archives](http://cemete.ch/DL1481).

2. Extract the `.zip` file you just downloaded using a program such as Bandizip, winRAR, 7zip or something similar.

3. If you are using a real calculator, send both `ICE.8xp` and `ICEHOOKS.8xv` to your TI-84 Plus CE using [TI Connect CE](https://education.ti.com/en/products/computer-software/ti-connect-ce-sw). `ICE.8xp` should be put in RAM, and `ICEHOOKS.8xv` in Archive.

4. If you are using CEmu, drag and drop `ICE.8xp` to the right half of the screen (labeled "RAM"), then drag and drop `ICEHOOKS.8xv` to the left half of the screen (labeled "Archive").

5. Run ICE at least once so it can setup itself and installing the necessary hooks. If you are **not** using OS 5.3 or newer, you must use the `Asm(` token found in the catalog (`[2nd]`, `[0]`), before the program name to run an assembly program like ICE. It should look like this:

      ![Run ICE](https://i.imgur.com/9HiNIWu.png)

      If you **are** using OS 5.3 or newer, you can omit the `Asm(` token and run it like any other program.