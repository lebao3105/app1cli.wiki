## Some-lines...
Welcome back, I'm here. From version 1.0.28 of app1, we have a new unit : app1_utils. What is it and I use it for what? Check out this page.<br>
**Note first:** This 1.0.28 version is in the development state and it doesn't completed yet. But you can use some completed part of the unit app1_utils. I will explain later. 

## What is app1_utils?
app1_utils is a new unit that I was mentioned in [##Some-lines](#some-lines) that used for app1cli as a Ultilities Library. app1_utils available in the next app1cli version 1.0.28, but 1.0.27 might have in a new update. app1_utils will be fully completed in the same time as app1cli 1.0.28.

## About the functions
There is a body example of Pascal unit:
```
unit app1_utils;
Interface
// name of the functions will be here
IMPLEMENTATION
(* load library *)
uses crt,maths;
var abc:string //set variables
function name(arguments:string, item:integer);
begin 
   (* Do stuff *)
end;
procedure name2();
begin
   // do stuff too
end;
end. // end of the file
```
I use procedures in this Unit. Procedures are subprograms that, instead of returning a single value, allow to obtain a group of results. (From TutorialsPoint). Both **functions** and **procedures** are used to do some work that we use it many times.<br>
Now we will see how many functions are included in this time.<br>

### text*()
This function frints a colored (red, green) text. Functions with "ln" word will print a line, and functions without "ln" won't do that.<br>
See the source code here:
```
# Code
procedure textgreen(param:string);
begin
     TextColor(2); // change the text color to green
     write(param);
end;
procedure textredln(param:string);
begin
    TextColor(Red); // change the text color to red
    writeln(param);
        //^
       // see that? Use writeln to write a line and take the cursor to the next line
end;
```
The user should change the text color to normal after use this function by TextColor().

### warm*()
This function I use it for warm the user while they using app1 with command-line arguments. For example:
```
(Shell here) > ./app1 cpr 5 
Missing number. # use warm_num() 
(Shell) > ./app1 cal 
Note: After the first menu open, use 7 to exit the program.
You must use integer numbers, but if you want to use divide (/) use real numbers instead.
*Exited*
```
