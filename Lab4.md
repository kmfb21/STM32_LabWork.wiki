# C335 Lab4 - Introduction to the STM32 Board

## 1) Overview

**In this lab, you will:** 

* Setup your development repository with a fork of the course repository. 
* Setup your environment to allow you to access the development tools.
* Make a simple application and download it and run it on the Discovery Board
* Write functions to control I/O from the board LEDs and user input button.
* Develop an application that sequentially lights the board LEDs. 

While not essential initially for the completion of this lab, the
[C335 lab reference manual](docs/c335_lab_manual.pdf) is a very
valuable guide to the systems we are using in lab. **Please read
chapters 1-4 prior to submitting your work for this lab.** Future labs
will require that you read specific chapters from this reference prior
to coming to lab.

Another useful link is
[f3stm32 documentation](http://www.cs.indiana.edu/~bhimebau/f3lib/html/index.html). This
is the documentation for the STM32F303 libraries that we will be using
throughout the semester.

## 2) Setup

In this section, you will be setting up your repository that contains the files for the board. 

### 2.1) Code Repository

You currently have a repository, **c335-Submissions**, that you are
using to turn in homework and lab reports. While you are going to continue to use this repository for homework, you will also need a repository containing source code for the Discovery Board and your lab reports. We will be updating the code base periodically throughout the semester. This repository will have the capability of pulling from the class repository to pick
up code samples, additional comments, and templates for each lab moving forward.

### 2.2) Creation

You should create a **PRIVATE** repository called **CS-Spring-2016** on
IU Github. The approach should be the same as the **c335-submissions**
repository. As with the **c335-submissions** repository, you will be
adding the following collaborators:

 
* **Course AIs** (**mkschleg**, **kebley**, **aparnand**, **cojthack**, **jlpusate**, **irbrown**, **galexeev**, and **zsulliva**)

### 2.3) Duplication

The [course repository](https://github.iu.edu/SOIC-Computer-Structures/Spring-2016)
should be duplicated using the steps below: 

* Change directories to a scratch area. Create a bare clone of the Spring-2016 repository using:

```bash
git clone --bare git@github.iu.edu:SOIC-Computer-Structures/Spring-2016.git
```

* Enter the Spring-2016.git directory

```bash
cd Spring-2016.git
```

* Push this repo data to your new repository replacing **yourreponame** with the appropriate git@github.iu.edu address. 

```bash
git push --mirror yourreponame
```

* If all went well and your shared repository has the data, you can remove the Spring-2016.git directory because it is no longer needed.

```bash
cd ..
rm -rf Spring-2016.git
```

### 2.4) Remote Setup

You will need to keep the original course repository as an upstream
remote for your repository. This repository will be updated
periodically with new lab material. Adding an upstream remote will
allow you to keep your copy synchronized with updated lab material.

* Clone your **CS-Spring-2016** to your home directory.

* cd into the CS-Spring-2016 directory. Add an upstream remote to your repository. (Both partners will need to do this)

```bash
git remote add upstream git@github.iu.edu:SOIC-Computer-Structures/Spring-2016.git
```

* In the future, you can pull in updates to the course repository using a fetch command.

```bash
git fetch upstream
```

### 2.5) Path

The path to the arm development tools needs be added to your environment. The path to the tools is as follows:

``` bash
/l/arm2/devtools/bin
```

Note: The above is a lowercase "L," not the digit "1"

If you are using a bash shell, which is default on the lab computers, you can add the following line to your **.bashrc** file.

``` bash
export PATH=/l/arm2/devtools/bin:$PATH
```

The .bashrc file is only read when a terminal is started or when you use the *source* command such as the following:

```bash
source ~/.bashrc
```

To confirm that the environment is properly set up, you should be able to locate the arm compiler using the *which* command:

```bash
[bhimebau@batman:~] $ which arm-none-eabi-gcc
/l/arm2/devtools/bin/arm-none-eabi-gcc
[bhimebau@batman:~] $
```

## 2.6) Building the lab4 code template

In your team repository, there is a directory named *lab4*. Enter this directory and type make. You should get a result similar to the following:

```bash
[bhimebau@batman:~/CS-Fall-2015/lab4] $ ls
gdbinit-template  main.c  Makefile
[bhimebau@batman:~/CS-Fall-2015/lab4] $ make
Compiling ../startup_stm32f30x.c  
Compiling /l/arm2/STM32F3-Discovery_FW_V1.1.0/Libraries/CMSIS/Device/ST/STM32F30x/Source/Templates/system_stm32f30x.c  
Compiling main.c  
Compiling ../driver/src/f3d_led.c  
Compiling ../driver/src/f3d_user_btn.c  
Linking lab4.elf
[bhimebau@batman:~/CS-Fall-2015/lab4] $ 
```

If there are errors, see if the source can be located. A potential source would likely be the PATH environment variable. 


## 2.7) Downloading your code to the STM32

You will be downloading your code to the flash memory on the STM32F303
processor. Once downloaded, the code will remain on the board until
the next download and it will run at each power on or reset event.

**Steps to download to the board:**

* Connect a USB cable to the STM32 board and then to the workstation - connecting to the monitor or hub is also effective.

[[images/stm32usb.JPG]]

* Use the download argument from the makefile to cause your newly created file to be downloaded

```bash
bhimebau@osprey:~/CS-Fall-2015/lab4$ make download
Creating Bin Downloadable File
Downloading 
Success 
```

## 3) STM32 I/O

In this section, you will focus on lighting the LEDs on the board along
with reading the state of the blue *user* button.

### 3.1) Understanding LED Output

The LEDs on the board, are connected to general purpose I/O (GPIO)
pins on the processor. GPIO pins are configurable as input (default)
or output. To use a specific pin to drive an LED it will need to be
configured as an output and then set to **1**.

Individual GPIO pins are packaged into groups of 16 pins called a
PORT. The ports are labelled using letters A-F. The north LED that we
are interested is attached to pin 9 of Port E. 

* As a reference, you can confirm that the red LED is connected to PE9
  by looking at the [schematic](docs/f3_schematic.pdf). See page 4.
  which includes a compass rose that illustrates the LEDs along with
  the associated port mapping. Don't worry if the schematic symbols
  are unfamiliar at this point. Focus on the PEXX labels on the lower
  left corner of the schematic.

* Notice that all of the LEDs are attached to Port E (this will become
  significant later in the lab). Additionally, note that the port pins
  run through the LEDs to ground. This indicates that a **1** on the pin
  will cause the led to light.

* For this lab, we are going to use a software library provided by the
  chip manufacturer to configure the GPIO pin for the LED. These
  libraries greatly simplify the interface to the peripherals in the
  STM32.

* For reference, the documentation for the libraries is located at
  [f3dox](http://www.cs.indiana.edu/~bhimebau/f3lib/html/). 

* We are going to look at the GPIO Init structure that will be used
  to perform the GPIO pin configuration. The documentation for this
  structure is located at
  [stm32f30x_gpio.c](http://www.cs.indiana.edu/~bhimebau/f3lib/html/stm32f30x__gpio_8c.html).
  The structure allows us to configure the parameter for one or many
  pins on the same port simultaneously. 

* The following code initializes the GPIO pin that is connected to the
  north LED. The basic process is to create a structure, set its
  parameters to the appropriate values, and call a function that
  communicates this to the processor. It should be placed in the in
  the **main()** function which is located in the the **main.c** file
  in the **Lab4** directory.

``` c
  RCC_AHBPeriphClockCmd(RCC_AHBPeriph_GPIOE, ENABLE);

  GPIO_InitTypeDef GPIO_InitStructure;
  GPIO_StructInit(&GPIO_InitStructure);
  GPIO_InitStructure.GPIO_Pin = GPIO_Pin_9; 
  GPIO_InitStructure.GPIO_Mode = GPIO_Mode_OUT;
  GPIO_InitStructure.GPIO_OType = GPIO_OType_PP;
  GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
  GPIO_InitStructure.GPIO_PuPd = GPIO_PuPd_NOPULL;

  GPIO_Init(GPIOE, &GPIO_InitStructure);
```

* An architectural detail of the STM32 requires that the clock signal
  be specifically enabled for an individual GPIO port prior to
  configuration. We will discuss more about the clock signal in later
  labs. However, it is important to have the following line to your
  code prior to configuring the port.

``` c
RCC_AHBPeriphClockCmd(RCC_AHBPeriph_GPIOE, ENABLE);
```

* Now that the configuration structure is defined and the clock is
  enabled, the
  [*GPIO_Init*](http://www.cs.indiana.edu/~bhimebau/f3lib/html/group__GPIO__Group1.html#ga71abf9404261370d03cca449b88d3a65)
  function can be called to apply the configuration to the specific
  port pin. Notice that the function applies a configuration structure
  to a specific GPIO port. In this case, GPIOE.

``` c
GPIO_Init(GPIOE, &GPIO_InitStructure);
```

* Pin 9 of GPIOE is now configured as an output. However, we have not
  written a value to it yet. The default value is 0 which causes the
  LED to be off. To set pin 9 of GPIOE to a 1, use the following command. You should try this in main.c

``` c
GPIOE->BSRR = GPIO_Pin_9;
```

* To set the pin back to 0, use the following command. 

```c
GPIOE->BRR = GPIO_Pin_9;
```


* In summary, to turn on the North LED, you need to configure the
  appropriate GPIO pin and then write the pin to a 1. Your *main* function should look like the following:

```c
int main(void) { 
  GPIO_InitTypeDef GPIO_InitStructure;
  GPIO_StructInit(&GPIO_InitStructure);
  GPIO_InitStructure.GPIO_Pin = GPIO_Pin_9; 
  GPIO_InitStructure.GPIO_Mode = GPIO_Mode_OUT;
  GPIO_InitStructure.GPIO_OType = GPIO_OType_PP;
  GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
  GPIO_InitStructure.GPIO_PuPd = GPIO_PuPd_NOPULL;
  RCC_AHBPeriphClockCmd(RCC_AHBPeriph_GPIOE, ENABLE);
  GPIO_Init(GPIOE, &GPIO_InitStructure);
  GPIOE->BSRR = GPIO_Pin_9;
  while (1);
}
```


```bash
bhimebau@osprey:~/CS-Fall-2015/lab4$ make
Compiling main.c  
Linking lab4.elf
main.o: In function `main':
.../CS-Fall-2015/lab4/main.c:41: undefined reference to `GPIO_StructInit'
.../CS-Fall-2015/lab4/main.c:47: undefined reference to `RCC_AHBPeriphClockCmd'
...CS-Fall-2015/lab4/main.c:48: undefined reference to `GPIO_Init'
collect2: error: ld returned 1 exit status
make: *** [lab4.elf] Error 1
```

* These error are the result of the failure to add the related STM32
  library files to the Makefile. Edit the **Makefile** in the lab4 and
  add **stm32f30x_rcc.o** and **stm32f30x_gpio.o** to the *OBJS* line. 

```Makefile
OBJS=  $(STARTUP) main.o f3d_led.o f3d_user_btn.o stm32f30x_rcc.o stm32f30x_gpio.o
```

* Recompile your code and the errors should be resolved.

```bash
bhimebau@osprey:~/CS-Fall-2015/lab4$ make
Compiling /l/arm2/STM32F3-Discovery_FW_V1.1.0/Libraries/STM32F30x_StdPeriph_Driver/src/stm32f30x_rcc.c  
Compiling /l/arm2/STM32F3-Discovery_FW_V1.1.0/Libraries/STM32F30x_StdPeriph_Driver/src/stm32f30x_gpio.c  
Linking lab4.elf
```

* Download the code to the target to confirm that the red LED comes on at the end of the download.

``` bash
bhimebau@osprey:~/CS-Fall-2015/lab4$ make download
Creating Bin Downloadable File
Downloading 
Success
```



### 3.2) Button Input

The F3 board includes a user input button. The user input button is blue while the system reset is the black button. We are going to track the status of the user button on the red LED. 

* Like the LEDs, it is necessary that we initialize the GPIO structure for the button to be an input: Using page 4 of the [schematic](docs/f3_schematic.pdf) to identify the port and pin for the **USER & WAKE-UP** button, we know that PA0 (Port A, pin 0) is the correct pin.

``` c
GPIO_StructInit(&GPIO_InitStructure);
GPIO_InitStructure.GPIO_Pin = GPIO_Pin_0;
GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IN;
GPIO_InitStructure.GPIO_PuPd = GPIO_PuPd_NOPULL;
```

* The clocks are enabled prior to the initialization via the following command.

``` c
RCC_AHBPeriphClockCmd(RCC_AHBPeriph_GPIOA, ENABLE);
```

* The pin is configured and initialized. 

``` c
GPIO_Init(GPIOA, &GPIO_InitStructure);
```

* The STM library has function named [GPIO_ReadInputDataBit](http://www.cs.indiana.edu/~bhimebau/f3lib/html/group__GPIO__Group2.html#ga98772ef6b639b3fa06c8ae5ba28d3aaa) that can be used to read the state of a particular I/O pin. 

```c
GPIO_ReadInputDataBit(GPIOA,GPIO_Pin_0);
```

### 3.3) Bringing it together

Develop an application that has the LED on if and only if the user button is being pressed. 

## 4) Writing Driver Files

Each lab has it's own unique directory, but we have a driver directory that contains all of 
the .h and .c files that have the initialization functions of the peripherals we are communicating with as well as other commonly used functions. Today we are using the User Button and the LEDs. 

### 4.1) f3d_led.c

Go ahead and open the **driver/src/f3d_led.c** file. It should look like this. 
```c
/************************
 *f3d_led.c - contains intializations/functions for the leds
 ************************/

#include <stm32f30x.h>
#include <stm32f30x_gpio.h>
#include <stm32f30x_rcc.h>
#include <f3d_led.h>


//intializes the port and pins for the leds on the board
void f3d_led_init(void) {
 
}
/*Turns on the appropriate led as specified by the parameter 0 - 7.*/
void f3d_led_on(int led) {
  /*YOUR CODE HERE*/
}

/*Turns off the approiate led as specified by the parameter 0 - 7*/ 
void f3d_led_off(int led) {
  /*YOUR CODE HERE*/
} 

/*Turns on all LEDs*/
void f3d_led_all_on(void) {
  /*YOUR CODE HERE*/
 
} 

/*Turns off all LEDs*/
void f3d_led_all_off(void) {
  /*YOUR CODE HERE*/
} 

/* led.c ends here */

```
You are tasked with initializing all of the leds on the board. Be sure to make use of your [schematic](docs/f3_schematic.pdf). Making functions that takes a number 0 - 7 and turns on/off the corresponding LED (N being 0 and increasing in a clockwise direction). And turning on/off all of the leds. Be sure to add the declarations to .h files located in the **/driver/inc/**

### 4.2) f3d_user_button

Open the **driver/src/f3d_user_btn.c** file and write the user_btn_read() and user_btn_init() (also .h).

## 5) Delay Function

In main.c of lab1, you will notice that there is a function called
delay. This function runs through a loop to create a delay. You are
going to use this function to create pause between lighting each of
the leds in sequence. You can adjust **i** to set the length of the
delay.

```c
void delay(void) {
  int i = 2000000;
  while (i-- > 0) {
    asm("nop"); /* This stops it optimising code out */
  }
}
```

## 6) SequenceLED

Modify your **lab4/main.c** file to utilize your led control functions
to sequentially light each led. Pressing and holding the user button will pause
the sequence. The sequence should start with all leds off and and then
end with all leds on. With exception of the all leds on state, only
one led should be on at a time. The sequence should proceed around the
circuit in a clockwise direction. The speed the sequence operates is
up to you. However, it should be possible to visually identify each
individual led state.

## 7) Turning in your work

**REMEMBER**, you are working with your team/partner in this lab, but each individual is responsible 
for his/her code bases. It is recommended that you work on one individual's repository and give the files to other partner.

* Each teammate will submit their own code.
* Each teammate will submit their INDIVIDUAL report.

The submission deadline is before lab on Thursday (by 5:00pm) and
before lab on Friday, (by 9:00am and 12:15pm, respectively).  Submit
your work by committing your source files and report to the CS-Fall-2015 repository

* CS-Fall-2015
  * driver/src/f3d_led.c
  * driver/inc/f3d_led.h
  * driver/src/f3d_user_btn.c
  * driver/inc/f3d_user_btn.h
  * lab4/main.c
  * lab4/report.txt

### 7.1) How this assignment will be scored:

* Lab Report (report.txt) 
    - Anwer these questions: [3 points a piece]
		- 1) What are specs of the board you are using (ex. Speed, RAM, Flash)? 
		- 2) What does GPIO stand for?
		- 3) Is the provided delay function accurate? Why or why not? **EDIT** This question will be disregarded as this delay function does not have parameter **Sorry for the confusion**
		- 4) What are the Port and Pin Numbers of the two Green LEDs?
		- 5) What are the public attributes of the GPIO_InitTypeDef Struct?
	- Were there any difficulties? If not, what did you learn? [5 points]
    -   **SUB-TOTAL [20]:**

* f3d_led.c/f3d_user_btn.c 
    -   Heading Comment Block (with Partners clearly listed) and Comments in the [10]:
    -   4 helper functions written with proper function interfaces. [10]:
	-   Functions compile and run correctly as part of sequenceLED application. [10]:
	-   **SUB-TOTAL [30]:**

* sequenceLED (main.c)
    -   Heading Comment Block (with Partners clearly listed) and
        Comments in the [10]:
    -   Makefile successfully compiles application [10]:\
         **This means:** We should be able to download your code, type `make`, see everything compile, and type `make download` to run
        your program on an STM32 board. 
    -   Compiled executable performs exactly as required through a demo to your lab AI [30]:
    -   **SUB-TOTAL [50]:**

*  **Lab Assignment 4 TOTAL [100]:**

Remember to commit and push your work !



	 
