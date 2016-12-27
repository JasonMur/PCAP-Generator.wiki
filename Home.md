Welcome to the PCAP-Generator wiki!

This project builds on the previous 2 (I2CMatrix and DP83848) to create a PCAP interface.  The FPGA design again uses the Raspberry Pi I2C interface to provide commands and read the status of the DP83848 internal registers.  I have also added a FIFO using the LogiPi's on board SDRAM.  This buffer allows for continuous capture of network traffic, whilst the Raspberry Pi SPI Interface allows software to flush the buffer, reading stored packets.

![](https://github.com/JasonMur/PCAP-Generator/blob/master/phyProject2.png)
The Epoch generator ensures packets are stamped with microsecond accuracy.  The Phy Registers allow the user to set the time and reset/set the FIFO pointer.  If left to run the design will fill the FIFO buffer with packet data until a buffer overrun is reached.