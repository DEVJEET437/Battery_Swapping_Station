# Fuzzy Logic Based Dynamic Power Management for a Multi-Battery EV Battery Swapping Station



## Overview



This project presents a MATLAB/Simulink-based simulation of a multi-battery Electric Vehicle (EV) battery swapping station integrated with a bidirectional EV charging system (G2V/V2G).



The system dynamically manages multiple batteries connected to multiple charging ports. A fuzzy logic controller determines charging priority based on battery State of Charge (SOC) and temperature, while a battery assignment algorithm manages battery-port connections and a thermal protection system prevents overheating.



The objective is to improve battery utilization, charging management, thermal safety, and operational flexibility within a battery swapping station.



## Objectives



- Develop a multi-battery, multi-port battery swapping station model.

- Implement dynamic battery-to-port assignment.

- Develop a fuzzy logic-based charging priority controller.

- Manage battery charging based on SOC and temperature.

- Implement battery thermal protection with trip and reset thresholds.

- Enable bidirectional power flow through the existing G2V/V2G system.

- Analyze battery SOC and temperature behavior during charging and swapping operations.



## System Architecture



The system consists of the following major subsystems:



1. **Grid-Connected Bidirectional EV Charger** – Handles AC/DC conversion and bidirectional power flow.

2. **Battery Swapping Matrix** – Enables six batteries to connect dynamically to any of four charging ports.

3. **Battery Assignment Algorithm** – Selects eligible batteries and assigns them to available ports without duplicate assignments.

4. **Fuzzy Logic Controller** – Determines charging priority based on SOC and temperature.

5. **Battery Protection System** – Disconnects batteries when temperature exceeds the specified safety threshold.

6. **Battery Feedback Selection** – Routes SOC, voltage, current and temperature feedback from the assigned battery to the corresponding charging controller.

7. **Charging Port Controllers** – Independently control charging current for the connected batteries.



## Block Diagram



### Overall Block Diagram



![Overall Block Diagram](Images/Block%20Diagram.png)



## Battery Swapping Configuration



| Parameter                 | Configuration     |
|---------------------------|-------------------|
| Number of batteries       | 6                 |
| Number of charging ports  | 4                 |
| Battery identifiers       | B0–B5             |
| Charging port identifiers | P0–P3             |
| Battery-port combinations | 24                |
| Switching elements        | 48 Ideal Switches |
| Assignment                | Dynamic           |
| Duplicate assignment      | Prevented         |



Each battery can be connected to any charging port through the switching matrix. Each battery-port connection consists of two switching elements for the positive and negative electrical paths, operated using a common control signal.



The assignment algorithm ensures that a battery is not connected to multiple ports simultaneously.



## Battery Assignment Algorithm



The battery assignment subsystem evaluates the SOC and availability of each battery before assigning it to a charging port.



### Assignment Criteria



- Batteries are evaluated according to predefined assignment priority.

- Batteries exceeding the SOC assignment threshold are excluded from charging.

- Thermally tripped batteries are marked unavailable.

- A battery already assigned to another port cannot be assigned again.

- If no eligible battery is available, the corresponding port remains disconnected.



The selected battery index is decoded into switching signals to establish the required battery-port connection.



## Fuzzy Logic-Based Charging Priority



A Mamdani-type fuzzy logic controller is implemented to determine charging priority.



### Inputs



| Input                 | Membership Functions |
|-----------------------|----------------------|
| State of Charge (SOC) | Low, Medium, High    |
| Battery Temperature   | Normal, Warm, Hot    |



### Output



| Output            | Membership Functions                   |
|-------------------|----------------------------------------|
| Charging Priority | Very Low, Low, Medium, High, Very High |



The fuzzy logic controller generates a normalized charging priority value between 0 and 1.



The charging current reference is determined using:



$$I_{\text{ref}} = I_{\text{base}} \times \text{Charge Priority}$$




This allows the charging current reference to be adjusted dynamically according to battery SOC and temperature.



## Battery Thermal Protection



An independent thermal protection subsystem continuously monitors the temperature of all batteries.



### Protection Logic



| Condition                         | Action                                |
|-----------------------------------|---------------------------------------|
| Temperature ≥ 45°C                | Battery trips and becomes unavailable |
| Temperature ≤ 30°C                | Battery protection resets             |
| Temperature between 30°C and 45°C | Retains previous trip state           |



The protection system uses a latching mechanism to prevent repeated switching near the trip threshold.



A disconnected battery can cool toward ambient temperature through the battery thermal model.



## Battery Swapping Operation



The battery swapping operation is implemented through dynamic switching control.



1. The assignment algorithm selects an eligible battery.

2. The battery selection signal is decoded.

3. The corresponding positive and negative switching paths are activated.

4. Battery feedback signals are routed to the appropriate port controller.

5. The fuzzy logic controller calculates charging priority.

6. The charging controller regulates the battery charging current.



When a battery reaches the SOC threshold or becomes unavailable due to thermal protection, it can be disconnected and another eligible battery can be assigned to the port.



## Simulation Results



### 1. Battery To be Swapped Based On SOC



![Battery To be Swapped Based On SOC](Images/SOC_1.jpg)



**Observation:** On reaching the cutoff SOC value (i.e., 90%) the battery stops charging.



### 2. SOC of Swapped Battery



![SOC of Swapped Battery](Images/SOC_5.jpg)



**Observation:** The swapped battery starts charging the moment previous battery stops.



### 3. Battery To be Swapped Based On Temperature



![Battery To be Swapped Based On Temperature](Images/Temp_2.jpg)



**Observation:** On reaching the cutoff Temperature value (i.e., 50°C) the battery stops charging and starts to cool.



### 4. Temperature of Swapped Battery



![Temperature of Swapped Battery](Images/Temp_4.jpg)



**Observation:** The swapped battery starts charging the moment previous battery stops.



## Project Scope



This project focuses primarily on simulation-based development and analysis of intelligent battery assignment, charging priority management, battery thermal protection, and multi-port battery swapping.



The model integrates these functionalities with an existing bidirectional EV charger architecture to investigate the operation of a dynamically managed battery swapping station.



## Future Improvements



- Optimization of battery assignment based on SOC, temperature and battery health.

- Incorporation of State of Health (SOH) estimation.

- Advanced thermal management strategies.

- Adaptive fuzzy logic control.

- Hardware implementation of the battery switching matrix.

- Real-time implementation using microcontrollers or DSP platforms.

- Integration of communication protocols for battery monitoring and station management.

