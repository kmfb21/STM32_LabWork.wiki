## 1.0) Overview

In this lab, you will accelerating the performance of the LCD and SD
card by moving from CPU polling to DMA. Then you will be adding audio
to your system. Your system will be capable of playing a WAV file from
the SD card when you have completed this lab.

You will do the following in this lab:

* Read Chapter 12 and 13 in the [C335 Lab Manual](docs/c335_lab_manual.pdf)
* Re-write LCD/SD card low level SPI handlers to utilize DMA.
* Add driver for timer used as audio timebase. 
* Add driver for Digital-to-Analog Converter (DAC) used to convert bytes to analog voltage for the speaker driver.
* Write audioplayer application which reads a WAV file from SD card and plays it using the timer/DAC.

## 2.0) Resources

* [C335 Lab Manual (DMA) p179-188](docs/c335_lab_manual.pdf): Chapter
  12 contains information on migrating your LCD/SD card SPI handlers
  to DMA. For larger transactions, we are going to see large
  performatnce gains by using DMA. This is especially important when
  writing to the screen or read/writing to the file system.
* [C335 Lab Manual (DMA) p189-200](docs/c335_lab_manual.pdf): Chapter
  13 contains information about using the DAC on the board and writing
  an audio player application.
  
## 3.0) LCD/SD DMA 

At the core of the LCD and SD card driver is the *spiReadWrite* and
*spiReadWrite16* functions. These functions perform the low level
transfer of data. For transfers that are greater than 4 bytes, the is
an advantage of allowing the DMA subsytem to manage these
transactions. The CPU will still poll. However, it will be polling for
the completion of the entire transfer rather than each individual
byte/word.

We will first develop a DMA based transfer function called
xchng_datablock and then we will incorporate this function into the
*spiReadWriteXX* functions.

The functions that are developed in this section will reside in the
file **f3d_lcd_sd.c** in your driver directory.

## 3.1a) Init the DMA clock
Initialize the DMA clock in your LCD init function.
```c
RCC_AHBPeriphClockCmd(RCC_AHBPeriph_DMA1, ENABLE);
```

## 3.1b) xchang_datablock function

This function take a block of data and transfers it using DMA. The
function polls the DMA controller for completion.

**Input Arguments:**

* **SPI_TypeDef *SPIx**: SPI channel to be used. In the case of the LCD/SD card, this will be SPI2. 
* **int half**:
  * 1 = 16 bit data
  * 0 = 8 bit data
* **const void *tbuf**: Pointer to the data to transfer. 0 if there is nothing to send. 
* **void *rbuf**: Pointer to the receive buffer
* **unsigned count**: Length of the data to transfer.

**The function has been provided below. While you are not being asked
  to write this function because of the low level detail, you should
  study this code along with reading chapter of the lab manual to
  understand how it functions. You will be asked to answer questions about this code below.**

