**INTRODUCTION TO CRYTO HACK**

```Finding Flags```

I paste the given  flag and click submit .

**FLAG:**
```
crypto{y0ur_f1rst_fl4g}
```

```GREAT SNAKES```

I downloaded the given file and run the code in IDLE , the output of the code is our flag.

**FLAG:**
```
crypto{z3n_0f_pyth0n}
```

```ASCII```

I assign the given array to a variable and run chr() function for each integer using for loop
to convert them into ascii text and joined them.

**CODE:**
```
a=[99, 114, 121, 112, 116, 111, 123, 65, 83, 67, 73, 73, 95, 112, 114, 49, 110, 116, 52, 98, 108, 51, 125]
result=""
for i in a:
    result=result+chr(i)
print(result)
```

**Flag:**

```
crypto{ASCII_pr1nt4bl3}
```

```HEX```

I assigned the given hexadecimal string to a variable ,used 'bytes.fromhex() function to convert it into byte object and decode it into a readable string.

**CODE:**

```
a="63727970746f7b596f755f77696c6c5f62655f776f726b696e675f776974685f6865785f737472696e67735f615f6c6f747d"
flag=bytes.fromhex(a).decode("ascii")
print(flag)
```

**FLAG:**

```
crypto{You_will_be_working_with_hex_strings_a_lot}
```

```BASE 64```

First I convert the given hexadecimal string into bytes by using bytes.fromhex() function and encode it by using base64.b64encode() function and decode it into readable string.

**CODE:**
```
import base64
a="72bca9b68fc16ac7beeb8f849dca1d8a783e8acf9679bf9269f7bf"
result=bytes.fromhex(a)
flag=base64.b64encode(result).decode("ascii")
print(flag)
```

**FLAG:**
```
crypto/Base+64+Encoding+is+Web+Safe/
```

``` BYTES AND BIG INTEGERS```

First I installed PyCryptodome and imported long_to_bytes function. Then I stored the given integer to a variable and convert it into bytes by using long_to_bytes() function and decoded it to get a flag.

**CODE:**
```
from Crypto.Util.number import long_to_bytes
n=11515195063862318899931685488813747395775516287289682636499965282714637259206269
m=long_to_bytes(n)
print(m.decode("ascii"))
```

**FLAG:**
```
crypto{3nc0d1n6_4ll_7h3_w4y_d0wn}
```














