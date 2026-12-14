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

```
code:








