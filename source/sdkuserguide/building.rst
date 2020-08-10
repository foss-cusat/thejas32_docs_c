Building a Project
==================

.. index:: Build a VEGA SDK Project

Building example Projects
-------------------------

To compile an example project, say *hello_world*

.. code-block:: bash

    cd examples/uart/hello_world/
    make

If the result is :

.. code-block:: bash

    Compiling hello.c
    Build successful!

then your build is sucessfull.After a sucessfull build, an **elf** file, **.bin** file, **.hex** file will be created in the ``build/`` directory. 
 
Cleaning a Target Program Build Directory
-----------------------------------------

The clean target can be used to restore a **target** program’s directory to a clean state.

.. code-block:: bash

    make clean
