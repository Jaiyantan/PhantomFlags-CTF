## Biriyani 

Each line has the word "biriyani" written a certain number of times. If you count up the number of times it says "biriyani" on each line, you'll get an opcode. What the opcodes mean is explained below. All the program does is make numbers from math, turn those numbers into ASCII characters, and puts it at a certain index of the flag.

Opcodes:

10+ - Push n-10 onto the top of the stack (ie, "biriyani" 15 times means to put 5 on the stack)
2 - pop the top two numbers off the stack, add them, and push the result back onto the stack
3 - pop the top two numbers off the stack, subtract them, and push the result back onto the stack
4 - pop the top two numbers off the stack, multiply them, and push the result back onto the stack
7 - pops a value off of the top of the stack and stores the character at that index
9 - pops a number off of the top of the stack, converts it into ASCII, and pushes the result onto the stack

can be scripted as :-

```
lines = open("biriyani.br").read().split("\n")
commands = []

for line in lines:
    commands.append(len(line.split(" ")))

flag = "!"*50
stack = []

for com in commands:
    # cast to int
    com = int(com)

    # push num onto stack
    if com >= 10:
        stack.append(com-10)

    # pop 2 nums from stack, add, and push back on
    elif com == 2:
        val1 = stack.pop()
        val2 = stack.pop()
        stack.append(val1+val2)

    # pop 2 nums from stack, subtract, and push back on
    elif com == 3:
        val1 = stack.pop()
        val2 = stack.pop()
        stack.append(val2-val1)

    # pop 2 nums from stack, multiply, and push back on
    elif com == 4:
        val1 = stack.pop()
        val2 = stack.pop()
        stack.append(val1*val2)

    # takes the index at the top of the stack and stores the character at that index
    elif com == 7:
        index = stack.pop()
        char = stack.pop()
        flag = flag[:index] + char + flag[index+1:]

    # takes the number from the top of the stack and converts it into ASCII
    elif com == 9:
        num = stack.pop()
        stack.append(chr(num))

    else:
        print("Unknown opcode -", com)

print(flag)
```

Flag :-

```
ts_cyber{3v1l_biriyani_chicken_biriyan?}
```

## Worse 

The goal of this problem is to reverse engineer the Python script and find a flag hidden somewhere.

After base64 and base32 decoding all of the lines of code present, The code becomes readable

```
import base64

𝒾𝒻=[int('🯱🯶'),int('🯳🯳'),int('🯱🯹'),int('🯴🯰'),int('🯲🯲'),int('🯱🯲'),int('🯲🯵'),int('-🯳🯵'),int('🯳🯵'),int('🯱🯸'),int('🯱🯲'),int('🯳🯴'),int('🯲🯷'),int('🯲🯲'),int('🯱🯶'),int('-🯳🯵'),int('🯱🯷'),int('-🯳🯲'),int('🯱🯲'),int('🯱🯵'),int('🯱🯶'),int('🯱🯲'),int('🯳🯸'),int('-🯳🯵'),int('🯳🯴'),int('🯱🯲'),int('🯱🯶'),int('🯱🯴'),int('🯲🯷'),int('🯱🯲'),int('🯱🯷'),int('-🯳🯵'),int('🯱🯲'),int('🯳🯳'),int('🯲🯱'),int('-🯳🯲'),int('🯱🯲'),int('🯳🯲'),int('🯳🯳'),int('🯳🯴'),int('🯲🯹'),int...............]

answer=input("Flag> ")

if len(𝓪𝓃𝘴𝔀𝓮𝓻)!=int('᧗')*int('߈')-int('𑄹'):
    print("Incorrect")
    quit()

for 𝙛𝙤𝙧 in range(len(𝘢𝘯𝓈𝘸𝘦𝘳)):
    if 𝒾𝒻[𝙛𝙤𝙧]!=ord(𝒶𝓷𝓼𝓌𝑒𝓇[𝙛𝙤𝙧])-eval("00000........"):
        print("Incorrect")
        quit()

print("Success!")
```

In order to make the if array readable, just add a printf()

Using a python3 terminal, the line int('᧗')*int('߈')-int('𑄹') resulted in 53, and the Unicode-encoded string (the "\U00000069..." line) resulted in "int('꧹')*int('୮')+int('੪')+int('৭')". int('꧹')*int('୮')+int('੪')+int('৭') was then run and resulted in 83

It is now clear that the flag is 53 characters long, and the script takes the decimal value of the character, subtracts 83 from it, and see if it matches the corresponding element in the var1 array. To get the flag, all we need to do is add 83 to every number in the array and convert to ascii.


Flag :-

```
ts_cyber{y0u_c4n_d0_th3_stupid35t_stuff_in_unic0de}
```

# Chained-Memory 

The given zip contains a base64 encoded c program file, which contains the encoded array of ASCII characters of the flag, 
The key is the ASCII value of Z (as given in the hint in the code)

Flag :-

```
ts_cyber{memories_bring_back_memoriess_}
```