app1cli can be compiled easily in macOS via FP or FPC like other operating systems.
## Getting FPC or FP
If you want to install FP (Free Pascal), try to download it from this [page](https://www.freepascal.org/download.html). FPC is included in FP so if you want to use FPC just skip to [Compile](#compile) section. <br>
If you want to install FPC (Free Pascal Compiler) without installing FP, make sure you have installed macports or Homebrew.<br>
In Terminal, choose a command below to proceed. You may need to enter your password.
```
# macports
% sudo port selfupdate && sudo port install fpc
# brew
% sudo brew update && sudo brew install fpc
```

## Compile app1
Still in Terminal, "cd" to Pascal from the project folder, then type:
```
$ fpc [filename, replace this].pas
```
If the Terminal says "fpc not found", make sure that you have set the $PATH variable correctly, or open a new Terminal window.

On version 1.0.28 above, replace ```lang_en``` and ```lang_vi`` to each other on the following files:
* app1[version if have].pas
* app1_utils.pas
* maths.pas
to set the application language.

Make the output (the file that don't have any file extension) executable then run it.

## C#
If you want to use the C# version, install .NET SDK, then cd to C# folder in the cloned repository, and type 
```
% dotnet run
``` 

To build:
```
% dotnet build
```
