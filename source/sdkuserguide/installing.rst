Installing VEGA SDK
===================

Supported Systems
-----------------

VEGA SDK supports Linux machines only. Currently the Linux distributions that support VEGA SDK are :

- Ubuntu 18.04
- Ubuntu 20.04

We expect other Linux distributions to work as well, provided that the
user can either run our provided toolchains on them or produce their own
toolchain.

Prerequisites
-------------

To use this SDK, you will need the following software available on your Linux machine :

- GNU Make

  .. code-block:: bash
  
   sudo apt update
   sudo apt install build-essential

- GNU Autoconf  

  .. code-block:: bash
    
   sudo apt install autoconf

- Git

  .. code-block:: bash
    
   sudo apt install git

- Minicom

  .. code-block:: bash
    
   sudo apt install minicom

- VEGA Tools

.. index:: Install VEGA Tools

Install VEGA Tools
------------------

VEGA Tools contains necessary RISC-V Toolchains to compile C/C++ programs and other utilities. To Install VEGA Tools :

.. warning::
   Watch `How to get cdac-vega GitLab access video`_ before you **clone**.

.. code-block:: bash

   git clone https://gitlab.com/cdac-vega/vega-tools.git
   cd vega-tools
   ./setup-env.sh
   cd ..

.. index:: Install VEGA SDK

Install VEGA SDK
----------------

Clone VEGA SDK

.. code-block:: bash

   git clone https://gitlab.com/cdac-vega/vega-sdk.git
   cd vega-sdk

VEGA SDK supports several development boards. Choose the setup script according to your target development board.  

- For **THEJAS32** (Arty A7-35T)

  .. code-block:: bash

   ./setup-thejas32.sh

- For **THEJAS64** (Arty A7-100T)

  .. code-block:: bash

   ./setup-thejas64.sh

.. index:: Update VEGA SDK

Updating the SDK/Tools
----------------------

If you'd like to update your SDK/Tools to the latest version, go to respective directory and :

.. code-block:: bash

   git pull origin master
   git submodule update --init --recursive

.. note::
   It is recommended to update **VEGA Tools** before you update **VEGA SDK**.

.. _How to get cdac-vega GitLab access video:
   https://www.youtube.com/watch?v=FiFmj9SZi8g

