# What is the batch?
Well a batch compiles if you want to learn more about that goto [[Compiling]]
## The code behind the scenes
some of this code revealed a project I'm working on so here is the code without revealing my project
```batch
@echo off
if exist bf16.dll del bf16.dll
:: This is where the line was put the filepath of your golink.exe and nasm.exe is
%p%nasm.exe -f win64 bf16.asm -o bf16.obj
%p%golink.exe /dll /entry _ bf16.obj kernel32.dll msvcrt.dll /export:c,a,n,p,s,m,v,x,f,q,r
del bf16.obj
echo done
```
## What does it do
### 1. Cleaning the Workspace
Before starting, the script checks if there is an old version of the file (called `bf16.dll`) lying around. If it finds one, it deletes it. This ensures that you are always getting a fresh, updated version and not accidentally using an old one.

### 2. Translating and Packaging
The script uses two specialized workers to build your file:
*   **The Translator (NASM):** It takes the robotic "Assembly" text you saw earlier and translates it into "Object code"—a version that is closer to the 1s and 0s a computer understands.
*   **The Assembler (GoLink):** It takes that translated code and packages it into a DLL (a "Library"). This step also "glues" your code to standard Windows systems (like `kernel32`) so your math tools have the power to run on your PC.

### 3. Tidying Up
Once the final file is created, the script is a good "digital citizen." It deletes the messy temporary files (the `.obj` file) it used during the building process. Finally, it types the word "done" on your screen to let you know the math library is ready to be used by other programs.