## 1.0) Overview

In this lab, you will be working with an I2C communication link that
will allow data to be collected from the onboard accelerometer and
magnetometer (measures earth's magnetic field). These devices are
packaged together on the F3 board (meaning they require no wiring).

You will be writing drivers to bring up the I2C link. This type of
synchronous serial link is more flexible in regards to adding devices, but it 
is more complex to set up. For this reason, much of the set up code
will be provided to allow you to focus on the application that
utilizes the data from the link. You will only be responsible for the GPIO Pin 
initializations.

You will be developing an application that will be able to alternate between the 
displays of accelerometer and magnetometer data. You will
navigate between the two different screens using the user button. 
As with the LCD lab, you will be given significant
latitude in how you accomplish this objective. There will be more information on
the specific requirements later in the lab. 

You will do the following in this lab:

* Write initialization code to configure the I2C Pins.
* Evaluate code to set up the I2C link.
* Evaluate functions that read and write bytes from the I2C link.
* Evaluate code to configure and read from the accelerometer and magnetometer.
* Develop functions to utilize sensor data to compute tilt angle and compass heading.
* Create an graphical application to display the data. 
* As in Lab7, there will be questions to be answered along the way.   

## 2.0) Resources

* [C335 Lab Manual p 123-137](docs/c335_lab_manual.pdf): Chapter 9
  contains important information about the I2C communication protocol. While the 
  wiring and some of the I2C communication libraries will be different in this lab, 
  the concepts in the manual are directly applicable. There is a lot of information
  about the Wii Nunchuk in this section as well. Although you can skip over it for this lab,
  we will setting up the Nunchuk next week. 
* [STM32F3 Data Sheet p43-50](docs/F3_datasheet.pdf): The F3 datasheet
  will be useful to determine the alternate function values (I2C) for the
  two GPIO pins.
* [STM32F3 I2C Library Documentation](http://www.cs.indiana.edu/~bhimebau/f3lib/html/stm32f30x__i2c_8c.html):
  You will likely use other areas of the documentation (GPIO, etc) to
  complete the lab. However, you will focus on the functions in this
  library.
* [Tilt Angle Application Note](docs/CD00268887.pdf): This application
  describes how to utilize an accelerometer to compute tilt angle.
* [Compass Heading Application Note](docs/LSM303DLH-compass-app-note.pdf):
  This application note describes how to use the data from
  anaccelerometer/magnetometer to compute the compass heading. The
  LSM303DLH is the same component that is used on the F3 board.
* [Accelerometer/Magnetometer Data Sheet](docs/DM00027543.pdf):
  This datasheet might be useful for background on the functionality of this F3 board component.

## 3.0) [Write] Initializing I2C

Please download these files and put them in their respective directories<br>
Driver:
* [f3d_i2c.c](resources/Lab8/f3d_i2c.c)
* [f3d_mag.c](resources/Lab8/f3d_mag.c)
* [f3d_accel.c](resources/Lab8/f3d_accel.c)

Lab8:
* [Makefile](resources/Lab8/Makefile)
* [main.c](resources/Lab8/main.c)

### 3.1) **f3d_i2c.c: f3d_i2c_init():** GPIO Pin Configuration

Use the following table as your guide for how to configure you Pins.

| STM32 Pin | Pin Mode | Comment | 
|:-----:|:---------:|:-------:|
| PB6 | AF | I2C1 |
| PB7 | AF | I2C1 |

We are going to keep all of the members of the GPIO_InitStructure the same as the 
previous labs. Meaning that the PuPd, Speed, and OType are all the same as the previous labs. 
Be sure to initialize you structure when you are done!

**Q1)** The accelerometer/magnetometer comes pre-wired on the STM board. Open up the the [Data Sheet](docs/DM00027543.pdf) and find the page with the **Pin Descriptions**. How many pins does it have? List the pins and their names. Next find the electrical specifications under the **Electrical Characteristics** section. How many volts (Vdd) are required to power the accelerometer/magnetometer? The accelerometer/magnetometer is sitting somewhere on the STM board. Try to find it and describe where it is.

## 4.0) [Understand] Functions in **f3d_i2c.c**

### 4.1) **f3d_i2c1_init()**

This setup has been provided. This configuration sets the I2C link to use 7-bit 
addressing and run at 100khz. Make sure that you review chapter 9 in the lab manual 
for more information on I2C in addition to understanding how this particular I2C link
is configured.

### 4.2) **f3d_i2c1_write(), f3d_i2c1_read()**

These functions implement the protocol used to communicate across the I2C
link. The accelerometer and magnetometer use the standard read/write
functions. You may find it helpful to look at where these functions are called which is 
in the next section.

**NOTE: Next week, we will take a look at a peripheral that does not
use the standard read write functions.** 

## 5.0) [Understand] Sensor Init/Read Functions: **f3d_accel.c , f3d_mag.c**

### 5.1) INIT: f3d_accel.c: f3d_accel_init()        f3d_mag.c: f3d_mag_init() 

Looking at the initialization of the accelerometer and the magnetometer, it is important to 
note the differences between these two functions (mostly the first argument of the call to 
f3d_i2c1_write function). 

**Q2)** Why do we write to the accelerometer/magnetometer before we can read from them? What are the following lines of code doing? **HINT: LOOK AT THE COMMENTS**

