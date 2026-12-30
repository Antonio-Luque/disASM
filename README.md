# disASM
![Screenshot](disASM.png)
 
A Z80 disassembler for the ZX Spectrum, written in Z80 assembly. Based on the Disassembler support from Small Computer Monitor ([SCM](https://smallcomputercentral.com/small-computer-monitor/small-computer-monitor-v1-0/)) by Stephen C Cousins.
 
### Features:
- Relocatable: can be loaded at any address above RAMTOP.
- Uses an internal stack.
- Needs less than 2 Kbytes of RAM (2046 bytes).
- Recognizes all documented Z80 instructions and the undocumented ones:
  - Instructions using the IXH, IXL, IYH and IYL registers (e.g. `LD IXH,IXL`).
  - `SLL`.
  - `DD CB` / `FD CB` instructions that also copy the result to a register (e.g. `RLC (IX+$05),B`).
  - `IN (C)` and `OUT (C),0`.
  - Duplicates of `NEG`, `RETN` and `IM` with the `ED` prefix.
- Shows the destination address of `JR` and `DJNZ` instructions.
- Data mode: shows memory as `DEFB` bytes (e.g. `DEFB $3E,$12,$C9`) instead of instructions.
 
### Usage:
1. CLEAR \<address\>-1 (recommended, default: CLEAR 57599)
2. LOAD ""CODE \<address\> (default: 57600)
3. RANDOMIZE USR \<address\>
4. Input the "from" address to start disassembly and the "to" address to end disassembly, in hexadecimal (up to 4 digits; press ENTER if you type fewer, e.g. 38 ENTER for $0038). DELETE removes the last digit typed and BREAK cancels the input.
5. Optionally, press ENTER with no digits to switch between code mode (cursor C) and data mode (cursor D). The mode is kept between runs.
 
Disassembly stops after the last instruction that starts at or before the "to" address (in data mode, exactly at the "to" address), or when the end of memory ($FFFF) is reached. When the screen is full, the ROM asks "scroll?": press any key to continue, or N, SPACE or BREAK to stop.
 
Once loaded, disASM can be run again with RANDOMIZE USR \<address\>.
 
### Building:
The project was developed with SpectNetIDE. The source code also assembles unchanged with the Klive Z80 Assembler. The main file is `Z80CodeFiles/disASM.z80asm`.
 
### Credits and license:
- Disassembler support: Small Computer Monitor (SCM) by Stephen C Cousins.
- Reallocation and address input routines: adapted from MONS v4.1, HiSoft Devpac, (C) 1983 HiSoft.
- ZX Spectrum 48K ROM, (C) 1982 Sinclair Research Ltd, now owned by Amstrad. It is included unmodified for use with the emulator of the development environment. Amstrad have kindly given their permission for the redistribution of their copyrighted material but retain that copyright.
- ZX Spectrum adaptation: Antonio Luque.
 
disASM is free software for non-commercial use. See [LICENSE](LICENSE) for details.
 
