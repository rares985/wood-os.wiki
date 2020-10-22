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
When BIOS loads us

## boot1
The second stage is responsible for more things than the first, since it is not constrained to fit into only 512 bytes. There are still some size constraints, since we are still in 16-bit Real Mode, and we can adrress only 1MiB of memory, some of which is already filled by the BIOS settings and other things (VGA buffers) but even a few KiB is better than just 512B.