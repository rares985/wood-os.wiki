Here is the disas of the `bootloader.bin` file, obtained by using:
`objdump -D -Mintel,i8086 -b binary -m i386 bootloader.bin > bootloader.disas`.

This is very neat because we can see exactly how the bootloader code maps into the 512 bytes we have available for the boot sector.

_Note: In the sections where strings are defined, the disassembler does not know this and treats them as actual instructions. For those sections, I had to_
_do some editing in order to show how the string is actually laid out in memory._

Take for example, `DISK_ERR_MSG`. The following instruction is defined at memory address `e0`:<br>
```
e0:	66 bb f0 7c e8 2e    	mov ebx,0x2ee87cf0	   mov bx, DISK_ERR_MSG		(disk_error)
```

If we look at the definition of the instruction in assembly (how we have written it), it is `mov bx, DISK_ERR_MSG`. NASM however compiled it to `mov ebx, 0x2ee87cf0`, which is the address of `DISK_ERR_MSG`, offseted by `0x7c00`. Therefore, the DISK_ERR_MSG string will be defined at `0x7cf0 - 0x7c00 = f0`.

Taking a look at contents of memory at address `f0`:
```
  f0:   44 69             	inc    WORD PTR [si+0x69]				db "Disk read error", 0
  f2:	73 6b                	jae    0x15f
  f4:	20 72 65             	and    BYTE PTR [bp+si+0x65],dh
  f7:	61                   	popa   
  f8:	64 20 65 72          	and    BYTE PTR fs:[di+0x72],ah
  fc:	72 6f                	jb     0x16d
  fe:	72 21                	jb     0x121
 100:	00 
 101:   bb 26 7d             	add    BYTE PTR [bp+di+0x7d26],bh		mov bx, MSG_LOAD_KERNEL		(load_kernel)
```
Note that if we take the string `Disk read error` and convert each of the characters to its ASCII Code in hexadecimal, we would be getting the following:

```
44 69 73 6b  20  72 65 61 64  20  65 72 72 6f 72  00 
D  i  s  k       r  e  a  d       e  r  r  o  r   0
```
This is stored in our memory from `f0` to `101`, this is exactly our string. The disassembler does not know this, and treats it as instructions, which is why we are seeing the seemingly random instructions in the 3rd column.
 

