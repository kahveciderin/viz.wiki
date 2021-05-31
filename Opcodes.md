Available opcodes are:


```
NOP  --Does absolutely nothing
ADD  --ADD second value to the first value and write to the first
SUB  --SUBtract second value from the first value and write to the first
MUL  --MULtiplies both values and write to the first
DIV  --DIVide first value to the second and write to the first
CMP  --CoMPare two values, set the second value to 0 if both are equal, 1 if second is bigger, FFFF if first is bigger.
JMP  --JuMP to the second address
AND  --AND both values and write to the second
NOT  --NOT every bit and write back
OOR  --OR both values and write to the second
XOR  --XOR both values and write to the second
INP  --get INPut from peripheral, port id is second
OUT  --OUTput first value to peripheral, port id is second
RSH  --Right SHift second value by the first and write to the second
LSH  --Left SHift second value by the first and write to the second
SET  --SET first memory address to second value
GET  --GET first memory address to second
JOZ  --Jump to the second address when first is Zero
RND  --set both values RaNDom
MOV  --MOVe the first value to the second
PSH  --PuSH first to the stack
POP  --POP from the stack to the second
MOD  --MODulus first % second to the first
HLT  --HaLT
JNZ  --Jump to the second address when first is Not Zero
POW  --secondth POWer of first
CAL  --CALl a function pointed by the second
RET  --RETurn from a function
CON  --CONnect a peripheral with id first to the virtual port second
DCN  --DisCoNnect the peripheral connected to the firstth port
```

Be aware that the stdin and stdout is connected to the virtual port 0 by default