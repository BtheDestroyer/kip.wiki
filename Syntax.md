# Instruction syntax

All instructions follow the assembly-like syntax below:

    INSTRUCTION ARG0 ARG1 ...

# Argument Types

Arguments can be made up of the following types:

* Decimal literal. eg: `10`

* Hex literal. eg: `$10` (decimal 16)

* Binary literal. eg: `:10` (decimal 2)

* Octal literal. eg: `#10` (decimal 8)

* Dereferenced address. eg: `*10` (value at address `10

Data is stored as 1-byte unsigned integers. Addresses are stored as 4-byte unsigned integers in little-endian format.

Multiple levels of indirection are permitted but discouraged due to the rapid increase in complexity. For example, `**10` will return the value stored at the address stored at `10`. If `$0020` is stored across [10,14) and `$64` is stored at `$20`, then `**10` will return `$64`.

When dereferencing different literals, place the asterisk _before_ the literal. eg: `*$20`, **not** `$*20`.