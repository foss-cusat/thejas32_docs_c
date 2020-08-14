Tools Installation
==================

.. index::Vivado Lab Edition installation

Vivado Lab Edition
------------------

- First the user has to create a `Free Xilinx Account`_.

- Once the account is created, login and download `Vivado Lab Edition 2018.3`_ *(full version not required)*, extract the package and install as follows. Also please install dependent libraries using the below command.

   .. code-block:: bash
   
     sudo apt install libtinfo5 libncurses5
     cd Xilinx_Vivado_Lab_Lin_2018.3_1207_2324
     ./xsetup

- For details about installation refer  `Vivado Lab Edition installation video`_.

- Install the Xilinx cable drivers. Goto **Vivado_Lab**  installation directory and

   .. code-block:: bash

     cd Vivado_Lab/2018.3/data/xicom/cable_drivers/lin64/install_script/install_drivers
     sudo ./install_drivers


.. note::
   WARNING: Cable(s) on the system must be unplugged and then plugged back, in order for the driver scripts to update the cables.

- Add **Vivado Lab Edition** main directory path *(Eg :-/home/user/Vivado_Lab)* to **VEGA_VIVADO_PATH** variable.

   .. code-block:: bash

    export VEGA_VIVADO_PATH=/home/user/Vivado_Lab

.. _Free Xilinx Account:
   https://www.xilinx.com/registration/create-account.html

.. _Vivado Lab Edition installation video:
   https://www.youtube.com/watch?v=yHX5WnjVUH4

.. _Vivado Lab Edition 2018.3:
   https://www.xilinx.com/member/forms/download/xef-vivado.html?filename=Xilinx_Vivado_Lab_Lin_2018.3_1207_2324.tar.gz

VEGA Tools
----------
 Refer :ref:`Install VEGA Tools`.
