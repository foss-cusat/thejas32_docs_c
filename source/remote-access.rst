****************************
Remote Access to FPGA Boards
****************************

Genesys Board Remote Access
---------------------------
• Open two terminals in your Linux system
• Open the ssh session in both terminals, using the credentials shared with you through mail

.. code-block:: bash

	ssh <username>@<ip-address>

• Change directory to CDAC_DIR

.. code-block:: bash

	cd CDAC_DIR

• In first terminal, execute ./console.sh for displaying the execution output

.. code-block:: bash

	./console.sh

• In second terminal, execute ./send.sh hello.bin

.. code-block:: bash

	./send.sh hello.bin

• You can see the hello_world output in terminal 1
