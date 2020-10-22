# What does a bootloader do
The general purpose of a bootloader is to set up the environment (registers, stack, memory) and transfer execution control to the kernel.

# Implementation
A bootloader can be implemented in many ways, for example it can have anywhere from 1 to 3 (seldomly, more) stages. Each of these stages is responsible of two things:
set up part of the environment and transfer execution control to the next stage or the kernel.

The bootloader for wood-os is implemented in two stages at the moment (boot0 and boot1).

# Stages
## boot0
The first stage, which we will call boot0 from now on, is responsible for the following:
* Set up the stack
* Load next stage (boot1) from the disk and map it into memory so it can be executed
* Transfer execution to the next stage of the bootloader

The first stage of the bootloader is what is loaded into RAM by the BIOS. This is where control is transferred to us. For the BIOS to recognize it, it must fit into the Master Boot Record (MBR), which represents the first sector (512B) of a drive. Out of these 512, some are reserved by the BIOS, and only around 440 bytes are available for code. So that does not leave us with space to maneuver. This is why we employ the second stage.
Another condition for the BIOS to recognize our program as a "boot sector" is that it should end with the bytes `55aa`.
When BIOS loads us from disk, it maps the bootsector into memory at address `0x7C00`.
We need to decide where in memory to load the boot1, in order not to overlap with reserved memory. If we take a look at the x86 memory map, we see there is a gap in which we can place both boot1 and our stack base. This gap occurs from the address `500` to the adress `9FBFF`. Since we are in 16-bit Real Mode, we can only address 1MiB of memory. This is because the 8086 uses a 20-bit address bus, so the biggest addressable byte of memory would be the one at `FFFFF`. We have taken the decision to map the boot1 into memory at `0x1000` and provide it with 8KiB of size, so that there is enough space for other things which we will discuss later. This means that boot1 will fit in the memory range `0x1000-0x1FFF`. The stack top will be placed at memory `0x7000`, and due to how it is implemented, will be growing downwards. The location was chosen such that it does not overlap with our code.

## boot1
The second stage will be responsible for the following:
* Set up the stack pointers
* Load the kernel into memory
* Set up and load the GDT
* Switch to 32-bit Protected Mode
* Pass control to the kernel

The kernel will be mapped at `0xF000`, with the protected mode stack starting at `0x90000`.