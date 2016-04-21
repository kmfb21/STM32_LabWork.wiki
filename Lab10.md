## 1.0) Overview

In this lab, you will be working with a provided SD card connected to your lab
board though the back of the LCD. As we move toward the final project
of a video game, access to removable storage will provide us with
flexibility and data volume not possible in the STM32's internal
flash. The SD card uses SPI which is helpful because the primitive SPI
functions written for the LCD will work for this device as well! The
only difference is the additional chip select for the SD card that
will need to be connected and initialized.

You will develop an application that takes 3 images of your choice
stored on the SD card and displays them on the LCD. You will move
between the images using the nunchuk's joystick. Additionally, the
board should detect whether the display is in portrait or landscape
mode and rotate the image accordingly.

You will do the following in this lab:

* Read Chapter 8 of the lab manual which covers the SD card in detail. **PLEASE READ**
* Wire the chip select for the SD card.
* Add code to setup the CS pin and macros that the file system code will set the pin high and low. 
* Integrate code used to manage transactions with the file system on the SD card.
* Read and write a simple text file.  
* Develop functions to read and display images from the SD cards. 
* Create an image display application. 

## 2.0) Resources

* [C335 Lab Manual (SD Card) p111-122](docs/c335_lab_manual.pdf): Chapter 8
  contains important background information on the functionality of an
  SD card along with information on the FAT (file allocation table)
  file system. 
* [STM32F3 Data Sheet p43-50](docs/F3_datasheet.pdf): The F3 datasheet
  will be useful to determine the alternate function values for the
  two I2C pins.
* [C335 Lab Manual (BMP Images) p185-188](docs/c335_lab_manual.pdf):
  Chapter 12 details how direct memory access transactions can be used
  to accelerate access to devices such as the LCD and the SD
  card. However, for the purpose of this lab, we are going to focus
  on the section related to managing bmp images.

## 3.0) Things to read

It is highly recommended that you understand the following things before continuing with the lab:

####The BMP file format 
  * The file header
  * How to make a BMP file using terminal 
####SD CARDS
  * The FAT file system
  * How to reformat an SD CARD 

####COLOURS
  * How to convert colours read from the SD CARD to the colour format of the board.

**It is inevitable that you will corrupt your file system on the SD. Be sure to develop a nice way of reformatting quickly.**  

## 4.0) Pin Wiring and Configuration: 

Most of the wiring for the SD card is shared with the LCD. You should
only need to add a single wire for the SD card chip select which will
be defined as a GPIO output.

### 4.1) Pin Wiring

| STM32 Pin | SD Card | Pin Mode |
|:-----:|:----------:|:---------:|
| PB8 | SD_CS | OUTPUT |

### 4.2) [Write] Pin Configuration: **f3d_lcd_sd.c: f3d_lcd_sd_interface_init()**

Add initialization code to this GPIO pin to the lcd/sd card initialization function. 

### 4.3) [Write] Set/Clear Macros **f3d_lcd_sd.h**

To make the code more general, the fat file system library expects macros called the following macros. 

* SD_CS_HIGH() 
* SD_CS_LOW()


**Lab Report Question**

    * Q1.) What are we doing here and how does it relate to what we know about SPI?

## 5.0) Preparing your SD card

You should have received a microSD card and SD card carrier from your
AI. Insert the microSD card into the SD card carrier. You should be
able to read the card from your Linux machine. Add a file to this card
named **message.txt** filed with some text of your choice.

If you SD card will not mount on the Linux workstation, you can try to
format the card on your windows/mac/linux machine. (You do not have access to the formatting commands for obvious reasons) Make sure to format it with one 
of the FAT file system variants (they are all backwards compatible). If you are 
still having problems please contact your AI for assistance.

## 6.0) Helper functions

You have been provided with functions to read the real-time clock and
a function that will provide delays that are shorter than 1mS. This
function uses a hardware timer on the system. We will learn more about
the real time clock and timers in the coming weeks. For now, these
functions will allow us to interact with the SD card.  

### 6.1) [Understand] **f3d_rtc.c: f3d_rtc_init()/get_fattime()**

A realtime clock is a hardware device built into the processor that
keeps track conventional time and date. They typically have provisions
to be powered and clocked separately from the main processor to
conserve power. In the case of our board, the realtime clock have
provisions to be powered off of a watch battery and a separate low
frequencey crystal. However, these features are not currently
connected. For our purposes in this lab, we will set the clock to a
default value and use for stamping writes to the SD card.

The *get_fattime()* function reads the current time from the realtime clock and
encodes it into the format expected by the FAT FS library. 

**You will need to call the initialization function along with your
  other initialization functions.**

### 6.2) [Understand] **f3d_delay.c: f3d_delay_init()/f3d_delay_uS()**

