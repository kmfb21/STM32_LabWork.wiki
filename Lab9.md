## 1.0) Overview
In this lab, you will be working with everyone's favourite debugging method: GDB!
We have given you some broken code and will show you some of the most 
important features of GDB.
 
After absorbing all of this awesome GDB knowledge, 
you will be working with the I2C communication link that
you set up last week. You will adding the best peripheral to the I2C link: the nunchuk! 
The nunchuk has a joystick, 3 axis accelerometer, and two buttons (c and z).

You will then be developing an application that will cycle between your
graphical displays from the sensors (gyro, STM
board tilt angle, compass heading, and nunchuk tilt angle). You will
navigate between the different screens using the nunchuk joystick and
the two buttons. As with the LCD lab, you will be given significant
latitude in how you accomplish this objective.

You will do the following in this lab:

* Familiarize yourself with some of the most useful features of GDB. 
* Read Chapter 9 of the lab manual which covers the Wii Nunchuk in detail.
* Wire the nunchuk to the STM32. 
* Understand the nunchuk initialization and learn more about the I2C link. 
* Understand how we read data from the nunchuk.
* Create a graphical application to display the data of the magnetometer, accelerometer, 
nunchuck accelerometer, and the gyroscope. 

## 2.0) Resources

* [C335 Lab Manual p 123-137](docs/c335_lab_manual.pdf): Chapter 9
  contains important information about the I2C communication protocol
  and the Wii nunchuk. While the wiring and some of the I2C
  communication libraries will be different in this lab, the concepts
  in the manual are directly applicable.
* [STM32F3 Data Sheet p43-50](docs/F3_datasheet.pdf): The F3 datasheet
  will be useful to determine the alternate function values for the
  two I2C pins.
