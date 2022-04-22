app1 can be compiled by Free Pascal IDE or fpc command-line tool - which is included with FP by default. 

If you don't want to loss more your disk space by install FP and you're in Linux, you can check out these command below.

Depending on your package manager on your distribution, run the corresponding command on your preferred Terminal. This may require administrator permission.

## Installing fpc
Now, in your new Terminal window (or tab), try one of the following commands:
* apt-based distros (Ubuntu, Debian, Linux Mint...):
```
$ sudo apt update && sudo apt install fpc -y
```
* dnf-based distros (Fedora, Red Hat, Centos...):
```
$ sudo dnf update && sudo dnf install fpc -y
```
* zypper (openSUSE):
```
$ sudo zypper refresh && sudo zypper in fpc
```
* pacman (Arch Linux):
```
$ sudo pacman -Syu fpc
```

## Compile app1
Still in your Terminal window, "cd" to Pascal folder in the root of the cloned project (use git), then type:
```
$ fpc app1[version number if have].pas -Mdelphi
```

On version 1.0.28 and above, compile with any language you want by replace ```lang_en``` or ```lang_vi``` to each other in ```app1_utils.pas```, ```app1.pas``` and ```maths.pas```. Run this to set the language: 
```
$ cat Pascal/app1.pas | grep lang_en | grep lang_vi
$ sed -i 's/<current language>/<selected language>/g' Pascal/{app1{,_utils},maths}.pas
```

Now compile the application
Now, if you run the program now, you may see a error like "permission denied.", the file is not configured to be executable yet.

Make it executable with chmod now:
```
$ chmod +x ./*the output that you think is the program*
```
Then try again. 

## C#
Download .NET SDK, go to the C# directory that under the root project folder then use this command:
```
$ dotnet run
```

To build:
```
$ dotnet build
```