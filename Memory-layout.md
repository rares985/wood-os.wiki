```
      0 -    3FF : Interrupt Vector Table (IVT)  
    400 -    4FF: BIOS Data Area (BDA)  
    500 -   1000: free memory  
   1000 -   2FFF: bootloader1 (boot1)
       <-   7000: stack (real mode)
   7000 -   7BFF: Free memory  
   7C00 -   7DFF: bootsector (boot0)
   7E00 -   F000: free memory  
   F000 -  12FFF: kernel
       <-  90000: stack (protected mode)
100 000 - 500FFF: paging directory + paging table (4KB + 4MB)
```