* [STM32F3 I2C Library Documentation](http://www.cs.indiana.edu/~bhimebau/f3lib/html/stm32f30x__i2c_8c.html):
  You will likely use other areas of the documentation (GPIO, etc) to
  complete the lab. However, you will focus on the functions in this
  library.
* [Tilt Angle Application Note](docs/CD00268887.pdf): This application
  describes how to utilize an accelerometer to compute tilt angle.
* [Compass Heading Application Note](docs/LSM303DLH-compass-app-note.pdf):
  This application note describes how to use the data from
  an accelerometer/magnetometer to compute the compass heading. The
  LSM303DLH is the same component that is used on the F3 board.
* [Accelerometer/Magnetometer Data Sheet](docs/DM00027543.pdf):
  This datasheet might be useful for background on the functionality of this F3 board component

## 3.0) GDB 

For this section, we will be debugging this code: [DOWNLOAD_HERE](resources/lab9/lab9_debugg.tgz). Be sure to
put this in your CS-SPRING-2015 directory.

In addition to that, [here](http://darkdust.net/files/GDB%20Cheat%20Sheet.pdf) is a good GDB cheat sheet. 

Here are the major focuses: 
* Setting up gdb on a target
* Learning basic commands
* Learning about breakpoints
* Learning how to inspect variables
* Learning how to print registers 

### 3.1) Setting up gdb on the STM

Open up two terminal windows. On one, type in the following command:

```bash
~]$ st-util
2013-10-03T10:53:39 INFO src/stlink-common.c: Loading device parameters....
2013-10-03T10:53:39 INFO src/stlink-common.c: Device connected is: F3 device, id 0x10036422
2013-10-03T10:53:39 INFO src/stlink-common.c: SRAM size: 0xa000 bytes (40 KiB), Flash: 0x40000 bytes (256 KiB) in pages of 2048 bytes
Chip ID is 00000422, Core ID is  2ba01477.
KARL - should read back as 0x03, not 60 02 00 00
init watchpoints
Listening at *:4242...
```
Using the other window, **make** the .elf file in the lab9_debugg folder and run the following command

```bash
$ arm-none-eabi-gdb lab9_debugg.elf 
```

Now establish a connection to your target. 

```gdb
(gdb) target extended-remote :4242
```
Load the program into the flash with the following command. This is actually how the downloader that you have been using works. It does all of these steps in the background. 

```gdb
(gdb) load
```
Now we are going to open up TUI mode by pressing the following key strokes **CTRL-X a.**

### 3.2) Stepping through program.

As you can see, we are currently in a startup assembly file related to moving the 
code onto the board. It should look something like this. 

```gdb
   ┌──/l/arm2/STM32F3-Discovery_FW_V1.1.0/Libraries/CMSIS/Device/ST/STM32F30x/So
   urce/Templates/gcc_ride7/startup_stm32f30x.s                               
   │69          .section  .text.Reset_Handler                                  
   │70        .weak  Reset_Handler                                             
   │71        .type  Reset_Handler, %function                                  
   │72      Reset_Handler:                                                     
   │73                                                                         
   │74      /* Copy the data segment initializers from flash to SRAM */        
  >│75        movs  r1, #0                                                     
   │76        b  LoopCopyDataInit                                              
   │77                                                                         
   │78      CopyDataInit:                                                      
   │79        ldr  r3, =_sidata                                                
   │80        ldr  r3, [r3, r1]                                                
   │81        str  r3, [r0, r1]                                                
   │82        adds  r1, r1, #4                                                 
   │83                                                                        
   │84      LoopCopyDataInit:                                                  
   └───────────────────────────────────────────────────────────────────────────┘
extended-r Thread <main> In: Reset_Handler             Line: 75   PC: 0x800fb54 
(gdb) 

```
But we do not want to navigate through an assembly file we did not write, so we can 
use the following series of commands to move to our main function.

```gdb
(gdb) b main
```
b sets a breakpoint at our main function

```gdb
(gdb) cont
```
cont continues to the next breakpoint

Now your terminal should look something like this:

```gdb
┌──main.c───────────────────────────────────────────────────────────────────┐
   │28      #include <stm32f30x.h>  // Pull in include files for F30x standard 
   │29      #include <f3d_uart.h>   //Pull in include file for the local driver
   │30      #include <string.h>  //included for strlen()                       
   │31      #include <stdio.h>    //Pull in include file for the library       
   │32                                                                         
   │33      void encryptStr(char*, char*, char*);                             
   │34                                                                         
B+>│35      int main(void) {                                                   
   │36        setvbuf(stdin, NULL, _IONBF, 0);                                 
   │37        setvbuf(stdout, NULL, _IONBF, 0);                                
   │38        setvbuf(stderr, NULL, _IONBF, 0);                                
   │39        //init uart                                                      
   │40        f3d_uart_init();                                                 
   │41        //reset button                                                   
   │42        printf("Reset\n");                                               
   │43                                                                         
   │44        char* xPhrase = "whatsup";                                       
   └───────────────────────────────────────────────────────────────────────────┘
extended-r Thread <main> In: main                      Line: 35   PC: 0x8000434 
(gdb) breakpoint main
Breakpoint 1 at    0x8000434: file    main.c,    line 35.
(gdb) continue
Continuing.
Note: automatically using hardware breakpoints for read-only addresses.
Breakpoint 1, main () at main.c:35
(gdb) 

```
###THIS IS FOR A GRADE Checkpoint 1

In order to ensure that you are completing the gdb activity, we are asking that you do the following:

* Type in the following command that prints out the register data.
```gdb
(gdb) info r
```
* Copy and paste the output data to a **gdb.txt** (Make sure you get all 16 registers because you may have to continue through)
* Label this register printout GDB checkpoint 1 in your gdb.txt.

Now we can step through the program using the following command:

```gdb
(gdb) step
```
### 3.3) Finding the bug

It would seem that the for loop in **encryptStr(char*, char*)** is causing the problems here. Lets
try and set a breakpoint inside the for loop and see what is going on. 

```gdb
(gdb) b 63
```

Now continue to this line.

```gdb
(gdb) cont
```
We are now in the for loop. Using **step and continue**, make your way through the for loop. If you would like to inspect i, you must do it on line 62 because it is optimized out after that (this is where steps come in).

Use the following command on line 62 to inspect i (you can inspect any variable with the command p).

```gdb
(gdb) p i
```

**THIS IS FOR A GRADE Checkpoint 2**

* Every time we continue to a breakpoint, a "breakpoint status" is returned.
* Note how the value of the variable key, phrase and ncrypt change as we go through the loop.
* Copy the last "breakpoint status" before the code breaks and place it in the gdb.txt file.
  
## 4.0) Pin Wiring and Initialization: **f3d_i2c.c: f3d_i2c1_init()**

Please download the file and put in the respective directory<br>
Driver: [f3d_nunchuk.c] (resources/lab9/f3d_nunchuk.c)

In this section, we will wire the nunchuk to the STM32 F3 Discovery Board, learn about the initialization of the nunchuk, and how we read data from the nunchuk.


 

### 4.1)[Connect] Pin Wiring
| STM32 Pin | Nunchuk Pin | Pin Mode | Comment | 
|:-----:|:----------:|:---------:|:-------:|
| PB6 | Clk | AF | I2C1 |
| PB7 | Data | AF | I2C1 |

The nunchuk controller ports are located at the bottom of the board and the corresponding 
nunchuk pins are located just next to the controller port.
  
### 4.2) [Understand] **f3d_nunchuk.c: f3d_nunchuck_init()**
Similar to f3d_accel_init() and f3d_mag_init(), we write the initial values to
configure the peripheral.

```c
// Use for 3 party nunchuks like we have in the lab
  f3d_i2c1_write(NUNCHUK_ADDRESS,0xf0,&buf); 
  f3d_i2c1_write(NUNCHUK_ADDRESS,0xfb,&buf2);
```  
**Lab Question**

Q1) In previous labs, adding a peripheral has required pin initializations. Why were able to add 
the nunchuk without initializing anything? 

### 5.0) [Understand] Reading from the nunchuk
The I2C read/write functions are implementing the protocol to communicate across this I2C link. The accelerometer and magnetometer use the standard read/write
functions. The nunchuk has some peculiarities that made it necessary
to create a special read function **f3d_i2c.c: f3d_i2c1_read_nunchuk(uint8_t device, uint8_t* buffer, uint16_t numbytes)**.

#### 5.1) [Understand] **f3d_i2c.c: f3d_i2c1_read_nunchuk(uint8_t device, uint8_t* buffer, uint16_t numbytes) 

Go through the code in both the **f3d_i2c1_read_nunchuk** and **f3d_i2c1_read** functions and answer the following question.  

**Lab Question**

Q2) What are the major differences between these two functions and what does that imply about communicating with the nunchuk?

