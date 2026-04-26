# DLL Compilation & Binary Structure

In version 1.0.5, the compilation process was overhauled to move from NASM/GoLink to **FASM** (Flat Assembler). This allowed us to shrink the DLL to exactly **1.00 KB** by manually defining the internal structure of the file.

## The Compilation Process
The `comp.bat` file is the heart of the build process. Unlike the old version that required a separate Linker (GoLink), the new process is a "single-pass" build.

*   **FASM**: Instead of just turning code into an object file, FASM is instructed to build the final **PE64 DLL** directly.
*   **No Linker Needed**: By using the `format PE64 DLL` and `data export` directives inside the assembly source, we eliminated the need for `golink.exe`. This removed all the extra "bloat" and watermarks that linkers usually add.

## Binary Anatomy (Hidden DLL Text)
If you open `bf16.dll` in a Hex Editor or a text viewer, you will see specific technical markers. Because we hand-crafted the headers in FASM, every byte has a purpose.

### 1. The Headers
*   **MZ**: This is the **DOS Header**. It stands for Mark Zbikowski (a designer of MS-DOS). It remains for legacy compatibility, ensuring Windows recognizes the file as a valid executable.
*   **PE**: This identifies the file as a **Portable Executable**, the standard format for modern 64-bit Windows binaries.

### 2. Section Headers
*   **.text**: This is the "Code Section." It contains the raw x64 Assembly instructions for your math functions (`addss`, `cvtsd2ss`, etc.).
*   **export**: In v1.0.5, we combined the export data directly into the binary structure. This is the "map" that tells the Python `CFFI` bridge exactly where functions like `p` (plus) and `m` (multiply) live.

### 3. Export Symbols
*   **a, c, f, m, n, p, r, s, v, x**: These are the **Export Symbols**. These names are stored as plain text inside the DLL's Export Directory. This is how Python is able to find the functions by name when you call `l.p(s.d, g(o))`.

## Why 1.00 KB?
By switching to FASM, we achieved "Binary Perfection":
1.  **Removed Linker Watermarks**: We removed the "GoLink" signatures and other unnecessary metadata.
2.  **Section Merging**: We minimized the alignment padding between the code and the data.
3.  **No DOS Stub**: We kept the DOS header to its absolute minimum size.

The result is a high-performance math library that is as small as a single text file but runs at the full speed of your CPU.