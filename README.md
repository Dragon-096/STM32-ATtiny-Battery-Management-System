# Battery Management System (BMS) using STM32 and ATtiny1604

## Project Overview

This project focuses on the design and development of a Battery Management System (BMS) for monitoring and managing a lithium-ion battery pack using embedded systems.

The system is designed around an STM32F401RE microcontroller as the main controller and ATtiny1604 microcontrollers as distributed cell-monitoring units.

The primary objective is to monitor individual cell voltages, calculate battery parameters, support passive cell balancing, and provide real-time battery status monitoring.

## System Architecture

The proposed architecture consists of:

- **STM32F401RE:** Main controller responsible for battery data acquisition, processing, monitoring, and system control.
- **ATtiny1604:** Distributed cell-monitoring controllers intended for individual cell measurements and communication with the main controller.
- **Voltage Sensing Circuit:** Resistor-divider-based voltage measurement for individual battery cells.
- **Passive Cell Balancing:** MOSFET-based balancing circuit designed to dissipate excess energy from higher-voltage cells through balancing resistors.
- **LCD Interface:** JHD162A LCD for displaying battery parameters.
- **Monitoring Interface:** Arduino-based monitoring prototype for displaying battery voltage and State of Charge (SOC) through a web application.

## Hardware Components

| Component | Purpose |
|---|---|
| STM32 NUCLEO-F401RE | Main BMS controller |
| ATtiny1604 | Distributed cell-monitoring controller |
| Lithium-ion battery cells | Battery pack |
| Voltage divider resistors | Cell voltage measurement |
| IRF744N MOSFET | Passive balancing circuit experimentation |
| Balancing resistors | Cell energy dissipation |
| JHD162A LCD | Battery parameter display |
| Arduino UNO R4 | Monitoring interface prototype |

## Software and Development Tools

- STM32CubeMX
- STM32CubeIDE
- Embedded C
- Arduino IDE
- I2C Communication
- ADC-based voltage measurement
- UART communication for debugging
- GPIO-based control

## Key Features and Development Work

### 1. Individual Cell Voltage Monitoring
Implemented ADC-based voltage measurement using resistor-divider circuits to monitor individual battery cell voltages.

### 2. Battery Voltage Calculation
The system calculates total battery voltage using individual cell voltage measurements.

### 3. State of Charge (SOC) Monitoring
Developed the battery monitoring logic to represent the battery's State of Charge as a percentage.

### 4. Passive Cell Balancing
Developed and experimented with a MOSFET-based passive balancing circuit using an IRF744N MOSFET and balancing resistor.

### 5. LCD Display
Interfaced a JHD162A LCD with the STM32 controller to display battery parameters.

### 6. Microcontroller Communication
Explored I2C communication between the STM32F401RE and ATtiny1604 controllers for distributed battery monitoring.

### 7. Web-Based Monitoring
Worked on transferring battery parameters to an Arduino-based monitoring interface for displaying total battery voltage and SOC through a web application.

## Pin Configuration

| Peripheral | STM32 Pin |
|---|---|
| I2C SCL | PB6 |
| I2C SDA | PB7 |
| Cell 1 Voltage Sensing | ADC6 |
| Total Pack Voltage Sensing | ADC7 |
| Balancing Control Experiment | PA8 |

*Refer to the source code and circuit diagrams for the complete hardware connections.*

## Repository Structure

```text
BMS/
│
├── STM32/
│   ├── Core/
│   ├── Drivers/
│   └── BMS.ioc
│
├── ATtiny1604/
│
├── Arduino/
│
├── Circuit_Diagrams/
│
├── Documentation/
│
└── README.md
```

*The structure above represents the intended organization; refer to the actual repository folders for available files.*

## Future Improvements

- Establish reliable communication between the STM32 and ATtiny1604 controllers.
- Implement complete multi-cell monitoring.
- Improve passive balancing control and validation.
- Integrate accurate current sensing and temperature monitoring.
- Improve SOC estimation using voltage and current-based algorithms.
- Implement battery protection against overvoltage, undervoltage, overcurrent, and overtemperature.
- Complete integration of real-time web-based battery monitoring.

## Learning Outcomes

- STM32 microcontroller programming using Embedded C.
- ADC-based sensor interfacing and voltage measurement.
- I2C and UART communication.
- GPIO and MOSFET-based control.
- Battery monitoring and management concepts.
- Embedded hardware and software integration.

## Project Status

This repository contains the hardware and firmware development work, experiments, and monitoring prototypes associated with the BMS project.

Some subsystems are experimental or under development. Refer to individual source files and testing documentation for their implementation and validation status.

---

**Project Domain:** Embedded Systems | Battery Management Systems | Microcontrollers | Power Electronics

**Controller:** STM32F401RE

**Distributed Controller:** ATtiny1604
