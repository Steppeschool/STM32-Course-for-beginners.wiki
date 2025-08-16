We worked with the GPIO input and output modes in the previous chapter. To control the LEDs using the button, we wrote this code within the infinite loop:

```c
if(HAL_GPIO_ReadPin(BUTTON_GPIO_Port, BUTTON_Pin))
{
    HAL_GPIO_WritePin(LED2_CONTROL_GPIO_Port, LED2_CONTROL_Pin, GPIO_PIN_RESET);
}
else {
    HAL_GPIO_WritePin(LED2_CONTROL_GPIO_Port, LED2_CONTROL_Pin, GPIO_PIN_SET);
}
```

However, this approach is inefficient because we continuously check the state of the pin even if it is not necessary, which leads to wasting precious computational time. The microcontroller must respond when the button is pressed or released. In other instances, the microcontroller can be in an idle state or execute other operations. An analogy to this approach is how we deal with mundane things in our daily lives. We do tasks when devices notify us. For instance, we check our messages when a smartphone notifies us or wake up when an alarm rings. In microcontrollers, we utilize **Interrupts** to execute operations when certain events occur. Interrupts can be triggered, for example, when the state of a pin changes, when the MCU receives some data, etc. To have an intuitive understanding of Interrupts, we need to cover a fundamental concept in processors: **Program Counter (PC)**. When you write code, the compiler will translate it into a set of instructions. Instructions are the smallest conceivable piece of operations a CPU can execute. The processor applies the PC value to keep the proper order of the instructions. It points to the address of the instruction to be executed. Since the C language is sequential, usually, the value of PC gets incremented:

PC = PC + 1

However, if an interrupt gets triggered, the processor will load a new specific value to the PC, and the stack memory will keep the current value of the PC. Because of it, the CPU will jump to a new instruction. In other words, it will jump to a function that we call Interrupt Service Routine (ISR) or Interrupt Handler function, dedicated explicitly for the triggered interrupt. After executing this function, the old value of PC stored in the memory will be loaded back, which means that the processor will resume the execution of the code where it stopped last time. You can refer to the Figure below, which illustrates the working principle of the interrupts.

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292089/interrupt_illustration_dl1gjt.png" alt="Interrupt Illustration" width="700">

<em>Interrupt Illustration</em>


In this section, we will work with **External Interrupts**, whose primary purpose is to detect the change in the state of external pins. We will program using STM32CubeMX and the CMSIS library, covering fundamental topics related to Interrupts.

All ARM-based microcontrollers possess a **Nested Vector Interrupt Controller (NVIC)** peripheral. It defines the address (PC value) of Interrupt Handler Functions (vectors) of interrupts. In addition, this peripheral comprises registers to enable/disable and set the priority of different interrupts.

### Extended Interrupts and events controller (EXTI)

We will work on an interrupt responsible for detecting the change in the external pins' states, EXTI. This peripheral incorporates multiple lines (check page 328 of the reference manual), but lines 0-15 monitor the state of the external pins. We are interested in working with **PB7** (we connected the button to this line), which means dealing with EXTI7.

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292085/exti_lines_vdcvp2.png" alt="EXTI Lines" width="400">

<em>EXTI Lines</em>

## External Interrupts, STM32CubeMX and HAL API

Finally, let's program External interrupts using the STM32CubeMX software. What we are trying to accomplish is that instead of continuously checking PB7, we will invoke Interrupts when the button is pressed or released (the state of the pin is changed). When this happens, we switch on or off the LEDs accordingly within the Interrupt Handler function. In other words, the microcontroller reacts when only the button is pressed or released.
In the graphical tool, we have to change the mode of the Button pin to GPIO_EXTI7.

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292085/exti_change_mode_hi6h0f.png" alt="Changing PB7 Mode to EXTI Interrupt Line" width="400">

<em>Changing PB7 Mode to EXTI Interrupt Line</em>


Next, we have to enable the corresponding interrupt in the NVIC peripheral (EXTI lines 9-5):

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292089/nvic_enable_exti_phweeh.png" alt="Enabling EXTI 9-5 interrupts within NVIC" width="400">

<em>Enabling EXTI 9-5 interrupts within NVIC</em>


Also, do not forget to connect a pull-up resistor and set the mode to External interrupt Mode with Rising/Falling edge trigger detection:

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292090/pin_pullup_rising_falling_cy2zfk.png" alt="Connecting a pull-up resistor and detecting both falling/rising edges" width="400">

<em>Connecting a pull-up resistor and detecting both falling/rising edges</em>


After the code generation, check the stm32l4xx_it.c file. You will find the Interrupt Handler function. There is only one line within the function.

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292085/exti9_5_irqhandler_nbpyje.png" alt="EXTI 9-5 line Interrupt handler
function" width="400">

<em>EXTI 9-5 line Interrupt handler function</em>

Open the declaration of the function used in this line. Inside of it, you will find the HAL_GPIO_EXTI_Callback function.

