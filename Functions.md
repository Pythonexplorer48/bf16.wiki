# What are the functions of bf16
## Main Functions
the main functions are the class functions so lets assume on everything we always do this code
```python
from bf16 import bfloat16
myBf16 = bfloat16(10.00)
```
well that code imports all of it so far in the code the bf16 has these 25 functions
* \_\_slots__
* \_\_init__
* \_\_abs__
* \_\_neg__
* \_\_add__
* \_\_sub__
* \_\_mul__
* \_\_truediv__
* \_\_xor__
* \_\_floordiv__
* \_\_pow__
* \_\_lt__
* \_\_le__
* \_\_gt__
* \_\_ge__
* \_\_eq__
* \_\_ne__
* is_integer
* conjugate
* as_integer_ratio
* hex
* fromhex
* \_\_float__
* \_\_repr__
* \_\_str__
***
all of the technically count as functions that build the current bfloat16 class but what deos it actually do well one by one I'll explain all the functions in the code
### \_\_init__
\_\_init__ is short for initialize \_\_text__ actually means that it is a function in python that actually makes it do stuff that is built in for example this \_\_init__ where talking about is what lets you make the class. You use it in this code right here.
```python
from bf16 import bfloat16
myBf = bfloat16(2.00) # you just used the __init__ function allowing you to make this variable.
### \_\_slots__
\_\_slots__ is a weird one but the truth is its not actually a function and instead just code that you can't really use that gets rid of the __Dict__ python adds automatically because that \_\_dict__ adds extra memory and RAM we don't want
### \_\_abs__
this does a trick most functions do and this makes the abs function compatible with this variable allowing you to use absolute value so like this.
```python
# import at the top
myBf16 = bfloat16(-20)
absolute_value = abs(myBf16) # this triggers the __abs__ function which is just absolute_value which means instead of you getting -20 you just get 20 because thats the absolute value
```
### \_\_neg__
\_\_neg__ is special because its what allows you to put the negative or opposite value in a function an example
```python
# import and define at the top
negative = -myBf16 # you just used the __neg__ functions since myBf16 is 10.00 its now -10.00 for negative but if it were already -10.00 we just atd the - sign anyway saying --10.00 and since its 2 -s then its positive so now its value would be 10.00
```
### \_\_add__
this is pretty cool because it allows you to do addition but only if bf16 is on the left side otherwise I haven't implemented that in yet
```python
# import and define at the top
addition_example = myBf16+3 # boom you just used that __add__ function quite simple
```
### \_\_sub__
\_\_sub__ is the same as \_\_add__ but for subtraction like this
```python
# import and define at the top
subtraction_example = myBf16-3 # boom you just used that __sub__ function quite simple
```
### \_\_mul__
\_\_mul__ again is the same as the add and sub functions but for multiplication like this
```python
# import and define at the top
multiplication_example = myBf16*3 # boom you just used that __mul__ function quite simple
```
### \_\_truediv__
this is like mul,sub,and add but instead it has true at the start for some reason weird but its fine so ya
```python
# import and define at the top
division_example = myBf16/5 # boom you just used that __truediv__ function quite simple
```
### \_\_xor__
this does the xor function which of course is ^ if you learned about it so ya its used simply in myBf16^3 and thats it so boom its actually like mul truediv add and sub again
### \_\_floordiv__
another weird one but its actually // instead of / though it always goes to the floor
### \_\_pow__
this does the ** which is the power function weirdly so use it like myBf16**3 since myBf16 was 10 10**3 = 1000 so it returns 1000 biggest return yet
### \_\_lt__
lt stands for less than so as you would expect it compares less then so where in the boolean stuff now
```python
# import and define at the top
if myBf16 < 14:
 print("myBf16 is less than 14")
else:
 print("myBf16 is not less than 14")
```
### \_\_le__
le stands for (l)ess than or (e)qual to so this time it's like this
```python
# import and define at the top
if myBf16 <= 10:
 print("myBf16 is less than or equal to 14")
else:
 print("myBf16 is not less than or equal to 14")
```
### \_\_gt__
just like lt but for greater then
### \_\_ge__
same as le but again greater instead of less
### \_\_eq__
this is the == function so it tells you if it is equivalent to that value here is an example
```python
# import and define at the top
if myBf16 == 10:
 print("myBf16 is equal to 10")
else:
 print("myBf16 isn't equal to 10")
```
### \_\_ne__
this is not equal to or the != function so its not equal to an example would be this
```python
if myBf16 != 10:
 print("myBf16 isn't equal to 10")
else:
 print("myBf16 is equal to 10")
```
### is_integer
this is the first not built-in python function but what it does is it calculates if the bf16 is a whole number or no
### conjugate
well for floats it just returns the bfloat16 itself ya
### hex
hex transforms it into the 4 character hex value of the bfloat16
### fromhex
fromhex tranforms any 4 digit hex value into its equivalent value as a bfloat16
### \_\_float__
\_\_float__ allows you to convert bf16 to float with the float() function
### \_\_repr__
\_\_repr__ returns a string for the programmers using the repr() function
### \_\_str__
same as repr but for the audience also it's the print function
## bfloat16 other functions in the code
* g(o)
um this simply runs this code
```python
return o.d if hasattr(o,'d')else l.c(c_double(o))
```
* t(v):
it runs this code
```python
 n=bfloat16.__new__(bfloat16)
 n.d=v
 return n
```