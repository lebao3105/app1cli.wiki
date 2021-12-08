## Table of contents
* [Welcome](#welcome)
* [Compile](#compile)
* [What's new](#whats-new)

## Welcome
Welcome to app1's Wiki page! This page is created for help you building and testing, or developing and contribute to this project.<br>
So, let's start by building app1.

## Compile
app1 is built in Pascal and C#, and we have to use its own tool.
* In Pascal:
  - Option 1: Install Free Pascal IDE (FP): <br>
    This is the easiest way to build app1 with Free Pascal IDE- yeah - you don't need to type any command here (or yes if you want:). <br>
    After installed FP, open it and open the file by press F3 -> use ../ (go to the parent directory of the current one) and find to your wanted directory. Or, just find your file in the file manager, double click on app1*.pas (not the utils one!), and select open Free Pascal if there are any select-app prompt. Then, press F9 to compile, or Ctrl + F9 to compile and run.
    You can choose this option in Windows, Linux and macOS.
  - Option 2: Use fpc<br>
    fpc (free pascal compiler) comes with FP and it's used for compile Pascal program. If you don't like to compile app1 just with a key, or you want to see the debug log (this application has nothing to see:)), do the following (don't type or copy >) :
   ```
   > fpc [app1].pas
   ```
   Replace [app1] with any file name you want to compile. The needed output will be a executable file (.exe in windows), .ppu (unit library).<br>
   Any question, or errors you have should be answered in other page.<br>
   This way also available in Windows, Linux and macOS.<br>

 - You may want to check out how to install fpc with out installing FP.<br>
   * Linux
   Based on your distribution package manager, try to install fpc by one of these commands (don't type or copy $):
   ```
   # for ap1-based distros:
   $ sudo apt update && sudo apt install fpc -y
   # for dnf-based distros:
   $ sudo dnf update && sudo dnf install fpc -y
   # pacman:
   $ sudo pacman -Syu fpc
   # zypper:
   $ sudo zypper ref && sudo zypper in fpc
   ```
   * And with macOS:
   ```
   # macports
   $ sudo port selfupdate && sudo port install fpc
   # brew
   $ brew install fpc (you may need sudo)
   ```
* C# <br>
   Install .NET SDK [here](https://dotnet.microsoft.com/download), then open a Terminal window, **cd** to the cloned project folder and type:
   ```
   dotnet run
   ```
   .NET will compile and run app1 shortly. This way also available on Windows, macOS and Linux.