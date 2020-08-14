Programming FPGA Con​figuration Flash​
======================================

This method should only be followed if there is change in the **.mcs** file.

#. Download the zip file from the website or use the mcs emailed directly.

#. Extract it anywhere and move inside the folder vega-tools/utils/fpga_tools/**your_target_board**.

#. After the above step is done, in the terminal execute **./mcs_upload.sh**. This will automatically start programming the FLASH with the given **.mcs** file.

#. Always press the **PROG button** for board reset after programming Flash. Find PROG button from :ref:`Board pin mapping`.

#. After programming, check the UART terminal (refer :ref:`Setting Up Serial Device`) for  the bootloader.

#. Programming status are indicated by 2 LED indications (LD8 and LD11).
