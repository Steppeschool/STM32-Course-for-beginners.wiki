# TIMERS

## Clocks

A clock is a synchronization tool in digital systems. Clocks are physical devices (ceramic resonators, etc. ) that generate a certain number of ticks per unit of time. We measure it using a frequency unit. For instance, an 8 MHz clock induces eight million ticks per second.

A clock of a system dictates its computational speed. A 1 MHz clock computer executes one million instructions per second, whereas a 16 MHz
clock computer executes 16 million instructions per second. However, a higher rate comes with a cost: greater power consumption.

The clock configuration window within the IOC file is a tool to configure the microcontroller's clock. I'd like to point out the essential features of the clock configuration. We have several options for choosing the clock source, including the internal clocks embedded in the microcontroller and external clocks. Additionally, it features adjustable blocks for clock frequency and multiplexers for selecting the microcontroller's clock.

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292084/clock_configuration_bghc7e.png" alt="Clock Configuration tool" width="700">

<em>Clock Configuration tool</em>

## Timers

A timer is an essential peripheral in microcontrollers. It allows tracking time, generating digital signals, periodically executing some code, and
many other things. At first glance, the concepts of a clock and a timer might be confusing. But they are entirely different things. The former is a
physical part and is responsible for synchronizing all components of the microcontroller. The latter is a peripheral used with other peripherals
to execute code periodically and generate digital signals. Let me present the fundamental parameters of timers:

1.  **The Operating frequency** of the timer is the number of ticks it does per second.

2.  **Prescaler** is required to adjust the operating frequency of the timer:
    $operating\; frequency = \frac{Clock\; frequency}{prescaler + 1}$

3.  **Counter** of the timer is a value that tracks the ticks of the Timer. It is incremented based on the frequency of the timer. For
    example, a 1 MHz frequency timer increments the counter million times per second. From a software point of view, the counter is a
    16-bit variable (register) whose change rate is governed by the frequency of the timer.

4.  **Auto-reload**. The counter cannot tick to an infinity. In STM32 microcontrollers usually have 16-bit counters, meaning they can count up to 65535      ($2^{16} - 1$) and resets to zero. However, we can set a custom maximum value of the counter using the auto-reload register. If we set the auto-reload to 2000, the counter starts from 0 and reaches 2000. Then, instead of getting incremented further, it
    starts from zero.

It is also worthwhile to mention the counting modes of timers: **upcounting, downcounting, and center-aligned**. By default, timers operate in an upcounting manner, starting from zero and incrementing up to the auto-reload value. Then it restarts from zero. In the **downcounting** mode the timer starts from the auto-reload value and gets decremented up to zero. Then it resumes from the auto-reload value. The counter starts from zero and reaches the auto-reload value in the **center-aligned mode**. After, instead of starting from zero, the timer decrements the counter until it reaches zero.

## Enabling Timer, STM32CubeMx

Let's configure Timer 1 using STM32CubeMX. The default clock frequency of the Nucleo-l412kb board is equal to 32 MHz (HCLK), see
Figure below

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292093/stm32_timer_hclk_clock_configuration_pue361.png" alt="HCLK frequency, clock configuration" width="700">

<em>HCLK frequency, clock configuration</em>

To enable Timer 1, we choose the internal clock as the clock source of the timer. Also, we need to set the Prescaler to 31999 to achieve a 1 kHz operating frequency because the HCLK frequency is equal to 32 MHz.

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292093/stm32_timer_configuration_1khz_jynucx.png" alt="Enabling Timer, setting 1 kHz frequency" width="700">

<em>Enabling Timer, setting 1 kHz frequency</em>

Then, we can generate the code by saving the IOC file. Eventually, we enable the timer using $HAL\_TIM\_Base\_Start();$ function. As an argument, we provide a struct variable. We can write this line at the end of the $MX\_TIM1\_Init$ function.

```c
HAL_TIM_Base_Start(&htim1);
```

Finally, to check how it works, I defined two global variables and wrote the following code within the while loop:

```c
timer_value1 = __HAL_TIM_GET_COUNTER(&htim1); 
HAL_Delay(1000);
timer_value2 = __HAL_TIM_GET_COUNTER(&htim1); 
HAL_Delay(1000); 
// __HAL_TIM_GET_COUNTER function provides the Timer's counter value.
```

