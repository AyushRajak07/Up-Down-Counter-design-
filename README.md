# 8-Bit Synchronous Up/Down Counter:

## 📌 Project Overview
This repository contains the complete ASIC design flow for an 8-bit Synchronous Up/Down Counter. The project was driven from behavioral RTL through logic synthesis and into physical design (layout) using industry-standard Xilinx ISE.

This project serves as a foundational proof-of-concept for executing a complete Digital VLSI front-end 

## 🛠️ Tools & Technology
* **Technology Node:** TSMC 180nm (slow corner library for worst-case analysis)
* **Simulation & Verification:** Xilinx Vivado
* **Logic Synthesis:** Xilinx Vivado


## 🏗️ Design Specifications
* **Architecture:** 8-Bit Synchronous Counter
* **Features:** Up/Down directional control, clock-synchronous state updates.
* **Target Clock Frequency:** 100 MHz (10ns Period)

## 📈 Functional Verification
The behavioral logic was verified using a Verilog testbench simulated in Xilinx. The resulting waveforms were analyzed in SimVision to ensure proper up/down counting and reset functionality.
















