Installing Vega SDK
===================

Supported Systems
-----------------

Vega SDK supports Linux machines only.Currently the Linux distributions that support Vega SDK are :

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

- The Vega Tools

Install the Vega Tools
----------------------

Vega Tools contains necessary RISC-V Toolchains to compile C/C++ programs and other utilities.To Install Vega Tools :

.. code-block:: bash

   git clone https://gitlab.com/cdac-vega/vega-tools.git
   cd vega-tools
   ./setup-env.sh

Install the Vega SDK
---------------------

To install Vega SDK :

.. code-block:: bash

   git clone https://gitlab.com/cdac-vega/vega-sdk.git
   cd vega-sdk
   ./setup-env.sh

Updating the SDK/Tools
----------------------

If you'd like to update your SDK/Tools to the latest version, goto repspective directory and :

.. code-block:: bash

   git pull origin master
   git submodule update --init --recursive
   ./setup-env.sh

.. note::
   It is recommended to update **Vega Tools** before you update **Vega SDK**.

