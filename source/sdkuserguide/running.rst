Running Program on Target Board
===============================

.. index:: Run VEGA SDK Project

Setting Up Serial Device
------------------------

Since we use ``uart0`` as stdout and stdin, we need to setup the serial device.Here we use Linux program ``minicom`` for serial communication, But you could use any serial communication programs like ``python-serial``.

To setup minicom :

.. code-block:: bash

   sudo minicom -D /dev/ttyUSB0 -b 115200 

- **-D** option is used to specify serial device.
- **-b** option is used to specify baudrate.

.. note::
   Make sure that you use the correct **serial device**! In most cases it would be ``/dev/ttyUSB0``.

   ``minicom -h`` will give you an idea of rest options avilable in minicom.

.. index:: Reset Board

Resetting Target Board
----------------------

You could reset target board by pressing the **reset button**.You should reset the Board every time before you upload programs to the Board.You could find **reset button** of your target board from :ref:`Board pin mapping`.

Uploading Program to Target Board
---------------------------------

While uploading, we are trasfering the **.bin** file to the target board and executing that file on target board.Since VEGA SDK support many development boards, each board have unique way of uploading.Follow the steps of your target board.

Arty 35T (Thejas 32)
""""""""""""""""""""
Thejas 32 SoC in Arty 35T uses **UART** *(XMODEM protocol)* to upload program.

.. warning::
    Make sure that board is **reseted** and **minicom** is open before you upload program.

Arty 100T (Thejas 64)
"""""""""""""""""""""
Thejas 64 SoC in Arty 100T uses **Ethernet** *(Raw Packet)* to upload program.

.. warning::
    Make sure that you **connected ethernet** cable to board and board is **reseted** before you upload program.

You could upload program to target board ``make`` command.We use ethernet to upload program to Board.To upload program goto progam directory and open in Termial and :

.. code-block:: bash

   make upload

If the file was uploaded sucessfully, then you will see something like this in terminal :

.. code-block:: bash
   
   Sat Jul 18 23:16:27 IST 2020
   No of files :1
   address 1 : 0x80000000 [ bbl.bin ]
   entry : 0x80000000
   Mac : a02201018e
   Total files :1
   File : bbl.bin
   Read count 7076644 
   ..........File checksum: 16ab1ad5 

