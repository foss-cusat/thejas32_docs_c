Running Program on Target Board
===============================

.. index:: Run VEGA SDK Project

Setting Up Serial Device
------------------------

We are using Linux application ``minicom`` for serial communication. You could use any other serial communication applications like ``python-serial``.

.. note::
   Make sure that the board is connected to the host PC via micro USB cable. Also ensure that you use the correct **serial device**! In most cases it would be ``/dev/ttyUSB1``.
   
   ``minicom -h`` will give you an idea of options avilable in minicom.
   
To setup minicom :


.. code-block:: bash

   sudo minicom thejas32 
  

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
| THEJAS 32                    | BOOT SEL ON           | :ref:`Uploading Using UART`      |
| (Arty 35T)                   +-----------------------+----------------------------------+          
|                              | BOOT SEL OFF          | :ref:`Uploading To Flash`        |  
+------------------------------+-----------------------+----------------------------------+
| THEJAS 64                    | BOOT SEL ON           | :ref:`Uploading Using Ethernet`  |
| (Arty 100T)                  +-----------------------+----------------------------------+
|                              | BOOT SEL OFF          |  :ref:`Uploading To Flash`       |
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
 
Uploading Using Ethernet
^^^^^^^^^^^^^^^^^^^^^^^^

Uploading using **Ethernet** method uses **Raw Packet** to upload program.

.. warning::
    Make sure that you **connected ethernet** cable to board and board is **reset** before you upload program.

#. Open **minicom**, **reset** board and make sure Transfer mode is **Ethernet**.

#. You could upload program to target board using ``make`` command. To upload program use :

   .. code-block:: bash

      make upload

#. If the file was uploaded successfully, then you will see the following message in terminal :

   .. literalinclude:: minicom/ethernet_sending_log.txt
      :language: none

Uploading To Flash
^^^^^^^^^^^^^^^^^^

This method can be used for **standalone** applications. Here the program is saved in Flash memory. You could upload program to Flash memory in target board using ``make`` command. To upload program use :

.. code-block:: bash

   make flash_upload