```

bootloader.bin:     file format binary


Disassembly of section .data:

00000000 <.data>:
   0:	88 16 25 7d          	mov    BYTE PTR ds:0x7d25,dl		        mov [BOOT_DRIVE], dl
   4:	bd 00 90             	mov    bp,0x9000			 	mov bp, 0x9000
   7:	89 ec                	mov    sp,bp				 	mov sp, bp
   9:	bb 41 7d             	mov    bx,0x7d41			 	mov bx, MSG_REAL_MODE
   c:	e8 08 00             	call   0x17 					call print
   f:	e8 ef 00             	call   0x101					call load_kernel
  12:	e8 83 00             	call   0x98					call switch_pm
  15:	eb fe                	jmp    0x15 					jmp $

  
										%include "print.asm"
  17:	60                   	pusha  						pusha				(print)
  18:	b4 0e                	mov    ah,0xe					mov ah, 0x0e
  1a:	8a 07                	mov    al,BYTE PTR [bx]				mov al, [bx]			 (print_char)
  1c:	3c 00                	cmp    al,0x0					cmp al, 0
  1e:	74 07                	je     0x27					je done
  20:	cd 10                	int    0x10					int 0x10
  22:	83 c3 01             	add    bx,0x1					add bx, 1
  25:	eb f3                	jmp    0x1a					jmp print_char
  27:	61                   	popa   						popa				(done)
  28:	c3                   	ret    						ret

  
										%include "print_hex.asm"
  29:	60                   	pusha  						pusha				(print_hex)
  2a:	b4 0e                	mov    ah,0xe					mov ah, 0xE
  2c:	b9 00 00             	mov    cx,0x0					mov cx, 0
  2f:	83 f9 04             	cmp    cx,0x4					cmp cx, 4			(convert_char)
  32:	74 1c                	je     0x50					je end
  34:	89 d0                	mov    ax,dx					mov ax, dx
  36:	83 e0 0f             	and    ax,0xf					and ax, 0x000f
  39:	04 30                	add    al,0x30					add al, 0x30
  3b:	3c 39                	cmp    al,0x39					add al, 0x39
  3d:	7e 02                	jle    0x41					jle copy_char
  3f:	04 07                	add    al,0x7					add al, 7
  41:	bb 5d 7c             	mov    bx,0x7c5d				mov bx, HEX_STRING+5	        (copy_char)
  44:	29 cb                	sub    bx,cx					sub bx, cx
  46:	88 07                	mov    BYTE PTR [bx],al				mov [bx], al
  48:	c1 ca 04             	ror    dx,0x4					ror dx, 4
  4b:	83 c1 01             	add    cx,0x1					add cx, 1
  4e:	eb df                	jmp    0x2f					jmp convert_chart
  50:	bb 58 7c             	mov    bx,0x7c58				mov bx, HEX_STRING		(end)
  53:	e8 c1 ff             	call   0x17					call print
  56:	61                   	popa   						popa
  57:	c3                   	ret    						ret
  58:	30 78 30             	xor    BYTE PTR [bx+si+0x30],bh			db 0x0000			(HEX_STRING)
  5b:	30 30                	xor    BYTE PTR [bx+si],dh
  5d:	30 00                	xor    BYTE PTR [bx+si],al
  
  
										%include "print_no_bios.asm"
  5f:	60                   	pusha  						pusha					(print_no_bios)
  60:	ba 00 80             	mov    dx,0x8000				edx, 0xB8000
  63:	0b 00                	or     ax,WORD PTR [bx+si]			mov al, [ebx]
  65:	8a 03                	mov    al,BYTE PTR [bp+di]			                                         (print_no_bios_loop)
  67:	b4 0f                	mov    ah,0xf					mov ah, 0x0F
  69:	3c 00                	cmp    al,0x0					cmp al, 0
  6b:	74 0b                	je     0x78					je print_no_bios_done
  6d:	66 89 02             	mov    DWORD PTR [bp+si],eax			mov [edx], ax
  70:	83 c3 01             	add    bx,0x1					add ebx, 1
  73:	83 c2 02             	add    dx,0x2					add edx, 2
  76:	eb ed                	jmp    0x65					jmp print_no_bios_loop
  78:	61                   	popa   						popa					(print_no_bios_done)
  79:	c3                   	ret    						ret  
  
										%include "gdt.asm"
  7a:   00 00 00 00								dq 0x00					(gdt_start) (gdt_null)
  7e:   00 00 00 00
  82:	ff ff                   (bad)  						dw 0xffff				(gdt_code)
  84:   00 00                	inc    WORD PTR [bx+si]				dw 0x00
  86:	00                   	add    BYTE PTR [bx+si],al			db 0x00
  87:	9a									db 10011010b
  88:   cf									db 11001111b
  89:   00
  8a:   ff ff       	        call   0xffff:0xcf				dw 0xFFFF				(gdt_data)
  8c:	00 00                	add    BYTE PTR [bx+si],al			dw 0x0
  8e:	00 									db 0x0
  8f:   92									db 10010010b
  90:   cf									db 11001111b
  91:   00          	        add    BYTE PTR [bp+si+0xcf],dl			db 0x0
  92:	17                   	pop    ss														(gdt_descriptor)(gdt end)
  93:	00 7a 7c             	add    BYTE PTR [bp+si+0x7c],bh			CODE_SEQ = (...)
  96:	00 00                	add    BYTE PTR [bx+si],al			DATA_SEG = (...)

  
  
										%include "switch_pm.asm"
  98:	fa                   	cli						cli							(switch_pm)
  99:	0f 01 16 92 7c       	lgdtw  ds:0x7c92				lgdt [gdt_descriptor]
  9e:	0f 20 c0             	mov    eax,cr0					mov eax, cr0
  a1:	66 83 c8 01          	or     eax,0x1					or eax, 0x1
  a5:	0f 22 c0             	mov    cr0,eax					mov cr0, eax
  a8:	ea ad 7c 08 00       	jmp    0x8:0x7cad				jmp CODE_SEG:initalise_pm
  ad:	66 b8 10 00 8e d8    	mov    eax,0xd88e0010				mov ax, DATA_SEG			(initialise_pm)
  b3:	8e d0                	mov    ss,ax					mov ss, ax
  b5:	8e c0                	mov    es,ax					mov ss, ax
  b7:	8e e0                	mov    fs,ax					mov es, ax
  b9:	8e e8                	mov    gs,ax					mov fs, ax
  bb:	bd 00 00             	mov    bp,0x0					mov ebp, 0x90000
  be:	09 00                	or     WORD PTR [bx+si],ax				
  c0:	89 ec                	mov    sp,bp					mov esp, ebp
  c2:	e8 4d 00             	call   0x112					call BEGIN_PM
  c5:	00 00                	add    BYTE PTR [bx+si],al
																		
										%include "disk.asm"
  c7:	60                   	pusha  						pusha 						(disk_load)
  c8:	66 52                	push   edx					push dx
  ca:	b4 02                	mov    ah,0x2					mov ah, 0x02
  cc:	88 f0                	mov    al,dh					mov al, dh
  ce:	b5 00                	mov    ch,0x0					mov ch, 0x00
  d0:	b6 00                	mov    dh,0x0					mov dh, 0x00
  d2:	b1 02                	mov    cl,0x2					mov cl, 0x02
  d4:	cd 13                	int    0x13					int 0x13
  d6:	72 08                	jb     0xe0					jc disk_error
  d8:	66 5a                	pop    edx					pop dx
  da:	38 c6                	cmp    dh,al					cmp dh, al
  dc:	75 02                	jne    0xe0					jc disk_error
  de:	61                   	popa   						popa
  df:	c3                   	ret    						ret
  e0:	66 bb f0 7c e8 2e    	mov    ebx,0x2ee87cf0				mov bx, DISK_ERR_MSG		(disk_error)
  e6:	ff                   	(bad)  
  e7:	ff                   	(bad)  
  e8:	ff 88 e6 e8          	dec    WORD PTR [bx+si-0x171a]
  ec:	39 ff                	cmp    di,di
  ee:	ff                   	(bad)  
  ef:	ff
  f0:   44 69             	inc    WORD PTR [si+0x69]			db "Disk read error", 0
  f2:	73 6b                	jae    0x15f
  f4:	20 72 65             	and    BYTE PTR [bp+si+0x65],dh
  f7:	61                   	popa   
  f8:	64 20 65 72          	and    BYTE PTR fs:[di+0x72],ah
  fc:	72 6f                	jb     0x16d
  fe:	72 21                	jb     0x121
 100:	00 
 101:   bb 26 7d             	add    BYTE PTR [bp+di+0x7d26],bh		mov bx, MSG_LOAD_KERNEL		(load_kernel)
 104:	e8 10 ff             	call   0x17					call print
 107:	bb 00 10             	mov    bx,0x1000				mov bx, KERNEL_OFFSET
 10a:	b6 10                	mov    dh,0x10					mov dh, 16
 10c:	8a 16 25 7d          	mov    dl,BYTE PTR ds:0x7d25			mov dl, [BOOT_DRIVE]
 110:	e8 b4 ff             	call   0xc7					call disk_load
 113:	c3                   	ret   						ret
 114:	bb 5d 7d             	mov    bx,0x7d5d				mov ebx, MSG_PROT_MODE		(BEGIN_PM)
 117:	00 00                	add    BYTE PTR [bx+si],al
 119:	e8 41 ff             	call   0x5d					call print_no_bios
 11c:	ff                   	(bad)  
 11d:	ff                   	(bad)  
 11e:	e8 dd 92             	call   0x93fe					call KERNEL_OFFSET
 121:	ff                   	(bad)  
 122:	ff                   	(bad)  
 123:	eb fe                	jmp    0x123					jmp $
 125:	00
 126:   4c 6f             	    add    BYTE PTR [si+0x6f],cl		MSG_LOAD_KERNEL db "Loading kernel into memory", 0
 128:	61                   	popa							
 129:	64 69 6e 67 20 6b    	imul   bp,WORD PTR fs:[bp+0x67],0x6b20	
 12f:	65 72 6e             	gs jb  0x1a0
 132:	65 6c                	gs ins BYTE PTR es:[di],dx
 134:	20 69 6e             	and    BYTE PTR [bx+di+0x6e],ch
 137:	74 6f                	je     0x1a8
 139:	20 6d 65             	and    BYTE PTR [di+0x65],ch
 13c:	6d                   	ins    WORD PTR es:[di],dx
 13d:	6f                   	outs   dx,WORD PTR ds:[si]
 13e:	72 79                	jb     0x1b9
 140:	00
 141:   53 74             	    add    BYTE PTR [bp+di+0x74],dl		MSG_REAL_MODE "Started in 16-bit Real Mode", 0
 143:	61                   	popa   
 144:	72 74                	jb     0x1ba
 146:	65 64 20 69 6e       	gs and BYTE PTR fs:[bx+di+0x6e],ch
 14b:	20 31                	and    BYTE PTR [bx+di],dh
 14d:	36 2d 62 69          	ss sub ax,0x6962
 151:	74 20                	je     0x173
 153:	52                   	push   dx
 154:	65 61                	gs popa 
 156:	6c                   	ins    BYTE PTR es:[di],dx
 157:	20 4d 6f             	and    BYTE PTR [di+0x6f],cl
 15a:	64 65 
 15c:   00 
 15d:   4c 61       	        fs add BYTE PTR gs:[si+0x61],cl			MSG_PROT_MODE db "Landed in 32-bit Protected Mode", 0
 15f:	6e                   	outs   dx,BYTE PTR ds:[si]
 160:	64 65 64 20 69 6e    	fs gs and BYTE PTR fs:[bx+di+0x6e],ch
 166:	20 33                	and    BYTE PTR [bp+di],dh
 168:	32 2d                	xor    ch,BYTE PTR [di]
 16a:	62 69 74             	bound  bp,DWORD PTR [bx+di+0x74]
 16d:	20 50 72             	and    BYTE PTR [bx+si+0x72],dl
 170:	6f                   	outs   dx,WORD PTR ds:[si]
 171:	74 65                	je     0x1d8
 173:	63 74 65             	arpl   WORD PTR [si+0x65],si
 176:	64 20 4d 6f          	and    BYTE PTR fs:[di+0x6f],cl
 17a:	64 65 
 17c:   00 
 17d:   00                	    fs add BYTE PTR gs:[bx+si],al		times 510 - ($ - $$) db 0
	...
 1fe:	55                   	push   bp					dw 0xAA55
 1ff:	aa                   	stos   BYTE PTR es:[di],al				
```