# Industrial Control Systems (ICS) Threat Detection Lab

## Overview

This project demonstrates network threat detection and monitoring in a simulated Industrial Control Systems (ICS) environment. The lab uses OpenPLC to simulate industrial processes, Modbus TCP to generate PLC communications, Wireshark to analyze network traffic, and Suricata to detect suspicious industrial protocol activity.

The objective was to establish a baseline of normal PLC communications, develop custom Suricata detection signatures, and validate detection capabilities through controlled Modbus TCP activity.

## Lab Architecture

| Component | Technology |
|---|---|
| Host Operating System | Windows 11 |
| Virtualization | VMware Workstation Pro 17.5.2 |
| PLC Simulation | OpenPLC |
| Industrial Protocol | Modbus TCP |
| Network Monitoring | Suricata 7.0.3 |
| Packet Analysis | Wireshark |
| Attack Simulation | Kali Linux |
| Sensor Environment | Ubuntu Server 24.04 |

### Simulated Industrial Environment

The OpenPLC environment was configured with four Modbus holding registers representing:

- Tank Level
- Temperature
- Pump Control
- Process Setpoint

This provided a simulated industrial process for generating and monitoring Modbus TCP communications.

## Detection Engineering

A custom Suricata signature was developed to identify Modbus TCP Write Single Register operations (Function Code 06).

| Signature ID | Detection | Validation |
|---|---|---|
| 9000001 | Modbus TCP Write Single Register (FC06) | Successfully validated |

### Custom Detection Rule

```text
alert tcp any any -> any 502 (msg:"ICS ALERT - Modbus Write Single Register FC06"; flow:established,to_server; content:"|06|"; offset:7; depth:1; sid:9000001; rev:1;)
```

## Detection Validation Evidence

### 1. Modbus TCP Write Execution

A controlled Modbus TCP Function Code 06 write request was generated from Kali Linux against the simulated OpenPLC environment.

![Modbus Write Execution](evidence/AttackScript.png)

### 2. Suricata Detection Alert

Suricata successfully generated matching alerts for custom signature SID 9000001, identifying Modbus TCP Write Single Register activity.

Two matching alerts were observed in the Suricata `fast.log` output.

![Suricata Detection](evidence/DetectionValidation.png)

### 3. Wireshark Modbus Traffic Analysis

Wireshark was used to inspect captured Modbus TCP communications. The capture includes Function Code 03 Read Holding Registers traffic between the Kali Linux system and the simulated PLC environment.

![Wireshark Modbus Analysis](evidence/Wiresharkpcap.png)

## MITRE ATT&CK for ICS

The observed Modbus write activity is relevant to:

- **T0855 – Unauthorized Command Message**

This technique is relevant when an industrial command is issued without authorization. A Modbus write operation alone does not establish malicious intent; authorization and operational context must also be considered.

## Project Results

- Established a simulated ICS environment using OpenPLC and Modbus TCP.
- Configured four Modbus holding registers to represent industrial process variables.
- Captured and analyzed industrial protocol traffic using Wireshark.
- Developed a custom Suricata signature for Modbus TCP Function Code 06.
- Successfully validated the signature using controlled Modbus write activity.
- Confirmed matching detection alerts in Suricata logs.

## Limitations and Future Improvements

- The environment uses a simulated PLC rather than physical industrial hardware.
- The current validated custom detection focuses on Modbus TCP Function Code 06.
- Additional Modbus behaviors and detection scenarios require separate testing and validation.
- Future improvements include expanding protocol coverage, developing additional Suricata signatures, and mapping validated detections to MITRE ATT&CK for ICS.

## Disclaimer

This project was conducted in an isolated, controlled virtual lab environment for educational and defensive cybersecurity research. All network activity was generated against simulated infrastructure.
