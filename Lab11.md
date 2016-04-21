## 1.0) Overview

In this lab, you will be adding a periodic systick interrupt along
with converting your uart driver from polled to interrupt driven. The
systick interrupt will allow us to build a simple scheduler for the
game project in upcoming labs.

We will be branching your code in this lab. After the branch, you will
be able to go between the "poll" and the "interrupt" branches. This
will make it easier to go back and run earlier labs where the uart is
polled. 

You will do the following in this lab:

* Read chapter 3 of the Pro Git book on branching. If you have not read chapters 1 and 2, please do this as well. 
* Add an initialization function and an interrupt handler for the systick timer. 
* Write a test function that causes the leds to cycle at two different
  rates based on the board's button.
* Develop a library of circular queue functions. 
* Convert the current uart driver from polling to interrupt driven.

## 2.0) Resources

* [C335 Lab Manual (Interrupts) p151-177](docs/c335_lab_manual.pdf): Chapter 11
  contains information related the STM32 interrupts, systick, and interrupt driven uarts. 
* [Pro Git Book Chapter 3](http://git-scm.com/book): Chapter focusing
  on branching. This is very useful information especially given that
  your codebase will need to branch to allow you to go back and run
  earlier labs that were based on a polling uart.
  
## 3.0) Git Branching

Because we are going to be changing the function of the uart code. You
will need to create a *"polling"* and an *"interrupt"* branch. You
should checkout the interrupt branch and work from it for this
lab. You should read the
[Pro Git Book Chapter 3](http://git-scm.com/book) to get more details
on branching.

**Make sure to push your interrupt branch to your repository when you have finished the lab.**


## 4.0) Systick

Systick is a timing mechanism that is provided in the Cortex family of
ARM processors. This hardware provides a periodic interrupt based a
frequency that is passed in when the device is configured. You will be
creating the following functions in the file f3d_systick.[c|h].

* f3d_systick_init(): Function to setup the initial rate of
  timer. This function should pass the number of interrupts per second in as the divisor to the SysTick_Config function. For example, this call would produce generate 12 interrupts per second. 

```c
SysTick_Config(SystemCoreClock/12);
```

* SysTick_Handler(): This handler is call on each interrupt. When this
  function is run, it clears the pending interrupt from the systick
  timer. Your code does not need to clear any systick flags.


### 4.1) LED Slow Motion

In this section, you will be writing a program that cycles through
each of the board LEDs at the rate of the systick interrupt. This rate
will be 100 interrupts per second. On every interrupt, a different LED
should light (only one LED on at a time) working around the circle in
a clockwise direction. Every 10 mS, a new LED will light.

When the board blue button is pressed, the LEDs should cycle at
10hz. Every 100mS a different LED will light. As long as the button is
pressed, the LEDs should cycle at the 10Hz rate. When the button is
released, the LEDs should return to the 100Hz rate.

**You should implement this using the SysTick_Handler rather than either of the delay functions from f3d_delay.c.**

## 5.0) Interrupt Driven UART

In this section, you will be changing your current polled implementation of your uart code to interrupt driven. You will initialize the UART using a very similar approach to the polled uart. The primary difference will be related to setting up the Interrupt controller (NVIC). Once the UART is setup with the interrupt enabled, transmit and receive will be handled through the interrupt handler, **USART1_IRQHandler()**. Buffers will need to be created and manage the interaction between the putchar and getchar functions and the interrupt handler.

### 5.1) Circular Queues

Create circular queues to buffer characters that will be sent and characters as they are received. Add your functions to **queue.c** which should be placed in the same directory as main.c. The file should contain the following functions: 

* void init_queue(*queue_t); Initialize the 
* int enqueue(*queue_t, int): Adds an int to the buffer. This function needs to return 1 when the character was successfully added and 0 when the buffer did not have room to add the character.
* int dequeue(*queue_t): Remove a character from the buffer. If the buffer is empty, 0 should be returned.
* int queue_empty(*queue_t); Returns 1 if the buffer is empty and 0 otherwise.

Here is the queue structure that you should use. Include this structure definition in **queue.h**. Your queue size should be 32 bytes. 

```c
typedef struct queue {
  int head;
  int tail;
  int buffer[QUEUE_SIZE];
} queue_t;
```

### 5.2) UART Initialization

Replace your current UART initialization function in *f3d_uart_init()* with the following function that enables USART1 interrupts at the end. Note that this code also initializes two circular queues: txbuf and rxbuf. You also have to include stm32f30x_misc.o in your Makefile


```c
void f3d_uart_init(void) {
  GPIO_InitTypeDef GPIO_InitStructure;
  USART_InitTypeDef USART_InitStructure;
  NVIC_InitTypeDef NVIC_InitStructure;

  RCC_AHBPeriphClockCmd(RCC_AHBPeriph_GPIOC, ENABLE);
  
  GPIO_StructInit(&GPIO_InitStructure);
  GPIO_InitStructure.GPIO_Pin = GPIO_Pin_4;
  GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
  GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF;
  GPIO_InitStructure.GPIO_OType = GPIO_OType_PP;
  GPIO_InitStructure.GPIO_PuPd = GPIO_PuPd_NOPULL;
  GPIO_Init(GPIOC,&GPIO_InitStructure);
  
  GPIO_StructInit(&GPIO_InitStructure);
  GPIO_InitStructure.GPIO_Pin = GPIO_Pin_5;
  GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
  GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF;
  GPIO_InitStructure.GPIO_OType = GPIO_OType_PP;
  GPIO_InitStructure.GPIO_PuPd = GPIO_PuPd_NOPULL;
  GPIO_Init(GPIOC , &GPIO_InitStructure);

  GPIO_PinAFConfig(GPIOC,4,GPIO_AF_7);
  GPIO_PinAFConfig(GPIOC,5,GPIO_AF_7);
  
  RCC_APB2PeriphClockCmd(RCC_APB2Periph_USART1, ENABLE);

  USART_StructInit(&USART_InitStructure);
  USART_InitStructure.USART_BaudRate = 9600;
  USART_InitStructure.USART_Mode = USART_Mode_Rx | USART_Mode_Tx;
  USART_Init(USART1 ,&USART_InitStructure);
  USART_Cmd(USART1 , ENABLE);

  // Initialize the rx and tx queues
  init_queue(&rxbuf);
  init_queue(&txbuf);
  
  // Setup the NVIC priority and subpriority
  NVIC_InitStructure.NVIC_IRQChannel = USART1_IRQn;
  NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority = 0x08;
  NVIC_InitStructure.NVIC_IRQChannelSubPriority = 0x08;
  NVIC_InitStructure.NVIC_IRQChannelCmd = ENABLE;
  NVIC_Init(&NVIC_InitStructure);

  // Enable the RX interrupt 
  USART_ITConfig(USART1,USART_IT_RXNE,ENABLE);
}
```

### 5.3) UART Interrupt Handler

The following is the interrupt handler for UART1. Notice that the code
works to distinguish between a transmit interrupt and a receive
interrupt. The TX and RX interrupt share the same vector and both have
the capability of triggering this code to run.

Additionally, note that the transmitter will continue to interrupt
until the transmit queue is empty. The code then disables the
transmitter interrupt. The implication is that we will need to turn on
the interrupt when we want to transmit.

The following is the completed interrupt handler. 


```c
void USART1_IRQHandler(void) {
  int ch; 

  if (USART_GetFlagStatus(USART1, USART_FLAG_RXNE)) {
    ch = USART_ReceiveData(USART1);
    if (!enqueue(&rxbuf,ch)) {}   // overflow case -- 
                                   // throw away data and perhaps flag status
  }
  if (USART_GetFlagStatus(USART1,USART_FLAG_TXE)) {
    ch = dequeue(&txbuf);
    if (ch) {
      USART_SendData(USART1,ch);
    }
    else {
      USART_ITConfig(USART1,USART_IT_TXE,DISABLE); 
    }
  }
}
```

### 5.4) Getchar and Putchar

In the interrupt handler, different queues are used for the transmitter and the receiver.

In the case of the transmitter, putchar puts characters into the txbuf
using the enqueue function. The interrupt handler then pulls
characters from the txbuf using the dequeue function. The receiver
works in just the opposite way with the getchar function pulling
characters from the queue and the interrupt handler adding characters
using enqueue.

**Re-write your putchar and getchar functions to use the appropriate queues and enqueue/dequeue function.**

### 5.5) Putchar Flush

When transmitting, the interrupt for the TX device must be enabled to
send the first character. Until the queue is empty, subsequent
characters will be sent without needing to call the flush function
again. Once the queue is empty, the interrupt will be disabled.

Add this code to enable the transmitter interrupt. **Because it is
often helpful to have this called periodically to flush any characters
that might have been added to the queue, you should call this function
from the systick interrupt handler.**

```c
void flush_uart(void) {
  USART_ITConfig(USART1,USART_IT_TXE,ENABLE); 
}
```

In the systick handler, you might consider doing the following:

* check to see if the transmitter queue is empty.
* If not empty, call the flush function to start the transmission of the characters in the buffer. 

```c
 if (!queue_empty(&txbuf)) {
    flush_uart();
  }
```

### 5.6) Character Echo

Your main function should echo received characters using the following
code to loop characters between getchar and putchars.

```c
putchar(getchar());
```

## 8.0) Scoring and what to turn in

* Lab Report (report.txt) 
**EACH PARTNER SUBMITS OWN, UNIQUE VERSION.**  Properly formatted
   * Difficulties [5]:
   * What did you learn [5]:
    * **SUB-TOTAL [10]:**

* LED Slow Motion
  * **SUB-TOTAL [20]:**

* Circular Queue Routines
   * **SUB-TOTAL [30]:**

* Character Echo using Interrupt Driven UART
   * **SUB-TOTAL [40]:**

**Lab Assignment 11 TOTAL [100]:**


