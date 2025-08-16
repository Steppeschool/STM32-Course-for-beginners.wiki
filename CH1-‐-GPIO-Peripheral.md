
Finally, we are ready to learn about STM32 microcontrollers. We start with the GPIO peripheral. In addition, this chapter will cover fundamental Embedded C topics to lay a strong foundation for understanding STM32 microcontrollers.

## Introduction

Microcontrollers have external wires that allow us to connect other components. We call these wires pins. A General-Purpose-Input-Output (GPIO) peripheral is used to control and read the state of the pins of a microcontroller. In general, we can use the GPIO peripheral in two modes: input and output.

**The output mode** of the GPIO Peripheral allows us to control the voltage level of the pins. If we set a specific pin (writing ' 1'), from a
hardware point of view, the voltage will be 3 V (equal to the microcontroller's power supply). At the same time, resetting the pin (writing' 0') sets the voltage of the pin to 0V. The classic example of GPIO output mode is controlling an LED light.

**The input mode** is necessary to read the state of the pins. If the voltage level of the pin is less than a threshold (1.5 V), we obtain a
logical' 0' in the software. A voltage higher than a threshold will set a logical' 1' for this specific pin.

### Pull-up and Pull-down resistors

The classic example of the **GPIO Input mode** is reading the state of a button. However, using a pull-up or pull-down resistor with the button
is essential. The figure below illustrates how it works. When connecting a pull-up resistor, pressing (closed gate) the button sets the voltage
level to 0V, whereas releasing the button (open gate) provides 3V. The pull-down resistor works similarly but provides opposite states. To sum
up, connecting either a pull-down or pull-up resistor to the button lets us identify the button state using GPIO Input mode.

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292090/pull_up_pull_down_mdf7es.png" alt="Pull-down and Pull-up resistors" width="700">

<em>Pull-up and Pull-down resistors</em>

It is also worth mentioning that Modern Microcontrollers already have internal pull-up and pull-down resistors. We can connect them by writing
code instead of integrating them into the Hardware. We will see later how to do this.

### Labeling the pins

In microcontrollers, pins are grouped into ports. For instance, we might have Ports A, B, and C. Each port has 16 pins (pin 0, 1, 2, \... , 15).
For instance, PA7 means Port A, pin 7. Similarly, we might have the following pins:

1.  PB7 - Port B, pin 7

2.  PC1 - Port C, pin 1

3.  PD10 - Port D, pin 10

## Hardware Configuration

Finally, we are ready to write our first code. But before that, we need to prepare the Hardware. It is necessary to connect LEDs to PA9 and
PA10. Attach 40-70 Ohm resistors in series to the LEDs to limit the current. We link the button to PB7.

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292085/GPIO_configuration_simple_qxsxkw.png" alt="Hardware Configuration" width="700">

<em>Hardware Configuration</em>

The microcontroller cannot provide enough current to drive several LEDs. Although it is purely optional, you can use transistors, as shown in the
Figure below:
<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292086/GPIO_configuration_transistors_emp4gc.png" alt="Hardware Configuration with transistors" width="700">

<em>Hardware Configuration with transistors</em>

## GPIO HAL programming

We are familiar with the essentials of the GPIO peripheral, so we are ready to start coding. First, we will learn how to program using the
STM32CubeMx software.

### Launching IDE and Creating a Project

When we launch STM32CubeIDE, it will ask for a workspace. Workspace is a folder where we can store multiple projects. You can create a folder for this course and browse it when launching the IDE.

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292097/workspace_browse_taiqtd.png" alt="STM32CubeIDE workspace" width="700">

<em>STM32CubeIde workspace</em>

Next, we need to create a new STM32 Project. At this step, we select the microcontroller or the board we are willing to program.

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292093/target_selector_fs7hph.png" alt="STM32CubeIDE workspace" width="700">

<em>Hardware STM32CUbeIde Workspace</em>


### STM32CubeMX Graphical Tool

You will find the **IOC** file within the project folder when you create the project. This file is the STM32CubeMX tool to configure the
peripherals without writing any code. The figure below shows the typical view of this software. On the left side, there is a list of categories of peripherals. In the center, we find the graphical view of the microcontroller. We can configure the pins by just pressing them.

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292085/cubemx_software_jmyae7.png" alt="STM32CubeMx SOftware" width="700">

<em>STM32CubeMx Graphical Tool</em>

### Configuring GPIO output and input pins

As aforementioned, we use **PA9** and **PA10** to control the LEDs. We have to specify the mode of these pins. Orient the mouse cursor on top of
those pins and press the mouse's left button. Choose GPIO Output mode:

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292086/gpio_output_leuv0h.png" alt="STM32CubeMx GPIO Output" width="700">

<em>STM32CubeMx GPIO Output</em>


We can also enter the user label for those pins by pressing the mouse's right button. We will use these labels later when we write code.

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292086/gpio_user_label_kx0pg9.png" alt="STM32CubeMx User Label" width="700">

<em>STM32CubeMx User Label</em>

We need to configure **PB7** likewise, but instead of GPIO Output, we have to choose GPIO Input mode. Also, it is necessary to connect a Pull-up resistor to the button. We can do this by configuring the GPIO pin within the CubeMx software. Within System Core -\> GPIO, there will be a list of GPIO pins. Within this list, choose PB7 and connect the pull-up resistor.

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292090/pull_up_cubemx_x2e67c.png" alt="STM32CubeMx Pull-up and pull-down resistors" width="700">

<em>STM32CubeMx Pull-up and pull-down resistors</em>

Finally, we save the file by **pressing CTRL S**, and the program asks to generate code. Press 'Yes'.

### Controlling the LEDs using the Button

After the code generation completion, let's look at the main function within **main.c** source file. We can notice the configuration functions
that are generated automatically by the software. In the end, we have an endless **while(1)** loop. If you want to run code continuously, you can
write it within this loop.

The next step is to write code to control the LEDs.

Writing to the GPIO Pin:

```C
// We use HAL_GPIO_WritePin function to control the state of the pin:
HAL_GPIO_WritePin(GPIO_TypeDef\* GPIOx, uint16_t GPIO_Pin, GPIO_PinState PinState); 
/* It has three arguments: 
1. GPIOx - Port (GPIOA, GPIOB, GPIOC, etc.) 
2. GPIO_Pin - Pin(GPIO_PIN_0, GPIO_PIN_1, etc) 
3. PinState - Pin state (GPIO_PIN_RESET or GPIO_PIN_SET) */
```

Reading the GPIO Pin:

```C
// We use HAL_GPIO_ReadPin function to control the state of the pin:
HAL_GPIO_ReadPin(GPIO_TypeDef\* GPIOx, uint16_t GPIO_Pin); 
/* It has two arguments: 
1. GPIOx - Port (GPIOA, GPIOB, GPIOC, etc.) 
2. GPIO_Pin - Pin(GPIO_PIN_0, GPIO_PIN_1, etc) 
It returns the status of the pin: GPIO_PIN_RESET or GPIO_PIN_SET 
*/
```

Using these two functions, we can write code to control the LEDs using the button. Please keep in mind that we used the user labels defined
within the CubeMx software. You can check ***main.h*** for the user labels.

```C
if(HAL_GPIO_ReadPin(BUTTON_GPIO_Port, BUTTON_Pin))
{
HAL_GPIO_WritePin(LED2_CONTROL_GPIO_Port, LED2_CONTROL_Pin, GPIO_PIN_RESET); 
HAL_GPIO_WritePin(LED1_CONTROL_GPIO_Port, LED1_CONTROL_Pin, GPIO_PIN_RESET);
} else
{
HAL_GPIO_WritePin(LED2_CONTROL_GPIO_Port, LED2_CONTROL_Pin, GPIO_PIN_SET); 
HAL_GPIO_WritePin(LED1_CONTROL_GPIO_Port, LED1_CONTROL_Pin, GPIO_PIN_SET);
}
```

Finally, we write this code within a **while(1)** loop. **Pay attention that we wrote this code between */\* USER CODE BEGIN \...* and */\* USER
CODE END \...* comments. These comments are \"guards\" that keep the code from erasing when updating the STM32CubeMX (.IOC) file. Next time, when we update the microcontroller configuration using the IOC file, the software will regenerate all files and erase code written outside the comments. Therefore, writing our code between these \"guard\" comments is super important.**

## Binary System and Bitwise Operations

In the previous section, we covered in detail how to program the GPIO peripheral using the CubeMX software. It was easy to work with the STM32CubeMX software because it handles all the tedious tasks. However, the less effort we put into programming, the shallower our understanding becomes. Therefore, we will work with the GPIO peripheral using only the CMSIS library. But before that, I would like to cover some fundamental topics to make the transition to complex stuff smoother.

### Binary numbering system

Fundamentally, all digital devices work based on binary numbers. In terms of historical and technical contexts, there are many reasons why
binary numbers conquered the digital world. Let me provide some of them:

1.  **Easy to represent**. We can employ a single switch representing one binary digit (1 - switch on, 0 - switch off).

2.  **Easy to scale**. Once you have a robust binary system, replicating it is comparatively easy. In modern computers, billions of transistors (tiny electronic switches) allow us to manipulate billions of binary digits.

3.  **Simple to operate with.** It is easy to work with only 0's and 1's.

4.  **Noise robust.** Even if there is some noise in a system, it is not difficult to distinguish 0 and 1.

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292084/electric_relay_zyeplo.jpg" alt="Relay" width="500">

<em>Old Relay</em>

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292094/transistor_ll71va.jpg" alt="First Transistor" width="500">

<em>STM32CubeMx First transistor</em>

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292095/transistor_billion_imlubt.jpg" alt="Billions of transistors" width="500">

<em>Billions of transistors</em>

<em>STM32CubeMx Pull-up and pull-down resistors</em>

In 1938 Claude Shannon published a master thesis work that, in retrospect, we consider one of the most influential master thesis works. In this manuscript, he demonstrated that arranging the switches in a specific manner enables the construction of a machine capable of performing addition operations. In other words, designing a computing machine based on binary numbers is technically feasible. This manuscript was the birth of digital circuit design.

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292084/claude_last_page_adfm9o.png" alt="Claude Shannon Master thesis" width="500">

<em>Claude Shannon Master thesis</em>

We call one binary digit a bit, and a collection of 8 bits is called a byte. When converting from binary to decimal, we multiply every digit by base two
raised to the respective power depending on the digit's position. Then we sum up all the results:

$01001101_2 =1\times2^{0}+ 0\times2^{1}+ 1\times2^{2} +1\times2^{3}+0\times2^{4}+ 0\times2^{5}+1\times2^{6}+ 0\times2^{7} = 77$. When converting from decimal to binary, we divide the number by two repeatedly keeping track of the remainder:

Converting $34_{10}$ to the binary number:\
34/2 = 17, remainder = 0, 1st digit = 0\
17/2 = 8, remainder = 1, 2nd digit = 1\
8/2 = 4, remainder = 0, 3rd digit = 0\
4/2 = 2, remainder = 0, 4th digit = 0\
2/2 = 1, remainder = 0, 5th digit = 0\
1/2 = 0, remainder = 1, 5th digit = 1\
Total result: $34_{10} = 100010_2 = 00100010_2$

### Hexadecimal numbering system

Although binary numbers offer several advantages, they are error-prone when used in code. Look at the 32-bit binary number; you can easily mess up with digits::

$11110000110101011111001101010011_2$\
We can convert it to a decimal number, but as we saw before, it is not a straightforward process. Therefore, we usually use hexadecimal numbers
whose base is 16. It has 16 digits:

$0_{16} = 0_{10}, 1_{16} = 1_{10}, 2_{16} = 2_{10}, 3_{16} = 3_{10}, 4_{16} = 4_{10}, 5_{16} = 5_{10}, 6_{16} = 6_{10}, 7_{16} = 7_{10}, 8_{16} = 8_{10}, 9_{16} = 9_{10}, a_{16} = 10_{10}, b_{16} = 11_{10}, c_{16} = 12_{10}, d_{16} = 13_{10}, e_{16} = 14_{10}, f_{16} = 15_{10}$

Letters $a-f$ are real digits that represent numbers $10-15$. Because hexadecimal numbers have a base of 16 ($2^4$), we can define 4 binary digits using a single hexadecimal digit. This feature makes the conversion to hexadecimal numbers a relatively straightforward process. We first divide binary digits into 4-digit chunks. Then we write a corresponding hexadecimal digit for each piece:

$1111'0000'1101'0101'1111'0011'0101'0011_2 = f0d9f353_{16}$

Converting from hex to binary is similar; we write four binary digits for each hex digit.

Finally, we use the fact that hex numbers have a base of 16 when converting to the decimal number:\
```cf2_{16} = 2\times16^{0}+15\times16^{1} = 242_{10}```

### Numbering systems in C

When assigning a binary value in C, we use the prefix 0b. For example, these two expressions are interchangeable because 0b101 is equal to 5:\
```c
int x = 0b101;
int x = 5;
```
For hex numbers, we utilize the prefix $0x$. For instance, we can define a
hex number in this way:
```c
int x = 0x3f;
```

### stdint library

In C, the size of the data types might vary from compiler to compiler. To avoid issues arising from data size variations, we utilize *stdint.h*
which defines alternative data types with a fixed size. Also, the name of a data type provides its size. For example, when using *$int16\_t$*, we can be sure that its size is 16 bytes.

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292093/stdint_data_types_nhth69.png" alt="Stdint Library" width="500">

<em>stdint library</em>


### Bitwise operations

In embedded system programming, we apply bitwise operations to work on a bit level.

1.  **AND bitwise operator:** applying AND logic operator. We use & to denote AND bitwise operator in C:

    ```C 
     0b11000101 & 0b10101100 = 0b10000100;
     ```

2.  **OR bitwise operator:** applying OR logic operator. We use | to denote OR bitwise operator:

    ```C  
       0b11000101 | 0b10101100 = 0b11101101;
    ```

3.  **ONE's complement bitwise operator:** inverting every bit. We use ~ to denote ONE's complement bitwise operator in C:

    ```C 
    ~(0b11000101) = 0b00111010; 
    ```

4.  **XOR bitwise operator:** applying XOR logic operator. We use ^ to denote XOR bitwise operator in C:

    ```C 
    0b11000101 ^ 0b10101100 = 0b01101001;
    ``` 

5.  **RIGHT shift bitwise operator:** shifting bits to the right. We use >> to denote the Right shift bitwise operator in C:

    ```C 
    0b11000101 >> 2 = 0b00110001;
    ```

6.  **LEFT shift bitwise operator:** shifting bits to the left. We use << to denote the Left shift bitwise operator in C:

    ```C 
    0b11000101 << 2 = 0b00010100;
    ```

## GPIO Programming, CMSIS Library

### Registers
After covering fundamental embedded C topics, let's turn to how we can program the microcontroller at the low level. And first and foremost, we need to understand the concept of a register. The register is a fundamental concept in microcontrollers. It is a piece of memory with a specific address. By manipulating the bits of the registers, we configure the parameters of the peripherals. In other words, we control how the microcontroller operates. We can find the address of the registers and their description in the reference manual. Let's consider a real example when we control the mode of the pins using the MODER register (page 267 of the reference manual). There are two bits dedicated to each pin, as shown in the Figure below.

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292089/moder_register_ohue76.png" alt="MODER Register" width="500">

<em>MODER Register</em>


If we reset both bits of the corresponding pin, we configure it in input mode. Setting '01' allows us to get output mode. '10' and '11' lead to alternate function and analog modes, respectively. When it comes to writing code, it is inconvenient and error-prone to identify the address of the registers manually. Therefore, we use the **Common Microcontroller Software Interface Standard (CMSIS)** library. It provides us with user-friendly macros and structs. For example, if we decide to set a specific value to the MODER register of PORTA, we can write the following line:

```c
GPIOA -> MODER = value;
```

From a programming point of view, GPIOA is a struct that embodies all GPIO registers. To access the MODER register, we access the specific member of this struct, MODER.

### Bit manipulation of the Registers

When working with the registers, we have to change specific bits' values without affecting others. We can accomplish this by using **bitwise operations**. Let's consider the MODER register to configure **PA9 and PA10** as output pins. For that purpose, we need to write '0101' to bits 21-18 of
the MODER register. At the same time, we must not touch other bits. We divide this problem into two sub-problems: resetting these bits (writing' 0000' to bits 21-18) and then setting bits 20 and 18.

#### Resetting bits

If we perform an AND bitwise operation between 0 and X (a variable that can be either 0 or 1), the output is 0: 0 & X = 0. However, if we perform the AND operator between 1 and X, we retain the value of X: 1 & X = X. We can use this feature of the AND bitwise operator to reset only specific
bits of the register. Let's denote the value of the register as a variable with 32 bits: register = 0bxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx. Then we can perform the following AND bitwise operation to reset bits 18-21:

```c
register & 0b11111111100001111111111111111111 =
0bxxxxxxxxxx0000xxxxxxxxxxxxxxxxxx;
```
We can simplify the long sequence using one's complement and left shift
operators:

```c
$0b11111111100001111111111111111111 = ~(0b00000000001111000000000000000000) = 
    ~(0b1111 << 18) = ~(0xf << 18);
```

Finally, we can rewrite the above equation in the following way:
```c
    register & ~ (0xf << 18) = 0bxxxxxxxxxx0000xxxxxxxxxxxxxxxxxx;
```

In general, to reset n's bit of the register, we do the following operation:
```c
    register = register & ~(1 << n);
```
#### Setting bits
We use OR bitwise operation to set specific bits:1|x = 1, 0|x =x. No matter what value x is, OR bitwise operations with one will turn x into 1. Meanwhile, OR bitwise operations with zero will keep the value of x. Using these characteristics, we set bits 18 and 20: 
```c
    register = 0b00000000000101000000000000000000 | 
    0bxxxxxxxxxxx1x1xxxxxxxxxxxxxxxxxx = 
     0bxxxxxxxxxxx1x1xxxxxxxxxxxxxxxxxx;
```
Again we simplify the sequence: 
```c
    0b00000000000101000000000000000000 = (0b101 << 18);
```

Finally, we can perform AND and OR bitwise operations sequentially to get the desired result:
```c
    register = register & ~(0xf << 18);
    register = register | (0b101 << 18);
```

To set  n's bit of the register, we do this operation:
```c
    register = register | (1 << n);
```


###  Configuring Pins using the CMSIS library and Controlling them
Finally, we are ready to program the GPIO Peripheral using only the CMSIS library.
1. First we configure PA9 and PA10 as GPIO output pins:
    ```c
    GPIOA -> MODER &= ~(0x3 << 18);
    GPIOA -> MODER |= (0x1 << 18);
    GPIOA -> MODER &= ~(0x3 << 20);
    GPIOA -> MODER |= (0x1 << 20);
    ```
2. Next, we configure PB7 as GPIO input pin:
    ```c
    GPIOB ->MODER &= ~(0x3 << 14);
    ```
3. But before configuring the GPIO peripheral, we have to enable the clock in PORT B and A. We will discuss clocks later, but it is an essential component for the microcontroller. We work with the AHB2ENR register of the RCC peripheral. It is necessary to set the two least significant bits of this register. Again, we can use the CMSIS library to do that:
    ```c
    RCC -> ANB2ENR |=0x3;
    ```
Also, we connect a pull-up resistor using the PUPDR register. Finally, we collect all these fragments and define a function for configuring GPIO peripheral:

```c
void gpio_init()
{
    // GPIOA, Pin 10 and Pin 9, output mode
    RCC ->AHB2ENR |= 0x3;
    
    LED2_CONTROL_GPIO_Port ->MODER &= ~(0X3 << LED2_CONTROL_Pin_Pos * 2);
    LED2_CONTROL_GPIO_Port ->MODER |= (0x01 << LED2_CONTROL_Pin_Pos * 2);
    
    LED1_CONTROL_GPIO_Port ->MODER &= ~(0X3 << LED1_CONTROL_Pin_Pos * 2);
    LED1_CONTROL_GPIO_Port ->MODER |= (0x01 << LED1_CONTROL_Pin_Pos * 2);

    // GPIOB, pin 7
    BUTTON_GPIO_Port ->MODER &= ~(0X3 << BUTTON_Pin_Pos * 2);
    
    // pull-up resistor, pin 7, PORT B
    BUTTON_GPIO_Port ->PUPDR &= ~(0X3 << BUTTON_Pin_Pos * 2);
    BUTTON_GPIO_Port ->PUPDR |= (0x1 << BUTTON_Pin_Pos * 2);
}
```

In the code snippet above, we used the symbolic names defined in main.h

Next, as we did using the HAL API, we have to continuously check the state of the button and control the LEDs. We work with the IDR register to read the state of the input pins. To get the state of the specific pin, we use the AND bitwise operator. This statement is true if PB7 is in a reset state (button is pressed):
```c
if(GPIOB -> IDR &  (1 << 7))
{
// ....
}
```

We work with the BSRR register to set/reset the output pins. This register has lower and upper parts. They are used to set and reset
corresponding bits, respectively. For instance, if we want to set PA10, we write the following expression:

```c
GPIOA ->BSRR |= 1 << 10;
```

To reset PA10,

```c
$GPIOA ->BSRR |= 1 << 26;
```

We just add 16 to the pin number to find the corresponding bit to reset this pin. Finally, using all these lines, we write this code within \textit{while(1)} loop:
```c
if(BUTTON_GPIO_Port -> IDR) &  (0x1 << BUTTON_Pin_Pos))
{
LED2_CONTROL_GPIO_Port -> BSRR |= 0x01 << (LED2_CONTROL_Pin_Pos + 16); 
} else {
LED2_CONTROL_GPIO_Port -> BSRR |= 0x01 << LED2_CONTROL_Pin_Pos;
}
```

Just to let you know, we used macros when writing code. We defined them within *main.h* file:

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292086/gpio_port_pin_defines_y0im3t.png" alt="Gpio Port defines within main.h" width="500">

<em>GPIO PIN defines within main.h</em>



