Installing VEGA SDK
===================

Supported Systems
-----------------

VEGA SDK supports Linux machines only.Currently the Linux distributions that support VEGA SDK are :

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
    
   sudo apt install build-essential

- Git

.. code-block:: bash
    
   sudo apt install git
   git config --global user.name "Your Name"
   git config --global user.email "youremail@yourdomain.com"

- Minicom

.. code-block:: bash
    
   sudo apt install minicom

- The VEGA Tools

.. index:: Install VEGA Tools

Install the VEGA Tools
----------------------

VEGA Tools contains necessary RISC-V Toolchains to compile C/C++ programs and other utilities.To Install VEGA Tools :

.. code-block:: bash

   git clone https://gitlab.com/cdac-vega/vega-tools.git
   cd vega-tools
   ./setup-env.sh

.. index:: Install VEGA SDK

Install the VEGA SDK
---------------------

To install VEGA SDK :

.. code-block:: bash

   git clone https://gitlab.com/cdac-vega/vega-sdk.git
   cd vega-sdk
   ./setup-env.sh

.. index:: Update VEGA SDK

Updating the SDK/Tools
----------------------

If you'd like to update your SDK/Tools to the latest version, goto repspective directory and :

.. code-block:: bash

   git pull origin master
   git submodule update --init --recursive
   ./setup-env.sh

.. note::
   It is recommended to update **VEGA Tools** before you update **VEGA SDK**.

