## 1.0) Overview

In this lab, you will be writing a driver for the LCD on your lab
board. This LCD has an ST7735R controller that the STM32 will be
interfacing with to write to the display. The display will be
connected to the STM32 using a SPI link as was done with the gyro. Unlike
the gyro, the LCD is not pre-wired.

You will be developing an application to output data from the gyro on
the LCD. The application will output the data textually and
graphically on the display. 

You will do the following in this lab:

* Test the effects of using printf as a debugging tool.
* Read Chapter 7 of the lab manual which covers the LCD in detail.
* Wire the LCD to the STM32
* Write initialization code to: 
  * Configure I/O Pins
  * Configure the SPI2 peripheral
* Evaluate the programmable delay function. 
* Evaluate functions that read and write bytes from the SPI link.
* Evaluate the configuration sequence to the LCD to enable operation. 
* Evaluate functions to allow the following screen operations
  * Fill with a solid color
  * Pixel set/clear
  * Character output
* Create an application that renders the three channels of gyro data
  (X,Y,Z) on the LCD both textually and graphically. You will be
  given considerable latitude in your approach to solving this
  problem so this is an opportunity for creativity.

## 1.1) Important Notes

* To allow you to focus more on the key elements of the lab, I have provided
a considerable amount of code. In some spots I have removed code and
included a comment and explanation about the code that you need to add. 
You will notice that the comments included in the part of the lab guide
you should go to for directions (e.g. 4.2.3). 

**WARNING**

* We are using a new version of the LCD display this semester.  For reasons only known to some
anonymous designer, the bit order for colors has changed.  
* Blue  : bits 15..11
* Green : bits 10..5
* Red   : bits 4..0

For example, the encoding of a dark blue pixel is now 0xF800 and the encoding of a dark red pixel is
now 0x001F.  The constants in the supplied code for the sample colors have been modified to reflect this
change.  

## 2.0) Resources

* [C335 Lab Manual p 97-109](docs/c335_lab_manual.pdf): Chapter 7
  contains important information about the LCD display. While the
  wiring and some of the SPI communication libraries will be different
  in this lab, the concepts in the manual are directly applicable.
* [STM32F3 Data Sheet p43-50](docs/F3_datasheet.pdf): The F3 datasheet
  will be useful to determine the alternate function values for the
  SPI pins.
