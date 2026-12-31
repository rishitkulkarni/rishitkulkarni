<h3 align="center">EEE undergrad at MIT Manipal, working on embedded firmware and digital design</h3>

I'm a third-year Electrical and Electronics Engineering student at MIT Manipal and Avionics Head at thrustMIT, the student rocketry team. I write bare-metal and FreeRTOS firmware for STM32, ESP32, Teensy and Arduino, design PCBs, and design RTL in Verilog and SystemVerilog, with a growing focus on design verification. I like knowing what the hardware is actually doing, down to the registers and pipeline stages.

---

### Selected Work

| Project | Description | Core Concepts | Technologies |
|---|---|---|---|
| **[riscv-core](https://github.com/rishitkulkarni/riscv-core)** | 5-stage pipelined RV32I core, checked against a single-cycle reference | Forwarding, hazards, golden-model and random testing | Verilog, cocotb, Icarus |
| **[Teensy-4.1-Drivers](https://github.com/rishitkulkarni/Teensy-4.1-Drivers)** | Register-level I2C and UART drivers, without Wire or Serial | LPI2C, LPUART, eDMA | C++, Teensy 4.1 |
| **[async-fifo-dv](https://github.com/rishitkulkarni/async-fifo-dv)** | Parameterized dual-clock FIFO with a self-checking testbench | Gray pointers, CDC synchronizers, scoreboard, coverage, assertions | SystemVerilog |
| **[fuzzy-boost-pfc-simulink](https://github.com/rishitkulkarni/fuzzy-boost-pfc-simulink)** | Fuzzy-logic-controlled single-phase boost PFC converter (simulation), input current THD down from 70.22% to 2.70% | Voltage and current control loops, FFT analysis | MATLAB, Simulink |

---

### Avionics at thrustMIT

- Used an RTOS to raise flight computer data rate by 33%
- Kalman filter apogee detection with 0.02% error on a 30,000 ft flight
- RYLR LoRa telemetry, plus PCBs for sensor interfacing and power management

---

### Toolbox

**Languages:** C, C++, Python, MATLAB, Verilog, SystemVerilog<br>
**Hardware:** STM32, ESP32, Teensy, Arduino, RYLR LoRa<br>
**Control:** PID, fuzzy logic, Kalman filtering, sensor fusion<br>
**Verification:** SystemVerilog testbenches, SVA, functional coverage, cocotb<br>
**Tools:** KiCad, STM32CubeIDE, Arduino IDE, MATLAB/Simulink, XCTU, FreeRTOS, Icarus Verilog, GTKWave

---

**Contact:** rishitkulkarni59@gmail.com
