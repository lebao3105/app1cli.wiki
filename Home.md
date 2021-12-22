## Table of contents
* [Welcome](#welcome)
* [Compile](#compile)
* [What's new](#whats-new)

## Welcome
Welcome to app1's Wiki page! This page is created for help you building and testing, or developing and contribute to this project.<br>
So, let's start by building app1.

## Compile
app1 is built in Pascal and C#, and we have to use its own tool.<br>
With Pascal, we use [Free Pascal Compiler](https://freepascal.org) (fpc); and with C#, we will choose [.NET SDK](https://dotnet.microsoft.com/en-us/download).<br>

## Source code tree (may have some Vietnamese words):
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
├── C# # the C# version 
│   ├── app1.csproj # this file contains the target version of .NET...
│   ├── bin
│   │   └── Debug # debug files, including the output
│   │       └── net5.0
│   │           ├── app1.deps.json
│   │           ├── app1.dll
│   │           ├── app1.pdb
│   │           ├── app1.runtimeconfig.dev.json
│   │           ├── app1.runtimeconfig.json
│   │           └── ref
│   │               └── app1.dll
│   ├── obj # Object files
│   │   ├── app1.csproj.nuget.dgspec.json
│   │   ├── app1.csproj.nuget.g.props
│   │   ├── app1.csproj.nuget.g.targets
│   │   ├── Debug
│   │   │   └── net5.0
│   │   │       ├── app1.AssemblyInfo.cs
│   │   │       ├── app1.AssemblyInfoInputs.cache
│   │   │       ├── app1.assets.cache
│   │   │       ├── app1.csproj.AssemblyReference.cache
│   │   │       ├── app1.csproj.CoreCompileInputs.cache
│   │   │       ├── app1.csproj.FileListAbsolute.txt
│   │   │       ├── app1.dll
│   │   │       ├── app1.GeneratedMSBuildEditorConfig.editorconfig
│   │   │       ├── app1.genruntimeconfig.cache
│   │   │       ├── app1.pdb
│   │   │       ├── apphost.exe
│   │   │       └── ref
│   │   │           └── app1.dll
│   │   ├── project.assets.json
│   │   └── project.nuget.cache
│   └── Program.cs # The main source code
├── Pascal # The Pascal version
│   ├── app1.pas 
│   └── maths.pas
└── README.md

10 directories, 28 files
```


