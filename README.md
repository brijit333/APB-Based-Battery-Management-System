# RTL Design and SystemVerilog Verification of an APB-Based Battery Management System Controller

## Project Overview

This project implements an **AMBA APB-based Battery Management System (BMS) Controller** using SystemVerilog.

The controller monitors battery voltage, current, and temperature. It detects abnormal operating conditions by comparing sensor readings against programmable threshold values. When a fault is detected, the controller updates the fault status register and generates an interrupt signal.

The design uses an FSM-based control mechanism and a memory-mapped register bank for communication through the APB interface.
 
**Role:** RTL Designer  
 

## Technologies Used

- SystemVerilog
- AMBA APB Protocol
- Finite State Machine (FSM)
- Assertions
- Functional Coverage
- vivado

## Project Objectives

- Design an APB slave interface for battery monitoring.
- Monitor battery voltage, current, and temperature.
- Implement programmable fault thresholds.
- Detect overvoltage, undervoltage, overcurrent, and overtemperature conditions.
- Maintain fault status using a sticky fault mechanism.
- Generate an interrupt when a fault occurs.
- Verify the functionality using a SystemVerilog testbench.

## System Architecture

The controller consists of the following functional blocks:

1. **Sensor Monitoring:** Samples battery voltage, current, and temperature inputs.
2. **APB Interface:** Supports read and write operations through the AMBA APB protocol.
3. **Register Bank:** Stores sensor readings, threshold values, and fault status.
4. **Fault Detection Logic:** Compares sensor readings with their programmed thresholds.
5. **FSM Controller:** Controls the normal and fault operating states.
6. **Interrupt Logic:** Generates an interrupt when a fault is active.

## Register Map

The controller uses memory-mapped registers to access sensor readings and configuration values.

| Register | Address | Description |
|---|---|---|
| Voltage Register | 0x00 | Stores battery voltage |
| Current Register | 0x04 | Stores battery current |
| Temperature Register | 0x08 | Stores battery temperature |
| Overvoltage Threshold | 0x0C | Overvoltage limit |
| Undervoltage Threshold | 0x10 | Undervoltage limit |
| Overcurrent Threshold | 0x14 | Overcurrent limit |
| Overtemperature Threshold | 0x18 | Overtemperature limit |
| Fault Status Register | 0x1C | Stores detected fault conditions |

## Fault Detection

The controller monitors four battery fault conditions.

| Fault | Condition | Fault Bit |
|---|---|---|
| Overvoltage (OV) | Voltage exceeds OV threshold | 3 |
| Undervoltage (UV) | Voltage falls below UV threshold | 2 |
| Overcurrent (OC) | Current exceeds OC threshold | 1 |
| Overtemperature (OT) | Temperature exceeds OT threshold | 0 |

### Default Threshold Values

| Parameter | Default Value |
|---|---:|
| Overvoltage | 14000 |
| Undervoltage | 10000 |
| Overcurrent | 2000 |
| Overtemperature | 600 |

The threshold registers can be programmed through APB write transactions.

## Fault Status and Interrupt Generation

- When a fault is detected, the corresponding bit in the fault status register is set.
- The fault status uses a sticky-bit mechanism, meaning the fault remains recorded until software clears it.
- The fault status register supports write-one-to-clear operation.
- The interrupt output becomes HIGH whenever at least one fault status bit is set.

The fault status bit mapping is:

- Bit 3: Overvoltage
- Bit 2: Undervoltage
- Bit 1: Overcurrent
- Bit 0: Overtemperature

## FSM Operation

The controller uses two main states:

**1. NORMAL State**
- Monitors battery sensor readings.
- Checks for abnormal operating conditions.
- Remains in the normal state when no fault is detected.

**2. FAULT State**
- Entered when a fault condition is detected.
- Records the detected fault in the fault status register.
- Activates the interrupt output when a fault is present.

## APB Communication

The controller uses the AMBA APB interface for communication with a processor or other bus master.

