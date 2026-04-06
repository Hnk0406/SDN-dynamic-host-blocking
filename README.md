# Dynamic Host Blocking System using SDN (Mininet + POX + OpenFlow)

## Overview
This project implements a **Dynamic Host Blocking System** using **Software Defined Networking (SDN)** principles. The system monitors host traffic behavior in a **Mininet** emulated network and uses a **POX controller** to dynamically detect and block suspicious hosts by installing explicit **OpenFlow drop rules**.

The project demonstrates how an SDN controller can:
- observe traffic,
- analyze packet behavior,
- detect suspicious activity,
- and enforce blocking policies dynamically.

---

## Problem Statement
Traditional networks are difficult to manage when suspicious or malicious hosts begin generating abnormal traffic. In SDN, the controller has centralized visibility and can dynamically enforce network policies.

This project solves the problem of:
> **Detecting high-rate suspicious host traffic and dynamically blocking that host using OpenFlow rules.**

---

## Objective
The objective of this project is to build a working SDN security prototype that:

- uses **Mininet** for network topology,
- uses **POX** as the SDN controller,
- handles **PacketIn events**,
- applies **match + action logic**,
- installs explicit **OpenFlow flow rules**,
- dynamically blocks suspicious hosts,
- and demonstrates the behavior using **ping / flow table inspection / packet capture tools**.

---

## Features
- Custom **Mininet topology** with 3 hosts and 1 switch
- **POX controller** with custom logic
- Handles **OpenFlow PacketIn** events
- Tracks traffic behavior per source host
- Detects suspicious traffic using **threshold-based anomaly detection**
- Dynamically installs **OpenFlow drop rules**
- Supports **temporary blocking**
- Verifiable using:
  - `ping`
  - `ovs-ofctl`
  - `tcpdump` / Wireshark

---

## Technologies Used
- **Ubuntu WSL**
- **Python 3**
- **Mininet**
- **POX Controller**
- **Open vSwitch**
- **OpenFlow 1.0**
- **tcpdump / Wireshark**
- **Git & GitHub**

---

## Project Structure

```text
dynamic-host-blocking/
├── controller/
│   └── dynamic_block.py
├── topology.py
├── logs/
│   └── sample-events.txt
├── screenshots/
├── docs/
│   └── notes.md
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE

#Read the Instructions file to run the project

--
##Conclusion

This project demonstrates how Software Defined Networking (SDN) can be used to implement dynamic and programmable security controls.

By combining:

Mininet
POX
OpenFlow
and behavior-based detection

the system successfully identifies suspicious traffic and blocks the offending host dynamically.

--

##References
Mininet Documentation — https://mininet.org/
POX Controller GitHub Repository — https://github.com/noxrepo/pox
Open vSwitch Documentation — https://docs.openvswitch.org/
OpenFlow Switch Management (ovs-ofctl) — Open vSwitch Manual
Python 3 Documentation — https://docs.python.org/3/

--
## Author
Hariom.N.Kini  
Mini Project / SDN Security Demonstration
