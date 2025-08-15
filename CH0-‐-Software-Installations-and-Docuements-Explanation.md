
## Documents explanation

Working with microcontrollers inevitably requires using datasheets, reference manuals, and other technical documents. Although every
technical report has its purpose, it might not be evident to beginners. Hence, I would like to clarify the function of frequently
used documents.

The microcontroller's **datasheet** provides general information about the microcontroller, including its peripherals, the pinout, power
consumption, etc. The **reference manual** provides more comprehensive information about peripherals, registers, and various other topics. We will
mainly work with reference manuals. Another type of document is a **user manual**. Rather than microcontrollers, they are designed for
microcontroller boards. For example, if you are looking for details on the board you are using, you have to check the user manual for the
board. Finally, **application notes** provide specific yet exhaustive information about a very narrow topic. For instance, if you want to know
the Analog-to-Digital-Converter operation modes of STM32 MCUs, you need to find the application note for it.

## IDE installation

For the software installation, please visit the web page: <https://www.st.com/en/development-tools/stm32cubeide.html> or google
*STM32CubeIDE install*. You will find the installation links for various operating systems on this page. Click on the one that corresponds to
your operating system (Windows, Linux, MAC, etc.). When pressing the link, a license agreement pops up. We push the \"accept\" button and
continue (we do not have any other option, though).

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292093/stm32cubeide_os_screen_mdyurn.png" alt="STM32CubeIde
versions" width="700">

Next, we need to enter our first name, last name, and email address. Then we press Download and should receive an installation link on an
The email address we entered.

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292093/stm32installation_email_mlcbkt.png" alt="STM32CubeIde
Installation" width="700">

We open our email, click the Download now button, and the download of a zip file should start immediately.

<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292093/stm32installation_download_button_a758gn.png" alt="STM32CubeIde
Installation" width="700">

Eventually, we open the file and run the execution file. The
installation process is straightforward. We agree with the license
agreement; we keep the destination folder and install the drivers (by
default). After all these procedures, the IDE installation will be over.

