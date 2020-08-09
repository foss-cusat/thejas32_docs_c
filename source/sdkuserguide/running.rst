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

Resetting Target Board
----------------------

You could reset target board by pressing the reset button.You should reset the Board every time before you upload programs to the Board.

Uploading Program to Target Board
---------------------------------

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

