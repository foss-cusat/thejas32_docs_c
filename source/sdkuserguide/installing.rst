Installing Vega SDK
===================

Supported Systems
-----------------

Vega SDK currently supports only Linux.

Linux support is officially provided to distributions we distribute
builds of the RISC-V toolchain for. Currently, these distributions are

- Ubuntu 18.04
- Ubuntu 20.04

We expect other Linux distributions to work as well, provided that the
user can either run our provided toolchains on them or produce their own
toolchain.

Prerequisites
-------------

To use this SDK, you will need the following software available on your machine:

- GNU Make
- Git
- Minicom
- The Vega Tools

Install the Vega Tools
----------------------

Vega Tools contains necessary RISC-V Toolchains to compile C/C++ programs.To Install Vega Tools :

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

If you'd like to update your SDK/Tools to the latest version, goto repspective directory and:

.. code-block:: bash

   git pull origin master
   git submodule update --init --recursive

