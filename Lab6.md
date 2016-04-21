## 1.) Overview

In this lab, you will be learning about running GDB on the STM and developing an application to measure and
output the angular velocities reported by the [ST L3GD20 3-Axis Gyroscope](docs/gyro_manual.pdf) 
on the F3 Discovery board.This is a microelectromechanical system (MEMS) device 
that is designed to measure angular velocity in 3 axis.

You will do the following in this lab:

* Debug an application using GDB. 
* Review background on the gyroscope and Serial Peripheral Interface (SPI) communication.
* Go through the driver file and do/understand the following: 
  * The configuration of the I/O Pins
  * The configuration of the SPI1 peripheral
  * The reading and writing of bytes from the SPI link.
* Write an application that utilizes the led display to visualize the
  sensor data for a specific axis. The user button will allow
  selection of a specific axis. 

## 2.0) Resources
* [GDB Manual](http://sourceware.org/gdb/current/onlinedocs/gdb/) contains information on important commands that will 
	guide you through your debugging quest. 
* [C335 Lab Manual p85-87](docs/c335_lab_manual.pdf): Chapter 6
  contains a very helpful overview of SPI communication. This chapter
  goes on to provide and example of an STM32F1 board connected to an
  EEPROM chip. Because the STM32F3 is somewhat different in
  initialization and we are using a different slave device, the
  chapter beyond p87 is less relevant to completing the lab.
* [ST L3GD20 3-Axis Gyroscope Data Sheet p29](docs/gyro_manual.pdf):
  The datasheet for the gyro will be needed to provide the specific
  addresses for the control and data registers within the device. It
  should be noted that these gyro local register addresses are not
  correlated to addresses within the STM32.
* [STM32F3 SPI Library Documentation](http://www.cs.indiana.edu/~bhimebau/f3lib/html/stm32f30x__spi_8c.html):
  You will likely use other areas of the documentation (GPIO, etc) to
  complete the lab. However, you will focus on the functions in this
  library. 

## 3.0) GDB on the STM

##3.1 Debugging Assignment
Enter the debug directory in the **CS-SPRING-2015** directory and compile.

A Guide to running GDB on the Board:

For complex code issues, GDB can be a very helpful window into the
operation of your code. GDB allows the program to be loaded, single
stepped, and run. Breakpoints can be installed and variables
viewed.

* Advantages
   * Complex internal state of the program can be observed. 
   * Breakpoints 
* Disadvantages
  * Processor must be halted to observe state.
  * Complex interaction between the GDB and the target hardware.

GDB for the STM32 works very similarly to using GDB on a program for a
workstation. However, there are a few key differences. Here are the
steps to setting up a GDB connection with your STM32 board.

* The program st-util is used to connect to the STM32. It establishes
  connection with the JTAG link on the STM32 processor and exposes a
  network port that can be used to connect using arm-none-eabi-gdb.

In any directory type the following command: **st-util**

```bash
bhimebau@osprey:~/forge/SOIC-Computer-Structures/Fall-2013-Development/debug$ st-util
2013-10-03T10:53:39 INFO src/stlink-common.c: Loading device parameters....
2013-10-03T10:53:39 INFO src/stlink-common.c: Device connected is: F3 device, id 0x10036422
2013-10-03T10:53:39 INFO src/stlink-common.c: SRAM size: 0xa000 bytes (40 KiB), Flash: 0x40000 bytes (256 KiB) in pages of 2048 bytes
Chip ID is 00000422, Core ID is  2ba01477.
KARL - should read back as 0x03, not 60 02 00 00
init watchpoints
Listening at *:4242...
```
* In the directory containing your elf executable file, type the following command **arm-none-eabi-gdb debug.elf**. Be sure to run command on your .elf file!

```bash
bhimebau@osprey:~/lab6$ arm-none-eabi-gdb debug.elf 
GNU gdb (Sourcery CodeBench Lite 2012.09-63) 7.4.50.20120716-cvs
Copyright (C) 2012 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
and "show warranty" for details.
This GDB was configured as "--host=i686-pc-linux-gnu --target=arm-none-eabi".
For bug reporting instructions, please see:
<https://support.codesourcery.com/GNUToolchain/>...
Reading symbols from /home/bhimebau/forge/SOIC-Computer-Structures/Fall-2013-Development/debug/debug.elf...done.
(gdb) 
```

* Establish a connection to the target from GDB.

```gdb
(gdb) target extended-remote :4242
Remote debugging using :4242
Reset_Handler () at /l/arm2/STM32F3-Discovery_FW_V1.1.0/Libraries/CMSIS/Device/ST/STM32F30x/Source/Templates/gcc_ride7/startup_stm32f30x.s:75
75        movs  r1, #0
(gdb) 
```

* Load the program into the flash. This is actually how the downloader that you have been using works. It just does all of these steps in the background. 

```gdb
(gdb) load debug.elf
Loading section .isr_vector, size 0x188 lma 0x8000000
Loading section .text, size 0xa944 lma 0x8000188
Loading section .eh_frame, size 0x4 lma 0x800aacc
Loading section .ARM, size 0x8 lma 0x800aad0
Loading section .init_array, size 0x4 lma 0x800aad8
Loading section .fini_array, size 0x4 lma 0x800aadc
Loading section .data, size 0x5cc lma 0x800aae0
Loading section .jcr, size 0x4 lma 0x800b0ac
Start address 0x800a6b4, load size 45232
Transfer rate: 10 KB/sec, 4523 bytes/write.
(gdb) 
```

* Set a breakpoint in the code. It does not have to be main, any label in your code can be used. 

```gdb
(gdb) b main
Breakpoint 1 at SOMETHING: file main.c, line X.
(gdb) 
```

* Use the continue operation to run your code to the breakpoint.

```gdb
(gdb) cont
Continuing.
Note: automatically using hardware breakpoints for read-only addresses.

Breakpoint 1, main () at main.c:X
warning: Source file is more recent than executable.
X     int main(void) { 
(gdb) 
```

You can use the "list" command to see where you are at in the
code.

Now try **ctrl-x ctrl-a**. Some prefer this window to see where they are in the code.

Here are more useful gdb commands:

```gdb
(gdb) b <line_number>
..sets a breakpoint at a specific line..

(gdb) step
..lets you step through one line of code at a time..

(gdb) print <variable_name>
..prints the stored value of a variable..

(gdb)
```

* Just for fun, you can report the values of registers with the **info** command.

```gdb
(gdb) info reg
r0             0xc      12
r1             0xa      10
r2             0xc      12
r3             0xffd    4093
r4             0x2      2
r5             0x800a8fc        134260988
r6             0x1      1
r7             0x0      0
r8             0x0      0
r9             0x0      0
r10            0x0      0
r11            0x0      0
r12            0xffffffff       4294967295
sp             0x20009ff0       0x20009ff0
lr             0x8000473        134218867
pc             0x8000472        0x8000472 <main+114>
cpsr           0x21000000       553648128
```

##3.1 Debugging Assignment

You are tasked with using GDB and any other resources at your disposal to fix the code given.
This program is suppose to print out the bit respresentation of the different
types. Here is how the numbers are printed out when the program executes correctly.
The following output should be printed when you *make download.*

```c
3200 = 0000110010000000
unsigned a = 01100001
-94 = 11111111111111111111111110100010
unsigned int 234 = 00000000000000000000000011101010

```

Good Luck!

## 4.0) Gyroscope/SPI Background 

A gyro is a device that provide a signal (digital or analog) that is
proportional to the current angular velocity that the device is
experiencing. The device on the F3 Discovery board is the
[ST L3GD20 3-Axis Gyroscope](docs/gyro_manual.pdf). This device is
mounted to the STM32 board between the user and the reset buttons.

[[images/gyro.jpg]]

The gyroscope measures angular rate in 3 axes (X, Y, Z) and reports it
digitally across a communication link.

[[images/gyro_diagram.jpg]]

The communication link is called Serial Peripheral Interface (SPI). It
uses 4 wires that are already wired through the Discovery circuit
board. 

[[images/gyro_spi.jpg]]

A SPI communication link is a master-slave network where devices
exchange data by shifting data between an internal register in each device.

[[images/spi_block.jpg]]

The master presents a bit of data on the **MOSI** (Master Out/Slave
In) pin and then uses a clock signal, **SCK** (Serial Clock), to
transfer it to the slave's shift register. Simultaneously, the slave
clocks data out on the **MISO** (Master In/Slave Out) pin. By clocking
through all of the bits in the register, the master swaps it's
register with the slave.

It is possible to connect more than one slave device to a SPI
network. To ensure that the data is directed at the correct slave
device, the **CS** (Chip Select) pin is used to enable the correct
device for communication.

[[images/spi_wave.jpg]]

MISO, MOSI, and SCK pins are controlled by the STM32F3's SPI
peripheral when a transfer occurs. They are assigned to the SPI
peripheral through the alternate function mode (similar to the UART
pins). The CS pin is controlled directly by the driver software and
will be initialized as a GPIO pin (similar to the LEDs). The CS pin is
used to signal to the slave when a transfer of data is starting and
ending.

## 5.0) STM32F3 Configuration 

Download [f3d_gyro.c](https://github.iu.edu/raw/SOIC-Computer-Structures/Spring-2016/master/driver/src/f3d_gyro.c?token=AAAIhSahB8kLEHKUlDeceAwH7LUhIZC3ks5W0HlGwA%3D%3D) and replace the one you have in the driver/src directory.  

The STM32 has 3 SPI links. We are going to be setting up SPI1. In the *f3d_gyro_interface_init()* function from the **f3d_gyro.c** file, you need to initialize and configure the MISO, MOSI, SCK and CS pins. 

* Alternate Function Pins (assigned to SPI1) 

| Pin | SPI Function |
|:-----:|:----------:|
| PA5 | SCK |
| PA6 | MISO |
| PA7 | MOSI |

You used AF pins in the UART pin initialization. Use UART as a reference for these three pins. Remember you need to determine the alternate function number to connect each pin to SPI1. Use the [F3 Data Sheet](docs/F3_datasheet.pdf) to determine these function numbers.



* GPIO Pin (used to select the gyro) 

| Pin | SPI Function |
|:-----:|:----------:|
| PE3 | CS   |

The CS pin will be set up as a standard GPIO output. The LEDs were GPIO pins, use those as reference.

Once pin PE3 is configured, set it high. Later functions that read/write to the gyro will assume that this pin is high after initialization.

```c
GPIO_SetBits(GPIOE, GPIO_Pin_3);
```

## 6.0) SPI Read/Write Functions

There are several base functions that you will need to create to allow
basic reading and writing of the gyro. The macros should be placed in
**f3d_gyro.h** and the functions should be placed in
**f3d_gyro.c**. The functions are the as follows:

* (macros) GYRO_CS_LOW/GYRO_CS_HIGH
* f3d_gyro_sendbyte(uint8_t byte);
* f3d_gyro_read(uint8_t* pBuffer, uint8_t ReadAddr, uint16_t NumByteToRead);
* f3d_gyro_write(uint8_t* pBuffer, uint8_t WriteAddr, uint16_t NumByteToWrite);

#### 6.1) (macros) GYRO_CS_LOW/GYRO_CS_HIGH

In C, you can define a macro that will cause the compiler to replace
the macro call with the code specified in the macro. This can often
make code more readable by condensing frequently repeated code.

The purpose of the following macros is to control the chip select. These macros
should be placed in **f3d_gyro.h**. 

```c
#define GYRO_CS_LOW()   GPIO_ResetBits(GPIOE, GPIO_Pin_3)
#define GYRO_CS_HIGH()  GPIO_SetBits(GPIOE, GPIO_Pin_3)
```

#### 6.2) f3d_gyro_sendbyte(uint8_t byte);

Similar to the functionality of the UART from lab5, you will need to poll the transmitter status prior to writing the byte to send to the transmitter register. 

```c
while (SPI_I2S_GetFlagStatus(SPI1, SPI_I2S_FLAG_TXE) == RESET); 
SPI_SendData8(SPI1, byte);
```

One key difference between the UART and SPI is that a byte is received
for each one that is sent. You will need to poll to confirm that
receiver has fully received the character prior to reading it.
**THIS IS A FUNDAMENTAL CONCEPT OF SPI**

```c
while (SPI_I2S_GetFlagStatus(SPI1, SPI_I2S_FLAG_RXNE) == RESET);
return (uint8_t)SPI_ReceiveData8(SPI1);
```

** Notice that we did not control the chip select in this function. We
   will use this function to create read and write functions that read
   one or more bytes. When reading/writing multiple bytes, the chip
   select remains asserted throughout the entire transmission. This is
   why the chip select is not controlled in the low level single byte
   function. **

#### 6.3) An explanation of f3d_gyro_read(uint8_t* pBuffer, uint8_t ReadAddr, uint16_t NumByteToRead);

This function needs to be able to handle the reading of multiple bytes
from the interface. When we are talking to the gyro, we need to
indicate the following related to the transaction.
* Read or Write 
* Single or Multiple Byte

**First (Read/Write Mode)** and **Second (Single/Multiple Byte Mode)** of
**ReadAddr** (see function prototype above) are used to indicate the mode
of the transfer. Because this read function handles both single and
multiple transactions, we will need to look at the number of bytes to
determine if the first bit should be set.

**Just to clarify what we mean by first and second bit. Let us examine the following 
byte: 11000000. In this case both the first and seconds bits are one.**

```c
//are we reading one byte or more than one byte???
  if (NumByteToRead > 1) {
    ReadAddr |= (uint8_t)(0x80 | 0x40); // sets to multibyte mode
  }
  else {
    ReadAddr |= (uint8_t) (0x80); // sets to read mode (first bit 1)
  }
```

The address now carries information about where to start the read and
whether the gyro should expect to see addition bytes being read.

To start the transaction, the chip select goes low and the address byte is sent. 

```c
  //setting chip select to low (LETS TALK!)
  GYRO_CS_LOW();
  //sending address byte
  f3d_gyro_sendbyte(ReadAddr);
```

The gyro will now return the data from the previous transaction as
each byte is clocked. We will clock out the dummy data just to cause
the SPI to clock the SCLK pins.

```c
 while(NumByteToRead > 0x00) {
    //WE are now sending dummy data so we can read the valuable!
    //remember we must write to read!
    //putting the information in the buffer
    *pBuffer = f3d_gyro_sendbyte(((uint8_t)0x00));
    NumByteToRead--;
    pBuffer++;
  }

```
To complete the transaction, we need to set the chip select high. 

```c
	//setting chip select to high (DONE TALKING)
  GYRO_CS_HIGH();
```

#### 6.4) Write void f3d_gyro_write(uint8_t* pBuffer, uint8_t WriteAddr, uint16_t NumByteToWrite)

Similar to the read function, this function has the capability to
handle multiple bytes. Below is the pseudocode for the function.

* If multiple bytes, set second bit of WriteAddr.
* Assert the chip select (write it to low).
* Send the first byte.
* If multiple bytes, loop to send the additional bytes. 
* De-assert the chip select (write it high). 

Use the pseudocode and the read function example to create the gyro write function. 

## 7.0) Reading Sensor Data from the Gyro

### 7.1)Explanation of void f3d_gyro_getdata(float *pfData) 

The data for each axis is encoded in two bytes. These bytes are stored
in 6 successive bytes on the gyro starting at address 0x28. The data can be read
using:

```c
f3d_gyro_read(tmpbuffer,0x28,6); 
```

The data needs to be combined into 16 bit words which can be accomplished using the following code. **Make sure that type of RawData is defined as int16_t**. 

```c
for(i=0; i<3; i++) {
  RawData[i]=(int16_t)(((uint16_t)tmpbuffer[2*i+1] << 8) + tmpbuffer[2*i]);
}
```

The raw data needs to be divided by the sensitivity value to get the
final value for angular rate. The 500 dps (degrees/second) scale
setting should be used to match what was sent to the gyro during
configuration.

```c
for(i=0; i<3; i++) {
  pfData[i]=(float)RawData[i]/GYRO_Sensitivity_500dps;
}
```
### 7.2) Testing 

The easist way to test to see if your gyro is running is to print out data using UART. In your main.c pass the f3d_gyro_getdata(float*) function an array of floating point numbers and print them out 
over SerialT.


## 8.0) Angular Velocity Visualization Application

Develop an application that allows a user to select a measurement axis
using the user button. The system should output the current axis on
the console along with the measured data (SerialT). Additionally, each sample
should be displayed on the LED display. Start by lighting the north
led for values greater than 5 dgps and then lighting additional leds
proportional to the rate with south led being the maximum rate. The
idea is that the leds will act as a type of bar graph. Positive values
should light the western side of the led circle and negative values
should light the eastern side.

Along with being able to cycle through the X, Y, and Z axis with the
user button, the user should also be able to type the letter of the
axis into the console to select it. If the user then elects to use the
button, the cycle should start at the current axis.

## 9.0) Scoring and what to turn in

* Lab Report (report.txt)
**EACH PARTNER SUBMITS OWN, UNIQUE VERSION.**  Properly formatted
   * Questions [3 points each]
       * What does the CS pin do (the CS pin is called SS in the lab manual)?
       * Why do you set the CS high at the end of the pin initializations? What other functions in f3d_gyro.c change CS from low to high or high to low?
       * How do you hook up multiple peripherals on one SPI bus?
       * The STM has an Operating Frequency of 72 MHz. When initializing SPI1, what do you set the baud rate prescaler to? What is the resulting SPI clock frequency?
       * Does a peripheral (slave) need to be configured with the transmission speed before it can communicate with the microcontroler (master)? Why would you want to be able to do on-the-fly changes in transmission speed?
   * Describe what you learned and any difficulties you had [5]:
   * **SUB-TOTAL [20]:**

* GDB Debugging
	* Program gives the right output. (Formatting not important) [10] 
	* **SUB-TOTAL [10]:**

* Logic Analyzer
        * Screen shot displaying SPI transaction with GYRO [5]
        * **SUB-TOTAL [5]:**

* SPI Drivers: 
	**f3d_gyro.c** and **f3d_gyro.h** which will include the SPI1 initialization
	function, sendbyte, and the gyro read/write functions.
   * Compiled system read/writes from the gyro. When demonstrating
     your system, this portion will be assumed to be correct if your
     application properly reads from the gyro. You do not need a
     separate application for the lab that only exercises the
     interface. [25]
   * **SUB-TOTAL [25]:**

* Angular Velocity Visualization Application
   * Heading Comment Block (with Partners clearly listed) and Comments
     in the code for ALL FILES including **f3d_gyro.c** and **f3d_gyro.h** [5]:
   * Compiled executable performs as specified in the description [35]:
   * **SUB-TOTAL [40]:**

**Lab Assignment 6 TOTAL [100]:**