Usually, interrupt handler functions are responsible for handling multiple interrupts. For example, the ISR function EXTI9_5_IRQHandler is invoked when either of the lines between 5 and 9 is triggered. We can apply if statements to identify which interrupt is triggered exactly. However, we utilize Callback functions to distinguish interrupts when using the HAL API. Also, callback functions have a keyword weak, which means we can overwrite this function by defining another function with the same name. In our case, let's define HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin) function within main.c. Finally, we copy the piece of code written within the while loop inside of this function.

```c
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin) 
{
if(GPIO_Pin == BUTTON_Pin){ 
   if(HAL_GPIO_ReadPin(BUTTON_GPIO_Port, BUTTON_Pin)){
     HAL_GPIO_WritePin(LED2_CONTROL_GPIO_Port, LED2_CONTROL_Pin, GPIO_PIN_RESET); 
     HAL_GPIO_WritePin(LED1_CONTROL_GPIO_Port, LED1_CONTROL_Pin, GPIO_PIN_RESET);
  } else {
     HAL_GPIO_WritePin(LED2_CONTROL_GPIO_Port, LED2_CONTROL_Pin, GPIO_PIN_SET); 
     HAL_GPIO_WritePin(LED1_CONTROL_GPIO_Port, LED1_CONTROL_Pin, GPIO_PIN_SET);
  }
}
```

This code will be invoked when the button is pressed or released. In other instances, the microcontroller is silent. This approach is much
more efficient than continuously checking the state of it within the while loop.

## External Interrupts Programming, CMSIS Library

Next, let's perform the same operation using the CMSIS library. First, we enable the clock of the SYSCFG peripheral. This peripheral is needed to
select EXTI lines.

```c
RCC -> APB2ENR |= 0x01;
```
<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292093/rcc_ap2enr_kbvpob.png" alt="RCC, APB2ENR register" width="400">

<em>RCC, APB2ENR register</em>

We work with SYSCFG EXTICR registers, to be specific with EXTICR2, to connect PB7 to line 7:

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292084/exitcr2_reg_yr7lyq.png" alt="EXTICR2 register" width="400">

<em>RCC, EXTICR2 register</em>

In this register, there are three bits to select the input for each line. We need to write '001' to choose Port B (because of PB7):

```c
SYSCFG -> EXTICR[1] & = ~(0x7 << 12); 
SYSCFG -> EXTICR[1] |= (0x1 << 12);
```

By default, all the lines of EXTI are disabled. We need to enable Line 7 (PB7) using the IMRI register (page 330). We have to set a corresponding bit to unmask (enable) an interrupt line. Masking means disabling the Interrupt.

```c
EXTI -> IMR1 |= 1 << BUTTON_Pin_Pos;
```

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755354190/EXTI_IMR1_b9hxy1.png" alt="IMR1 register" width="400">

<em>RCC, IMR1 register</em>

It is necessary to specify the type of edges we are willing to detect: rising (when the state of the pin changes from 0 to 1), falling (when the state of the pin changes from 1 to 0), or both of them. Since we want to capture an event when the button is pressed (falling) and released (rising), we have to enable both triggers. We can do that using RTSR and FTSR registers (page 331):

We need to set bit 7 of both registers to enable both falling and rising triggers:

```c
EXTI -> RTSR1 |= 1 << BUTTON_Pin_Pos; 
EXTI -> FTSR1 |= 1 << BUTTON_Pin_Pos;
```

We create a function within main.c and write all the lines. Also, we enable the interrupt and set a priority:

```c
void external_it_init()
{
    RCC -> APB2ENR |= 0x1; 
    SYSCFG -> EXTICR[1] &=  ~(0x7 << 12);
    SYSCFG -> EXTICR[1] |= (0x1 << 12);

    EXTI -> IMR1 |= 1 << BUTTON_Pin_Pos; 
    EXTI -> RTSR1 |= 1 << BUTTON_Pin_Pos; 
    EXTI -> FTSR1 |= 1 << BUTTON_Pin_Pos;

    NVIC_SetPriority(EXTI9_5_IRQn, 0); 
    NVIC_EnableIRQ(EXTI9_5_IRQn);
}
```

Finally, we define the  Interrupt Handler function **EXTI9_5_IRQHandler** and write code to control the LEDs using the button:

```c
void EXTI9_5_IRQHandler() {
    if (EXTI ->PR1 & 0x1 << BUTTON_Pin_Pos)
    {
        EXTI ->PR1 |= 0x1 << BUTTON_Pin_Pos; 
       if((BUTTON_GPIO_Port -> IDR) &(0x1 << BUTTON_Pin_Pos)) 
       {
         LED2_CONTROL_GPIO_Port ->BSRR |= 0x1 << (LED2_CONTROL_Pin_Pos + 16); 
       }
      else 
      { 
         LED2_CONTROL_GPIO_Port ->BSRR |= 0x1 << (LED2_CONTROL_Pin_Pos);
      }
}
```
