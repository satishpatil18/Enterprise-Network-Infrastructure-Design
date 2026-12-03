# Enterprise Network Infrastructure Design, Security & Monitoring

## 1. Project Overview

This project focuses on designing, implementing, securing, and monitoring an enterprise network infrastructure using PNETLab.

The simulated organization, **TechNova Solutions**, represents a medium-sized IT company with multiple departments. The network infrastructure is designed using VLAN segmentation, inter-VLAN routing, trunk links, access control, and centralized network management.

The project demonstrates practical enterprise networking concepts through network configuration, connectivity validation, security implementation, monitoring, troubleshooting, and automation.

## 2. Project Objectives

- Design and implement a structured enterprise network topology.
- Configure VLANs for departmental network segmentation.
- Configure 802.1Q trunk links between network switches.
- Implement inter-VLAN routing using router-on-a-stick.
- Apply network security policies using Access Control Lists (ACLs).
- Secure network device management access.
- Explore routing protocols and network redundancy.
- Implement network monitoring, logging, and troubleshooting.
- Explore network automation using Python and Ansible.
- Document configurations, testing procedures, and implementation results.

## 3. Network Environment

| Component | Technology |
|---|---|
| Network Simulation | PNETLab |
| Virtualization Platform | VMware Workstation |
| Network Devices | Cisco IOS-based routers and switches |
| End Devices | Virtual PCs (VPCS) |
| Network Configuration | Cisco IOS CLI |
| Routing Method | Router-on-a-Stick |
| Switching Technology | VLANs and IEEE 802.1Q Trunking |
| Documentation | Markdown |
| Version Control | Git and GitHub |

## 4. Network Topology

The network consists of a central core switch connected to an edge router and an access switch.

The access switch connects the departmental endpoints, server network, guest network, and network management endpoint.

### Network Devices

| Device Name | Device Type | Purpose |
|---|---|---|
| EDGE-R1 | Cisco IOL Layer 3 Router | Inter-VLAN routing |
| SW-CORE-01 | Cisco IOL Layer 2 Switch | Core switching and VLAN connectivity |
| SW-ACCESS-01 | Cisco IOL Layer 2 Switch | Departmental endpoint connectivity |

### Topology Diagram

![Enterprise Network Topology](screenshots/topology.png)

## 5. VLAN and IP Addressing Plan

The enterprise network uses the following VLANs and IP addressing scheme.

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

## 6. End Device Addressing

The following virtual PCs have been configured for testing the departmental networks.

| Device Name | Department | IP Address | Default Gateway |
|---|---|---|---|
| PC-MGMT-01 | Management | 10.10.10.10/27 | 10.10.10.1 |
| PC-MGMT-02 | Management | 10.10.10.11/27 | 10.10.10.1 |
| PC-HR-01 | HR | 10.10.20.10/27 | 10.10.20.1 |
| PC-FINANCE-01 | Finance | 10.10.30.10/27 | 10.10.30.1 |
| PC-ENGINEERING-01 | Engineering | 10.10.40.10/25 | 10.10.40.1 |
| PC-IT-01 | IT Support | 10.10.50.10/27 | 10.10.50.1 |
| PC-SERVER-01 | Servers | 10.10.60.10/27 | 10.10.60.1 |
| PC-GUEST-01 | Guest | 10.10.70.10/26 | 10.10.70.1 |
| PC-NET-MGMT-01 | Network Management | 10.10.99.10/27 | 10.10.99.1 |

## 7. Implementation Progress

### Phase 1: VLAN Segmentation and Inter-VLAN Routing — Completed

- Created the enterprise network topology in PNETLab.
- Configured hostnames for the router and switches.
- Created all eight departmental and infrastructure VLANs.
- Configured access ports for the respective VLANs.
- Expanded the access switch to provide 16 Ethernet interfaces.
- Configured 802.1Q trunking between SW-CORE-01 and SW-ACCESS-01.
- Configured router-on-a-stick inter-VLAN routing on EDGE-R1.
- Created router subinterfaces for all eight VLANs.
- Assigned IP addresses and default gateways to the virtual PCs.
- Verified VLAN propagation and trunk forwarding.
- Saved device configurations to startup-config.

### Phase 2: Network Security — Planned

- Implement extended Access Control Lists (ACLs).
- Restrict unauthorized communication between departments.
- Implement Guest VLAN isolation.
- Control access to internal server resources.
- Restrict network management access to authorized devices.
- Implement least-privilege network access policies.

### Phase 3: Network Monitoring and Troubleshooting — Planned

- Implement network monitoring and logging.
- Explore SNMP-based monitoring.
- Monitor device availability and interface status.
- Perform network troubleshooting scenarios.
- Test network connectivity and failure conditions.

### Phase 4: Network Automation — Planned

- Explore Python-based network automation.
- Automate network device information collection.
- Perform configuration backup and verification.
- Explore Ansible for network configuration management.

### Phase 5: Advanced Networking and Final Validation — Planned

- Explore dynamic routing protocols.
- Implement network redundancy where supported.
- Perform network failure and recovery scenarios.
- Validate security, connectivity, and network performance.
- Document final implementation results.

## 8. Testing and Verification

Connectivity has been verified using ICMP ping tests from the configured virtual PCs.

### Gateway Connectivity

Each departmental endpoint successfully communicated with its respective default gateway.

### Inter-VLAN Connectivity

The following cross-network connectivity tests were performed successfully:

- PC-HR-01 to PC-MGMT-01 and PC-MGMT-02.
- PC-FINANCE-01 to Management and HR endpoints.
- PC-ENGINEERING-01 to Management, HR, and Finance endpoints.
- PC-IT-01 to Management, HR, Finance, and Engineering endpoints.
- PC-SERVER-01 to Management and IT Support endpoints.
- PC-GUEST-01 to its gateway and selected internal endpoints.
- PC-NET-MGMT-01 to its gateway, Management, and IT Support endpoints.

All the above connectivity tests were successful before implementing ACL restrictions.

### Switching and Routing Verification

The following Cisco IOS commands were used to validate the network:

```cisco
show vlan brief
show interfaces trunk
show ip interface brief
show running-config
show ip route
```

All eight VLANs were verified as active, and their corresponding router subinterfaces were verified as operational.

**Note:** Inter-VLAN communication is currently permitted. Department-level security restrictions will be implemented and tested during Phase 2.

## 9. Repository Structure

```text
Enterprise-Network-Infrastructure-Design/
│
├── configs/
│   ├── EDGE-R1.txt
│   ├── SW-ACCESS-01.txt
│   └── SW-CORE-01.txt
│
├── screenshots/
│   └── topology.png
│
└── README.md
```

## 10. Project Status

**Current Status: Phase 1 Completed — Phase 2 Pending**

The initial enterprise network infrastructure has been implemented successfully with eight VLANs, router-on-a-stick inter-VLAN routing, 802.1Q trunking, and configured departmental endpoints.

Connectivity between the networks has been verified through ICMP testing.

The next stage focuses on implementing network security policies using ACLs, followed by network monitoring, troubleshooting, and automation.

This repository will be updated throughout the project with device configurations, topology diagrams, screenshots, testing results, and technical documentation.