* [STM32F3 Library Documentation](http://www.cs.indiana.edu/~bhimebau/f3lib/html/files.html):
Do I need to explain why this is important? 

## 3.0) Debugging Assignment (printf)

In this section of the lab, you will create a program that analyzes the effects of using 
printf as a debugging tool. You will need to have use UART and LED for this portion of the
lab. **You should only spend about 30 minutes on this.**

### 3.1) Where to put the code
As far as where to put this code, I would recommend making a new directory call debug_printf
and copy your Makefile, main.c (then delete your main function), and newlib_stubs.c files from Lab6 into it. 
##### ***HINT: You are going to need the following in your Makefile*** 
* main.o 
* f3d_uart.o 
* f3d_usr_btn.o 
* f3d_led.o
* newlib_stubs.o 
* stm32f30x_rcc.o 
* stm32f30x_gpio.o
* stm32f30x_usart.o

### 3.2) Make the test
As mentioned above, you have been tasked with making an analysis of printf. Design a program where an led turns
on and off in an infinite loop, then design a program where the same led turns on and off but with several calls to printf in 
between turning the led on and off. If you want style points (which are in no way equivalent to extra credit), allow the user
to toggle between the two types of led strobes with the user button.

### 3.3) Turning it in    
Please push this directory to your CS-FALL-2016 git hub repository. We are expecting that the code has the Comment Header Block and is commented appropriately. **NOTE: This is worth 20 points.**  


## 4.0) Pin Wiring and Configuration: **f3d_lcd_sd.c: f3d_lcd_sd_interface_init()**
Please download these files and put them in their respective directories<br>
Driver [f3d_lcd_sd.c] (resources/f3d_lcd_sd.c) <br>
Lab7 [Makefile] (resources/Makefile) [main.c] (resources/main.c)

Unlike the gyro, wiring will be required to connect the LCD with the
STM32. Below is a table of the connections. Please get wires from your
AI and make these connections. **Please note that PB9 is on the right
side of the STM32 while all of the other connections are on the
left. Also, you do not need to connect 5V or GND. These pins are
connected through the circuit board.**

### 4.1) Pin Wiring
| STM32 Pin | LCD Pin | Pin Mode | Comment | 
|:-----:|:----------:|:---------:|:-------:|
| PB9 | RS | OUT | |
| PB10 | RESET | OUT | |
| PB11 | BKL | OUT | |
| PB12 | CS  | OUT | |
| PB13 | SCK | AF | SPI2 | 
| PB14 | MISO | AF | SPI2 | 
| PB15 | MOSI | AF | SPI2 | 

### 4.2) [Write] Pin Configuration: **f3d_lcd_sd.c: f3d_lcd_sd_interface_init()**

For the next section, you may find the [STM32F3 Data Sheet p43-50](docs/F3_datasheet.pdf), the
[GPIO Documentation](http://www.cs.indiana.edu/~bhimebau/f3lib/html/group__GPIO.html), and the 
intializations in the previous labs helpful. 

#### 4.2.1) GPIO Mode
Be sure to select the correct GPIO mode for each of the pins as specified by the 
table above.

#### 4.2.2) Configure Alternate Functions 
Be sure to select the correct alternate functions for the different pins. 

#### 4.2.3) Intialize the pins
Intialize the pins!

## 5.0) Complete the SPI2 Configuration: **f3d_lcd_sd.c: f3d_lcd_sd_interface_init()**
We want to communicate on SPI link 2 (SPI2). Be sure to make the necessary additions to get
it up in running. Consult the code from the gryo lab to help guide you through the process.


#CHECKPOINT 
Let's make sure all of your initializations are correct. When you **make download**
the LCD screen should turn red. If not, start back at the beginning of section 4 and 
double check your initializations.

## 6.0) [Understand] Programmable Delay: **f3d_delay.c: delay()** 

We have created a parameterizable function that will take an integer number of
milliseconds as an argument and produces a delay for this interval. A similar 
function was used in [Lab4 section5](https://github.iu.edu/SOIC-Computer-Structures/Fall-2013/wiki/Lab4).
The parameter is the number of milliseconds that you want to delay. 

```c
void delay(int count) {
  while (count-- > 0) {
    int i = 10000; 
    while (i-- > 0) {
      asm("nop");/* This stops it optimizing code out */
    }
  }
}
```
## 7.0) [Understand] Pin Macros: **f3d_lcd_sd.h**

Macros need to be provided that can set and clear the GPIO pins that
were initialized in 4.2. These Macros have been provided for you, but it is
important that you understand them when analyzing the other communication functions, because they are used to set individual pins high/low to signal transmission of data to the screen.

| Pin    | Macro Name | Pin State |
|:------:|:-------:|:----------:| 
|PB10 | LCD_RESET_ASSERT() | Reset |
|PB10 | LCD_RESET_DEASSERT() | Set |
|PB11 | LCD_BKL_ON() | Reset |
|PB11 | LCD_BKL_OFF() | Set |
|PB12 | LCD_CS_ASSERT() | Reset | 
|PB12 | LCD_CS_DEASSERT() | Set |
 

## 8.0) [Understand] LCD Initialization: **f3d_lcd_sd.c: LCD Initialization and SPI R/W Functions**
Functions that perform the transmission of SPI data to the
LCD. There are low level functions that read/write bytes and short
ints to the spi link. There are also read/write functions which tailor
the transfer for the LCD.

* Low Level Functions: Read Chapter 6 (p. 87-90) in the lab manual for more information on spiReadWrite and spiReadWrite16. 

```c
int spiReadWrite(SPI_TypeDef *SPIx,uint8_t *rbuf,const uint8_t *tbuf, int cnt, uint16_t speed);
int spiReadWrite16(SPI_TypeDef *SPIx,uint8_t *rbuf,const uint16_t *tbuf, int cnt,  uint16_t speed);
```

* LCD Communication Functions: Read Chapter 6 (p99-101) in the lab manual for more information on the LcdWrite functions. 

```c
static void LcdWrite(char dc,const char *data,int nbytes);
static void LcdWrite16(char dc,const uint16_t *data,int cnt);
```

* LCD Init Functions:

This function calls the low level initialization functions and then writes configuration to the LCD to set parameters on the device. 

```c
void f3d_lcd_init(void);
```

### 9.0) [Understand] LCD Drawing Functions **f3d_lcd_sd.c: Drawing Functions**

Functions have been provided that provide the following features on the device. 

* *f3d_lcd_fillScreen*: Write a color to the display
* *f3d_lcd_drawPixel*: Pixel Set/Clear
* *f3d_lcd_drawChar*: Write a character to the screen at a defined location
* *f3d_lcd_drawString*: Write a group of characters to the screen. 

### 9.1) [Compare] f3d_lcd_fillScreen()

The implementation of fill screen that is given originally has two nested loops, which act to draw a single pixel at a time. Intuitively, a more efficient route would be to push larger blocks of color to the screen. Copy the following function into your driver file, and then use the Salae logic analyzer to explain why this new fillScreen function is faster. The last lab report question also asks for the difference in speed between the two, so make sure to take note of that information. After you have completed your testing, replace the one pixel at a time version with this new fillScreen.

```c
void f3d_lcd_fillScreen2(uint16_t color) {
  uint8_t y;
  uint16_t x[ST7735_width];
  for (y = 0; y < ST7735_width; y++) x[y] = color;
  f3d_lcd_setAddrWindow (0,0,ST7735_width-1,ST7735_height-1,MADCTLGRAPHICS);
  for (y=0;y<ST7735_height; y++) {
    f3d_lcd_pushColor(x,ST7735_width);
  }
}
```

### 10.0) [Write] Gyro LCD Display Application **main.c**

Initialize the LCD and use the drawing functions to write the gyro
data to the LCD. Your application should utilize both textual and
graphical display of the data. A simple graphical display might be a
bar chart representing the data for each axis. Use your imagination as
creativity solutions are definitely welcome!
**Hint: You may want to get uart in your Makefile**

## 11.0) Scoring and what to turn in

* Lab Report (report.txt): 
**EACH PARTNER SUBMITS OWN, UNIQUE VERSION.**  Properly formatted
   * Each question is worth 3 points
       * Discuss the advantages and disadvantages of printf debugging? Note: there is no right answer to this, we are just looking for your thoughts on the issue
       * Explain why the spiReadWrite function is called inside a higher level peripheral function (the lcdWrite function).
       * Why does LCD_CS_DEASSERT() do? Why is it important?
       * Explain how the character data from the ASCII array in **glcdfont.c** gets converted to pixels. 
       * Give the exact timing difference between the two versions of f3d_lcd_fillScreen, from the Salae analyzer, and explain why the new function is faster.
   * Include a logic analyzer screen shot of drawing to the LCD [5]
   * Difficulties [5]:
   * **SUB-TOTAL [25]:**

* debug_printf:
   * Heading Comment Block and comments in the code [5]:
   * Compiled executable performs as specified in the description [15]:
   * **SUB-TOTAL [20]:**

* Pin/SPI  Initialization: 
  * GPIO/SPI Initialization [10]
  * **SUB-TOTAL [10]:**

* Gyro LCD Display Application 
   * Heading Comment Block (with Partners clearly listed) and Comments
     in the code for ALL FILES [5]:
   * Compiled executable performs as specified in the description [40]:
   * **SUB-TOTAL [45]:**

**Lab Assignment 7 TOTAL [100]:**


