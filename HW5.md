# Homework 5 - Writing Assembly Language

## Overview 

In the last homework, you created data processing instructions to gain
understand about the behavior of these instructions. In this homework,
you will be using this understanding along with information from class
about the control flow instructions to write 3 functions in ARM Cortex
M0 assembly language. The functions are as follows:

* Absolute Value
* Greatest Common Denominator
* Fibonacci Sequence Generation

## Writing the functions

In the class repository, you will find a HW5 folder that includes code
that you will be using for this homework. Your focus will be editing the 3
assembly language files noted below to implement the functionality of
the function in the corresponding C file. 

* abs
  * abs_c.c 
  * abs.s
* gcd
  * gcd_c.c
  * gcd.s
* fib
  * fib_c.c
  * fib.s

As with HW4, test functions have been provided. These functions
compare the output of the C and assembly versions of the functions and
note differences.

Here is what you will find in abs_c.c
```c
int abs_c(int num) {
  if (num>=0) return num;
  else return -num;
}
```
In abs.s, a skeleton function has been provided. You need to provide the data processing and control instructions to implement the provided C functionality. 

```asm
	.text
	.syntax unified
	.thumb
	.global	abs	
	.type abs, %function
abs:
	push {r4-r7}
/*
	Your implementation goes here. 
*/
	pop {r4-r7}	
	bx	lr
```	

In this code, note that the arguments are passed in order starting
with R0. Additionally, the function leaves it's return value in R0 prior to popping the saved registers and exiting using the "bx lr" instruction. 

Registers R4-R7 are preserved on the stack to allow you to use them
for your solution. R0-R3 are considered scratch registers and can be
used without preserving them. So you have registers R0-R7
available. However, it is highly likely that your solution will not
use all of the registers.

## Testing your code

You are writing ARM Cortex M0 instructions. To run your program you
will be using QEMU. A "test" argument has been provided in the
Makefile that will execute your program. Here is the output that you
should expect when your program runs:

```bash
[bhimebau@batman:HW5] $ make test
qemu-system-arm  -machine versatilepb -cpu cortex-m3 -nographic \
                   -monitor null -serial null \
                   -semihosting -kernel HW5.elf
pulseaudio: set_sink_input_volume() failed
pulseaudio: Reason: Invalid argument
pulseaudio: set_sink_input_mute() failed
pulseaudio: Reason: Invalid argument
Fib Tests Passed
GCD Tests Passed
ABS Tests Passed
[bhimebau@batman:HW5] $ 
```
The error messages (if any) related to **pulseaudio** should be ignored.

## Debugging the code

In the event that your code is not perfect on the first try, you might
have to debug it. Along with the capability to run the code, the
Makefile provides the capability to start QEMU in gdb mode by typing
**make gdb**.

```bash
[bhimebau@batman:HW5] $ make gdb
qemu-system-arm -machine versatilepb -cpu cortex-m3 -nographic -monitor null \
                 -serial null -semihosting -kernel \
                 HW5.elf -gdb tcp::51234 -S 
```

This exposes a gdb port that a gdb session can use to connect to the
QEMU machine. You can connect using the gdb command line/TUI
mode. However, another approach is to start gdb from within emacs.

To make using gdb from emacs easier, add the following line to your **.emacs** file in your home directory.

```emacs
(setq gud-gdb-command-name "arm-none-eabi-gdb --i=mi ")
```

After making this change, restart emacs in your HW5 folder on one of the source files. Do the following:

* Type **ESC** then **x**. These keystrokes are separate. You will get a command prompt at the bottom of the editor that looks like **M-x**
* Type **gdb**. You will get a response that looks like the following. **Run gdb (like this): arm-none-eabi-gdb --i=mi  HW5.elf**. Accept this by hitting **enter**.
* You should now have a gdb session that looks like the following:

