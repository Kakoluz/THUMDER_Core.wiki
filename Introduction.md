# DLX (Deluxe)
The DLX processor is a 32-bit RISC architecture designed by John L. Hennessy and David A. Patterson in 1994. This CPU is used as of today to teach students about architecture and assembly language because of simple design compared to modern architectures. It has 32 General purpose registers, 32 Floating point register (paired for 64-bit doubles) 

## History
In the Stanford MIPS architecture one of the methods used to gain performance was to force all instructions to complete in one clock cycle. This forced compilers to insert no-ops in cases where the instruction would definitely take longer than one clock cycle. Thus input and output activities (like memory accesses) specifically forced this behaviour, leading to artificial program bloat. In general MIPS programs were forced to have a lot of wasteful NOP instructions, a behaviour that was an unintended consequence. The DLX architecture does not force single clock cycle execution, and is therefore immune to this problem.

In the DLX design a more modern approach to handling long instructions was used: data-forwarding and instruction reordering. In this case the longer instructions are "stalled" in their functional units, and then re-inserted into the instruction stream when they can complete. Externally this design behaviour makes it appear as if execution had occurred linearly. 

Source: [Wikipedia](https://en.wikipedia.org/wiki/DLX#History)

## Desing
DLX instructions can be broken down into three types, _R-type_, _I-type_ and _J-type_. _R-type_ instructions are operation between registers so the instruction references 3 registers. _I-type_ are immediate operations, the instruction contains on itself one of the operands while the other is stored in the register referenced. The _J-type_ instructions are jumps that contains an absolute memory address.

# **WIP**

