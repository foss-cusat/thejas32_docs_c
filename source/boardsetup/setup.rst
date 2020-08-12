Setting Up The Board 
====================

Powering the board
-------------------

There are three ways of powering Arty-7 series board. This power source can come from the Digilent USB-JTAG port (J10) or it can be derived from a 7 to 15 Volt DC power supply that’s connected to the Power Jack (J13) or Pin 8 of Header (J7). For more information about powering the board read `Arty A7 Power Supplies`_. 

In this entire flow we recommend using **micro USB**, as it can be used to power the board, program the FPGA and also can function as primary UART in one go.

Basic connection
----------------

The basic connection of the board prior to the advanced usage (while using separate connections from GPIO’s or voltage pins to other modules) can be observed in the image attached. As seen from the following figure user needs to connect a micro USB to the connector J10.

.. image:: arty-7/usb-power.jpg
    :align: center
    :alt: Micro USB Connection

This connector’s primary function is to provide power to the board as well as to act as a programming interface (via FTDI FT2232H). In our design this connector also serves as primary UART (UART0) (unless the user designates the UART function to any of the other two available ones). Once the board gets powered there will be 2 LED indications (LD8 and LD11). Once FPGA is programmed there will be two other LED indications (LD4 and LD3) (since FLASH programming is faster all the specified). Always make sure that the position of Slide switch SW3 is ON (refer :ref:`Board pin mapping`.)

If everything is correct then user can see the bootloader in the UART terminal (refer :ref:`Setting Up Serial Device`). The program from the user can be sent by referring :ref:`Uploading Program to Target Board`.

.. _Arty A7 Power Supplies:
   https://reference.digilentinc.com/reference/programmable-logic/arty-a7/reference-manual#power_supplies

