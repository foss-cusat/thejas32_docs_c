Microprocessors
===============

C-DAC has successfully completed the design, development and validation of a series of 32-bit /64-bit Single and Multi-core superscalar Out-of-Order high performance processors based on the open source RISC-V Instruction Set Architecture with Multilevel Caches, Memory Management Unit and Coherent Interconnect. C-DAC has also integrated a wide range of Silicon proven system and peripheral IPs and has successfully ported the SoCs on FPGA boards, booted Linux/ FreeRTOS, run various applications and verified the performance with standard benchmarks. The complete software ecosystem comprising of the Board Support Packages, SDK with integrated tool chain, IDE plug-ins and Debugger for development, testing and debugging is also available.

As part of the *Aatmanirbhar Bharat Swadeshi Microprocessor driven Hardware Challenge*, C-DAC will make available three microprocessor variants and ecosystem for participants to choose based on their requirements and target application.

`THEJAS32 (E 1031) <http://10.176.19.212:3000/MDP>`_
----------------------------------------------------

THEJAS32 is a small and efficient 3-stage in-order 32-bit RISC-V processor core. This Microprocessor can be used as an effective work horse in low power IoT applications The peripherals that are available in this processor are GPIO, Interrupt Controller, Timers, RAM, SPI, UART, I2C, PWM and ADC.

Key features :

- RISC-V (RV32IM) Instruction Set Architecture  
   - 32-bit RISC-V with 32 integer registers (I extension)
   - Integer multiplication and division (M extension)
- 3-stage in-order pipeline implementation
- Harvard architecture (separate instruction and data buses)
- Machine privilege mode

Applications :

- Sensor fusion
- Smart Meter
- System supervisors
- Remote sensors
- Small IoT devices
- Wearable devices
- Toy and electronic education equipment
- 8/16-bit applications
- Industrial networking

SoC details :

+------------------+------------------+
| RISC-V (RV32IM)  |                  |
| Processor core   |                  |
+==================+==================+
|       RAM        |     128KB        |
+------------------+------------------+
|      UART        |     3 nos        |
+------------------+------------------+
|       SPI        |     3 nos        |
+------------------+------------------+
|       I2C        |     2 nos        |
+------------------+------------------+
|  Timer (32-bit)  |     3 nos        |
+------------------+------------------+
|      GPIO        |     32 nos       |
+------------------+------------------+
|      PWM         |                  |
+------------------+------------------+
|      ADC         |                  |
+------------------+------------------+


Pin mapping : 

.. image:: e-1031-pinout.jpg
    :align: center
    :alt: E 1031 Pin mapping

`THEJAS64 (EX 1061) <http://10.176.19.212:3000/MDP>`_
-----------------------------------------------------

THEJAS64, a 64-bit processor with a 6-stage in-order pipeline optimized for high operating frequency and performance. This processor comprises of an efficient branch predictor and Instruction & Data caches and is targeted for applications like IoT devices, motor control, wearable devices, high-performance embedded, consumer electronics and industrial automation. The peripherals that are available in this processor are GPIO, Interrupt Controller, Timers, DDR3 RAM, SPI, UART, I2C PWM, ADC and Ethernet. 

Key features :

- RISC-V 64GC (RV64IMAC) Instruction Set Architecture   
   - 64-bit RISC-V with 32 integer registers (I extension)
   - Integer multiplication and division (M extension)
   - Atomic operation support (A extension)
   - Compressed mode for better code density (C extension)
- 6 stage in-order pipeline implementation
- 16/32-bit mix instruction format for compacting code density
- Branch predictor: BTB, BHT, RAS 
- Optional Memory Management Unit (MMU) and Physical Memory Protection (PMP)
- Harvard architecture (separate instruction and data buses)
- Supports user, supervisor and machine mode privilege levels. 
- 8 KiB L1 I-cache
- 8 KiB L1 D-cache
- Linux compatible 
- Zephyr compatible
- FreeRTOS port

Applications :

- High-performance embedded
- Consumer Electronics
- Motor Control
- Industrial Automation
- Storage

SoC details :

+------------------+------------------+
| RISC-V (RV32IM)  |                  |
| Processor core   |                  |
+==================+==================+
|       RAM        |     256MB        |
+------------------+------------------+
|     Ethernet     |  10/100 Mbps     |
+------------------+------------------+
|      UART        |     3 nos        |
+------------------+------------------+
|       SPI        |     3 nos        |
+------------------+------------------+
|       I2C        |     2 nos        |
+------------------+------------------+
|  Timer (32-bit)  |     8 nos        |
+------------------+------------------+
|      GPIO        |     32 nos       |
+------------------+------------------+
|      PWM         |                  |
+------------------+------------------+
|      ADC         |                  |
+------------------+------------------+

.. image:: ex-1061-pinout.jpg
    :align: center
    :alt: EX 1061 Pin mapping

