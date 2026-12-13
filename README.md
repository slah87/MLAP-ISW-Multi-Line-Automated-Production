أكيد، هذه صيغة محسّنة وجاهزة للنسخ 
# 🏭 Multi-Line Automated Production & Storage System (MLAP-ISW)

**An Integrated Industrial Automation, Production, Storage, and Monitoring System**

`MLAP-ISW` is an integrated industrial automation project developed using Siemens TIA Portal, Structured Control Language (SCL), Factory I/O, and WinCC SCADA.

The project demonstrates the design and implementation of three coordinated automated production lines connected to an Automated Storage and Retrieval System (AS/RS). It also incorporates a custom Python-based industrial monitoring and data acquisition application.

The system was developed and evaluated in a virtual industrial environment using Factory I/O and Siemens PLC simulation tools.

---

## Contents

- [1. Project Overview](#-1-project-overview)
- [2. Visual Results & System Demonstration](#-2-visual-results--system-demonstration)
- [3. Technology Stack & Development Tools](#-3-technology-stack--development-tools)
- [4. Production System Architecture & Workflow](#-4-production-system-architecture--workflow)
- [5. Industrial Monitor V3.3 – Python-Based Monitoring & Data Acquisition](#-5-industrial-monitor-v33--python-based-monitoring--data-acquisition)
- [6. PLC Programming & Control Logic](#-6-plc-programming--control-logic)
- [7. System Integration & Monitoring Architecture](#-7-system-integration--monitoring-architecture)
- [8. Project Documentation](#-8-project-documentation)
- [9. Project Source Files & Intellectual Property](#-9-project-source-files--intellectual-property)
- [10. Author](#-10-author)

---

## 📌 1. Project Overview

The Multi-Line Automated Production & Storage System (MLAP-ISW) demonstrates an integrated industrial automation architecture combining production processes, material handling, supervisory monitoring, and automated storage.

The system coordinates three production lines responsible for processing metal parts in three different colors:

- Blue
- Green
- Gray

The production workflow covers the complete process, from raw part production and color sorting to machining, assembly, packaging, and automated storage.

In addition to the PLC-based automation and SCADA interface, the project includes **Industrial Monitor V3.3**, a custom Python application developed to monitor Factory I/O process signals, visualize signal behavior, and record operational data.

### Main System Features

- Three coordinated automated production lines.
- Automated material handling and color-based sorting.
- CNC processing and part duplication.
- Pneumatic assembly and packaging operations.
- Coordinated conveyor operations and process synchronization.
- Collision and stacking prevention mechanisms.
- Automated Storage and Retrieval System (AS/RS).
- SCADA-based system supervision and monitoring.
- Python-based industrial process monitoring.
- Signal visualization and structured data logging.

---

## 🖼️ 2. Visual Results & System Demonstration

### 2.1 Factory I/O – 3D Industrial Simulation

![3D simulation of the integrated automated production and storage system](./factory_sim.png)

*3D simulation of the integrated automated production and storage system.*

### 2.2 SCADA – Supervisory Control Interface

![SCADA interface for monitoring system operation and production status](./scada_dashboard.png)

*SCADA interface for monitoring system operation and production status.*

### 2.3 Integrated Factory I/O and SCADA Environment

![Combined view of the simulated industrial environment and supervisory interface](./scada_and_factory.jpg)

*Combined view of the simulated industrial environment and supervisory interface.*

### 2.4 Industrial Monitor V3.3 – Python Monitoring Application

![Custom-developed application for Factory I/O process monitoring, signal visualization, and data logging](./industrial_monitor_v3_3.png)

*Custom-developed application for Factory I/O process monitoring, signal visualization, and data logging.*

---

## 🛠️ 3. Technology Stack & Development Tools

| Category | Technologies / Tools |
| :--- | :--- |
| PLC Programming | Siemens TIA Portal |
| Programming Languages | SCL (Structured Control Language), LAD |
| PLC Simulation | Siemens PLCSIM |
| PLC Platforms | S7-1200 / S7-1500 |
| Industrial Simulation | Factory I/O |
| Supervisory Control | WinCC SCADA |
| Monitoring Application | Python, PyQt5 |
| Data Acquisition Interface | Factory I/O Web API |
| Data Logging & Export | Excel |
| Control Methods | Sequential Control, State-Based Logic |
| Safety & Synchronization | Sensor-Based Interlocking, Collision and Stacking Prevention |

---

## ⚙️ 4. Production System Architecture & Workflow

The production process is organized into eight main stages:

1. **Raw Part Production:** Generation and introduction of raw metal parts into the production workflow.
2. **Color Sorting:** Identification and sorting of parts according to their colors: Blue, Green, and Gray.
3. **CNC Processing:** Automated transfer of selected parts to CNC machining stations for processing.
4. **Part Duplication:** Conveyor-based positioning and duplication operations.
5. **Assembly:** Pneumatic mechanisms perform the assembly of separate components into finished products.
6. **Packaging:** Automated handling mechanisms transfer assembled products into transport crates.
7. **Crate Handling:** Coordinated conveyor operations transport filled crates toward the storage system.
8. **Automated Storage and Retrieval System (AS/RS):** An automated positioning mechanism stores and retrieves crates using a predefined storage grid.

### Automated Storage System (AS/RS)

- The automated warehouse uses a **9 × 6** storage arrangement, providing a total capacity of **54 storage positions**.
- The storage-position calculation uses row-and-column indexing to determine the target location of each crate.
- The control logic also incorporates collision and stacking prevention mechanisms to support reliable material handling and coordinated storage operations.

---

## 🖥️ 5. Industrial Monitor V3.3 – Python-Based Monitoring & Data Acquisition

`Industrial Monitor V3.3` is a custom-developed Python application created as an additional software component of the MLAP-ISW project.

It provides a dedicated monitoring and data analysis interface for observing process signals exposed through the Factory I/O Web API.

The application complements the PLC-based automation and SCADA environment by providing additional tools for signal exploration, monitoring, and structured data logging.

### Key Capabilities

- **Process Signal Monitoring:** Accessing and monitoring selected Factory I/O process tags through its Web API.
- **Signal Visualization:** Exploring signal states and observing changes in process behavior.
- **Operational Monitoring:** Displaying relevant process information through a graphical user interface.
- **Data Logging:** Recording selected process signals and operational events.
- **Excel Export:** Organizing and exporting collected monitoring data for further analysis.
- **Graphical User Interface:** Providing an interactive monitoring environment developed using Python and PyQt5.

### Application Technology Stack

- Python
- PyQt5
- Factory I/O Web API
- Excel-based data logging and export

---

## 💻 6. PLC Programming & Control Logic

The PLC control system was developed using Siemens TIA Portal, with Structured Control Language (SCL) and Ladder Logic (LAD) used for implementing automation and sequential control operations.

The control architecture incorporates:

- State-based sequential control.
- Coordinated operation of multiple production lines.
- Sensor-based process transitions.
- Timer-based synchronization.
- Conveyor interlocking.
- Collision and stacking prevention.
- Automated storage-position management.

### Example: Sequential State Transition Logic

The following illustrative SCL snippet demonstrates a simplified state-transition approach for a pneumatic pick-and-place operation:

```pascal
CASE #CurrentState OF
    10: // Wait for Part Presence
        IF "Sensor_Part_In_Position" AND "System_Active" THEN
            "Pneumatic_Clamp" := TRUE;
            #CurrentState := 20;
        END_IF;
    20: // Vertical Press Motion
        "Actuator_Z_Down" := TRUE;
        IF "Sensor_Z_Lower_Limit" THEN
            "Actuator_Z_Down" := FALSE;
            #CurrentState := 30;
        END_IF;
    // Additional sequential states...
END_CASE;

> Note: This is an illustrative code example representing the sequential control concept. It is not the complete PLC program used in the project.
> 
🔗 7. System Integration & Monitoring Architecture
The project combines multiple software environments, each serving a specific role in the overall system:
| Component | Main Responsibility |
|---|---|
| Siemens TIA Portal | PLC programming and control logic development |
| Siemens PLCSIM | PLC logic simulation |
| Factory I/O | 3D industrial process simulation |
| WinCC SCADA | Supervisory monitoring and visualization |
| Industrial Monitor V3.3 | Python-based process signal monitoring and data logging |
Together, these components provide an integrated environment for developing, simulating, supervising, and analyzing the automated production and storage process.
> Important distinction: Industrial Monitor V3.3 retrieves process information through the Factory I/O Web API. It is an additional monitoring application and should not be interpreted as a direct PLC communication interface.
> 
📑 8. Project Documentation
The complete technical report documents the system design, implementation, automation architecture, control logic, and project development.
📄 Download the MLAP-ISW Technical Report (PDF)
🔒 9. Project Source Files & Intellectual Property
The native Siemens TIA Portal project files (.ap16 / .ap18) and original Factory I/O scene files are retained as project materials and are not included in this public repository.
The repository provides selected visual outputs, system descriptions, technical documentation, and illustrative code for academic and professional demonstration purposes.
👤 10. Author
Eng. Salah Al-Mwald
Mechatronics Engineer | Industrial Automation | Control Systems
Technical Interests
 * Industrial Automation and Control Systems
 * Siemens PLC Programming
 * SCADA and Industrial Monitoring
 * Embedded Systems and IoT
 * Electromechanical Systems
Contact & Professional Profiles
 * GitHub: github.com/slah87
 * LinkedIn: linkedin.com/in/salah-al-mwald-a1814b155
 * Email: salahalmwald87@gmail.com
MLAP-ISW – Integrating Industrial Automation, Production, Storage, and Monitoring.

