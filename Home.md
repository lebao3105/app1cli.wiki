## Welcome
Welcome to app1's Wiki page! This page is created for help you building and testing, or developing and contribute to this project.
Same work as [Building.md](/lebao3105/app1cli/tree/main/Building.md) here.

## Compile
app1 is built in Pascal and C#, and we have to use its own tool.

With Pascal, we use [Free Pascal Compiler](https://freepascal.org) (fpc); with C#, we choose [.NET SDK](https://dotnet.microsoft.com/en-us/download).

Refer to read Compile in ... (OS) to know how to compile the program.

## Source code tree:
This is the source code tree of the offical branch of app1. You can see some Vietnamese words, but they won't take effect to the result yet.
```
leabao@Jujitsumy-Inspiron-3847:~$ git clone https://github.com/lebao3105/app1cli
Đang nhân bản thành “app1cli”…
remote: Enumerating objects: 228, done.
remote: Counting objects: 100% (228/228), done.
remote: Compressing objects: 100% (188/188), done.
remote: Total 228 (delta 76), reused 132 (delta 31), pack-reused 0
Đang nhận về các đối tượng: 100% (228/228), 435.35 KiB | 1.64 MiB/giây, xong.
Đang phân giải các delta: 100% (76/76), xong.

leabao@Jujitsumy-Inspiron-3847:~$ cd app1cli

leabao@Jujitsumy-Inspiron-3847:~/app1cli$ tree
. # we are here
├── C#
# bin and obj are the compile output folders, so I won't show their content here but explain what they do. 
│   ├── app1.csproj # this file contains the target version of .NET...
│   ├── bin 
      # This is where the compile output goes. Default dotnet builds the application in Debug mode, so the
      # output will be in ```Debug``` folder.
│   ├── obj # Object files
│   └── Program.cs # The main source code
├── Pascal # The Pascal version
│   ├── app1.pas 
│   ├── maths.pas
      # Language resources
|   ├── lang_en.pas
|   ├── lang_vi.pas
      # Some needed tasks
|   └── app1_utils.pas
├── Building.md
└── README.md

10 directories, 28 files
```



