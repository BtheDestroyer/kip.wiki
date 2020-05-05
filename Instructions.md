# STR
_Introduced in V0.1_

    STR A B

Stores value of A at address B.

# RDB
_Introduced in V0.1_

    RDB A

Prints the byte at address A. Purely for debugging.

# RDA
_Introduced in V0.1_

    RDA A

Prints the address at address A. Purely for debugging.

# FIL
_Introduced in V0.1_

    FIL A B C

Fills value of A to addresses [B, B+C).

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

# JEQ
_Introduced in V0.2_

    JEQ A B C

Jumps to the address A if the value of B equals the value of C.

# JNE
_Introduced in V0.2_

    JNE A B C

Jumps to the address A if the value of B does not equal the value of C.

# JGT
_Introduced in V0.2_

    JGT A B C

Jumps to the address A if the value of B is greater than the value of C.

# JLT
_Introduced in V0.2_

    JLT A B C

Jumps to the address A if the value of B is less than the value of C.

# JGE
_Introduced in V0.2_

    JGE A B C

Jumps to the address A if the value of B is greater than or equal to the value of C.

# JLE
_Introduced in V0.2_

    JLE A B C

Jumps to the address A if the value of B is less than or equal to  the value of C.

# MUL
_Introduced in V0.2_

    MUL A B C

Multiplies the value of A and the value of B and stores the result at the address C.

# DIV
_Introduced in V0.2_

    DIV A B C

Divides the value of A by the value of B and stores the result at the address C.