```c
static int xchng_datablock(SPI_TypeDef *SPIx, int half, const void *tbuf, void *rbuf, unsigned count) {
  DMA_InitTypeDef DMA_InitStructure;
  uint16_t dummy[] = {0xffff};
  
  DMA_Channel_TypeDef *rxChan;
  DMA_Channel_TypeDef *txChan;
  uint32_t dmaflag;
  
  if (count & 1)
    return -1;
  
  if (SPIx == SPI1) {
    rxChan = DMA1_Channel2;
    txChan = DMA1_Channel3;
    dmaflag = DMA1_FLAG_TC2;
  }
  else if (SPIx == SPI2) {
    rxChan = DMA1_Channel4;
    txChan = DMA1_Channel5;
    dmaflag = DMA1_FLAG_TC4;
  }
  else
    return -1;
  
  DMA_InitStructure.DMA_PeripheralBaseAddr = (uint32_t)(&(SPIx->DR));
  if (half) {
    DMA_InitStructure.DMA_PeripheralDataSize = DMA_PeripheralDataSize_HalfWord;
    DMA_InitStructure.DMA_MemoryDataSize = DMA_MemoryDataSize_HalfWord;
  }
  else {
    DMA_InitStructure.DMA_PeripheralDataSize = DMA_PeripheralDataSize_Byte;
    DMA_InitStructure.DMA_MemoryDataSize = DMA_MemoryDataSize_Byte;
  }
  DMA_InitStructure.DMA_PeripheralInc = DMA_PeripheralInc_Disable;
  DMA_InitStructure.DMA_BufferSize = count;
  DMA_InitStructure.DMA_Mode = DMA_Mode_Normal;
  DMA_InitStructure.DMA_Priority = DMA_Priority_VeryHigh;
  DMA_InitStructure.DMA_M2M = DMA_M2M_Disable;
  
  DMA_DeInit(rxChan);
  DMA_DeInit(txChan);

  if (rbuf) {
    DMA_InitStructure.DMA_MemoryBaseAddr = (uint32_t)rbuf;
    DMA_InitStructure.DMA_MemoryInc = DMA_MemoryInc_Enable;
  }
  else {
    DMA_InitStructure.DMA_MemoryBaseAddr = (uint32_t) dummy;
    DMA_InitStructure.DMA_MemoryInc = DMA_MemoryInc_Disable;
  }
  DMA_InitStructure.DMA_DIR = DMA_DIR_PeripheralSRC;
  DMA_Init(rxChan, &DMA_InitStructure);
  
  if (tbuf) {
    DMA_InitStructure.DMA_MemoryBaseAddr = (uint32_t)tbuf;
    DMA_InitStructure.DMA_MemoryInc = DMA_MemoryInc_Enable;
  }
  else {
    DMA_InitStructure.DMA_MemoryBaseAddr = (uint32_t) dummy;
    DMA_InitStructure.DMA_MemoryInc = DMA_MemoryInc_Disable;
  }
  DMA_InitStructure.DMA_DIR = DMA_DIR_PeripheralDST;
  DMA_Init(txChan, &DMA_InitStructure);

  // Enable channels
  DMA_Cmd(rxChan, ENABLE);
  DMA_Cmd(txChan, ENABLE);

  // Enable SPI TX/RX request
  SPI_I2S_DMACmd(SPIx, SPI_I2S_DMAReq_Rx | SPI_I2S_DMAReq_Tx, ENABLE);

  // Wait for completion
  while (DMA_GetFlagStatus(dmaflag) == RESET) { ; }
  
  // Disable channels
  DMA_Cmd(rxChan, DISABLE);
  DMA_Cmd(txChan, DISABLE);
  SPI_I2S_DMACmd(SPIx, SPI_I2S_DMAReq_Rx | SPI_I2S_DMAReq_Tx, DISABLE);
  return count;
}
```

**Questions:**

* Q1. What is the significance of the peripheral base address? Where does it point? 

```c
DMA_InitStructure.DMA_PeripheralBaseAddr = (uint32_t)(&(SPIx->DR));
```

* Q2. Why is it necessary to enable incrementing as was done in this
  step? What will the DMA controller do in response to this
  configuration.

```c
DMA_InitStructure.DMA_MemoryBaseAddr = (uint32_t)tbuf;
DMA_InitStructure.DMA_MemoryInc = DMA_MemoryInc_Enable;
```

* Q3. Why is this line of the code necessary?

```c
while (DMA_GetFlagStatus(dmaflag) == RESET) { ; }
```

## 3.1) Improved spiReadWriteXX functions

Now that we have a function that can use DMA to transfer entire
buffers. We will incorporate this function into the spiReadWrite
functions to handle transfers of buffers that are greater than 4
bytes. 

```c
int spiReadWrite(SPI_TypeDef *SPIx, uint8_t *rbuf, 
	 const uint8_t *tbuf, int cnt, uint16_t speed) {
  int i;
  SPIx->CR1 = (SPIx->CR1 & ~SPI_BaudRatePrescaler_256) | speed;
  
  if ((cnt > 4) && !(cnt & 1)) {
    return xchng_datablock(SPIx, 0, tbuf, rbuf , cnt);
  }
  else {
    for (i = 0; i < cnt; i++){
      SPI_SendData8(SPIx, tbuf ? *tbuf++ : 0xff);
      while (SPI_I2S_GetFlagStatus(SPIx, SPI_I2S_FLAG_RXNE) == RESET);
      if (rbuf) {
	*rbuf++ = SPI_ReceiveData8(SPIx);
      } else  {
	SPI_ReceiveData8(SPIx);
      }
    }
    return i;
  }
}
```

