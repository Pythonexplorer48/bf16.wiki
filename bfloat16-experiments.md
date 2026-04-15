# bfloat16 Experiments

Since `bf16` is built for speed and range rather than decimal precision, you can do some pretty interesting tests to see where it shines—and where it starts to round things off. 

Here are 5 cool experiments to try with your new package:

## 1. The "Infinite" Range Test
Standard `float16` (Half Precision) taps out at **65,504**. If you go above that, it turns into `inf`. Because `bf16` uses the same exponent as `float32`, it can handle much larger numbers.

```python
from bf16 import bfloat16

# This would "break" standard 16-bit floats
huge_val = bfloat16(1000000) 
result = huge_val * huge_val

print(f"Bfloat16 handles huge numbers: {result}")
```
## 2. The "Lossy" Accumalator
This is a classic experiment to see how precision loss builds up. Because bf16 has a 7-bit mantissa, adding a very small number to a very large number eventually does... nothing!
```python
from bf16 import bfloat16

val = bfloat16(1000.0)
small_increment = 0.001

for _ in range(1000):
    val = val + small_increment

print(f"Result after 1000 adds: {val}")
# You'll notice the value barely changes because the increment is 
# "below the floor" of what bf16 can track at that scale.
```
## 3. The Sieve of Precision
Compare how bf16 rounds values compared to standard Python floats. This shows you exactly how much "detail" you are trading for speed.
```python
from bf16 import bfloat16

numbers = [1.2345678, 12.345678, 123.45678, 1234.5678]

print("Original  |  bfloat16")
print("-" * 25)
for n in numbers:
    print(f"{n:<10} | {bfloat16(n)}")
```
## 4. The Binary Comparison
Since your package uses a DLL, you can see how it handles logical comparisons after a conversion.
```python
from bf16 import bfloat16

# Does 1.1 + 2.2 == 3.3 in bfloat16?
a = bfloat16(1.1)
b = bfloat16(2.2)
c = bfloat16(3.3)

print(f"Is {a} + {b} == {c}?")
print(a + b == c) 
# In many float formats, this is False due to tiny rounding errors!
```
## 5. Memory Stress Test (Throughput)
Since the math is running in Assembly, you can run a massive loop of calculations to see how the DLL handles the load.
```python
import time
from bf16 import bfloat16

iterations = 1_000_000
x = bfloat16(1.0)
y = bfloat16(1.0001)

start = time.time()
for _ in range(iterations):
    x = x * y
end = time.time()

print(f"Processed {iterations} Assembly-backed operations in {end-start:.4f}s")
```