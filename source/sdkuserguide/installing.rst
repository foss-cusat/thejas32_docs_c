Installing MDP SDK
==================

Supported Systems
-----------------

MDP SDK currently supports only Linux.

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
- The MDP Tools

Install the MDP Tools
---------------------

MDP Tools contains necessary RISC-V Toolchains to compile C/C++ programs.To Install MDP Tools :

.. code-block:: bash

   git clone http://10.176.19.212:3000/MDP/mdp-tools.git
   cd mdp-tools
   ./setup-env.sh

Install the MDP SDK
---------------------

To install MDP SDK :

.. code-block:: bash

   git clone http://10.176.19.212:3000/MDP/mdp-sdk.git
   cd mdp-sdk
   ./setup-env.sh

Updating the SDK/Tools
----------------------

If you'd like to update your SDK/Tools to the latest version, goto repspective directory and:

.. code-block:: bash

   git pull origin master
   git submodule update --init --recursive

