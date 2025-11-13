# MQ135-Air-Quality-Arduino-QA
A simple Arduino-based air quality monitoring system using the MQ135 gas sensor, with QA documentation and issue tracking.

MQ135 Air Quality Monitoring using Arduino

Project Overview
This project monitors air quality using the **MQ135 gas sensor** connected to an **Arduino Uno**.  
The sensor detects gases like CO₂, NH₃, and smoke, providing an analog output that represents air pollution levels.

Components Used
- Arduino Uno  
- MQ135 Gas Sensor  
- Jumper Wires  
- Breadboard  
- USB Cable  

Circuit Connections
| MQ135 Pin | Arduino Pin |
|------------|--------------|
| VCC | 5V |
| GND | GND |
| AOUT | A0 |

Arduino Code Summary
The code reads the analog signal from MQ135 and displays air quality values on the Serial Monitor every second.

How to Run
1. Connect components as per the circuit table.  
2. Upload the `.ino` file using Arduino IDE.  
3. Open Serial Monitor (9600 baud) to view readings.

Quality Assurance (QA) Process
- Issues logged in GitHub under the “Issues” tab.  
- Each issue describes a problem, suggestion, or improvement.  
- Issues are closed once resolved and tested.

Learning Outcomes
- Learned interfacing of MQ135 with Arduino.  
- Practiced using GitHub for QA documentation and collaboration.  
- Understood analog data reading and issue tracking workflow.

