The first instruction executed by a PC (IBM Compatible) is the one located at reset vector (address FFF0h on 16-bit processors, FFFFFFF0h on 32-bit and 64-bit processors). The instruction usually consists of a jump to a memory location in ROM where the firmware is written (read that as UEFI or BIOS). This effectively transfers control to the BIOS.

# BIOS
The BIOS performs a POST (Power On Self Test)

# Bootloader

# Kernel


# Resources
You can read more about the Boot sequence [here](https://wiki.osdev.org/Boot_sequence) and [here](https://en.wikipedia.org/wiki/Booting#Boot_sequence).
