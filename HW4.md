# Homework 4 - Instruction Emulation

## Overview 

In the last homework you created a disassembler to explore the
encoding of machine instructions. In this homework, your are going to
be exploring the functionality of data processing and control flow
instructions. 

## Getting Started

The code that you will need for this homework assignment is posted to the same repository that contains the lab material. You should be able to pull from this repository to get this code. Here is a link for reference: 

[HW4 Code](https://github.iu.edu/SOIC-Computer-Structures/Spring-2016/tree/master/HW4)

## Data Processing Instruction Emulation

In this section, you will be creating C functions that emulate the
behavior of a selection of data processing instructions. You will be
implementing instructions that have the form: **INSTR RN, RD**. Your
functions will need to perform the requested operation and then set
the status register flags as appropriate for the result.

An example of an instruction would be the following implementation of
the ANDS instruction.

```c
void ands(int rn, int rm) {
  // Include your code to emulate the "and" instruction:
  // subs rn, rm
  // rn = index where operand1 is located in reg[], also destination for result
  // rm = index where operand2 is located in reg[]

  reg[rn] &= reg[rm];

  // Negative Flag 
  if (reg[rn]&0x80000000) SET_N;
  else CLEAR_N;
 
  // Zero Flag 
  if (!reg[rn]) SET_Z;
  else CLEAR_Z;
}
```

Notice that the registers are modeled by an array of integers:
**reg[]**. Additionally the program status register is modeled by an
int: **psr**. Your function will be passed the location of the
operands in the reg array though two variables named: **rn and
rm**. Your function should perform the requested operation on the
registers, write the result to the correct register, and then set the
appropriate status flags in the psr.

To evaluate the correctness of your program, a test function has been
provided called **test_instructions(int)**. This function can run tests
on a single instruction or on all of the instructions: **ADCS, ADDS,
ANDS, BICS, LSLS, ASRS, ALL**. Running on a single instruction is
useful as you are developing this instruction, after all of the
instructions are developed, you should use the **ALL** option to verify
that you are done.

To test your simulated instruction, an array of structures has been
created that includes test data in the following format:

```c
typedef struct testvector {
  int32_t instruction;          // Specific instruction type
  int32_t rn;                   // Register where operand 1 should be stored
  int32_t rn_value;             // Value of operand 1   
  int32_t rm;                   // Register where operand 2 should be stored
  int32_t rm_value;             // Value of operand 2  
  int32_t expected_result;      // Expected resultant value of the operation
  int32_t previous_psr;         // Value of the PSR prior to instruction to test.  
  int32_t expected_psr;         // NZCV in upper nibble 
} testvector_t;
```

The data is included in the file "vector.h".

```c
testvector_t vectors[] = \
  {{ADCS, 0x1, 0x00000001, 0x0, 0x00000002, 0x00000003, 0x00000000, 0x00000000},
   {ADCS, 0x2, 0x00000001, 0x0, 0x00000002, 0x00000003, 0x00000000, 0x00000000},
   {ADCS, 0x3, 0x00000001, 0x0, 0x00000002, 0x00000003, 0x00000000, 0x00000000},
   ...
```

The selected test or tests will be run when the program is started.

```bash
$ ./instrtest
```

When a test fails, your will get an output such as the following:

```bash
----------------------------------------------------
ERROR: Result Value Error:
Test Vector Number 146
Rn is R0 with value = 0x00000001
Rm is R1 with value = 0x00000002
Expected operation is ADCS
Expected Rn Value (result) = 0x00000004, Current Rn Value = 0x00000003
Expected Rm Value = 0x00000002, Current Rm Value = 0x00000002
PSR Before Instruction = 0x20000000
Expected PSR After Instruction = 0x00000000, Actual PSR After Instruction = 0x00000000
```

The **ERROR** line describes the nature of the issue with the
simulated instruction and the remaining data describes the expected
state of the reg[] and psr after your simulated instruction along with
the actual/current value.

In the error report above, the issue is that the expected register
value rn does not match the current value rn after the instruction has
completed.

When you the requested set of tests is successful, your will see the following message:

```bash
All Tests Passed!
```

## Long Long Addition

**For this portion of the assignment you will need a fully tested ADCS
  and ADDS instructions.** Up to this point you have been calling
  test_instructions() in main to run your instructions and confirm
  that they have the correct behavior.

For this portion of the assignment, you will be calling your adcs()
and adds() instructions directly to implement the addition of two long
long integers passed on the command line.

You will need to do the following in this portion of the assignment:
  * Modify main() to accept two **unsigned long long** integers on the command line. The numbers will be represented as hexidecimal. 
  * Convert these numbers from ASCII and store them in 4 "registers" in the reg[] array. Recall that the long long type is 64 bits long and the registers are 32 bits.
  * Using your adds and adcs instruction functions, perform the add of these two numbers.

The following is an example of how your program should be called and
the expected output. Test your program with a wide variety of input to
confirm proper functionality.

```bash
$ ./instrtest 0x0000000000000001  0x00000000FFFFFFFF
0x0000000100000000 
```

## Assignment/Scoring:

* Create functions in main.c that emulate the following instructions and successfully pass the tests for this instruction: 
  * ADCS (15 pts) 
  * ADDS (15 pts) 
  * BICS (15 pts) 
  * LSLS (15 pts) 
  * ASRS (15 pts) 

* Long Long Addition (25)

**Total: 100 pts**

## References
* [Thumb-2 Instruction Set Quick Reference Card](http://infocenter.arm.com/help/topic/com.arm.doc.qrc0006e/QRC0006_UAL16.pdf)
* [Thumb-2 Supplement Reference Manual](http://read.pudn.com/downloads159/doc/709030/Thumb-2SupplementReferenceManual.pdf)
* [PSR Condition Codes](http://community.arm.com/groups/processors/blog/2010/07/16/condition-codes-1-condition-flags-and-codes)









