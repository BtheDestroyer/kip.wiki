# Instruction syntax

All instructions follow the assembly-like syntax below:

    INSTRUCTION ARG0 ARG1 ...

# Argument Types

Arguments can be made up of the following types:

* Decimal literal. eg: `10`

* Hex literal. eg: `$10` (decimal 16)

* Binary literal. eg: `:10` (decimal 2)

* Octal literal. eg: `#10` (decimal 8)

* Dereferenced address. eg: `*10` (value at address `10`)

* String literal. eg: `"Hello, world!"`

Data is stored as 1-byte unsigned integers. Addresses are stored as 4-byte unsigned integers in little-endian format. Strings are null-terminated and currently do not support escape characters.

Multiple levels of indirection are permitted but discouraged due to the rapid increase in complexity. For example, `**10` will return the value stored at the address stored at `10`. If `$00000020` is stored across [10,14) and `$64` is stored at `$20`, then `**10` will return `$64`.

When dereferencing different literals, place the asterisk _before_ the literal. eg: `*$20`, **not** `$*20`.

# Labels

_Introduced in V0.3_

Labels are a good way of adding names to the locations of jump instructions. You can define a label like this:

    >my_label

This will store the current line number into the label. You can then retrieve that number later by simply using the label name in place of an argument, such as in a jump instruction.

    >loop_start
    ; other instructions
    JMP loop_start

You can also define labels as constants by following them with the value they should equal:

    >constant 4
    >constant_string "my string"

## Special labels

### start

_Introduced in V0.5_

Programs with a `start` label will begin at the line it designates. Programs without a `start` label will simply begin at line 1.

# Importing

_Introduced in V0.6_

You can import other kip files at specific locations within a kip program. This works similarly to C++'s `include`.

    <file_to_import.kip

This is useful for organizing programs across multiple files or leveraging preexisting libraries. Be careful when importing files that contain labels, as a label's value is determined in its _last_ definition before the program is executed.