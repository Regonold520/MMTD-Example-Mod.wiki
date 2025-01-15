# Morsel Formatting
In this guide I will teach you how to format a morsel script,

Firstly what is a morsel? Well, a morsel is an MMTD tower, so something that you the player place down that can attack enemies, buff other morsels etc

## Example Format
For this tutorial i have created a exampleFormatting.lua file to serve as the basis of the tutorial, and i have wrote this code into it

![image](https://github.com/user-attachments/assets/6e2d49e7-a2bc-41b9-9c43-14b4c4a9144e)

Dont worry if it looks confusing i will be showing you what every part of this is so you can come out like a pro

## Script Variable
![image](https://github.com/user-attachments/assets/770e1b0e-d8b9-4d6f-9067-6209f667d1c2)

This line here is the "Script Variable", not used by your morsel, but by other scripts so it is vital that you name it something defining, I usually just name it the name of the file.

Everytime you see "exampleFormatting", replace it with your own name but it has to be the same throughout

![image](https://github.com/user-attachments/assets/8378bd4b-ebd6-49cc-bdf3-bf40c024a5d2)

For example with the "load" function if your script variable was called "test" the line would be:

![image](https://github.com/user-attachments/assets/b92c9202-4d00-46c9-a5a5-2addfaf82342)

## Util
![image](https://github.com/user-attachments/assets/bec1a807-6277-4537-90a9-615596de4a1e)

This line here makes a variable which holds many functions we can use for our morsel for example: wait() (its pretty self explanatory)

I will explain more about util and other libraries i use in future tutorials

## Tick Function
![image](https://github.com/user-attachments/assets/02ac0839-1a23-4406-b798-82533ed8d2d7)

This function runs everytime that the morsel's cooldown has completed for example:

If my morsel had a cooldown of 1 then the function would run every second

It is vital you have the:
```
util.wait(self.cooldown)
self:tick()
```
at the end of the tick. As the wait() just waits the morsel's cooldown, and then the following line reruns the morsel's tick

## Path 1 Change Function
![image](https://github.com/user-attachments/assets/da83b7b5-c927-48b7-b16c-e43196443b95)

This code will be ran everytime your morsel is upgraded on path one (At the time of writing this there is only 1 path)

You would typically do stat changes in this function which will be displayed in later guides

The "stage" parameter is the current upgrade state of the morsel it goes from 1 - 5
