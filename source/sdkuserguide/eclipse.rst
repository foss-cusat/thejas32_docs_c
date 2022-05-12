Using SDK in IDE (Eclipse)
==========================

.. index:: Eclipse with VEGA SDK

Installing Eclipse IDE
----------------------

Eclipse is a Java-based application and it requires a Java runtime environment (JRE) to be installed in order to run. Install the default OpenJDK package with:

.. code-block:: bash
    
  sudo apt install default-jre


Download **Eclipse IDE installer** for ``Linux 64-bit`` version from https://www.eclipse.org/downloads/

The name of downloaded file will be ``eclipse-inst-linux64.tar.gz``. Extract the archive and :

.. code-block:: bash
    
  cd eclipse-installer
  ./eclipse-inst

Select **Eclipse IDE for C/C++ Developers** and click **INSTALL**. After installation to Open Eclipse go to installation directory 

.. code-block:: bash
     
  ./eclipse

Opening SDK Projects in Eclipse IDE
-----------------------------------

- To open your VEGA SDK project in Eclipse IDE, goto **File** -> **New** -> **Makefile Project with Existing Code** 

.. image:: eclipse/eclipse_open_makefile.jpg
    :align: center
    :alt: Open Makefile Project with Existing Code

- Browse to existing code location, 
.. image:: eclipse/eclipse-open-existing-project.png

- Select 'CROSS GCC' option for toolchain indexer and click **Finish** button.
.. image:: eclipse/eclipse-import.png


.. note::
   To Create a new project refer :ref:`Creating a Project` Section of Documentation.
  
Building SDK Projects in Eclipse IDE
------------------------------------
In the **Project Explorer** tab right click and select **Build Project** to build the selected project.

.. image:: eclipse/eclipse_build_project.jpg
    :align: center
    :alt: Build Project in Eclipse

Selecting **Clean Project** will Clean the target program build directory.

Running SDK Projects in Eclipse IDE
-----------------------------------
- In the **Project Explorer** tab right click and select **Show in Local Terminal** -> **Terminal**.

.. image:: eclipse/eclipse_open_terminal.jpg
    :align: center
    :alt: Eclipse Show Local Terminal

.. warning::
    Before giving ``make upload`` command do all the steps in  :ref:`Setting Up Serial Device` and :ref:`Resetting Target Board` subsections.

- In **Terminal** Tab give command 

.. code-block:: bash
    
  make upload

