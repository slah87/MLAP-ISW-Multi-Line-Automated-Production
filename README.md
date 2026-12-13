إليك الصيغة الكاملة لملف READ
# 🏭 Multi-Line Automated Production & Storage System (MLAP-ISW)

**An Integrated Industrial Automation, Production, Storage, and Monitoring System**

MLAP-ISW is a multi-line automated manufacturing and storage system developed using Siemens TIA Portal, Structured Control Language (SCL), Factory I/O, and SCADA technologies. The project integrates three coordinated production lines with an Automated Storage and Retrieval System (AS/RS), complemented by a custom Python-based industrial monitoring and data acquisition application.

The system was developed and evaluated in a virtual industrial environment using Factory I/O and PLC simulation tools.

---

## 📌 1. Project Overview

The Multi-Line Automated Production & Storage System (MLAP-ISW) demonstrates the design and implementation of an integrated industrial automation architecture.

The system coordinates three concurrent production lines that process metal parts in three different colors: Blue, Green, and Gray.

The production workflow includes raw material production, color sorting, CNC processing, part duplication, pneumatic assembly, packaging, crate handling, and automated storage.

In addition to the PLC-based automation and SCADA interface, the project includes Industrial Monitor V3.3, a custom Python application developed to monitor Factory I/O process signals, visualize signal behavior, and record operational data.

### Main System Features

- Three coordinated automated production lines.
- Automated material handling and color-based sorting.
- CNC machining and part duplication.
- Pneumatic assembly and packaging operations.
- Conveyor synchronization and collision prevention.
- Automated Storage and Retrieval System (AS/RS).
- SCADA-based system supervision and storage monitoring.
- Python-based industrial monitoring and data logging.
- Process signal visualization and historical data recording.

---

## 🖼️ 2. Visual Results & System Demonstration

### 2.1 Factory I/O – 3D Industrial Simulation

![3D simulation of the integrated automated production and storage system](./factory_sim.png)

3D simulation of the integrated automated production and storage system.

### 2.2 SCADA – Supervisory Control Interface

![SCADA interface for monitoring system operation and production status](./scada_dashboard.png)

SCADA interface for monitoring system operation and production status.

### 2.3 Integrated Factory I/O and SCADA Environment

![Combined view of the simulated industrial environment and supervisory interface](./scada_and_factory.jpg)

Combined view of the simulated industrial environment and supervisory interface.

### 2.4 Industrial Monitor V3.3 – Python Monitoring Application

![Custom Python-based application for Factory I/O process monitoring, signal visualization, and data logging](./industrial_monitor_v3_3.png)

Custom Python-based application for Factory I/O process monitoring, signal visualization, and data logging.

---

## 🛠️ 3. Technology Stack & Development Tools

| Category | Technologies / Tools |
| :--- | :--- |
| PLC Programming | Siemens TIA Portal |
| Programming Languages | SCL (Structured Control Language), LAD |
| PLC Simulation | Siemens PLCSIM |
| PLC Platforms | S7-1200 / S7-1500 |
| 3D Industrial Simulation | Factory I/O |
| Supervisory Control | WinCC SCADA |
| Industrial Monitoring Application | Python, PyQt5 |
| Data Acquisition Interface | Factory I/O Web API |
| Data Logging & Export | Excel |
| Control Strategies | Finite State Machines (FSM), Sequential Control |
| Safety & Synchronization | Sensor-Based Interlocking, Collision and Stacking Prevention |

---

## ⚙️ 4. Production System Architecture & Workflow

The production process is organized into the following coordinated stages:

- **Raw Part Production:** Generation and introduction of raw metal parts into the production workflow.
- **Color Sorting:** Identification and sorting of parts according to their colors: Blue, Green, and Gray.
- **CNC Processing:** Automated transfer of selected parts to CNC machining stations for processing.
- **Part Duplication:** Conveyor-based positioning and duplication operations.
- **Assembly:** Pneumatic mechanisms perform the assembly of separate components into finished products.
- **Packaging:** Automated handling mechanisms transfer assembled products into transport crates.
- **Crate Handling:** Coordinated conveyor operations transport filled crates toward the storage system.
- **Automated Storage and Retrieval System (AS/RS):** An automated positioning mechanism stores and retrieves crates using a predefined storage grid.

### Storage System

The automated warehouse uses a 9 × 6 storage arrangement, providing a total capacity of 54 storage positions.

The storage-position calculation uses row-and-column indexing to determine the target location of each crate.

The control logic also incorporates collision and stacking prevention mechanisms to support reliable material handling.

---

## 🖥️ 5. Industrial Monitor V3.3 – Python-Based Monitoring & Data Acquisition

Industrial Monitor V3.3 is a custom-developed Python application created as an additional software component of the MLAP-ISW project.

It provides a dedicated monitoring and data analysis interface for observing process signals exposed by the Factory I/O Web API.

The application complements the PLC-based automation and SCADA environment by providing additional tools for signal exploration, monitoring, and structured data logging.

### Key Capabilities

- **Process Signal Monitoring:** Accessing and monitoring selected Factory I/O process tags through its Web API.
- **Signal Visualization:** Exploring signal states and observing changes in process behavior.
- **Operational Monitoring:** Displaying relevant process information through a graphical user interface.
- **Data Logging:** Recording selected process signals and operational events.
- **Excel Export:** Organizing and exporting collected monitoring data for further analysis.
- **Graphical User Interface:** Providing an interactive monitoring environment developed with Python and PyQt5.

### Application Technology Stack

- Python
- PyQt5
- Factory I/O Web API
- Excel-based data logging and export

### Application Interface

![Industrial Monitor V3.3 – Custom-developed monitoring and data acquisition application](./industrial_monitor_v3_3.png)

Industrial Monitor V3.3 – Custom-developed monitoring and data acquisition application.

---

## 💻 6. PLC Programming & Control Logic

The PLC control system was developed using Siemens TIA Portal, with Structured Control Language (SCL) used to implement sequential control operations and system coordination.

The control architecture incorporates:

- State-based sequential control.
- Coordinated operation of multiple production lines.
- Sensor-based process transitions.
- Timer-based synchronization.
- Conveyor interlocking.
- Collision and stacking prevention.
- Automated storage-position management.

### Example: Sequential State Transition Logic

The following illustrative SCL snippet demonstrates a simplified state transition approach for a pneumatic pick-and-place operation:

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

> Note: This is an illustrative code example representing the sequential control concept, not the complete PLC program.
> 
🔗 7. System Integration & Monitoring Architecture
The project combines multiple software environments, each serving a specific role:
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
Full Technical Report
The complete technical report documents the system design, implementation, control architecture, and project development.
📄 Download the MLAP-ISW Technical Report (PDF)
🔒 9. Project Source Files & Intellectual Property
The native Siemens TIA Portal project files (.ap16 / .ap18) and original Factory I/O scene files are retained as proprietary project materials and are not included in this public repository.
The repository provides selected visual outputs, system descriptions, technical documentation, and illustrative code for academic and professional demonstration purposes.
👤 10. Author
Eng. Salah Al-Mwald
Mechatronics Engineer | Industrial Automation | Control Systems
Technical Interests
 * Industrial Automation and Control Systems
 * Siemens PLC Programming
 * SCADA and Industrial Monitoring
 * Embedded Systems and IoT
Contact & Professional Profiles
 * GitHub: github.com/slah87
 * LinkedIn: linkedin.com/in/salah-al-mwald-a1814b155
 * Email: salahalmwald87@gmail.com

