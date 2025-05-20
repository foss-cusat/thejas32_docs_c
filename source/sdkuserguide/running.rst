Running Program on Target Board
===============================

.. index:: Run VEGA SDK Project

Setting Up Serial Device
------------------------

We are using Linux application ``minicom`` for serial communication. You could use any other serial communication applications like ``python-serial``.

.. note::
   Make sure that the board is connected to the host PC via micro USB cable. Also ensure that you use the correct **serial device**! In most cases it would be ``/dev/ttyUSB0``.
   
   ``minicom -h`` will give you an idea of options avilable in minicom.
   
To setup minicom :


.. code-block:: bash

   sudo minicom aries
  

.. index:: Reset Board

Resetting Target Board
----------------------

You could reset target board by pressing the **reset button**. You should reset the Board every time before you upload programs to the Board. You could find **reset button** of your target board from :ref:`Board pin mapping`. If your reset was correct you will see something like this in terminal :

.. literalinclude:: minicom/bootloader_data.txt
   :language: none

Uploading Program to Target Board
---------------------------------

While uploading, we are transferring the **.bin** file to the target board and executing that file on target board. VEGA SDK supports many methods for uploading program. Follow the method supported by your target board. Upload mode is set using **BOOT SEL** Switch. Find BOOT SEL Switch from :ref:`Board pin mapping`.

+------------------------------+-----------------------+----------------------------------+
| ARIES                        | BOOT SEL OPEN         | :ref:`Uploading Using UART`      |
| Board                        +-----------------------+----------------------------------+          
|                              | BOOT SEL CLOSE        | :ref:`Boot from Flash`           |  
+------------------------------+-----------------------+----------------------------------+

Uploading Using UART
^^^^^^^^^^^^^^^^^^^^

Uploading using **UART** method uses **XMODEM protocol** to upload program.

#. Open **minicom**, **reset** board and make sure Transfer mode is **UART XMODEM**.

#. Use **CTRL+A S** to enter file sending menu and select **xmodem** by pressing **Enter**.

   .. literalinclude:: minicom/file_sending_menu.txt
      :language: none
      :emphasize-lines: 4

#. In the next window, with **space bar** select the **.bin** file to be transferred, by pressing **Enter**, transfer process starts.

#. Wait until the process is completed. The screen should display how much data has been transferred.

#. After completing transfer the Program will start to execute.


Boot from Flash
^^^^^^^^^^^^^^^

#. Download the `flasher.bin` file from the following link and place it in the `vega-sdk/bin` directory:  
   `Download flasher.bin <https://cdac-vega.gitlab.io/_static/files/flasher.bin>`_

#. Launch **minicom**, **reset** the board, and ensure that the transfer mode is set to **UART XMODEM**.

#. Press **CTRL+A S** to access the file transfer menu, and select the **xmodem** protocol by pressing **Enter**.

   .. literalinclude:: minicom/file_sending_menu.txt
      :language: none
      :emphasize-lines: 4

#. The flash will be erased and will wait for the main program to be transmitted.

#. Transfer your compiled program binary to the board using the xmodem protocol.

#. Place the jumper on header **J12 (BOOT_SEL)**.

#. Reset the board to execute the newly flashed program.

