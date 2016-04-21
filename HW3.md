# Homework 3

## Due: Before class on the due date. 

In your submission repository, submit **hw3.c** and a **Makefile** used to build the application **disassember**. For grading, your application will be built and tested on silo. [100 points total]

In this homework, you are to write a program to decode the ARM thumb
data processing register and Add/subtract register instruction formats.
The prompted input (i.e., the user
will be prompted to enter input while your compiled binary is running)
to your program will be a list of hexadecimal strings such as:

```hex
4008
4050
4098
40E0
1888
```

[Your program should accept one set of 4 hex values at a time and
return the proper assembly. See the sample output below.]

Your program is to read such hex and generate legal Thumb-2 assembly:

```asm
.text
.syntax unified
.thumb
   ands r0,r1
   eors r0,r2
   lsls r0,r3
   lsrs r0,r4
   adds r0,r1,r2
```

[Thumb-2 supplement](docs/Thumb2_Sup.pdf) pages 3-3 to 3-6 provide
most of what you need to know. You are to decode only the formats
corresponding to  the second and fifth rows of Figure 3-1.
Hex corresponding to any other instruction should be
printed as

```asm
.hword 0x....
```

You should review the lecture notes on the
[[stored program interpreter (pages 11-12) | lectures/instInterp-1-slides.pdf]]

The following small data set is provided for you to begin your work:

Your binary should first display the 3 lines of “.” information, then
for each set of 4 hex values entered, it should show the following
output. For example, once your program is running, if you enter “4008”
at the prompt, the output should be “ands r0, r1"

```asm
   0:   4008   ands     r0, r1
   2:   4050   eors     r0, r2
   4:   4098   lsls     r0, r3
   6:   40e0   lsrs     r0, r4
   8:	1888   adds     r0, r1, r2
```

You can easily generate more test cases by writing legal Thumb-2
assembly instructions in a file  (e.g.)

```asm
.text
.syntax unified
.thumb
    ands r0,r1
    eors r0,r2
    lsls r0,r3
    lsrs r0,r4
    asrs r0,r5
```


and executing the following commands:

```bash
arm-none-eabi-as test_case_file -o test.o
arm-none-eabi-objcopy test.o -O binary --only-section=.text test.bin
hexdump -x test.bin |sed -e 's/^[^ ]*//' > test.hex
```
The result test.hex contains the hex encoded instructions.

Remember to test your code thoroughly and to generate legal assembly as output!

One good test is to “roundtrip” a test file – generate the assembly,
and use the instructions about the assembly to generate a new hex
output – your inputs and outputs should agree.

## Hints

* Consider structuring your code around a small set of “lookup”
  tables. For example, you might build a table of register names:

```c
char *regnames[] = {"r0", "r1", ... "pc"};
```

Similarly, you can build tables for opcode names and condition names.
```c
char *opname[]   = {"ands", "eors", ... };
```

* Write macros to assist in extracting the various bit fields.
```c
Rm(x) (((x) >> 3) & 0x3)
```

* Reading hex values with scanf is easy

```c
while (scanf("%x", &inst) == 1){ ... }
```

* If your **hw3.c** program is more than 75 lines of C (not counting white space),
 you’re probably on the wrong path.

