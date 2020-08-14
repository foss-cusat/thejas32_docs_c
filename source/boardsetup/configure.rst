Programming FPGA Con​figuration Flash​
======================================

This method should only be followed if there is change in the **mcs** file.

#. Download the **zip** file from the website or use the **mcs** emailed directly.

<<<<<<< HEAD
#. Extract it anywhere and move inside the directory, ``vega-tools/utils/boards/*your_target_board*/``.
=======
#. Extract it anywhere and move inside the folder vega-tools/utils/fpga_tools/**your_target_board**.
>>>>>>> f3b48fc17fe18d49f16aa93971553880257afcd2

#. After the above step is done, in the terminal, execute **./mcs_upload.sh**. This will automatically start programming the Flash with the given **mcs** file.

#. Always press the **PROG** button for board reset after programming Flash. Find **PROG** button from :ref:`Board pin mapping`.

#. After programming, check the UART terminal for  the bootloader (refer :ref:`Setting Up Serial Device`).

#. Programming status are indicated by 2 LED indications (LD8 and LD11).
