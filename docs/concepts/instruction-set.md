# Instruction set

The eBPF instruction set defines the operations that BPF programs can execute in the kernel. It is a register-based instruction set with support for arithmetic, memory access, conditional branching, and function calls.

## Registers

eBPF has ten general-purpose registers (R0-R9) and one read-only frame pointer register (R10). All registers are 64 bits wide.

The calling convention defines their usage:

* R0: Holds the return value of a function and the exit value of a BPF program.
* R1-R5: Used to pass arguments to functions.
* R6-R9: Callee-saved registers.
* R10: Read-only frame pointer used to access the BPF stack.

## Instruction encoding

A basic eBPF instruction occupies 64 bits (8 bytes). It contains the following fields:

* Opcode: Specifies the operation to perform.
* Destination register: Specifies the destination register.
* Source register: Specifies the source register.
* Offset: Specifies an offset used by certain instructions.
* Immediate: Contains a constant value used by the instruction.

Some instructions use a wide encoding that occupies 128 bits (16 bytes), allowing a 64-bit immediate value.

## Instruction classes

Instructions are grouped into classes according to their operations:

* `BPF_LD`: Load operations.
* `BPF_LDX`: Load data into a register.
* `BPF_ST`: Store immediate values to memory.
* `BPF_STX`: Store register values to memory.
* `BPF_ALU`: 32-bit arithmetic and logical operations.
* `BPF_ALU64`: 64-bit arithmetic and logical operations.
* `BPF_JMP`: 64-bit jump and control-flow operations.
* `BPF_JMP32`: 32-bit jump and control-flow operations.

For a complete description of instruction encoding, operations, and instruction classes, see the [Linux kernel eBPF instruction set documentation].

[Linux kernel eBPF instruction set documentation]: https://origin.kernel.org/doc/html/next/bpf/standardization/instruction-set.html
