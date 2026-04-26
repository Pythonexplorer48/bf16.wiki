# Making bfloat16s
Of course the entire purpose of this package is an optimized bfloat16 for x86_64 AMD windows so how do you actually make a bfloat16 well lets start with importing.
## Importing bf16
to import bf16 there are a couple of options.
### import bf16 [best direct import]
This is just import it meaning you have to call exactly bf16 every time but it imports everything which isn't really that useful for its features.
### import bf16 as bf [best to prevent name disagreements while being short]
import bf16 as bf or whatever you want to call bf16 when you need it this imports everything and makes you call bf instead of bf16
### from bf16 import* [best fast import while not calling it]
from bf16 import* imports every part of bf16 very well while making it so you don't have to call bf16 everytime
### from bf16 import bfloat16 [best for efficiency]
personally I recommend this one because it makes you use less ram because there is no abstraction tax and just the main feature since that is the only class and nothing else useless.
## Making the variable itself
So what I meant by call is I meant you have to say bf16.bfloat16 bf.bfloat16 or bfloat16 based on how you imported it if you did direct import import bf16 you have to call import bf6 as bf you have to say bf otherwise you just say nothing because you don't need to call the module because it essentially does it itself.
### Making the variable
based off how you called it this is how you make the variable.
* import bf16
```python
import bf16
myBfloat16 = bf16.bfloat16(3.14159) #This does the bf16 and sets the value to 3.14159 which gets converted to bfloat16 which has the result 3.140625
```
***
* import bf16 as bf
```python
import bf16 as bf
myBfloat16 = bf.bfloat16(3.14159) #This is the same thing but shorter to make the variable
```
***
* from bf16 import*
```python
from bf16 import*
myBfloat16 = bfloat16(3.14159) #Now you don't call the module at all
```
***
* from bf16 import bfloat16
```python
from bf16 import bfloat16
myBfloat16 = bfloat16(3.14159) #This is the same as the last but uses less RAM
```