# What is the batch?
Well a batch compiles if you want to learn more about that goto [[Compiling]]
## The code behind the scenes
```batch
@echo off
if exist bf16\bf16_dev.dll del bf16\bf16_dev.dll
if not exist bf16 mkdir bf16
set INCLUDE=%cd%\INCLUDE
echo 🛠️ Building DLL into bf16/ folder...
fasm.exe bf16.asm bf16\bf16.dll
if %errorlevel% neq 0 (
    echo ❌ FASM Error!
    pause
    exit /b
)
```
## What does it do
### 1. Cleaning the Workspace
It checks if there is an old version of bf16 and if there is it removes it so it can compile

### 2. Translating and Packaging
IT uses FASM.EXE in order to make a new dll for bf16