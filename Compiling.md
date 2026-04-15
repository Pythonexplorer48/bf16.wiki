# How does the package's compiling work to get the dll
Well first lets start off with the actual code of bf16.dll
## Dll code
I can't actually give you the dll code because of the raw bytes which show as null though with the right tools by downloading the package you can see the dll code
## The compilation process
well the comp.bat is short for compile.bat which means thats what compiles it points to golink and nasm.exe and uses those to compile it into the dll you have comp.bat is a very big part of it however golink.exe and nasm.exe are a big part of it to
## hidden dll text thats kinda cool
* **MZ, L!This program cannot be run in DOS mode.**  
This is the **DOS Stub**. The `MZ` stands for Mark Zbikowski (one of the original designers of MS-DOS). It’s a legacy header that tells old 16-bit systems that this is a modern Windows file and it can't run in an ancient DOS environment.

* **.text, .edata, .reloc**  
These are **Section Headers**. 
    * **.text**: This is the actual executable assembly code you wrote.
    * **.edata**: This is the **Export Data** section. It’s the "map" that tells Python exactly where to find functions like `p` and `m` inside the DLL.
    * **.reloc**: Short for **Base Relocation**. This helps Windows load the DLL into a different part of the computer's memory if the primary spot is already taken.

* **a, c, f, m, n, p, q, r, s, v, x**  
These are your **Export Symbols**. Because you used the `/export` flag in `comp.bat`, the names of your functions are saved as plain text inside the DLL. This is exactly how `ctypes` in Python is able to look at the DLL and say, "I found the function named `p`!"

* **GoLink (www.GoDevTool.com)**  
This is a **Linker Signature**. Many linkers leave a small "watermark" or credit in the binary they create. It doesn't affect the speed of your code; it's just a sign that GoLink was the tool that stitched the assembly into a working DLL.

* **bf16.dll**  
This is the **Internal Name**. The DLL stores its own filename inside its header so that if you ever rename the file to `something_else.dll`, Windows still knows what its original identity was.