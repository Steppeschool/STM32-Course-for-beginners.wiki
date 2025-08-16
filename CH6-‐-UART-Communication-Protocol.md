# UART Communication Protocol

USART stands for Universal Synchronous /Asynchronous Receiver Transmitter. UART is one of the oldest communication protocols, and nowadays, people mainly use it to establish communication between the microcontroller and a computer.

Along with a conventional ground pin, UART has RX and TX lines. Also, the clock line is added in the synchronous version of UART (USART). However, we focus on the asynchronous protocol version, omitting the clock line.

Due to the lack of a clock line, devices that are communicating through UART have to operate at the same baud rate (operating frequency). Commonly used baud rates are 4800 bps, 9600 bps, 19200 bps, 115200 bps, etc.

Let's look at how UART operates at a low level in detail. In the Idle state, the TX line is held high. Then, the transmitter keeps the line low for a one-bit duration, signaling the receiver the onset of the transaction. Then the transmitter transmits data (either 7, 8, or 8 bits). To signal the end of the transaction, we have a stop bit (keeping the line high for one bit). There is an optional parity bit to detect errors.


<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1755292097/usart_hal_configuration_snzdej.png" alt="STM32CUbeMx Uart Configuration" width="700">

<em>STM32CUbeMx Uart Configuration</em>

To crystallize our understanding of UART, let's consider an example of sending one-byte data: the letter' W..' From the ASCII table, we identify the letter's number: $0x57 = 0b01010111$. After the start bit, the transmitter will convey these bits starting from the least significant bit. If we utilize odd parity, we keep the parity bit low because we already have an odd number of logical ones. Conversely, we must set the parity bit to use when having an even parity.

However, we do not need to worry about the details because the microcontroller will handle all the dirty jobs.

![UART example](figures/uart_example.png){#fig:uart_example width="90%"}

## UART, HAL API

To enable UART2 using STM32CubeMx Software, we open Connectivity->USART2 and choose the Asynchoronous mode. We keep all parameters by default, including baud rate (115200 Bits/s) and word length (8 bits).

![UART configuration, CubeMx
software](figures/usart_hal_configuration.png){#fig:usart_hal_configuration
width="90%"}

When it comes to pinout, usually, UART pins are connected to the ST-LINK. It allows sending data to the computer without a UART-to-USB converter.

**To receive data through UART**, we utilize $HAL\_UART\_Receive$ function. It has four arguments:

1.  **huart** - UART handle

2.  **pData** - pointer to data buffer

3.  **Size** - amount of data elements to be received

4.  **Timeout** - timeout duration

**To transmit data through UART**, we utilize HAL_UART_Transmit. It has four arguments:

1.  **huart** - UART handle.

2.  **pData** - Pointer to data buffer.

3.  **Size** - Amount of data elements to be sent.

4.  **Timeout** - Timeout duration.

Both functions return HALStatusTypeDef status:

1.  **HAL_OK** - the function worked as expected

2.  **HAL_ERROR** - an error occurred

3.  **HAL_BUSY** - UART is busy with other transactions

4.  **HAL_TIMEOUT** - timeout happened

We write this code to receive a command from the computer to change the mode of the LEDs:

```c
while(1) 
{
    hal_receive_status = HAL_UART_Receive(&huart2, uart_received_data, 10, 100); 
    if (hal_receive_status == HAL_OK) 
    {
      led_mode = uart_received_data[8]; 
      text_uart[17] = led_mode;
      HAL_UART_Transmit(&huart2, text_uart, sizeof(text_uart), 100);
    }
}
```

if statement is necessary to verify the reception of the data.
