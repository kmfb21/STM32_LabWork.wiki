# Lab 5: Asynchronous Communication and the UART.

## 1.0) Overview

**In this lab, you will:**

* Learn how to create the code to use the STM32 UART for serial
  communication.
* Setup your STM32 to send and receive characters to the linux host. 
* Setup newlib stubs to allow printf to be used . 
* Port your word count code to the STM32.

In this lab, you will be exploring UART communication on the
STM32. You should read Chapter 5 of the
[c335 lab manual](docs/c335_lab_manual.pdf). This manual is going to
provide you with necessary information about uart communication, the
saleae logic analyzer, and the process for setting up the serial
port. Because the lab manual was written for the STM32F102
microcontroller and we are using the STM23F303, there are some
difference in the actual values that will be used for the setup. Where
there are differences in setup, please use the setup provided in this document.

## 2.0) Installing the Required Resources.

In Chapter 5 of the Lab Manual, you will have read about the various
additional tools/libraries you will have to have to connect the Logic
Analyzer to the STM32 boards. Work with your partner and follow with
your Lab Instructors to be sure your system is setup with all the
necessary software from Saleae Logic so you can connect to and gather
data from the Logic Analyzer.

## 3.0) Complete Exercise 5.1 from the [c335 lab manual](docs/c335_lab_manual.pdf) (pp. 73-76)

This exercise takes you through the process of testing the USB/UART Interface

Be sure to make notes on your experiences, for your report.txt. There
is no code to submit for this exercise, but you must be sure you
understand how all this works to write, load, test and complete the
rest of the exercises in this lab assignment.

In this exercise, you will connect the Saleae analyzer to the USB-UART
chip. You will connect to the **TX** pin on this chip on the lab base board. 

[[images/usbserial.gif]]


## 4.0) UART1 Setup 

In this portion of the lab you will learn about configuring relevant I/O pins along with the UART module. This will allow characters to be sent and received. 

## 4.1) UART1 I/O Configuration

The STM32 has a very flexible I/O pin design. The I/O for a specific
internal module like UART1 can be routed to specific pins on almost
every port. The designer can decide which port is most appropriate
given that some pin arrangements are mutually exclusive and prevent
the use of the peripheral for other purposes. To designate the a pin
is going to be dedicated to a specific module, the pin will be
designated as "Alternate Function".

We will be concerned with two UART1 pins - TX (transmit) and RX
(receive). **PC4** (TX) and **PC5** (RX) will be selected as the pins that we
will use for UART1. The initialization will follow very closely to
what was done for the LED driver in [[Lab4|Lab4]]. However, notice
that the pin is not defined as an input or an output but rather
alternate function (*GPIO_Mode_AF*).

* Driver Files - f3d_uart.c, f3d_uart.h

The initialization for the UART should be done in the driver/src/f3d_uart.c and .h files. A prototype for *f3d_uart_init()* has been provided. 

* Define a structure to handle the I/O initialization.

```c
GPIO_InitTypeDef GPIO_InitStructure;
```

* Enable Clock for GPIOC

```c
RCC_AHBPeriphClockCmd(RCC_AHBPeriph_GPIOC, ENABLE);
```

* TX Pin Initialization

```c
GPIO_StructInit(&GPIO_InitStructure);
GPIO_InitStructure.GPIO_Pin = GPIO_Pin_4;
GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF;
GPIO_InitStructure.GPIO_OType = GPIO_OType_PP;
GPIO_InitStructure.GPIO_PuPd = GPIO_PuPd_NOPULL;
GPIO_Init(GPIOC,&GPIO_InitStructure);
```

* RX Pin Initialization

The RX Pin should be initialized in the same was as the TX pin, except for the pin number.

* Alternate Function Configuration

The correct alternate function needs to be selected for PC4 and PC5 to
route UART1 to these pins. Information about specific alternate
function mapping is contained in the
[STM32F303 Data Sheet](docs/F3_datasheet.pdf). **Look at page 47 to
determine the appropriate alternate function to make PC4 and PC5 to
assign these pins to UART1. Once you have determined the proper
function number, you can replace the "X" in the following
configuration.**

```c
GPIO_PinAFConfig(GPIOC,4,GPIO_AF_X);
GPIO_PinAFConfig(GPIOC,5,GPIO_AF_X);
```

# 4.2) UART1 Module Configuration

The UART module is very flexible and capable. However, for the
purposes much of the default configuration is adequate. We will
primarily be concerned about setting the proper baud rate. Add this
setup to the initialization function included in f3d_uart.c.

