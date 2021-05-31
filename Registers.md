Registers in VIZ are written after the addressing mode, as two letters. There are 10 registers in VIZ: A, B, X, Y, Z, F, H, I, N, C.

Of those three are reserved for other purposes:
* F is the color register, but since graphics outputs were deprecated and will be shipped as a module instead, this register is meant to be used as a third input/output for module developers.
* N is the immediate register. It will use the values next to the instruction as input and output values.
* I is the instruction pointer register and it is best not to touch that.

You can also use the lowercase variants of some of these registers to read and/or write to the address pointed by the variable. You may only use the registers A, B, Z, H, N, and C for that.