app1 can be compiled by Free Pascal IDE or fpc command-line tool - which is included with FP by default. <br>
If you don't want to loss more your disk space by install FP and you're in Linux, you can check out these command below.<br>
Depending on your package manager on your distribution, run the corresponding command on your preferred Terminal. This may require administrator permission.<br> 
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
$ fpc app1[version number if have].pas
```
fpc will compile app1 then give us some files:
* *.bak : backup file(s)
* *.ppu : the Pascal unit file - which is , app1_utils (from 1.0.28+) and maths are required for app1.
* fpc.* (may have) : fpc configuration/error/log files
* a file with no extensions : this may be our needed program
* *.o : object files?
Now, if you run the program now, you may see a error like "permission denied.", the file is now configured to be executable.<br>
Make it executable with chmod now:
```
$ chmod +x ./*the output that you think is the program*
```
Then try again. 
## C#
Download .NET SDK, go to the C# directory from the root project folder then use this command:
```
dotnet run
```