```c
int spiReadWrite16(SPI_TypeDef *SPIx, uint16_t *rbuf, 
		   const uint16_t *tbuf, int cnt, uint16_t speed) {
  int i;
  SPIx->CR1 = (SPIx->CR1 & ~SPI_BaudRatePrescaler_256) | speed;
  SPI_DataSizeConfig(SPIx, SPI_DataSize_16b);
  if ((cnt > 4) && !(cnt & 3)) {
    i =  xchng_datablock(SPIx, 1, tbuf, rbuf , cnt);
  }
  else {
    for (i = 0; i < cnt; i++){
      SPI_I2S_SendData16(SPIx, tbuf ? *tbuf++ : 0xffff);
      while (SPI_I2S_GetFlagStatus(SPIx, SPI_I2S_FLAG_RXNE) == RESET);
      if (rbuf) {
	*rbuf++ = SPI_I2S_ReceiveData16(SPIx);
      } else {
	SPI_I2S_ReceiveData16(SPIx);
      }
    }
  }
  SPI_DataSizeConfig(SPIx, SPI_DataSize_8b);
  return i;
}
```
## 3.2) Updated fillScreen function
Now that we have all the low level functions updated for DMA, we need to change fillScreen
to send more than one pixel at a time. The current implementation will not trigger a call to xchng_datablock(), because it calls f3d_lcd_pushColor with only one 16bit element. In order to get images to draw quickly, using the f3d_lcd_pushColor() function is a good place to start, based on this example. Replace your current fillScreen with this code:

```c
/*  courtesy of bbmerric */
void f3d_lcd_fillScreen(uint16_t color) {
  uint8_t y;
  uint16_t x[ST7735_width];
  for (y = 0; y < ST7735_width; y++) x[y] = color;
  f3d_lcd_setAddrWindow (0,0,ST7735_width-1,ST7735_height-1,MADCTLGRAPHICS);
  for (y=0;y<ST7735_height; y++) {
    f3d_lcd_pushColor(x,ST7735_width);
  }
}
```
**With these improved read/write functions, you should note an
  significant improvement in the rate at which the display
  updates. Try something like the following to confirm that the
  display is updating faster.

```c
  f3d_lcd_fillScreen(WHITE);
  f3d_lcd_fillScreen(BLUE);
  f3d_lcd_fillScreen(WHITE);
  f3d_lcd_fillScreen(BLUE);
  f3d_lcd_fillScreen(WHITE);
```

* Q4. For transfers of less than 4 bytes, what do you think is the reason for not using the xchng_datablock functions?

## 4.0) Timer2 Driver

Audio output is very sensitive to fluctuations in the rate at which
digital data samples are tranfer to the DAC. A WAV file contains
metadata that specifies the rate that the samples should be played
back. Deviation from the rate will be very noticable to the end
user. Typically, it is not possible to produce precise timing using
the CPU alone. Just as was done with the systick timer, hardware
timers are used to provide a precise time reference. In the case of
timer2, we will set this timer up to accept the rate for the wave file
that we would like to play.

**There are two functions that are needed (located in f3d_timer2.c/h):**

* f3d_timer2_enable
* f3d_timer2_disable

The enable function will take the samplerate as input so that the
timer can run at the appropriate rate to output the samples from the
WAV file.

These functions will be used later by the DMA controller to trigger a transfer from memory to the DAC peripheral. The timer counts from 0 to the period count and then raises a flag. This flag will be used to signal to the DMA controller that it is time to send the next sample to the DAC. In this way, the rate of the transfer is precisely controlled. 

```c
void f3d_timer2_enable(uint32_t samplerate) {
   static TIM_TimeBaseInitTypeDef TIM_TimeBaseStructure;
   uint32_t period;
   RCC_APB1PeriphClockCmd(RCC_APB1Periph_TIM2, ENABLE);
   TIM_TimeBaseStructInit(&TIM_TimeBaseStructure); 
   TIM_TimeBaseStructure.TIM_Prescaler = 0x0;       
   TIM_TimeBaseStructure.TIM_ClockDivision = 0x0;    
   TIM_TimeBaseStructure.TIM_CounterMode = TIM_CounterMode_Up;  
   period = (SystemCoreClock/(samplerate<<1)) - 1;
   TIM_TimeBaseStructure.TIM_Period = (uint16_t) period;
   TIM_TimeBaseStructure.TIM_Period = period;          
   TIM_TimeBaseInit(TIM2, &TIM_TimeBaseStructure);
   TIM_Cmd(TIM2, ENABLE);
}
```

```c
void f3d_timer2_disable(void) {
  TIM_Cmd(TIM2, DISABLE);
}
```

