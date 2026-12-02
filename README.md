# Enterprise Network Infrastructure Design, Security & Monitoring

## 1. Project Overview

This project focuses on designing, implementing, securing, and monitoring an enterprise network infrastructure using PNETLab.

The simulated organization, TechNova Solutions, represents a medium-sized IT company with multiple departments. The network is designed using VLAN segmentation, inter-VLAN routing, access control, and centralized network management.

## 2. Project Objectives

- Design a structured enterprise network topology.
- Implement VLANs for departmental segmentation.
- Configure trunk links between network switches.
- Implement inter-VLAN routing.
- Apply network security policies using ACLs and firewall technologies.
- Configure routing protocols and network redundancy.
- Implement network monitoring and troubleshooting.
- Explore network automation using Python and Ansible.

## 3. Network Environment

| Component | Technology |
|---|---|
| Network Simulation | PNETLab |
| Network Devices | Cisco IOS-based routers and switches |
| End Devices | Virtual PCs (VPCS) |
| Configuration | Cisco IOS CLI |
| Documentation | Markdown |
| Version Control | Git and GitHub |

## 4. VLAN and IP Addressing Plan

| VLAN ID | Department | Network | Default Gateway |
|---|---|---|---|
| 10 | Management | 10.10.10.0/27 | 10.10.10.1 |
| 20 | HR | 10.10.20.0/27 | 10.10.20.1 |
| 30 | Finance | 10.10.30.0/27 | 10.10.30.1 |
| 40 | Engineering | 10.10.40.0/25 | 10.10.40.1 |
| 50 | IT Support | 10.10.50.0/27 | 10.10.50.1 |
| 60 | Servers | 10.10.60.0/27 | 10.10.60.1 |
| 70 | Guest | 10.10.70.0/26 | 10.10.70.1 |
| 99 | Network Management | 10.10.99.0/27 | 10.10.99.1 |

## 5. Implementation Progress

### Completed

- Created the initial enterprise network topology in PNETLab.
- Configured device hostnames.
- Created departmental VLANs on the core switch.
- Configured access ports for Management and HR.
- Configured 802.1Q trunking between the core and access switches.
- Configured router-on-a-stick inter-VLAN routing.
- Assigned IP addresses and default gateways to virtual PCs.
- Verified connectivity between Management and HR networks.

### Planned

- Configure remaining departmental access ports and end devices.
- Implement ACL-based network security.
- Configure routing and redundancy features.
- Implement monitoring and logging.
- Explore Python and Ansible network automation.
- Perform network failure and troubleshooting scenarios.

## 6. Repository Structure

```text
Enterprise-Network-Infrastructure-Design/
├── configs/
│   ├── EDGE-R1.txt
│   ├── SW-ACCESS-01.txt
│   └── SW-CORE-01.txt
├── screenshots/
│   └── topology.png
└── README.md
```

## 7. Testing and Verification

Connectivity has been verified using ICMP ping tests from PC-HR-01:

- PC-HR-01 to HR gateway (10.10.20.1).
- PC-HR-01 to PC-MGMT-01 (10.10.10.10).
- PC-HR-01 to PC-MGMT-02 (10.10.10.11).

All three connectivity tests were successful.

Further security, monitoring, and performance tests will be documented as implementation progresses.

## 8. Project Status

**Status:** In Progress

This repository will be updated throughout the implementation with device configurations, topology diagrams, screenshots, test results, and technical documentation.