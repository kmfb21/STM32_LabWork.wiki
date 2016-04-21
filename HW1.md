# HW1

## Background

This lab will provide you an opportunity to work with the ARM binutils. You will be asked to build the code, run it, and then analyze various properties of the code. You should review the lecture slides for the various Binutils.  There is ample documentation for these tools on the web.


## Code

You will be provided with the contents of two files that you will use
to create an ARM executable. Utilize the files exactly as they are
provided. The intent of this homework is to work with the binutils
rather than create unique code.

You will be creating an output file called HW1.elf. This file requires
test.c and t1.s. The ARM executable that you will be creating will be
run using a simulator called qemu.

### test.c

```c
#include <stdio.h>

extern int inc(int);

#define RED_COUNT 5
#define YELLOW_COUNT 2
#define GREEN_COUNT 5

enum light_states {RED, YELLOW, GREEN};
static int state = RED;

void stop_light () {
  static int state_counter = 0;

  switch (state) {
  case RED:
  printf("RED\n");
  if (++state_counter >= RED_COUNT) {
    state_counter = 0;
    state = GREEN;
  }
  break;

  case GREEN:
  printf("GREEN\n");
  if (++state_counter >= GREEN_COUNT) {
    state_counter = 0;
    state = YELLOW;
  }
  break;

  case YELLOW:
  printf("YELLOW\n");
  if (++state_counter >= YELLOW_COUNT) {
    state_counter = 0;
    state = RED;
  }
  break;

  default:
    state = RED;
    state_counter = 0;
    break;
  }
}

main(){
  int i;
  
  while (i < 36) {
    stop_light();
    i = inc(i);
  }
}
```

### t1.s

```asm
	.text
	.syntax unified
	.thumb
	.global	inc	
	.type	inc, %function
inc:
	adds	r0,r0,#1
	bx	lr
```

## Problems:

### Build Code Using Makefile (20 pts)

To complete this portion of the homework, your path will need to be set such that the arm-none-eabi tools can be located. Please refer to [Lab 4, Section 2.5](https://github.iu.edu/SOIC-Computer-Structures/Spring-2016/wiki/Lab4#25-path) for instructions on how to setup your path. 

Create a Makefile to build HW1.elf. Provide Makefile.  You will need
to use the following options for the listed tools.

**arm-none-eabi-gcc options:**
```
-g -O1 -mcpu=cortex-m0 -mthumb
```

The "-c" option passed to gcc indicates that an object file should be
created but not linked at this point. Additionally, "-o" allows the
object file that will be created to have a specific name. The "-o"
option also works for the assembler and while using gcc as the linker.


**arm-none-eabi-as options:**
```
-g -mcpu=cortex-m0 -mthumb
```

**linker options:**
In this homework, we are going to be using gcc as a front end to the linker ld. In this step, you will call **arm-none-eabi-gcc** to link the code with the following options. Don't forget that you will need to include the relevant object files and the define the name for the output file.  

```
-g -mcpu=cortex-m0 -mthumb --specs=rdimon.specs -lc -lrdimon
```

**Correction: The assignment was originally posted with incorrect link options. This lack of the -mcpu=cortex-m0 option prevents the code from running in qemu. You will not be penalized if your code does not run in qemu. The correct options are listed above**

### Run with QEMU and capture output.txt (10 pts) 

Run HW1.elf using qemu and capture program output. Provide output.txt
file. Add the following target to your Makefile.

```
test : HW1.elf
	qemu-system-arm  -machine versatilepb -cpu cortex-m3 -nographic \
                   -monitor null -serial null \
                   -semihosting -kernel HW1.elf
```

### Capture assembly language into file main.s (10 pts) 

Provide the assembly language that the c compiler generates for the
function *main()*. Provide the file main.s with this assembly language
output.


### Answer Questions in file report.txt (60 pts) 
Answer the following questions regarding the HW1.elf file. Add information to a file called report.txt.
* Address and size of global variable *state*. (10 pts)
* Address and size of global variable *state_counter*. (10 pts)
* Starting address and size of function *stop_light()*. (10 pts)
* Starting address and size of function *inc()*. (10 pts) 
* Largest function in the executable HW1.elf. (10 pts)
* Overall size of the executable HW1.elf in bytes. (10 pts)



