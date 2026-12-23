# RTL Design and SystemVerilog Verification of an APB-Based Battery Management System Controller

## Project Overview

This project implements an APB-based Battery Management System (BMS) controller using SystemVerilog.

The controller monitors battery voltage, current and temperature and detects abnormal operating conditions using programmable threshold registers.

## Features

- AMBA APB slave interface
- Memory-mapped register bank
- Voltage, current and temperature monitoring
- Programmable fault thresholds
- FSM-based fault detection
- Overvoltage detection
- Undervoltage detection
- Overcurrent detection
- Overtemperature detection
- Sticky fault status with Write-One-to-Clear mechanism
- Interrupt generation
- SystemVerilog assertions
- Functional coverage

## Technologies Used

- SystemVerilog
- AMBA APB Protocol
- FSM
- Vivado
- SystemVerilog Assertions
- Functional Coverage

## Register Map

| Address | Register |
|---|---|
| 0x00 | Voltage |
| 0x04 | Current |
| 0x08 | Temperature |
| 0x0C | Overvoltage Threshold |
| 0x10 | Undervoltage Threshold |
| 0x14 | Overcurrent Threshold |
| 0x18 | Overtemperature Threshold |
| 0x1C | Fault Status |

## Fault Detection

| Fault | Condition |
|---|---|
| Overvoltage | Voltage > OV threshold |
| Undervoltage | Voltage < UV threshold |
| Overcurrent | Current > OC threshold |
| Overtemperature | Temperature > OT threshold |

## Verification

The design is verified using a SystemVerilog testbench.

The testbench checks:
1. Normal battery condition
2. Voltage register read
3. Current register read
4. Temperature register read
5. Overvoltage threshold programming
6. Overvoltage detection
7. Overvoltage interrupt
8. Fault clearing
9. Undervoltage detection
10. Overcurrent detection
11. Overtemperature detection

**Expected verification result:** 11 PASS, 0 FAIL.

## Simulation

See the Simulation folder for the waveform screenshot and simulation output.

## Project Structure

- RTL: Design source code
- Testbench: Verification environment
- Simulation: Waveform and simulation results
- Documentation: Project report
