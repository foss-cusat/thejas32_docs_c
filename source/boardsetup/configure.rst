Programming FPGA Con​figuration Flash​
======================================

This method should only be followed if there is change in the **.mcs** file provided by the organization.

#. Download the zip file from the site / or use the mcs emailed directly.

#. Extract it anywhere and move inside the folder vega-tools/utils/boards/**your_target_board**.

#. After the above step is done, in the terminal call **./mcs_upload.sh**. This will automatically start programming the FLASH with the given **.mcs** file.

#. Always press the **PROG button** for board reset after programming Flash. Find PROG button from :ref:`Board pin mapping`.

#. After programming is done just check the UART terminal (refer :ref:`Setting Up Serial Device`) to find the bootloader.

#. Confirmation for programming can be done by 2 LED indications (LD8 and LD11). Find LEDs from :ref:`Board pin mapping`.
