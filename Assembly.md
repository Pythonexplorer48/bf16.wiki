# Assembly Code Specs (v1.0.5)

## Behind the Scenes
The core of this package is a high-performance, hand-crafted **Windows x64** DLL. By using **FASM** (Flat Assembler), we eliminate the bloat of standard compilers and linkers, resulting in a surgical **1.00 KB binary**.

### Source Code (`bf16.asm`)
```fasm
format PE64 DLL
entry _
include 'INCLUDE/win64a.inc'
section '.text' code readable executable
_:mov eax,1
ret
c:cvtsd2ss xmm0,xmm0
movd eax,xmm0
shr eax,16
ret
r:shl ecx,16
movd xmm0,ecx
cvtss2sd xmm0,xmm0
ret
a:mov eax,ecx
and eax,32767
ret
n:mov eax,ecx
xor eax,32768
ret
x:mov eax,ecx
xor eax,edx
ret
macro V o{shl ecx,16
shl edx,16
movd xmm0,ecx
movd xmm1,edx
o xmm0,xmm1
movd eax,xmm0
shr eax,16
ret}
p:V addss
s:V subss
m:V mulss
v:V divss
f:shl ecx,16
shl edx,16
movd xmm0,ecx
movd xmm1,edx
divss xmm0,xmm1
roundss xmm0,xmm0,1
movd eax,xmm0
shr eax,16
ret
data export
export 'bf16_dev.dll',_,'_',c,'c',r,'r',a,'a',n,'n',x,'x',p,'p',s,'s',m,'m',v,'v',f,'f'
end data
```
---

## Function Breakdown
### 1. High-Speed Arithmetic
These functions utilize **SSE (Streaming SIMD Extensions)** for hardware-accelerated math.
*   **Plus (p)**: Performs `addss` (Scalar Single-Precision Add).
*   **Subtract (s)**: Performs `subss` (Scalar Single-Precision Subtract).
*   **Multiply (m)**: Performs `mulss` (Scalar Single-Precision Multiply).
*   **Divide (v)**: Performs `divss` (Scalar Single-Precision Divide).
### 2. Logic & Bit Manipulation
These functions operate directly on the integer registers without involving the FPU, making them incredibly fast.
*   **Absolute (a)**: Uses a bitwise `AND` with `32767` (`0x7FFF`) to clear the sign bit, forcing the number to be positive.
*   **Negate (n)**: Uses a bitwise `XOR` with `32768` (`0x8000`) to flip the sign bit.
*   **XOR (x)**: A raw bitwise XOR across the 16-bit BFloat16 structure.
### 3. Conversion & Specialized Tools
*   **Floor (f)**: Divides two numbers and uses the `roundss` instruction to round toward negative infinity.
*   **Compression (c)**: Converts a 64-bit `double` into a 16-bit **BFloat16** by truncating the lower bits.
*   **Recovery (r)**: Converts a 16-bit **BFloat16** back into a 64-bit `double` for Python compatibility.
---