Two new functions have been added to f3d_delay which can be used to
create a delay with a resolution of 1uS with a maximum delay of 1mS.

**You will need to call the initialization function along with your
  other initialization functions.**


**Lab Report Question**

    * Q2.) Explain how you might use the *f3d_delay_uS()* function
      within the *delay()* function to replace the delay loop
      below. What would you expect to be the advantage of using a
      timer over a delay loop?

```c
    while (i-- > 0) {
      asm("nop");/* This stops it optimising code out */
    }
```

## 7.0) Fat File System Driver

A directory named *ff9b* has been provided in your lab template
directory. This code uses our low level SPI code such as
*spiReadWrite()* to read from the display. Read chapter 8 in the lab
manual for more detail on how the fat file system is organized.

**main.c** includes code to read and write from the SD card. You should see output that looks like the following: 

```bash
Reset

Open an existing file (message.txt).

Type the file content.
Here it is ... 


Close the file.

Create a new file (hello.txt).

Write a text data. (Hello world!)
14 bytes written.

Close the file.

Open root directory.

Directory listing...
      17  MESSAGE.TXT
      14  HELLO.TXT
   <dir>  TRASH-~1
```

If something is not set up correctly or your card is not plugged into
the system, you might get an error message such as the following: 

```bash
Reset

Open an existing file (message.txt).
Failed with rc=3.
```

Here is a more extensive list of error codes from
lab10/ff9b/src/ff.h.


```c 
typedef enum {
	FR_OK = 0,				/* (0) Succeeded */
	FR_DISK_ERR,			/* (1) A hard error occurred in the low level disk I/O layer */
	FR_INT_ERR,				/* (2) Assertion failed */
	FR_NOT_READY,			/* (3) The physical drive cannot work */
	FR_NO_FILE,				/* (4) Could not find the file */
	FR_NO_PATH,				/* (5) Could not find the path */
	FR_INVALID_NAME,		/* (6) The path name format is invalid */
	FR_DENIED,				/* (7) Access denied due to prohibited access or directory full */
	FR_EXIST,				/* (8) Access denied due to prohibited access */
	FR_INVALID_OBJECT,		/* (9) The file/directory object is invalid */
	FR_WRITE_PROTECTED,		/* (10) The physical drive is write protected */
	FR_INVALID_DRIVE,		/* (11) The logical drive number is invalid */
	FR_NOT_ENABLED,			/* (12) The volume has no work area */
	FR_NO_FILESYSTEM,		/* (13) There is no valid FAT volume */
	FR_MKFS_ABORTED,		/* (14) The f_mkfs() aborted due to any parameter error */
	FR_TIMEOUT,				/* (15) Could not get a grant to access the volume within defined period */
	FR_LOCKED,				/* (16) The operation is rejected according to the file sharing policy */
	FR_NOT_ENOUGH_CORE,		/* (17) LFN working buffer could not be allocated */
	FR_TOO_MANY_OPEN_FILES,	/* (18) Number of open files > _FS_SHARE */
	FR_INVALID_PARAMETER	/* (19) Given parameter is invalid */
} FRESULT;
```
## 8.0) [Write] Image Display Application

Write an application that displays at least 3 images from your SD card
on the system LCD. Based on board accelerometer data, the images
should display in the correct orientation (portrait/landscape) for the
current position of the board. If the user changes the orientation of
the board, the image should be updated to the current orientation.

It should be possible to change the images from the nunchuk. You are
free to determine how you would like to approach this portion. Here
are a few ideas for starters ... 

* use nunchuk buttons to advance forward and backward. 
* joystick/buttons to select an forward/backward button on the display. 
* accelerometer to detect a swiping motion

Review this section on creating and using BMP images in the c335 lab
manual: [C335 Lab Manual (BMP Images) p185-188](docs/c335_lab_manual.pdf)

* **Lab Report Questions**

	* Q3.) Read chapter 12 in the lab manual which covers DMA (direct
      memory access). Why might DMA be important in improving the
      performance of your image display application?

	* Q4.) Research the FAT file system and describe the function of
      the file allocation table. Explain how the corruption of an
      entry in the table can cause part of a file to be lost.

	* Q5.) What is the difference between FAT16 and FAT32? 

## 9.0) Scoring and what to turn in

* Lab Report (report.txt) 
**EACH PARTNER SUBMITS OWN, UNIQUE VERSION.**  Properly formatted
   * Difficulties [5]:
   * What did you learn [5]:
   * Answers to 5 questions in the lab. [20]
   * **SUB-TOTAL [30]:**

* SD CARD CS Pin Initialization and macros: 
  * GPIO Initialization [10]
  * **SUB-TOTAL [10]:**

* Image Display Application [60]
   * **SUB-TOTAL [60]:**

**Lab Assignment 10 TOTAL [100]:**


