# Storage

## STB
_Introduced in V0.1 as STR; updated in V0.4_

    STB A B

Stores the value of A at address B.

## STA
_Introduced in V0.4_

    STA A B

Stores the address of A at address B.

## STS
_Introduced in V0.8_

    STS A B

Stores the string of A at address B.

## FIL
_Introduced in V0.1_

    FIL A B C

Fills the value of A to addresses [B, B+C).

## CPY
_Introduced in V0.5_

    CPY A B C

Copies values from addresses [A,A+C) to address [B,B+C).

## PUB
_Introduced in V0.4_

    PUB A

Pushes the value of A onto the stack.

## PUA
_Introduced in V0.4_

    PUA A

Pushes the address of A onto the stack.

## PUS
_Introduced in V0.8_

    PUS A

Pushes the string of A onto the stack.

## POB
_Introduced in V0.4_

    POB A

Pops a value off the stack and stores it in address A.

## POA
_Introduced in V0.4_

    POA A

Pops an address off the stack and stores it in address A.

## POS
_Introduced in V0.8_

    POS A

Pops a string off the stack and stores it in address A.

## BIN
_Introduced in V0.9_

    BIN A B

Loads full file with from path A (string) to address B.

_Warning_: This instruction will load the whole file at once which can be potentially unsafe and allow for buffer overflows which either cause the instruction to fail at the interpreter level by exceeding mapped memory addresses or cause your program to function in unintended ways. When using this instruction it is recommended to validate that the expected range is not exceeded by utilizing a canary byte.

## SAV
_Introduced in V0.9_

    SAV A B C

Saves binary data from addresses in the range [B, B+C) to the file with path A (string).

# Debugging

## RDB
_Introduced in V0.1_

    RDB A

Prints the value at address A. Purely for debugging.

## RDA
_Introduced in V0.1_

    RDA A

Prints the address at address A. Purely for debugging.

## RDS
_Introduced in V0.1_

    RDS A

Prints the string at address A. If A is a string, then that string will be printed instead. Purely for debugging.

# Control Flow

## JMP
_Introduced in V0.2_

    JMP A

Jumps to the address A.

_NOTE_: This instruction will only work when used within a set of instructions.

## JEQ
_Introduced in V0.2_

    JEQ A B C

Jumps to the address A if the value of B equals the value of C.

_NOTE_: This instruction will only work when used within a set of instructions.

## JNE
_Introduced in V0.2_

    JNE A B C

Jumps to the address A if the value of B does not equal the value of C.

_NOTE_: This instruction will only work when used within a set of instructions.

## JGT
_Introduced in V0.2_

    JGT A B C

Jumps to the address A if the value of B is greater than the value of C.

_NOTE_: This instruction will only work when used within a set of instructions.

## JLT
_Introduced in V0.2_

    JLT A B C

Jumps to the address A if the value of B is less than the value of C.

_NOTE_: This instruction will only work when used within a set of instructions.

## JGE
_Introduced in V0.2_

    JGE A B C

Jumps to the address A if the value of B is greater than or equal to the value of C.

_NOTE_: This instruction will only work when used within a set of instructions.

## JLE
_Introduced in V0.2_

    JLE A B C

Jumps to the address A if the value of B is less than or equal to  the value of C.

_NOTE_: This instruction will only work when used within a set of instructions.

## HLT
_Introduced in V0.2_

    HLT

Stops the program.

## CAL
_Introduced in V0.7_

    CAL A

Equivalent to pushing the next instruction onto the stack then jumping to the instruction at line A.

# Arithmetic

## ADB
_Introduced in V0.1 as ADD; updated in V0.6_

    ADB A B C

Adds the value of B to the value of A and stores it at address C.

## ADA
_Introduced in V0.6_

    ADA A B C

Adds the address of B to the address of A and stores it at address C.

## SBB
_Introduced in V0.2 as SUB; updated in V0.6_

    SBB A B C

Subtracts the value of B from the value of A and stores it at address C.

## SBA
_Introduced in V0.6_

    SBA A B C

Subtracts the address of B from the address of A and stores it at address C.

## MLB
_Introduced in V0.2 as MUL; updated in V0.6_

    MLB A B C

Multiplies the value of A and the value of B and stores the result at the address C.

## MLA
_Introduced in V0.2_

    MLA A B C

Multiplies the address of A and the address of B and stores the result at the address C.

## DVB
_Introduced in V0.2 as DIV; updated in V0.6_

    DVB A B C

Divides the value of A by the value of B and stores the result at the address C.

## DVA
_Introduced in V0.6_

    DVA A B C

Divides the address of A by the address of B and stores the result at the address C.

## MDB
_Introduced in V0.2 as MOD; updated in V0.6_

    MDB A B C

Divides the value of A by the value of B and stores the remainder at the address C.

## MDA
_Introduced in V0.6_

    MDA A B C

Divides the address of A by the address of B and stores the remainder at the address C.

# Increment/Decrement

## INB
_Introduced in V0.3 as INC; updated in V0.6_

    INB A

Increments value at address A.

## INA
_Introduced in V0.6_

    INA A

Increments address at address A.

## DCB
_Introduced in V0.3 as DEC; updated in V0.6_

    DCB A

Decrements value at address A.

## DCA
_Introduced in V0.6_

    DCA A

Decrements address at address A.

# Bit Manipulation

## BLS
_Introduced in V0.2_

    BLS A B C

Binary left shifts the value of A by the value of B and stores the result at the address C.

## BRS
_Introduced in V0.2_

    BRS A B C

Binary right shifts the value of A by the value of B and stores the result at the address C.

## ROL
_Introduced in V0.2_

    ROL A B C

Binary rotates the value of A left by the value of B and stores the result at the address C.

## ROR
_Introduced in V0.2_

    ROR A B C

Binary rotates the value of A right by the value of B and stores the result at the address C.

## AND
_Introduced in V0.2_

    AND A B C

Binary AND the value of A right with the value of B and stores the result at the address C.

## BOR
_Introduced in V0.2_

    BOR A B C

Binary OR the value of A right with the value of B and stores the result at the address C.

## XOR
_Introduced in V0.2_

    XOR A B C

Binary XOR the value of A right with the value of B and stores the result at the address C.

## NOT
_Introduced in V0.2_

    NOT A B 

Stores the one's complement of the value of A right and stores the result at the address B.
