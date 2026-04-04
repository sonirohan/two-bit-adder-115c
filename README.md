# 2-Bit Adder: Combinational & Pipelined Designs

This repository contains the design and optimization of 2-bit adders developed during ECE 115C (Digital Electronic Circuits) at UCLA. The projects focus on static CMOS logic mapping and high-speed sequential pipelining.

---
<div align="center">
  <h2><b><font size="6">Optimized 2-Stage Pipelined Adder Schematic (>1.8 GHz Target)</font></b></h2>
  <img src="images/sequential_2bitadder_image.png" width="900">
</div>

---

## Project 1: Combinational 2-Bit Adder
The goal of this project was to design a functional 2-bit ripple-carry adder using static CMOS logic.
* **Optimization**: Sizing was determined using Logical Effort, Electrical Effort, and Branching Effort calculations to minimize critical path delay.
* **Architecture**: The circuit utilizes NAND2, NAND3, and NOT gate configurations. 
* **Target**: The design aims for a maximum critical path delay of 600ps and a total sum of transistor widths of 400um.

## Project 2: Sequential Pipelined 2-Bit Adder
This project converts the original combinational schematic into a 2-stage pipelined sequential circuit.
* **Logic Partitioning**: Stage 1 computes the first bit sum ($S_{0}$) and intermediate carry ($C_{1}$), while Stage 2 computes the second bit sum ($S_{1}$) and final carry ($C_{2}$).
* **Synchronization**: Flip-flops are implemented at the inputs, pipeline stages, and outputs to ensure data alignment.
* **Performance**: The design aims for a throughput increase of 1.5-2x compared to the combinational version.
* **Target**: The system is designed to meet a clock frequency ($f_{clk}$) of **>1.8 GHz** and have a total sum of transistor widths under 400um.

## Circuit Schematics

<table style="width: 100%; text-align: center;">
  <tr>
    <td style="width: 50%; text-align: center;">
      <img src="images/combinational_2bitadder_image.png" alt="Combinational Adder" width="100%" align="center">
      <br>
      <p align="center"><b>Project 1: Fully combinational 2-bit adder.</b></p>
    </td>

  </tr>
</table>

<table style="width: 100%;">
  <tr>
    <td align="center" colspan="3">
      <img src="images/FlipFlop_image.png" width="85%">
      <br>
      <p align="center"><b>Master-Slave Flip-Flop</b></p>
    </td>
  </tr>
  <tr>
    <td align="center" style="width: 33%;">
      <img src="images/NAND2_image.png" width="98%">
      <br>
      <p align="center"><b>NAND2 Gate</b></p>
    </td>
    <td align="center" style="width: 33%;">
      <img src="images/NAND3_image.png" width="91%">
      <br>
      <p align="center"><b>NAND3 Gate</b></p>
    </td>
    <td align="center" style="width: 33%;">
      <img src="images/Inverter_image.png" width="100%">
      <br>
      <p align="center"><b>1x Inverter (NOT)</b></p>
    </td>
  </tr>
</table>

---

## Technical Specifications
Both designs utilize the TSMC 180nm process parameters:
* **Supply Voltage ($V_{DD}$)**: 1.8V
* **Gate Length ($L$)**: 0.18µm
* **Minimum Width ($W_{min}$)**: 0.3µm
* **Beta ($\beta$)**: Approximately 2.5

---

## Simulation Instructions
To run the simulations in LTspice:
1.  Download the `combinational` or `sequential` folder.
2.  Open the `combinational_adder.asc` or `sequential_adder.asc` file with LTspice.
3.  Press **Alt+R** to run the simulation.
4.  Press **Ctrl+L** to view the SPICE output log for delay and performance results.
5.  Click on individual nets in the schematic to observe signal behavior over time.

---

## Repository Structure
* **/combinational**: LTspice schematics and symbols for the ripple-carry adder.
* **/sequential**: LTspice schematics for the 2-stage pipelined adder and flip-flop components.
* **/images**: Screenshots of the NAND2, NAND3, and NOT gates, as well as sequential elements.

---

## Author
**Rohan Soni** <br>
UCLA Henry Samueli School of Engineering and Applied Science

--- 

## Acknowledgments
This project was developed as part of the **ECE 115C: Digital Electronic Circuits** curriculum at **UCLA** during the **Winter 2026** term.

* **Instructor**: Professor Nader Sehatbakhsh
* **Teaching Assistant**: Guru Subramanian Annamalai