```c
 /* f3d_accel.c*/
 value = 0x40|0x07;                 // Normal Power Mode, All Axis Enable (X,Y,Z)
 f3d_i2c1_write(0x32, 0x20, &value); // Accel (0x32), Ctrl Reg1 (0x20) 

 value = 0x08;              // Continuous Update, Little Endian, 2G Sensitivity, High Resolution Mode
 f3d_i2c1_write(0x32, 0x23, &value); // Accel (0x32, Ctrl Reg4  (0x23)

 value = 0x10 | 0x80;               // HPF Cutoff 16, High Pass Filter Normal Mode, AO1/AO1 Disable
 f3d_i2c1_write(0x32, 0x21, &value); // Accel (0x32, Ctrl Reg2  (0x21)
```

```c
 /* f3d_mag.c */
 value = 0x14;                  //Temp sensor disable,30Hz Output Rate 
 f3d_i2c1_write(0x3C, 0x00,  &value); // Mag (0x3C), CRA (0x00) 

 value = 0xE0;                      // +/- 8.1 Gauss Full Scale
 f3d_i2c1_write(0x3C, 0x01, &value); // Mag (0x3C), CRB (0x01)

 value = 0x00;                      // Continuous Conversion
 f3d_i2c1_write(0x3C, 0x02, &value); // Mag (0x3C), MR  (0x23)
```

### 5.2) READ: **f3d_accel.c: f3d_accel_read(float *) f3d_mag.c: f3d_mag_read(float *)**

Be sure to understand the argument that these functions take and how the f3d_i2c1_read functions are called. Again, pay attention to the differences in the two functions. 

**Q3)** What do the following lines of code do? (it is only necessary to explain the accelerometer)

```c
/*f3d_accel.c*/
for (i=0; i<3; i++) {
  raw_data[i]=((int16_t)((uint16_t)buffer[2*i+1] << 8) + buffer[2*i])/(uint8_t)16;
  accel_data[i]=(float)raw_data[i]/1000.0;
}
```

## 6.0) CHECKPOINT: I2C Initialized Correctly
If you have configured the GPIO Pins correctly, you should be able to write a function that prints out the accelerometer and magnetometer data to ensure that it is working correctly.

**Note: When you call the initialization functions for the I2C
  devices, time needs to be provided between talking to the devices to
  allow them to stabilize. You should use your delay function to delay
  a minimum of 10mS between the call to each init function. If you do
  not have these delays or your delay function is not working
  properly, you may find that one of the init functions may become
  "stuck". Here is what we mean.**

```c
  f3d_i2c1_init();
  delay(10);
  f3d_accel_init();
  delay(10);
  f3d_mag_init();
  delay(10);
``` 

## 7.0) [Write] Tilt Angle and Compass Heading Computation

Utilize the application notes from the resources section to use
the sensor data to compute the following values.

* F3 board tilt angle
* F3 board compass heading

** You are not required to provide tilt compensation for your compass, but may do so for extra credit **
**Hint: Analysis of the output of these two sensors is vital to your success on this step**

* **Q4.)** Why might it be necessary to tilt compensate your compass computation?

## 8.0) [Write] Display Application

Design two visualizations. One for the tilt angle of the board and the other for the 
compass heading. Use the user button to switch between these two visualizations 
without breaking.

* **Tilt Angle Visualization**
A bar graph is acceptable for the tilt angle visualization, but since 
you did that in the last lab with the gyro think about other ways to
visualize tilt.

* **Compass visualization**
A bar graph will not work for the compass visualization. The user 
should be able to tell which direction is north, other than that, 
you have the freedom to come up with anything you want.  


## 9.0) Scoring and what to turn in

* Lab Report (report.txt) 
**EACH PARTNER SUBMITS OWN, UNIQUE VERSION.**  Properly formatted
   * Difficulties and What did you learn [4]:
   * Answers to 4 questions [16]:
   * **SUB-TOTAL [20]:**

* Logic Analyzer
   * Screen Shot displaying I2C transaction with the accelerometer [5]
   * **SUB-Total [5]:**

* I2C Pin Initialization: 
  * GPIO Initialization [10]
  * **SUB-TOTAL [5]:**

* Tilt Angle and Compass Heading Computation
  * Heading Comment Block and comments in the code [5]:
  * F3 board tilt angle [5]
  * F3 board compass heading [15]
     *  **(Honors Students Only)** tilt compensate the compass heading. 
  * **SUB-TOTAL [25]:**

* LCD Display Application [45]
   * **SUB-TOTAL [45]:**

**Lab Assignment 9 TOTAL [100]:**
