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

You could reset target board by pressing the **reset button**.You should reset the Board every time before you upload programs to the Board.You could find **reset button** of your target board from :ref:`Board pin mapping`.If your reset was corret you will see something like this in terminal :

.. literalinclude:: minicom/bootloader_data.txt
   :language: bash
   :emphasize-lines: 11,16

Uploading Program to Target Board
---------------------------------

While uploading, we are trasfering the **.bin** file to the target board and executing that file on target board.Since VEGA SDK support many methods for uploading program.Follow the method supported by your target board.Upload mode is set using **BOOT SEL** Switch.Find BOOT SEL Switch from :ref:`Board pin mapping`.

+-----------------------------+-----------------------+----------------------------------+
| Thejas 32 (Arty 35T)        | BOOT SEL ON           | :ref:`Uploading Using UART`      |
|                             +-----------------------+----------------------------------+          
|                             | BOOT SEL OFF          | :ref:`Uploading To Flash`        |
+-----------------------------+-----------------------+----------------------------------+
| Thejas 64 (Arty 100T)       |                       | :ref:`Uploading Using Ethernet`  |
|                             +-----------------------+----------------------------------+
|                             | BOOT SEL ON           | :ref:`Uploading Using UART`      |
|                             +-----------------------+----------------------------------+
|                             | BOOT SEL OFF          |  :ref:`Uploading To Flash`       |
+-----------------------------+-----------------------+----------------------------------+

Uploading Using UART
^^^^^^^^^^^^^^^^^^^^

Uploading using **UART** method uses **XMODEM protocol** to upload program.

#. Open **minicom**, **reset** board and make sure Transfer mode is **UART XMODEM**.

#. use **CTRL+A S** to enter file sending menu and select **xmodem** by pressing **Enter**.

   .. literalinclude:: minicom/file_sending_menu.txt
      :language: bash
      :emphasize-lines: 4

#. In the next window, with a **space** select the **.bin** file to be transferred, by pressing **Enter**, transfer process starts.

#. It remains to wait until the process is completed. The screen should display how much data has been transferred.

#. After completing transfer the Program will start to execute.
 
Uploading Using Ethernet
^^^^^^^^^^^^^^^^^^^^^^^^

Uploading using **Ethernet** method uses **Raw Packet** to upload program.

.. warning::
    Make sure that you **connected ethernet** cable to board and board is **reseted** before you upload program.

#. Open **minicom**, **reset** board and make sure Transfer mode is **ETHERNET**.

#. You could upload program to target board using ``make`` command.To upload program use :

   .. code-block:: bash

      make upload

#. If the file was uploaded sucessfully, then you will see something like this in terminal :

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

Uploading To Flash
^^^^^^^^^^^^^^^^^^

This method can be used for **stand alone** applications.There the program saved in FLASH memory.You could upload program to target board using ``make`` command.To upload program use :

.. code-block:: bash

   make flash_upload

