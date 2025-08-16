# Timer update Interrupts

In the last chapter, we covered the essentials of Interrupts and programmed external interrupts. In this section, we will work with a new type of interrupt that plays a vital role in programming microcontrollers: ** Timer update interrupts**. Timer update interrupt works entirely differently from External Interrupts. Once you enable the Timer update interrupt, it is invoked automatically at a particular period. It allows us to execute code with a specific interval. To understand the mechanisms behind timer update interrupts, consider a diagram on page 724 of the reference manual (check Figure below): the auto-reload value is equal to 36, and the Timer's mode is upcounting. The counter is incremented and reaches the auto-reload value (36). In this instance, we have a counter overflow event. We can generate the Timer update interrupt every time this event happens (update the interrupt flag). It is worth mentioning that the counter overflow occurs with a constant period. The period depends on the Timer's frequency and the auto-reload value.

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292094/timer_update_referenceexample_x12e65.png" alt="Timer Update Interrupt illustration" width="700">

<em>Timer Update Interrupt Illustration</em>

There is another notion called a repetition counter, which also controls the frequency of the timer update interrupt. If the value of the repetition counter is N, the processor will invoke the update interrupt every N + 1 timer overflows.

Finally, we can write the following formula for the Timer update interrupt's frequency:

$Interrupt-frequency = \frac{Clock-frequency}{(prescaler + 1)(auto-reload + 1)(repetition-counter + 1)}$

## Timer update interrupt, STM32CubeMx and HAL API

Let's enable Timer update interrupt using CubeMx software: within TIM1 -> NVIC Settings, enable TIM1 update interrupt. Then, we can generate code.

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292084/cubemx_enable_tim_interrupt_yuvxuw.png" alt="Enabling Timer Update Interrupt, CubeMx software" width="700">

<em>Enabling Timer Update Interrupt, CubeMx software</em>

Also, we use this function to start the Timer update interrupt:

```c
HAL_TIM_Base_Start_IT(&htim1);
```

As aforementioned, in the HAL API, every interrupt has its own callback function. For the Timer update interrupt, we need to utilize:

```c
void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef \*htim)
{ 
    static int16_t channel2_value = 0, channel3_value = 0; 
    if (htim == &htim1){
    __HAL_TIM_SET_COMPARE(&htim1, TIM_CHANNEL_2, channel2_value);
    __HAL_TIM_SET_COMPARE(&htim1, TIM_CHANNEL_3, channel3_value);
    channel2_value++; 
    channel3_value++; 
    if(channel2_value == 1000){
        channel2_value = 0;
    } 
    if(channel3_value == 1000) {
        channel3_value = 0;
    }
    }
}
```

Within the callback function, we adjust the duty cycle of the PWM signals to increase the light level of LEDs gradually.

The Prescaler equals 31, providing a 1 MHz frequency. The auto-reload value is 999, and the repetition counter is equal to 0, which means having a 1 kHz Timer update interrupt. This callback function will be invoked every 1 ms. If we set the repetition counter to 9, the callback will be invoked every 10 ms.

## Timer update interrupt, CMSIS library

We enable the timer update interrupt by setting UIE bit of the DIER register:

```c
TIM1 ->DIER |= 1 << TIM_DIER_UIE_Pos;
```

Then we enable the corresponding NVIC vector and set a priority:

```c
NVIC_SetPriority(TIM1_UP_TIM16_IRQn, 0);
NVIC_EnableIRQ(TIM1_UP_TIM16_IRQn);
```

We directly write our code within the ISR function rather than using the Callback function when working with the CMSIS library. As previously, we steadily increase the PWM signal's duty cycle within the ISR function.

```c
void TIM1_UP_TIM16_IRQHandler() 
{
     static uint16_t channel2_value = 0, channel3_value = 0; 
     if (TIM1 ->SR & 0x1){ 
         TIM1 ->SR &=  ~(0x1); 
         TIM1->CCR2 = channel2_value; 
         TIM1 ->CCR3 = channel3_value;
         channel2_value++; 
         channel3_value++; 
         if(channel2_value == 1000)
         {
             channel2_value = 0; 
         }
         if(channel3_value == 1000) 
         {
             channel3_value = 0;
         }  
      }        
}
```

We check the value of UIF bit of the SR register to verify that the
timer update interrupt happened. We also reset this bit:
```c
if (TIM1 ->SR & 0x1)
{
TIM1 ->SR &= ~(0x1);
// code..
}
```
