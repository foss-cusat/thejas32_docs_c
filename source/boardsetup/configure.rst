Programming FPGA Con​figuration Flash​
======================================

For changing the hardware mcs
------------------------------

This method should only be followed if there is change in the **mcs** file.
  
#. Download the **zip** file from the website or use the **mcs** emailed directly.

#. Extract it anywhere and move inside the directory, ``vega-tools/utils/fpga_tools/*your_target_board*/``.

#. After the above step is done, in the terminal, execute **./mcs_upload.sh**. This will automatically start programming the Flash with the given **mcs** file.

#. Always press the **PROG** button for board reset after programming Flash. Find **PROG** button from :ref:`Board pin mapping`.

#. After programming, check the UART terminal for  the bootloader (refer :ref:`Setting Up Serial Device`).

#. Programming status are indicated by 2 LED indications (LD8 and LD11).


For uploading data (rev. E board with spansion flash)
------------------------------------------------------
  
#. Download the **.bit** file from the website or use the **bit** file emailed directly.

#. Move the **bit** file along with the **program binary** file (user bin) to the directory, ``vega-tools/utils/fpga_tools/*your_target_board*/``.

#. After the above step is done, in the terminal, execute **./data_upload_spansion.sh**. This will automatically generate the required file and program the flash with it.

#. Always press the **PROG** button for board reset after programming Flash. Find **PROG** button from :ref:`Board pin mapping`.

#. After programming, check the UART terminal for  the bootloader (refer :ref:`Setting Up Serial Device`).

#. Programming status are indicated by 2 LED indications (LD8 and LD11).


For uploading data (rev. C board with micron flash)
----------------------------------------------------
  
#. Download the **.bit** file from the website or use the **bit** file emailed directly.

#. Move the **bit** file along with the **program binary** file (user bin) to the directory, ``vega-tools/utils/fpga_tools/*your_target_board*/``.

#. After the above step is done, in the terminal, execute **./data_upload_micron.sh**. This will automatically generate the required file and program the flash with it.

#. Always press the **PROG** button for board reset after programming Flash. Find **PROG** button from :ref:`Board pin mapping`.

#. After programming, check the UART terminal for  the bootloader (refer :ref:`Setting Up Serial Device`).

#. Programming status are indicated by 2 LED indications (LD8 and LD11).

