## Some-lines...
Welcome back, I'm here. From version 1.0.28 of app1, we have a new unit : app1_utils. What is it and I use it for what? Check out this page.<br>
**Note first:** This 1.0.28 version is in the development state and it doesn't completed yet. But you can use some completed part of the unit app1_utils. I will explain later. 

## Table of contents
* [What is app1_utils?](#what-is-app1_utils)
* [About the functions](#about-the-functions)
  - [help()](#help())
  - [text*()](#text*())
  - [cpr()](#cpr())
  - [Warm the user if they do something wrong(warm_*())](#warm-the-user-if-they-do-something-wrong)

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
 ## help() 
       The first function we have is help(). It's used to show the help box ☒ for app1 (the same as 3.Infomation) 
 ## text*() 
       The second function is test{colorname}{ln or not}(). Replace {colorname} with green or red. What can this function do?<br>
       Well, try replace {colorname}, and we have:
       1. textgreen() : Write green characters
       2. textred() : Write red characters 
       Include ln after the {colorname} to move the cursor to the next line.
