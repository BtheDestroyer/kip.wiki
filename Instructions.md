# STB
_Introduced in V0.1 as STR; updated in V0.4_

    STB A B

Stores the value of A at address B.

# STA
_Introduced in V0.4_

    STA A B

Stores the address of A at address B.

# RDB
_Introduced in V0.1_

    RDB A

Prints the value at address A. Purely for debugging.

# RDA
_Introduced in V0.1_

    RDA A

Prints the address at address A. Purely for debugging.

# FIL
_Introduced in V0.1_

    FIL A B C

Fills the value of A to addresses [B, B+C).

# ADD
_Introduced in V0.1_

    ADD A B C

Adds the value of B to the value of A and stores it at address C.

# SUB
_Introduced in V0.2_

    SUB A B C

Subtracts the value of B from the value of A and stores it at address C.

# JMP
_Introduced in V0.2_

    JMP A

Jumps to the address A.

_NOTE_: This instruction will only work when used within a set of instructions.

# JEQ
_Introduced in V0.2_

    JEQ A B C

Jumps to the address A if the value of B equals the value of C.

_NOTE_: This instruction will only work when used within a set of instructions.

# JNE
_Introduced in V0.2_

    JNE A B C

Jumps to the address A if the value of B does not equal the value of C.

_NOTE_: This instruction will only work when used within a set of instructions.

# JGT
_Introduced in V0.2_

    JGT A B C

Jumps to the address A if the value of B is greater than the value of C.

_NOTE_: This instruction will only work when used within a set of instructions.

# JLT
_Introduced in V0.2_

    JLT A B C

Jumps to the address A if the value of B is less than the value of C.

_NOTE_: This instruction will only work when used within a set of instructions.

# JGE
_Introduced in V0.2_

    JGE A B C

Jumps to the address A if the value of B is greater than or equal to the value of C.

_NOTE_: This instruction will only work when used within a set of instructions.

# JLE
_Introduced in V0.2_

    JLE A B C

Jumps to the address A if the value of B is less than or equal to  the value of C.

_NOTE_: This instruction will only work when used within a set of instructions.

# MUL
_Introduced in V0.2_

    MUL A B C

Multiplies the value of A and the value of B and stores the result at the address C.

# DIV
_Introduced in V0.2_

    DIV A B C

Divides the value of A by the value of B and stores the result at the address C.

# MOD
_Introduced in V0.2_

    MOD A B C

Divides the value of A by the value of B and stores the remainder at the address C.

# BLS
_Introduced in V0.2_

    BLS A B C

Binary left shifts the value of A by the value of B and stores the result at the address C.

# BRS
_Introduced in V0.2_

    BRS A B C

Binary right shifts the value of A by the value of B and stores the result at the address C.

# ROL
_Introduced in V0.2_

    ROL A B C

Binary rotates the value of A left by the value of B and stores the result at the address C.

# ROR
_Introduced in V0.2_

    ROR A B C

Binary rotates the value of A right by the value of B and stores the result at the address C.

# AND
_Introduced in V0.2_

    AND A B C

Binary AND the value of A right with the value of B and stores the result at the address C.

# BOR
_Introduced in V0.2_

    BOR A B C

Binary OR the value of A right with the value of B and stores the result at the address C.

# XOR
_Introduced in V0.2_

    XOR A B C

Binary XOR the value of A right with the value of B and stores the result at the address C.

# NOT
_Introduced in V0.2_

    NOT A B 

Stores the one's complement of the value of A right and stores the result at the address B.

# HLT
_Introduced in V0.2_

    HLT

# INC
_Introduced in V0.3_

    INC A

Increments value at address A.

# DEC
_Introduced in V0.3_

    DEC A

Decrements value at address A.

# PUB
_Introduced in V0.4_

    PUB A

Pushes the value of A onto the stack.

# PUA
_Introduced in V0.4_

    PUA A

Pushes the address of A onto the stack.

# POB
_Introduced in V0.4_

    POB A

Pops a value off the stack and stores it in address A.

# POA
_Introduced in V0.4_

    POA A

Pops an address off the stack and stores it in address A.

# CPY
_Introduced in V0.5_

    CPY A B C

Copies values from addresses [A,A+C) to address [B,B+C).