* Define a structure to hold the UART initialization.

```c
USART_InitTypeDef USART_InitStructure;
```
* UART1 Clock Enable

```c
RCC_APB2PeriphClockCmd(RCC_APB2Periph_USART1, ENABLE);
```

* UART1 Configuration

```c
USART_StructInit(&USART_InitStructure);
USART_InitStructure.USART_BaudRate = 9600;
USART_InitStructure.USART_Mode = USART_Mode_Rx | USART_Mode_Tx;
USART_Init(USART1 ,&USART_InitStructure);
USART_Cmd(USART1 , ENABLE);
```

* Linker

Don't forget to add **stm32f30x_usart.o**, **stm32f30x_rcc.o**, and **stm32f30x_gpio.o** to the "OBJS" variable in your Makefile. 

## 5.0)  Sending and Receiving Characters

Initially, we will develop functions to send and receive characters
using polling to test the status of the receiver and the
transmitter. In future labs, we will replace this approach with one
that allows us to be more efficiently use the processor's cycles. For
now, polling represents the simplest approach to getting initial
functionality from the UART.

### 5.1) Putchar

To transmit characters, we will need a routine to put characters on the transmitter. This routine will need to take a character as input, check to see if the transmitter is busy, and then write the character when the transmitter is available. The code to poll the UART status register and then write the data to the transmitter is as follows:

```c
while (USART_GetFlagStatus(USART1,USART_FLAG_TXE) == (uint16_t)RESET);
USART_SendData(USART1, c);
```

**Write a putchar function with the following prototype. Include this function in f3d_uart.c[h]** For now, your putchar function can always return 0.

```c
int putchar(int);
```

### 5.2) Getchar

Similar to putchar, we also need a function to read characters from
UART - getchar. This function will poll for the availability of a
character, read it from the receiver, and the return it. The code to
poll the UART's receiver is as follows:

```c
while (USART_GetFlagStatus(USART1, USART_FLAG_RXNE) == (uint16_t)RESET);
c = USART_ReceiveData(USART1);
```

**Write a getchar function with the following prototype. Include this function in f3d_uart.c[h]**

```c
int getchar(void);
```

## 6.0) USB-Serial Adapter

With the UART configured and our helper functions written, the
USB-Serial adapter needs to be connected to the STM32. You are going
to use jumper wires to connect the pins using the pin assignment
below. The STM pins have very clear labels. However, the labels on the
USB-Serial adapter are less clear but still legible at the bottom
edge. Use the image from earlier in the lab as a guide. 

Regarding connecting the components, notice that the TX on the STM is connected to the RX on the USB-Serial adapter. Also, note that you will need to connect the ground of the USB-Serial Adapter to a ground pin on the STM.

|STM32 Pin|USB-Serial Pin Label|
|:-------:|:------------------:|
|PC4|RX|
|PC5|TX|
|GND|GND|

## 6.1) Testing

* Connect the USB connection the USB-Serial adapter to the hub attached to the linux machine. Once the adapter is recognized by linux, a device will be added to the /dev directory called ttyUSB0. This is a character device that can be read and written. 

```bash
bhimebau@osprey:~$ ls /dev | grep ttyUSB
ttyUSB0
bhimebau@osprey:~$
```

* A program called **serialT** will be used to read and write the
  serial port from linux. This is a simple program that will allow you
  to send and receive character data. Go ahead and start serialT
  now. It will wait for serial data.

```bash
bhimebau@osprey:~$ serialT
```

* Verify that the system can send characters by sending a constant stream of a single letter. 

```c
while(1) {
  putchar('a');
}
```

* Verify that the system can also receive, add a function that
  transmits every character that is received.

```c
putchar(getchar());
```

