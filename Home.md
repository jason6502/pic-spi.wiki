# PIC-SPI Usage

### Register Summary

* Address 0:  Reads as a status register, writes as a control register
* Address 1:  Reads and writes as data
* Address 2:  Reads as a status register (future), writes as a second control register
* Address 3:  Reads and writes as the slave select register (bits 3-0 only)

### Overview

The master clock of the pic-spi runs at approximately 16 MHz.  This clock frequency is divided down based on a 5-bit value found in b7-b3 of the second control register (address 2).  The maximum supported SPI clock frequency is hardware limited to 8 MHz.  The default SPI clock frequency is 1 MHz.

SPI is a bidirectional protocol.  In other words, for every byte that is transmitted, a byte is simultaneously received.  Some devices are inherently read-only (like an ADC) but still need to have data written to them for configuration and command.  Other devices are inherently write-only (like a DAC) and may not need to be physically connected to a read line unless it is desired to receive status information from them.

SPI is also a master/slave protocol.  The master is the only device that is capable of initiating communications on the SPI bus.  Typically, the CPU is the master and the peripheral is a slave device, but there may be exceptions, especially in multiprocessor environments.  The initial implementation of pic-spi will only support master-mode, with slave-mode being added later on the development path.

### Physical Connections to SPI Devices

1. MISO:  Master in, slave out
2. MOSI:  Master out, slave in
3. SLK:   Serial clock
4. SS:    Slave select

### Data Transfer in Normal Mode (Fast RX bit clear):

1. The CPU configures the pic-spi by writing to the config register(s) (address 0, 2).
2. The CPU selects the slave(s) it wishes to communicate with by writing to the slave select register (address 3).  If more than one slave is selected, it is important that they be write-only devices to avoid contention on the MISO line.
3. In polled mode, the CPU waits for the Transfer Complete flag (bit 7) in the status register to become set.  In interrupt-driven mode, an interrupt will be generated at the completion of every SPI data transfer.
4. The CPU writes to the transmit data register at address 1.  This is always necessary, even if it is desired to only use the data that is read from the device (however, see Fast RX mode).  This write initiates the process of transferring data on the SPI bus.
5. In polled mode, and if received data is needed, the CPU again waits for the Transfer Complete Flag (bit 7) of the status register to become set before reading from the Receive Data Register at address 1.  In interrupt-driven mode, an interrupt will be generated at the completion of every SPI data transfer at which point the Receive Data Register at address 1 should be read.
6. We loop back to step 3 until the transfer is completed.
7. The CPU deselects the slave(s) it selected in step 2 by writing a zero to the slave select register (address 3).

### Data Transfer in Fast RX Mode:

1. The CPU configures the pic-spi by writing to the config register(s) (address, 0, 2).  Bit 4 of the first config register must be set for Fast RX mode to be active.
2. The CPU selects the slave(s) it wishes to communicate with by writing to the slave select register (address 3).  If more than one slave is selected, it is important that they be write-only devices to avoid contention on the MISO line.
3. The first transfer in a sequence would typically be initiated by writing to the Transmit Data Register at address 1.
4. In polled mode, the CPU waits for the Transfer Complete flag (bit 7) in the status register to become set.  In interrupt-driven mode, an interrupt will be generated at the completion of every SPI data transfer.
5. The CPU reads from the Receive Data Register at address 1.  This will automatically initiate a new transfer with a dummy byte (value 0) being transmitted.
6. We loop back to step 4 until the transfer is completed.
7. The CPU deselects the slave(s) it selected in step 2 by writing a zero to the slave select register (address 3).

An application may switch between Normal Mode and Fast RX Mode in order to optimize throughput.  For example, when addressing an SPI memory device, the application may need to first write out a memory address to the SPI bus in normal mode, before switching to Fast RX Mode in order to read memory data back from the memory device.

### First Configuration Register (address 0, write only)

* Bit 7:  chip enable
* Bit 6:  irq enable (generate interrupts)
* Bit 5:  reserved
* Bit 4:  fast RX mode (master mode only)
* Bit 3:  tri-state MOSI
* Bit 2:  reserved
* Bit 1:  clock polarity (master mode only)
* Bit 0:  clock phase (master mode only)

### Status Register (address 0, read-only)

* Bit 7:  transfer complete flag (cleared on read or write of data register)
* Bit 6:  irq enable
* Bit 5:  reserved
* Bit 4:  fast RX mode (master mode only)
* Bit 3:  tri-state MOSI
* Bit 2:  reserved
* Bit 1:  transmit overrun error (clear on read from receive data register)
* Bit 0:  receive overrun error (clear on read from receive data register)

When slave mode is supported in the future, bit 7 of the configuration register may become a mode selection (1=master mode, 0=slave mode) and bits 4-0 will become available for use in this mode.  Additionally, the meaning of some of the bits in the status register may change depending on which mode is active as necessary.

### Second Configuration Register (address 2, write only)

* Bits 7-3:  clock prescaler
* Bits 2-0:  reserved

### Clock Prescaler Values (b7-b3 of Second Config Register)

    Value        Clock Rate
    -----------------------
    00000          31.3 kHz
    00001          35.7 kHz
    00010          41.7 kHz
    00011          50.0 kHz
    00100          62.5 kHz
    00101          83.3 kHz
    00110         125.0 kHz
    00111         250.0 kHz
    01000         125.0 kHz
    01001         142.9 kHz
    01010         166.6 kHz
    01011         200.0 kHz
    01100         250.0 kHz
    01101         333.3 kHz
    01110         500.0 kHz
    01111        1000.0 kHz
    10000         500.0 kHz
    10001         571.5 kHz
    10010         666.7 kHz
    10011         800.0 kHz
    10100        1000.0 kHz
    10101        1333.3 kHz
    10110        2000.0 kHz
    10111        4000.0 kHz
    11000        2000.0 kHz
    11001        2285.7 kHz
    11010        2666.7 kHz
    11011        3200.0 kHz
    11100        4000.0 kHz
    11101        5333.3 kHz
    11110        8000.0 kHz
    11111        INVALID

### Slave Select Register (address 3, read/write)

* Bits 7-4:  reserved
* Bits 3-0:  slave select corresponding to pins 2-5 on the PIC