#### 5.2) [Understand] **f3d_nunchuk.h: nunchuk_t**

```c
typedef struct nunchuk_data { 
  unsigned char jx;
  unsigned char jy;
  unsigned short ax;
  unsigned short ay;
  unsigned short az;
  unsigned char c;
  unsigned char z;
} nunchuk_t; 
```

**Lab Question**

Q3) What do all of these variables correspond to in the nunchuk? **Hint: It may be best to answer this question after the checkpoint**

#### 5.3) [Understand] f3d_nunchuk.c:f3d_nunchuk_read(nunchuk_t *n)

Here is the function that takes in a pointer to a nunchuk_t and fills it will the 
data from the physical nunchuk. This is also where the **f3d_i2c1_read_nunchuk** function is called.

```c
//from f3d_nunchuk_read
  switch (data[5] & 0x03) {
  case 2:
    n->z = 1;
    n->c = 0;
    break;
  case 1:
    n->z = 0;
    n->c = 1;
    break;
  case 0:
    n->z = 1;
    n->c = 1;
    break;
  case 3:
    n->z = 0;
    n->c = 0;
    break;
  }

``` 
**Lab Question**

Q4) Explain the code above.

## Checkpoint: testing the nunchuk

Make an application that reads the nunchuck data and prints each member of nunchuk_t out to SerialT.
It is important to observe the ranges of the joystick directions and what happens when the buttons 
are pressed.   