* Write a function called putstring() in f3d_uart.c (don't forget to add to .h) that will send a string of data across the terminal. 

```c
void putstring(char *); 
```

## 7.0 [Newlib](http://sourceware.org/newlib/)

Newlib is a port of standard C libraries that does not depend on an
operating system. The library expects that the programmer will provide
functions that know how to handle the services that the operating
system typically provides. Even though our putstring() function is
useful, sometimes it would be more helpful to have a more
full-featured printf().

The library functions that need to be provided by the programmer are
called "stubs". A good example of a template for the stub functions is
posted at this
[site](https://sites.google.com/site/stm32discovery/open-source-development-with-the-stm32-discovery/getting-newlib-to-work-with-stm32-and-code-sourcery-lite-eabi). We
will adapt this piece of code to utilize our new getchar and putchar
functions.

* Open the newlib_stubs.c file in your repository. You will need make
  updates to the _read and _write functions to include your new
  getchar and putchar functions. Notice that comments have been
  included in these files to guide what needs to be added.

* Include this new object file in the Makefile.

* To prevent the library from buffing I/O, you will need to add the
  following lines to your startup code in your main function. Make
  sure to include stdio.h in your main.c file.

```c
setvbuf(stdin, NULL, _IONBF, 0);
setvbuf(stdout, NULL, _IONBF, 0);
setvbuf(stderr, NULL, _IONBF, 0);
```

* Confirm that printf works by outputting "Hello World!".

## 8.0)  Running your wc program on the STM32.

Finally, you are to re-target your wc program from Lab 2 to run on the
STM32.

You'll need to change the test for end of file from:

```c
while ((c = getchar()) != EOF)
```

to:

```c
while ((c = getchar()) != 0x1b)   /* end on Esc */
```

The reason is, the STM32 has no notion of "end of file". The host
simply sends characters whenever it reads them, and the STM32 reads
them whenever the host sends them. Nothing indicates the end of the
flow of characters. So, you have to implement your own convention for
indicating that the input file is done and it's time to output the
character, word, and line counts. We'll use the Esc character.  Using
a helper program to interact with the STM32 The screen program limits
our ability to interact with the STM32 to a simple terminal
interface. It can be useful to use a program running on the host to
interact with the STM32 -- for example to issue a sequence of test
commands to program running on the STM32.

Next, start a separate terminal window and run the following commands
to display all bytes sent from the STM32 onto a terminal window, and
transmit all keystrokes from your keyboard to the STM32:

```bash
serialT
```

serialT sends everything that it receives at its standard input to the
usb uart and sends everything it receives from the usb uart to its
standard input. It's usually most convenient to run this in a separate
terminal window so you can always monitor what the STM32 is doing even
while you do work in a different window.

Testing We can use the serialT as part of a pipe -- the input to
serialT is passed to the on to the STM32. The output of the STM32 is
passed back through the serialT. You can test wc as follows:

```bash
cat filename - | serialT
```

cat and some other Unix programs recognize the dash (-) as a special
argument which says "insert keyboard input here". That is important
here because it allows us to add enter "Esc" (followed by "return") to
terminate our program, rather than having to add an escape character
to the end of our test file.

## 9.0 Turning in your work

REMEMBER, you are working with your team/partner in this lab, so:

* Your team will create the code files together.
* Each teammate will submit exactly the same code files.
* Each teammate will submit their INDIVIDUAL report.

The submission deadline is before lab on Thursday (by 5:00 pm)
and before lab on Friday, (by 9:00 am and 12:15 pm,
respectively). Submit your work by adding a directory Lab 5 to the
github repository you created for submissions. This directory should
contain:

Additionally, you will commit your team's repository which will
include all of the files that you created for this lab. 

**How this assignment will be scored:**

* Lab Report (report.txt)
**EACH PARTNER SUBMITS OWN, UNIQUE VERSION.**  Properly formatted
   * Questions [3 points each]
       * How many connections are required to communicate over UART?
       * What is the purpose of "alternate functions" for GPIO pins?
       * Define "baud rate" in your own words.
       * Why do we need newlib_stubs? Specifically, is there a reason that printf won't work on the board without it?
       * Give an example of a situation in which the Salae Logic Analyzer is the best debugging method and include a screen shot of the Logic application.
   * What did you learn, any difficulties you had [5]:
   * **SUB-TOTAL [20]:**

* UART Drivers
f3d_uart.c and f3d_uart.h which will include the initialization function, putchar, and getchar. 
   * Heading Comment Block (with Partners clearly listed) and Comments in the code for ALL FILES [5]:
   * Board wired correctly [10]
   * Compiled executable performs putchar(getchar()) loopback of characters [20]: 
   * **SUB-TOTAL [35]:**

* Newlib Integration
   * Stub file properly modified [5]
   * Printf works properly when called from main [10]
   * **SUB-TOTAL [15]:**
   
* Word Count Port
   * Heading Comment Block (with Partners clearly listed) and Comments in the code for ALL FILES [5]:
   * Makefile successfully compiles the "wc" project [5]:
   * Compiled executable performs exactly as required [20]:
   * **SUB-TOTAL [30]:**

**Lab Assignment 5 TOTAL [100]:**

