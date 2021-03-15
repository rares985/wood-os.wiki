The first instruction executed by a PC (IBM Compatible) is the one located at reset vector (address FFF0h on 16-bit processors, FFFFFFF0h on 32-bit and 64-bit processors). The instruction usually consists of a jump to a memory location in ROM where the firmware is written (read that as UEFI or BIOS). This effectively transfers control to the BIOS.

# BIOS
The BIOS performs a POST (Power On Self Test), then finds the first bootable device (which has the last 2 bytes of the first sector set to the values AA, respectively 55). This sector (512B) is located on the disk and is loaded by the BIOS into RAM at the address 0x7c00. This size restriction means that the bootloader code must occupy at most 510 bytes, with the last two being the "magic number" which makes BIOS detect it.

# Bootloader
The purpose of the bootloader is to set up the early execution environment, and transfer execution control to the kernel of the operating system. This can be done in either one or more stages (usually one or two). In case a bootloader is implemented in multiple stages, the first stage is responsible for loading the second one (from disk, into RAM) and must occupy 512B, including the magic number at the end.

# Kernel


# Resources
You can read more about the Boot sequence [here](https://wiki.osdev.org/Boot_sequence) and [here](https://en.wikipedia.org/wiki/Booting#Boot_sequence).
