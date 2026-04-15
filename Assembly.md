# About Assembly code
## What assembly code was used behind the scenes?
Well the assembly code as it claims is windows AMD x86_64 made so it was called bf16.asm as a file and the code behind the scenes is this
```nasm
bits 64
global _,c,a,n,p,s,m,v,x,f,q,r
section .text
_:mov eax,1
ret
c:cvtsd2ss xmm0,xmm0
movd eax,xmm0
shr eax,16
ret
a:mov ax,cx
and ax,0x7FFF
ret
n:mov ax,cx
xor ax,0x8000
ret
p:shl ecx,16
shl edx,16
movd xmm0,ecx
movd xmm1,edx
addss xmm0,xmm1
movd eax,xmm0
shr eax,16
ret
s:shl ecx,16
shl edx,16
movd xmm0,ecx
movd xmm1,edx
subss xmm0,xmm1
movd eax,xmm0
shr eax,16
ret
m:shl ecx,16
shl edx,16
movd xmm0,ecx
movd xmm1,edx
mulss xmm0,xmm1
movd eax,xmm0
shr eax,16
ret
v:shl ecx,16
shl edx,16
movd xmm0,ecx
movd xmm1,edx
divss xmm0,xmm1
movd eax,xmm0
shr eax,16
ret
x:mov ax,cx
xor ax,dx
ret
f:shl ecx,16
shl edx,16
movd xmm0,ecx
movd xmm1,edx
divss xmm0,xmm1
roundss xmm0,xmm0,1
movd eax,xmm0
shr eax,16
ret
q:shl ecx,16
shl edx,16
movd xmm0,ecx
movd xmm1,edx
sub rsp,16
movss [rsp],xmm0
movss [rsp+4],xmm1
fld dword [rsp+4]
fld dword [rsp]
fyl2x
fld1
fld st1
fprem
f2xm1
faddp
fscale
fstp st1
fstp dword [rsp]
movss xmm0,[rsp]
add rsp,16
movd eax,xmm0
shr eax,16
ret
r:shl ecx,16
movd xmm0,ecx
cvtss2sd xmm0,xmm0
ret
```
## What does all the code do?
### 1. The Basic Math Tools
These functions work just like a pocket calculator. They take two numbers, perform a calculation, and give you the result.
*   **Plus (p):** Adds two numbers together.
*   **Subtract (s):** Subtracts the second number from the first.
*   **Multiply (m):** Times the numbers together.
*   **Divide (v):** Splits the first number by the second.

### 2. The Logic & Sign Flippers
These functions don't do math in the traditional sense; they change how a number "looks" or behaves by messing with its internal bits.
*   **Absolute (a):** If a number is negative (like -5), this turns it into a positive (5). If it’s already positive, it stays that way.
*   **Negate (n):** This is a "flip" switch. It turns positive numbers negative and negative numbers positive.
*   **XOR (x):** This is a logical "spot the difference" game between the bits of two numbers.

### 3. The Power & Conversion Tools
These are the more advanced instructions for complex tasks.
*   **Power (q):** This calculates exponents, like "2 to the power of 3" (2 x 2 x 2 = 8). It's the most complicated part of the code because it uses a very old math engine inside the computer.
*   **Floor (f):** This divides two numbers and then "rounds down" to the nearest whole number (so 5.7 becomes 5).
*   **The Translator (c & r):** These act as translators. Since computers use different "sizes" of numbers, these functions convert small numbers into big ones and back again so they fit into the computer's memory correctly.