# Quickstarters

The easiest way to get started with `bf16` is to import the class and perform basic arithmetic. Since the logic is handled by the assembly DLL, it works just like a native Python number but with the memory profile of bfloat16.

## Basic Arithmetic
You can treat `bfloat16` objects just like regular Python numbers. They support addition, subtraction, multiplication, and more.

```python
from bf16 import bfloat16

# Create bfloat16 numbers
a = bfloat16(1.5)
b = bfloat16(2.25)

# Perform math
print(f"Addition: {a + b}")       # Output: 3.75
print(f"Multiplication: {a * b}") # Output: 3.38 (approx due to precision)