## 6.0) [Write] Enhanced Display Application

Create an application that will cycle between the following graphical displays of
data synthesized from the sensors: 

* The gyro display application from Lab7
* The board tilt angle from Lab8
* The compass heading from Lab8
* The nunchuck tilt angle using the nunchuk's accelerometer (new to this lab)
 
You will navigate between the different screens using the nunchuck joystick and the two buttons. 
As with the LCD lab, you have significant latitude in how you accomplish
this objective. Listed below are some minimum requirements related to the nunchuk. 

**Minimum Requirements for nunchuk joystick/button navigation**

* Moving the joystick left or right changes to the previous or next 
display in the sequence respectively.
* Press the C or Z buttons changes the display to the previous or next displays (though for this, it does
not matter which button does what).
* Each display should be clearly labelled as to what data we are looking at.

In addition to adding the nunchuk tilt angle display and having the nunchuk navigate between 
the different displays, you will be graded on the performance of your application. At this time, 
you only have one performance requirement: **You should only rewrite the entire screen when the 
screen changes to another graphical display** 



## 7.0) Scoring and what to turn in

* Lab Report (report.txt) 
**EACH PARTNER SUBMITS OWN, UNIQUE VERSION.**  Properly formatted
   * Difficulties and What did you learn [4]
   * Answers to 4 questions in the lab(4 points each). [16]
   * **SUB-TOTAL [20]:**

* GDB Information (gdb.txt)
**EACH PARTNER SUBMITS OWN VERSION OF SAME INFO**
	* GDB checkpoint 1 [10]
    * GDB checkpoint 2 [10]
	* **SUB-TOTAL [20]:**

* Final Gyro LCD Display Application [60]
   * **SUB-TOTAL [60]:**

**Lab Assignment 9 TOTAL [100]:**

##More Information About I2C bus transfers.

The I2C involves the following steps. Many of the steps involve data
being read or written programmatically. However, some steps such as
acknowledgement and multiple byte handled automatically by the I2C
peripheral hardware. A STM32 peripheral library function named
"I2C_TransferHandling":http://www.cs.indiana.edu/~bhimebau/f3lib/html/group__I2C.html#ga4ea3fec0b966564f8d45e5620384a96a
manages the state of the I2C peripheral. 

This diagram shows the I2C bus transfers for the different types of transactions. 
[[images/protocol.001.jpg]]

* **ST:** The start bit signifies the start of a bus transaction. It is generated by the I2C peripheral.  
* **RS:** Restart is a start bit that comes within the middle of a transaction. This allows the master to change from a write transfer to a read transfer within a single transaction with stopping and restarting. We will use this capability to write the address of the register that we would like to read from and then switch to a read transaction to pull over the data.  
* **Device|R:** I2C Device Address (Accel=0x32, Mag=0x3C). The address is shifted up by one bit and a R/W bit i s appended (read=1, write=0). The STM32 I2C peripheral handles this operation. 
* **Ack/Nack:** a device pulls the SDA line low to acknowledge the receipt of a byte of data. To end multiple byte read, the master will Nack (not-acknowlege) to signify that the transfer is over. 
* **M|Reg:** Specific register within the accel or mag that is going to be written or read. If the intent is to handle multiple bytes, then the MSB of the register number needs to be set programatically.
* **Data:** One byte is transferred at a time and acknowledged. 
* **SP:** The Stop bit is generated by the I2C hardware. The read and write routines will test for the transmission of this bit to signify that the transaction is complete. 