```gdb
Current directory is /nfs/nfs3/home/bhimebau/forge/SOIC-Computer-Structures/Fall-2015-Development.wiki/HW5/
GNU gdb (GNU Tools for ARM Embedded Processors) 7.6.0.20140529-cvs
Copyright (C) 2013 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
and "show warranty" for details.
This GDB was configured as "--host=i686-linux-gnu --target=arm-none-eabi".
For bug reporting instructions, please see:
<http://www.gnu.org/software/gdb/bugs/>...
Reading symbols from /nfs/nfs3/home/bhimebau/forge/SOIC-Computer-Structures/Fall-2015-Development.wiki/HW5/HW5.elf...done.
(gdb)
```

* At the gdb prompt, connect to the remote QEMU session using the **target extended-remote :51234** command. 

```gdb
(gdb) target extended-remote :51234
Remote debugging using :51234
0x000080a8 in _start ()
(gdb) 
```
* Type **load** to load the elf file.

```gdb
(gdb) load
+download,{section=".init",section-size="12",total-size="50387"}
+download,{section=".init",section-sent="12",section-size="12",total-sent="12",total-size="50387"}
+download,{section=".text",section-size="36640",total-size="50387"}
Loading section .init, size 0xc lma 0x8000
Loading section .text, size 0x8f20 lma 0x8010
+download,{section=".fini",section-size="12",total-size="50387"}
+download,{section=".rodata",section-size="1592",total-size="50387"}
+download,{section=".ARM.exidx",section-size="8",total-size="50387"}
+download,{section=".eh_frame",section-size="4",total-size="50387"}
+download,{section=".init_array",section-size="8",total-size="50387"}
+download,{section=".fini_array",section-size="4",total-size="50387"}
+download,{section=".jcr",section-size="4",total-size="50387"}
+download,{section=".data",section-size="2516",total-size="50387"}
Loading section .fini, size 0xc lma 0x10f30
Loading section .rodata, size 0x638 lma 0x10f40
Loading section .ARM.exidx, size 0x8 lma 0x11578
Loading section .eh_frame, size 0x4 lma 0x11580
Loading section .init_array, size 0x8 lma 0x19584
Loading section .fini_array, size 0x4 lma 0x1958c
Loading section .jcr, size 0x4 lma 0x19590
Loading section .data, size 0x9d4 lma 0x19598
Start address 0x80a8, load size 40800
Transfer rate: 7968 KB/sec, 1406 bytes/write.
```
* Create a breakpoint at main and run to this breakpoint

```gdb
(gdb) b main
Breakpoint 1 at 0x8b00: file main.c, line 44.
(gdb) c
Continuing.
(gdb)
```

This should bring you to the **fib_test()** function in main. When
debugging in emacs a very helpful mode to utilize is called
**many-windows-mode**. To enter this mode, do the following.

* Type **ESC** then **x**.
* type **gdb-many-windows**. This will cause emacs to open tiles for
  the debugger, local variables/registers, call stack, and
  breakpoints. These windows will get updated each time that the
  debugger stops. The window that is most useful for this homework, is
  the the local variables/registers window. Click on **Registers** in
  the title bar for the window, this will display the registers. As
  you step your program, you will be able to examine the registers
  after each step.

## Scoring

You should create a HW5 directory in your submission respository. 

* Completed Assembly Source Files
   * abs.s **(20 points)** 
   * gcd.s **(40 points)** 
   * fib.s **(40 points)** 

**Total: 100 pts**

## References
* [Thumb-2 Instruction Set Quick Reference Card](http://infocenter.arm.com/help/topic/com.arm.doc.qrc0006e/QRC0006_UAL16.pdf)
* [Thumb-2 Supplement Reference Manual](http://read.pudn.com/downloads159/doc/709030/Thumb-2SupplementReferenceManual.pdf)
* [PSR Condition Codes](http://community.arm.com/groups/processors/blog/2010/07/16/condition-codes-1-condition-flags-and-codes)