The main APB signals are:

| Signal | Description |
|---|---|
| PCLK | APB clock |
| PRESETn | Active-low reset |
| PSEL | Selects the peripheral |
| PENABLE | Enables the access phase |
| PWRITE | Selects read or write operation |
| PADDR | Register address |
| PWDATA | Write data |
| PRDATA | Read data |
| PREADY | Indicates completion of the transfer |
| PSLVERR | Indicates a transfer error |

The controller supports APB register read and write operations.

## RTL Design

The main RTL module is:

`apb_bms_controller.sv`

It includes:
- APB slave interface logic.
- Sensor measurement registers.
- Memory-mapped register bank.
- Programmable threshold registers.
- Fault detection logic.
- FSM-based control.
- Interrupt generation logic.

## Verification and Simulation

A SystemVerilog testbench is used to verify the functionality of the controller.

The testbench includes:
- Clock generation.
- Active-low reset generation.
- APB read and write tasks.
- Sensor input stimulus.
- Output checking.
- Assertions.
- Functional coverage.

### Simulation Test Cases

The following scenarios are included in the testbench:

| Test No. | Test Scenario |
|---|---|
| 1 | Normal battery operation |
| 2 | Read voltage register |
| 3 | Read current register |
| 4 | Read temperature register |
| 5 | Write and read overvoltage threshold |
| 6 | Overvoltage fault detection |
| 7 | Interrupt generation during overvoltage |
| 8 | Clear overvoltage fault |
| 9 | Undervoltage fault detection |
| 10 | Overcurrent fault detection |
| 11 | Overtemperature fault detection |

### Simulation Waveform

The waveform can be viewed to observe the APB transactions, sensor values, fault status, and interrupt output during simulation.

<img width="1565" height="835" alt="Screenshot 2026-12-23 114302" src="https://github.com/user-attachments/assets/a1a23085-471a-4f9a-97ec-e48e0e1bae25" />


### Expected Fault Status Progression

The following values illustrate the expected sticky fault status progression when the tests are performed in sequence:

| Condition | Fault Status (Binary) |
|---|---|
| Normal operation | 0000 |
| Overvoltage detected | 1000 |
| Overvoltage cleared | 0000 |
| Undervoltage detected | 0100 |
| Overcurrent detected | 0110 |
| Overtemperature detected | 0111 |

The interrupt remains active whenever at least one fault bit is set.

## RTL Schematic

The RTL schematic represents the functional connections between the controller's internal logic blocks.

<img width="1567" height="835" alt="Screenshot 2026-12-23 114618" src="https://github.com/user-attachments/assets/5b60a9f3-96ba-4f4c-88d0-a593d9360361" />


 
 



## Tools Used

- **Vivado:** RTL elaboration and schematic viewing.
- **Cadence Xcelium:** SystemVerilog simulation and verification.

## Repository Structure

```text
APB-Based-Battery-Management-System/
│
├── RTL/
│   └── apb_bms_controller.sv
│
├── Testbench/
│   └── tb_apb_bms_controller.sv
│
├── Simulation/
│   ├── waveform.png
│   ├── rtl_schematic.png
│   └── simulation_output.txt
│
├── Documentation/
│   └── BMS_Simulation_and_Design_Report.pdf
│
└── README.md
```

## Learning Outcomes

Through this project, I gained practical experience in:

- RTL design using SystemVerilog.
- Understanding the AMBA APB protocol.
- Designing memory-mapped registers.
- Implementing FSM-based control logic.
- Developing battery fault detection mechanisms.
- Writing SystemVerilog testbenches.
- Using assertions and functional coverage.
- Debugging RTL designs through simulation waveforms.

## Conclusion

This project demonstrates the design and verification of an APB-based Battery Management System controller. It provides battery voltage, current, and temperature monitoring, programmable fault detection, fault status management, and interrupt generation through an APB interface.

The project helped develop practical knowledge of digital design, bus protocols, RTL development, and functional verification. 
