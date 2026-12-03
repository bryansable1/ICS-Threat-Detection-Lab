# Industrial Control Systems (ICS) Threat Detection Lab

## Overview
Built a simulated Industrial Control Systems environment using OpenPLC and Modbus TCP to establish a baseline of normal PLC communications and investigate suspicious industrial network activity.

## Architecture
- **PLC Simulation:** OpenPLC
- **Industrial Protocol:** Modbus TCP
- **Network Monitoring:** Suricata 7.0.3
- **Packet Analysis:** Wireshark
- **Attack Simulation:** Kali Linux
- **Target Environment:** Ubuntu Server 24.04

## Detection Engineering

Developed a custom Suricata signature to identify Modbus TCP Write Single Register (Function Code 06) operations.

| SID | Detection | Validation |
|---|---|---|
| 9000001 | Modbus FC06 Write Single Register | Successfully validated |

## Validation Evidence

Generated a controlled Modbus TCP write request from Kali Linux to the simulated OpenPLC environment.

Suricata successfully generated matching alerts:

- Source: `192.168.222.132`
- Destination: `192.168.222.134:502`
- Detection: `ICS ALERT - Modbus Write Single Register FC06`
- Observed matching alerts: 2

Alert evidence is preserved in `evidence/fast.log`.

## MITRE ATT&CK for ICS

The FC06 write operation is relevant to the MITRE ATT&CK for ICS technique **Unauthorized Command Message (T0855)** when the command is unauthorized. Detection of the write operation alone does not establish malicious intent.

## Limitations

This lab uses a simulated PLC environment. The validated signature identifies FC06 Modbus write activity; additional protocol behaviors and detection scenarios require separate validation.

## Disclaimer

All activity was conducted in an isolated, controlled virtual lab for defensive cybersecurity research.
