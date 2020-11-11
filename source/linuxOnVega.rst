************************
Linux On Vega 
************************

.. index:: Linux On Vega

.. toctree::
   :maxdepth: 2
   
Linux for VEGA is maintained at `VEGA Software Repository`_ ``/operating-systems/linux-on-vega``. Only THEJAS64 supports Linux.

.. _VEGA Software Repository:
   https://gitlab.com/cdac-vega/

Install VEGA Linux Toolchain
-----------------------------
VEGA Linux Toolchain contains necessary RISC-V Toolchains to compile C/C++ programs for Linux. To Install VEGA Linux Toolchain :

.. code-block:: bash

	git clone https://gitlab.com/cdac-vega/operating-systems/linux-on-vega/linux-toolchains.git

Also add the toolchain path to ``.bashrc`` file.

Download Precompiled Linux Image
--------------------------------

Precompiled Linux for VEGA is available at `VEGA Software Repository`_. To download precompiled Linux, 

.. code-block:: bash

	git clone https://gitlab.com/cdac-vega/operating-systems/precompiled-images.git
   
   
Inside the ``precompiled-images`` directory, ``Linux`` directory contains precompiled linux image `(bbl.bin)` and device tree file `(riscv.dts)`.

Uploading Linux image to board
--------------------------------

- Reset Board and wait **3** seconds till board is ready for **Ethernet mode**. 
- Copy **bbl.bin** and **riscv.dts** to ``vega-tools/utils/eth_transfer`` directory.
- Edit **env.txt** for sending two files. Refer sample **env.txt** :
   .. literalinclude:: linuxOnVega/files/env.txt
      :language: none
      :emphasize-lines: 6, 9, 10, 13, 16, 19
- Now generate binary device tree file `(riscv.dts)` by,

   .. code-block:: bash
   
      dtc -O dtb -o riscv.dtb riscv.dts
      
- Now upload Linux image to target board using **send.sh** script. To upload use

   .. code-block:: bash
   
      ./send.sh bbl.bin riscv.dtb
      
Compiling Applications for Linux
---------------------------------

To compile programs for Linux, use the VEGA Linux Toolchain. For example, to compile a C file *sample.c*, 

   .. code-block:: bash
   
      riscv64-buildroot-linux-gnu-gcc sample.c -o smaple.out
      
To run this you have to send executable *smaple.out* to Linux running on board using **scp**.


.. note::
   Before doing **scp** to Linux running on board, board should get a vaild **IP**, either dynamic IP using **udhcpc** command or static IP using **ifconfig** command.

