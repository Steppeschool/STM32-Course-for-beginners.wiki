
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

The microcontroller cannot provide enough current to drive several LEDs. Although it is purely optional, you can use transistors, as shown in the
Figure below:
<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292086/GPIO_configuration_transistors_emp4gc.png" alt="Hardware Configuration with transistors" width="700">

## GPIO HAL programming

We are familiar with the essentials of the GPIO peripheral, so we are ready to start coding. First, we will learn how to program using the
STM32CubeMx software.

### Launching IDE and Creating a Project

When we launch STM32CubeIDE, it will ask for a workspace. Workspace is a folder where we can store multiple projects. You can create a folder for this course and browse it when launching the IDE.

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292097/workspace_browse_taiqtd.png" alt="STM32CubeIDE workspace" width="700">

Next, we need to create a new STM32 Project. At this step, we select the microcontroller or the board we are willing to program.

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292093/target_selector_fs7hph.png" alt="STM32CubeIDE workspace" width="700">

### STM32CubeMX Graphical Tool

You will find the **IOC** file within the project folder when you create the project. This file is the STM32CubeMX tool to configure the
peripherals without writing any code. The figure below shows the typical view of this software. On the left side, there is a list of categories of peripherals. In the center, we find the graphical view of the microcontroller. We can configure the pins by just pressing them.

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292085/cubemx_software_jmyae7.png" alt="STM32CubeMx SOftware" width="700">