## 5.0) DAC Driver

A dac driver has been provided. Developing this type of driver
generally requires an oscilloscope to debug. An oscilloscope is a tool
that samples and displays voltage. This type of tool allows the DAC
analog output to be observed. This can be critical to understanding
issue with the setup of the DAC or associated DMA channel.

Because DAC channel 1 is being used to output audio samples, the DMA
controller is used to transfer bytes to the DAC at precise intervals
based on timer2. These samples are contained in a 512 byte
buffer. After the DMA controller has transferred the lower half of the
buffer, it generates an interrupt. This interrupt is used to signal to
the audioplayer application that this portion of the buffer can be
loaded with new data. Similarly, once the upper half of the buffer has
been transferred, another interrupt is generated to signal that this
portion of the buffer can be loaded again. In this way, the DMA
controller alternates between sections of the buffer to ensure that
the DMA controller and audioplayer are not working on the same parts
of the buffer at the same time.

The following functions are provided in **f3d_dac.c/h**:

* **void f3d_dac_init(void)**: Pin level initialization of the DAC output (Pin PA4). 
* **void f3d_dac_channel_setup(void)**: Initilization of the DAC channel, DMA controller channel, and Interrupt. The DMA channel is set to transfer the buffer called Audiobuf continuously. 
* **void DMA2_Channel4_IRQHandler(void)** Interrupt hander that signals which portion of the buffer is being transmitted. The terms "half transfer (HT)" and "full transfer (FT)" are used to indicate with the bottom and top halves have been transferred respectively. This handler sets global variables that are read by the audioplayer application. 
* **void audioplayerStart(void)**: Routines used by the audioplayer applcation to start the DMA buffer transfer. 
* **void audioplayerStop(void)**: Disables the DAC, DMA, and timer2 when the WAV file transfer is complete.

* Q5. Why is it important for the DMA controller and the audio player to work on differnt portions of Audiobuf. 


## 6.0) Wiring the Audio Subsystem

The audio subsystem can be broken into the following functional units:

* Analog Signal Generation: STM32 DAC pin PA4
* Signal Amplifier
* Speaker  **On the new boards, the amplifier output is pre-wired to the headphone jack**

While a very precise voltage can be created with the STM32 DAC pin,
the amount of power available through the DAC is very limited. It is
much to weak to drive a speaker which represents a relatively large
load. The solution is to add an amplifier between the speaker and the
DAC pin.

[[images/audioamp.jpg]]

The input to the amplifier is labeled "IN +" and "IN -" in the upper right corner of the small board. The DAC output will go to "IN +" and ground will go to "IN -". The pins labeled "OUT +" and "OUT -" will be connected to the speaker on the board. Follow the white wires from the speaker to the two pins. In general, speakers are not polarized so the pins to this device can be connected in either order.

| STM32 Pin | Amplifier Pin | Speaker Pin | 
|:-----:|:----------:|:---------:|
| PA4 | IN + |  |
| Ground | IN - |  | 
|      | OUT + | Speaker |
|      | OUT - | Speaker | 


## 6.0) Audioplayer

Chapter 13 of the [C335 Lab Manual](docs/c335_lab_manual.pdf)
describes an audio player application that reads WAV files from the SD
card and plays it through the DAC DMA infrastructure. In the *main.c*
file for this lab, you will find and example player.

This player reads a WAV file that has been placed on the SD card. Similar to BMP files, WAV files have header information that is used to determine how to interpret the following data. The application reads blocks of data from the SD card and loads the appropriate section of the Audiobuf. The samples are then transferred by the DMA controller. 


## 7.0) WAV selector Audio Application

Develop an application that allows WAV files to be selected from the SD card and played. The list of available WAV files should be displayed on the LCD and selectable through the nunchuk. 


## 8.0) Scoring and what to turn in

* Lab Report (report.txt) 
**EACH PARTNER SUBMITS OWN, UNIQUE VERSION.**  Properly formatted
   * Difficulties [5]:
   * What did you learn [5]:
   * Questions [30] 
   * **SUB-TOTAL [40]:**

* LCD/SD DMA
  * **SUB-TOTAL [10]:**

* Audioplayer
   * **SUB-TOTAL [10]:**

* WAV selector Application
   * **SUB-TOTAL [40]:**

**Lab Assignment 12 TOTAL [100]:**


