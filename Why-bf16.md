# Why use bfloat16?

`bfloat16` (Brain Floating Point) is a 16-bit format designed to give you the best of both worlds: the **speed** of a small format and the **range** of a large one.

### 1. The Dynamic Range
Standard `float16` often "breaks" (overflows to NaN) because its exponent is too small. `bfloat16` solves this by using the **same 8-bit exponent as a 32-bit float**. 
*   **Result:** You can represent massive numbers and tiny decimals just like a full `float32`, but at half the size.

### 2. Memory & Speed
By using 16 bits instead of 32 or 64:
*   You cut your memory usage in **half**.
*   You can fit more data into your CPU cache, which speeds up processing.
*   It is the industry standard for modern Deep Learning and AI.

### Comparison Table


| Format | Bits | Exponent | Precision | Range |
| :--- | :--- | :--- | :--- | :--- |
| Float32 | 32 | 8-bit | High | Wide |
| Float16 | 16 | 5-bit | Medium | **Narrow** |
| **bfloat16** | **16** | **8-bit** | **Medium** | **Wide** |

### Why this package?
While other libraries make you download gigabytes of data to use this format, this package gives it to you in a tiny, optimized Assembly-backed DLL specifically for Windows.