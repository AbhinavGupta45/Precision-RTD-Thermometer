# Precision Industrial PT100 Temperature Acquisition System

A complete Analog Front-End (AFE) and Digital Processing Pipeline for a Precision Digital Thermometer, developed for the EE252 Measurement and Instrumentation course. 

This repository contains the "digital twin" simulations used to validate the hardware and software prior to physical fabrication. It utilizes a high-precision Wheatstone bridge, a buffered voltage reference, an LT1167 instrumentation amplifier, and complex reverse-algorithmic processing to translate micro-volt analog fluctuations into highly accurate digital temperature readings.

## 🚀 Live Interactive Simulation
**[Test the C++ Digital Processing Pipeline on Wokwi](https://wokwi.com/projects/460761081864620033)**

## 📂 Project Files
* `amp_part1.asc`: LTspice schematic for the analog front-end.
* `amp_part1.raw` & `.log`: Raw simulation data and logs.
* `EE252 Project_25.pdf`: Comprehensive technical report and architecture documentation.

## ⚙️ System Architecture
The architecture is divided into four stages to ensure Maximum Signal Integrity:
1. **The Sensing Bridge:** A Wheatstone bridge driven by a 5V excitation source.
2. **Voltage Reference Buffer:** An OPA188 Zero-Drift Op-Amp providing a solid 0.9V artificial floor.
3. **Instrumentation Amplifier:** An LT1167 with a configured gain of 99.8.
4. **Digital Processing:** C++ logic executing real-time algebraic reversal to extract absolute resistance and temperature.

## 👥 Team Members
* **Ishita Sahoo** - Sensor and Physics Engineer
* **Aneek Mandal** - Signal Conditioning Engineer
* **Abhinav Gupta** - Error and Validation Engineer
* **Nandita Nupur** - Calibration and Metrology Engineer
* **Aman Kumar** - Data Acquisition Engineer
