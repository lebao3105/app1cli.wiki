## Getting Free Pascal
Install Free Pascal [here.](https://freepascal.org)

## Compile
Open Command Prompt, go to the Pascal folder, and type:
```
fpc app1.pas
```
Change-by-hand ```lang_en``` or ```lang_vi``` to each other in .pas files, from ```uses``` section.

If you see a error "fpc not found", make sure that you are included FPC correctly in %PATH%. Set the PATH temporaty:
```
set PATH=%PATH%;C:\path\to\fpc\version\bin\arch
```
For example, you installed FPC 3.2.2 with x64_win64 architecture in C:\FPC\3.2.2, you want to include it to the PATH:
```
set PATH=%PATH%;C:\FPC\3.2.2\bin\x64_win64\
```
That's it.
## C#
Like any other OSes, install .NET SDK, go to the C# folder, and type ``` dotnet run```. To build run ```dotnet build```
