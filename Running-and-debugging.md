Testing on real hardware can be really difficult, since real hardware is extremely fast given what we are running on it. So a continuous restart, for example, would almost be invisible to us.
Moreover, we cannot examine the content of the registers or of the memory. For these reasons, we are employing an emulator, Bochs, which provides us with a way to place breakpoints into the assembly code and also examine the registers' content.

# Bochs
For installing bochs, issue the following command on Linux-based OSes:
```
sudo apt-get install bochs
sudo apt-get install bochs-x
```

# Configuration file
The configuration file, called `bochsrc.txt`, has the following content:
```
megs: 32
romimage: file=/usr/share/bochs/BIOS-bochs-latest, address=0xfffe0000
vgaromimage: file=/usr/share/bochs/VGABIOS-lgpl-latest
floppya : 1_44 = build/os-image.bin , status = inserted
boot : a
log: bochsout.txt
display_library: x, options="gui_debug"
mouse: enabled=0
clock: sync=realtime
cpu: ips=1000000
magic_break: enabled=1
```
Make sure to replace the path build/os-image.bin with the relative path from the configuration file to your OS image.

# Running
For running, you must provide the configuration file from the previous section to bochs via the `-f` flag:
```
bochs -f bochsrc.txt
```
The way I usually do this is by adding a rule in the Makefile, under the name `run` or `debug`:
```
run:
    bochs -f bochsrc.txt
```
# Setting breakpoints
Bochs uses an almost useless instruction for setting breakpoints. Whenever the instruction `xchg bx, bx` is encountered, a break is issued. The idea behind this is that the instruction in question is seldomly used, as it only swaps the content of the bx register with the contents of the bx register.
