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

```XOR STATER```

First I convert the given text into number and perform xor operation with 13 and convert the result back into string and submit the flag as crypto{obtained_string}.
We can also do it by using xor() function by importing from pwn tools

**CODE:**
```
text="label"
result=""
for i in text:
    a=chr(ord(i)^13)
    result=result+a
print(result)
    (or)
from pwn import xor

result = xor(b"label", 13).decode()
print(result)
```

**FLAG:**
```
crypto{aloha}
```

```XOR PROPERTIES```

First i convert the the given hexadecimal string to raw bytes by using bytes.fromhex() function.
Next created a empty list named 'a' and by using for loop I applied xor operation for individual bits of key1 , key2_xor_key3,c and appened the result into the empty list. Next I applied bytes(a)
and decode it to get the flag.

**CODE:**
```
key1 = bytes.fromhex("a6c8b6733c9b22de7bc0253266a3867df55acde8635e19c73313")
key2_xor_key3 = bytes.fromhex("c1545756687e7573db23aa1c3452a098b71a7fbf0fddddde5fc1")
c = bytes.fromhex("04ee9855208a2cd59091d04767ae47963170d1660df7f56f5faf")
a= []
for i in range(len(c)):
    decrypted = c[i] ^ key1[i] ^ key2_xor_key3[i]
    a.append(decrypted)
flag = bytes(a).decode()
print(f"Flag: {flag}")
```

**FLAG:**
```
crypto{x0r_i5_ass0c1at1v3}
```

```FAVOURITE FLAG```

first I convert the given hexadecimal string into raw bytes . Next I perform Xor() operation on rawbytes and the numbers from 0 to 255 seperately by using for loop. Next I convert the result into letters and check if it starts with crypto{ . If yes , print the flag else continue the loop by further numbers.

**CODE:**
```
hex = "73626960647f6b206821204f21254f7d694f7624662065622127234f726927756d"
rawbytes = bytes.fromhex(hex)

for key in range(256):
    message = ""
    for n in rawbytes:
        result = n ^ key
        message += chr(result)
        
    if message.startswith("crypto{"):
        print(f"Flag: {message}")


```

**FLAG:**
```
crypto{0x10_15_my_f4v0ur173_by7e}
```

```You either know, XOR you donot```
First i convert the hexadecimal string into rawbytes by using bytes.fromhex() function. we know that every flag starts with crypto{ , so I convert it into binary and perform xor() operation for rawbytes and binary of crypto{ . Then I convert the result into letters .Therefore the key is obtained 'myXORke' = 'myXORkey'  . this key is repeated for the entire  flag to perform xor operation . After performing xor operation the result is converted into letters therefore,the flag is obtained.

**CODE:**
```
hex_text = "0e0b213f26041e480b26217f27342e175d0e070a3c5b103e2526217f27342e175d0e077e263451150104"
scrambled = bytes.fromhex(hex_text)
known_start = b"crypto{"
found_key = ""
for i in range(7):
    secret_number = scrambled[i] ^ known_start[i]
    found_key = found_key + chr(secret_number)
print("Found start of key:", found_key) 
full_key = b"myXORkey" * 10
flag = ""
for i in range(len(scrambled)):
    unlocked_number = scrambled[i] ^ full_key[i]
    flag = flag + chr(unlocked_number)
print("Flag:", flag)
```

**FLAG:**
```
crypto{1f_y0u_Kn0w_En0uGH_y0u_Kn0w_1t_4ll}
```






















