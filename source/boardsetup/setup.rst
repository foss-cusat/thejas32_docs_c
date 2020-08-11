Setting Up The Board 
====================

Powering the board
-------------------

There are three ways of powering Arty-7 series board. This power source can come from the Digilent USB-JTAG port (J10) or it can be derived from a 7 to 15 Volt DC power supply that’s connected to the Power Jack (J13) or Pin 8 of Header (J7). For more information about powering the board read `Arty A7 Power Supplies`_. 

In this entire flow we recommend using **micro USB**, as it can be used to power the board, program the FPGA and also can function as primary UART in one go.

Programming the board
---------------------

Basic connection
^^^^^^^^^^^^^^^^

The basic connection of the board prior to the advanced usage (while using separate connections from GPIO’s or voltage pins to other modules) can be observed in the image attached. As seen from the following figure user needs to connect a micro USB to the connector J10.

.. image:: arty-7/usb-power.jpg
    :align: center
    :alt: Micro USB Connection

This connector’s primary function is to provide power to the board as well as to act as a programming interface (via FTDI FT2232H). In our design this connector also serves as primary UART (UART0) (unless the user designates the UART function to any of the other two available ones). Once the board gets powered there will be 2 LED indications (LD8 and LD11). Once FPGA is programmed there will be two other LED indications (LD4 and LD3) (since FLASH programming is faster all the specified). Always make sure that the position of Slide switch SW3 is ON (refer :ref:`Board pin mapping`.)

Board Prerequisites
^^^^^^^^^^^^^^^^^^^

Vivado lab tools
""""""""""""""""

- First the user has to create a `Free Xilinx Account`_.

- Once the account is created login and download **vivado labtools** *(full version not required)* and install.

- For details about installation refer  `Vivado labtools installation video`_.

.. _Arty A7 Power Supplies:
   https://reference.digilentinc.com/reference/programmable-logic/arty-a7/reference-manual#power_supplies

.. _Free Xilinx Account:
   https://www.xilinx.com/registration/create-account.html

.. _Vivado labtools installation video:
   https://www.youtube.com/

Program scripts
"""""""""""""""

- mcs_upload

- data_upload

Default mode
^^^^^^^^^^^^

This method is followed when the user is expected to use the **Bootloader embedded bit file** provided within the FLASH. This method is preferred if the user wishes to check multiple programs with base bootloader provided.

In this mode the user once establishing the basic connection as above, can see the bootloader in the UART terminal. The program from the user can be sent by referring :ref:`Uploading Program to Target Board`.

Programming FLASH with the given Bit generated MCS file
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

In this method we specify programming of the board with a given **.mcs** file for Bit file *(as well as for program also)*. Two cases are explained below one in which program can also be embedded into FLASH and another where program has to be given separately. This method should only be followed if there is change in the .mcs file provided by the organization or the user wants to embed the program into the FLASH along with the SoC.

For given MCS file and program to be sent separately
""""""""""""""""""""""""""""""""""""""""""""""""""""

For this use the scripts the user only have to use the **mcs_upload** script, just follow the steps below :

- Download the zip file from the site

- Extract it anywhere and move inside the folder ""

- In the folder user will find install_dir.txt file which would be empty. Copy the path of vivado bin directory in the .txt file, Eg :-*/home/user/Vivado_Lab/2020.1/bin/* (the name of the directory may vary according to the system, user just need to make the bin directory pointed contains vivado_lab script)

- After the above step is done, in the terminal call **./mcs_upload.sh**. This will automatically start programming the FLASH with the given **.mcs** file (in the same location).

- Always press the PROG button for board reset after programming FLASH

- After programming is done just check the UART terminal (refer :ref:`Setting Up Serial Device`) to find the bootloader.

- Confirmation for programming can be done by

For given MCS file and program to be embedded in FLASH
""""""""""""""""""""""""""""""""""""""""""""""""""""""

For this use the scripts the user only have to use the **data_upload script**, just follow the steps below :

- Download the zip file from the site

- Extract it anywhere and move inside the folder "" 

- In the folder user will find install_dir.txt file which would be empty. Copy the path of vivado bin directory in the .txt file, Eg :-*/home/user/Vivado_Lab/2020.1/bin/*  (the name of the directory may vary according to the system, user just need to make the bin directory pointed contains vivado_lab script).

- After this copy your program file **.bin** to the same folder.

- After the above step is done, in the terminal call **./data_upload.sh**. This will automatically start programming the FLASH with the given .mcs file (in the same location)

- Always press the PROG button for board reset after programming FLASH

- After programming is done just check the UART terminal (refer :ref:`Setting Up Serial Device`) to find the bootloader.

- Confirmation  for programming can be done by

.. note::
   **Bootloader embedded bit file** :- This is a bit file configuration that has been modified with bootloader *(provided as MEM file)*.