In the debug mode, we can monitor timer_value1 and timer_value2 in real-time. Since I assign the value of the counter to the variables with a 1-second delay, the difference between these variables is equal to 1000 because the Timer ticks 1000 times per second, since the operating frequency of the Timer is 1 kHz.

## Enabling Timer, CMSIS library

Let's do the same operation using the CMSIS library. We define a new timer_init() function. Within this function, we need to write this code to enable the clock of the Timer:

```c
RCC ->APB2ENR |= 0x1 << RCC_APB2ENR_TIM1EN_Pos; 
// setting the prescaler 
TIM1 -> PSC = 31999;
````

We also need to choose the source clock of the Timer. You can use SMS bits of the SMCR register (page 785). By default the value of these bits is zero, meaning the internal clock is connected. Since this is what we need, we will not make any modifications to these bits. Finally, we enable the Timer:

```c
TIM1 -> CR1 |= 1;
```

To test our code, we use the same scheme applied in the previous case.

# PWM generation

We covered the basics of Clocks and Timers. Next, we will use Timers to generate a digital pulse-width modulation (PWM) signal. It is found in
wide electrical engineering applications, from generating sine signals to transmitting data.

The figure below represents the overall shape of the PWM signal. It has two main parameters: frequency (period) and duty cycle. The frequency is inversely proportional to the period of the signal. Duty cycle is the ratio between the pulse width and the signal period.

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292090/pwm_signal_shape_bdozbj.png" alt="PWM signal shape" width="700">

<em>PWM signal shape</em>

By modulating the duty cycle, we can control the signal's power. The classic example of the PWM signal is to regulate the light level of LEDs, as shown in the figure below.

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292085/duty_cycle_example_d48lr2.png" alt="PWM, duty cycle example" width="700">

<em>PWM, duty cycle example</em>

The Timer peripheral plays a central role in generating a PWM signal. Please take a look at the figure below and see how the microcontroller generates a PWM signal. We assume that the Timer operates in upcounting mode. The counter starts from zero and gets incremented. Unless its value is more than the Capture Compare value (CCRx), the PWM signal will be in a high state. When the counter reaches the CCRx value, the microcontroller resets the line. Finally, the counter reaches the auto-reload value, and the PWM signal will be high. This process will continue to generate a PWM signal with a particular frequency and duty cycle.

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292093/stm32_pwm_implementation_rp2fnt.png" alt="PWM implementation" width="700">

<em>PWM implementation</em>

We can control the PWM signal's frequency by manipulating the auto-reload value. CCRx allows us to tune the duty cycle:

$duty \; cycle = 100\% \times \frac{CCRx}{auto-reload + 1}\\ \\
PWM\; frequency = \frac{Timer \; frequency}{auto-reload + 1}$

## PWM, STM32CubeMx

Next, we need to generate a PWM signal using STM32CubeMX. First, we change the pin configuration of PA9 and PA10 to $TIM1\_CH2$ and $TIM1\_CH3$, respectively, as shown in Figure [33](#fig:pwm_pin_configuration){reference-type="ref" reference="fig:pwm_pin_configuration"}.

![PWM pin configuraiton](figures/stm32 pwm pin configuration.png){#fig:pwm_pin_configuration width="70%"}

Then, we enable Channel 2 and Channel 3 of TIM1. We also set the Prescaler to 31 to obtain 1 MHz frequency. Finally, we set the auto-reload (counter period) to 999 to achieve a 1 kHz PWM signal. Afterwards, we can generate the code.

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292090/pwm_configuration_timer_boxp0c.png" alt="PWM configuraiton, Timer" width="700">

<em>PWM configuraiton, Timer</em

Within our code, start PWM in channels 2 and 3:

```c
HAL_TIM_PWM_Start(&htim1, TIM_CHANNEL_2); HAL_TIM_PWM_Start(&htim1, TIM_CHANNEL_3);
```

Finally, we can play with the duty cycle using the following lines:

```c
__HAL_TIM_SET_COMPARE(&htim1, TIM_CHANNEL_2, channel2_value);
__HAL_TIM_SET_COMPARE(&htim1, TIM_CHANNEL_3, channel3_value);
```

Where channel2_value and channel3_value will dictate the duty cycle of the PWM signals, if we set these variables to 0, the LEDs will be entirely off. Setting 500 will provide half power, whereas setting 999 will ensure maximum light level on the LEDs.

## PWM configuration, CMSIS library

First, we need to set proper Prescaler and auto-reload values to obtain the desired PWM frequency:

```c
TIM1 -> PSC = 31;
TIM1 ->ARR = 999;
```

On page 720 of the reference manual, you find the block diagram of Timer 1. The Timers have channels that can be configured as either
output or input channels. Input channels allow us to capture digital signals. Output channels are for generating digital signals, including
PWM.

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292094/timer_block_diagram_knhfng.png" alt="STM32 Timer block diagram" width="700">

<em>STM32 Timer block diagram</em

In our case, we need to configure channels 2 and 3 of Timer 1 as output channels.

We work with CCMR registers to configure channels. It is worth mentioning that there are two versions of these registers. We use the alternate version to configure output channels. We proceed with the following steps to configure channels 2 and 3 to generate PWM signals:

1.  Configure channels 2 and 3 as output channels using CC2S bits of register CCMR1 and CC3S bits of register CCMR2:

    ```c
    // channel 2 and 3 output 
    TIM1 -> CCMR1 &=  ~(TIM_CCMR1_CC2S_Msk);
    TIM1 -> CCMR2 &=  ~(TIM_CCMR2_CC3S_Msk);
    ```

2.  We set the mode of channels 2 and 3 as PWM mode 1 using OC2M and OC3M bits:

    ```c
    // channel 2 and 3, pwm mode 1 
    TIM1 -> CCMR1 &= ~(TIM_CCMR1_OC2M_Msk); 
    TIM1 -> CCMR1 |= (0b110 << TIM_CCMR1_OC2M_Pos); 
    TIM1 -> CCMR2 &=  ~(TIM_CCMR2_OC3M_Msk); 
    TIM1-> CCMR2  |= (0b110 << TIM_CCMR2_OC3M_Pos);
    ```

3.  Next, we enable these channels:
    ```c
    // channel 2 and 3 enable 
    TIM1 -> CCMR1 |= 1 << TIM_CCMR1_OC2PE_Pos; 
    TIM1 -> CCMR2 |= 1 << TIM_CCMR2_OC3PE_Pos;
    ```

4.  Also, it is necessary to enable timer output to connect PWM signals to external pins
    ```c
    // channel 2 and 3 output enable 
    TIM1 ->CCER |= 1 << TIM_CCER_CC2E_Pos; 
    TIM1 ->CCER |= 1 << TIM_CCER_CC3E_Pos;
    ```

5.  Finally, we enable general output and initialize all registers by setting UG bit:

    ```c
    TIM1 ->BDTR |= 1 << TIM_BDTR_MOE_Pos; 
    TIM1 ->EGR  |= 1 << TIM_EGR_UG_Pos;
    ```

In the previous section, we configured PA9 and PA10 as output pins. However, we must change their modes to alternate function because we want to generate PWM signals using these pins. For that purpose, we need to set '0b10' of the corresponding pins in the MODER Register:

```c
LED2_CONTROL_GPIO_Port ->MODER &=  ~(0X3 << LED2_CONTROL_Pin_Pos2); 
LED2_CONTROL_GPIO_Port ->MODER |=  (0x2 << LED2_CONTROL_Pin_Pos2);

LED1_CONTROL_GPIO_Port ->MODER &=  ~(0X3 << LED1_CONTROL_Pin_Pos2); 
LED1_CONTROL_GPIO_Port ->MODER |= (0x2 << LED1_CONTROL_Pin_Pos2);
:::

When we decide to use pins for peripherals other than GPIO, it is necessary to configure these pins in the alternate function mode. In addition, merely selecting the alternate function is insufficient. We have to specify which alternate function we want to use. Please take a look at the datasheet (page 63) to identify the alternate functions of each pin. For the PWM signal, alternate function 1 is for connecting PA9 and PA10 to TIM1_CH2 and TIM1_CH3, respectively.

We use the AFRH register to choose the alternate function of the pins:

```c
// AF1, pins 9 and 10 
LED1_CONTROL_GPIO_Port ->AFR\[1] &=  (0Xf << 4); 
LED1_CONTROL_GPIO_Port ->AFR\[1] |= (0x1 << 4);
LED1_CONTROL_GPIO_Port ->AFR\[1] &=  (0Xf << 8);
LED1_CONTROL_GPIO_Port ->AFR\[1] |= (0x1 << 8);
```
