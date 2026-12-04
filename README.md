
# Enterprise Network Infrastructure Design, Security & Monitoring

## 1. Project Overview

This project demonstrates the design, implementation, security, and troubleshooting of an enterprise network infrastructure using **Cisco IOS devices in PNETLab**.

The network is designed for a fictional medium-sized IT services company, **TechNova Solutions**, with multiple departments. It uses VLAN segmentation, router-on-a-stick inter-VLAN routing, and Extended Access Control Lists (ACLs) to provide controlled communication between network segments.

The project is being developed as a practical enterprise networking lab to demonstrate network engineering concepts and hands-on configuration skills.

## 2. Project Objectives

- Design an enterprise network topology.
- Implement VLAN-based network segmentation.
- Configure trunk links using IEEE 802.1Q.
- Implement inter-VLAN routing using router-on-a-stick.
- Configure IP addressing and subnetting.
- Apply ACLs to control network traffic.
- Implement department-level network security policies.
- Validate connectivity and security policies.
- Perform network troubleshooting and maintain configuration documentation.
- Explore network monitoring and automation.

## 3. Technologies and Tools

| Technology / Tool | Purpose |
|---|---|
| PNETLab | Network simulation and lab environment |
| VMware Workstation | Virtualization platform |
| Cisco IOL Router | Layer 3 routing |
| Cisco IOL L2 Switch | Layer 2 switching and VLAN configuration |
| VPCS | End-device simulation |
| Cisco IOS CLI | Device configuration and troubleshooting |
| Git and GitHub | Version control and project documentation |

## 4. Network Architecture

The network follows a hierarchical design with an edge router, a core switch, and an access switch.

### Network Devices

| Device | Role |
|---|---|
| EDGE-R1 | Inter-VLAN routing and access control |
| SW-CORE-01 | Core switching and VLAN connectivity |
| SW-ACCESS-01 | Access-layer connectivity |
| PC-MGMT-01 | Management department client |
| PC-MGMT-02 | Management department client |
| PC-HR-01 | HR department client |
| PC-FINANCE-01 | Finance department client |
| PC-FINANCE-02 | Finance department client |
| PC-ENGINEERING-01 | Engineering department client |
| PC-IT-01 | IT Support client |
| PC-SERVER-01 | Server network client |
| PC-GUEST-01 | Guest network client |
| PC-NET-MGMT-01 | Network Management client |

### Network Topology

The topology consists of:

- EDGE-R1 connected to SW-CORE-01 through an 802.1Q trunk.
- SW-CORE-01 connected to SW-ACCESS-01 through an 802.1Q trunk.
- End devices connected to access ports assigned to their respective VLANs.
- Router subinterfaces providing default gateways for the VLANs.

Refer to `screenshots/topology.png` for the network topology.

## 5. IP Addressing and VLAN Design

The network uses the private IP address range `10.10.0.0/16`.

| VLAN ID | Department | Network Address | Subnet Mask | Default Gateway |
|---:|---|---|---|---|
| 10 | Management | 10.10.10.0/27 | 255.255.255.224 | 10.10.10.1 |
| 20 | HR | 10.10.20.0/27 | 255.255.255.224 | 10.10.20.1 |
| 30 | Finance | 10.10.30.0/27 | 255.255.255.224 | 10.10.30.1 |
| 40 | Engineering | 10.10.40.0/25 | 255.255.255.128 | 10.10.40.1 |
| 50 | IT Support | 10.10.50.0/27 | 255.255.255.224 | 10.10.50.1 |
| 60 | Servers | 10.10.60.0/27 | 255.255.255.224 | 10.10.60.1 |
| 70 | Guest | 10.10.70.0/26 | 255.255.255.192 | 10.10.70.1 |
| 99 | Network Management | 10.10.99.0/27 | 255.255.255.224 | 10.10.99.1 |

## 6. Implementation Progress

### Phase 1: Network Topology and Device Configuration

- Created the enterprise network topology in PNETLab.
- Deployed Cisco IOL router and Layer 2 switches.
- Configured device hostnames.
- Established connections between the router and core switch.
- Connected the core switch to the access switch.
- Verified interface status and connectivity.

### Phase 2: VLAN Configuration and Inter-VLAN Routing

- Created the required VLANs for different departments.
- Configured access ports for end devices.
- Configured 802.1Q trunk links between network devices.
- Implemented router-on-a-stick inter-VLAN routing on EDGE-R1.
- Configured router subinterfaces for VLANs 10, 20, 30, 40, 50, 60, 70, and 99.
- Assigned IP addresses to end devices and configured their default gateways.
- Verified connectivity between VLANs using ping tests.

### Phase 3: Network Security and ACL Implementation

Implemented Extended Access Control Lists (ACLs) on EDGE-R1 to control communication between department networks.

The ACLs are applied inbound on the corresponding router subinterfaces to filter traffic entering the router from each department.

#### Department-Level Security Policies

| ACL | Source Department | Implemented Policy |
|---|---|---|
| GUEST-IN | Guest | Allows traffic within the Guest subnet, blocks access to internal networks, and permits other destinations |
| HR-IN | HR | Allows traffic within HR; blocks access to Finance, Management, and Network Management |
| FINANCE-IN | Finance | Allows traffic within Finance; blocks access to Management, HR, Engineering, and Network Management |
| ENGINEERING-IN | Engineering | Allows traffic within Engineering and access to Servers; blocks access to Finance, HR, Management, Network Management, and other internal networks |
| IT-SUPPORT-IN | IT Support | Allows traffic within IT Support and access to Servers and Network Management; blocks other internal networks |
| Management | Management | Policy design and ACL implementation pending |

#### Guest VLAN Security Policy

| Source | Destination | Policy |
|---|---|---|
| Guest | Guest Gateway | Allow |
| Guest | Management | Deny |
| Guest | HR | Deny |
| Guest | Finance | Deny |
| Guest | Other internal networks | Deny |
| Guest | External destinations | Permit by ACL |

#### ACL Configuration and Traffic Filtering

The ACLs use the following traffic-filtering approach:

1. Permit traffic within the source department's own subnet where configured.
2. Permit explicitly approved destinations, such as the Server network and Network Management network for authorized departments.
3. Deny traffic to restricted department networks.
4. Deny other internal destinations where the department policy requires isolation.
5. Permit remaining traffic where specified by the ACL.

**Note:** ACLs are processed from top to bottom. The first matching rule determines the action. The final permit or deny rule must be considered when evaluating each department's policy.

#### Security Validation

The configured ACLs were tested using ping commands from department clients.

| Source | Destination | Expected Result | Observed Result |
|---|---|---|---|
| Guest | Guest Gateway | Allow | Pass |
| Guest | Management | Block | Blocked |
| Guest | HR | Block | Blocked |
| Guest | Finance | Block | Blocked |
| Engineering | Engineering Gateway | Allow | Pass |
| Engineering | Server | Allow | Pass |
| Engineering | Finance | Block | Blocked |
| Engineering | HR | Block | Blocked |
| Engineering | Management | Block | Blocked |
| Engineering | Network Management | Block | Blocked |
| IT Support | IT Support Gateway | Allow | Pass |
| IT Support | Server | Allow | Pass |
| IT Support | Network Management | Allow | Pass |
| IT Support | Management | Block | Blocked |
| IT Support | HR | Block | Blocked |
| IT Support | Finance | Block | Blocked |
| IT Support | Engineering | Block | Blocked |

The ping tests confirmed that the configured ACLs allow or block traffic according to the tested department policies.

**Note:** These tests validate ICMP connectivity only. They do not establish that every application protocol or service is permitted or blocked correctly.

The ACLs permit traffic to certain destinations outside the internal network, but actual internet access still requires WAN connectivity, appropriate routing, and NAT configuration.

#### Current Security Status

- Guest network isolation implemented and tested.
- HR department restrictions implemented and tested.
- Finance department restrictions implemented and tested.
- Engineering department restrictions implemented and tested.
- IT Support access restrictions implemented and tested.
- Management department policy pending.
- Further validation of application traffic and shared services pending.

## 7. Configuration and Testing

The following Cisco IOS commands were used during implementation and verification:

| Command | Purpose |
|---|---|
| `show ip interface brief` | Verify interface status and IP addresses |
| `show ip route` | View the routing table |
| `show vlan brief` | Verify VLAN configuration |
| `show interfaces trunk` | Verify trunk links |
| `show running-config` | Display active device configuration |
| `show access-lists` | Verify ACL configuration and match counters |
| `show ip interface e0/0.70` | Verify ACL application on the Guest subinterface |
| `ping` | Test network connectivity |
| `copy running-config startup-config` | Save device configuration |

## 8. Project Repository Structure

```text
Enterprise-Network-Infrastructure-Design/
│
├── configs/
│   ├── EDGE-R1.txt
│   ├── SW-ACCESS-01.txt
│   └── SW-CORE-01.txt
│
├── screenshots/
│   ├── topology.png
│   ├── guest-acl-configuration.png
│   └── guest-acl-ping-tests.png
│
└── README.md
```

### Configuration Files

- `EDGE-R1.txt` – Router configuration, subinterfaces, IP addressing, and ACL settings.
- `SW-CORE-01.txt` – Core switch VLAN and trunk configurations.
- `SW-ACCESS-01.txt` – Access switch VLAN and port configurations.

### Screenshots

- `topology.png` – Overall network topology.
- `guest-acl-configuration.png` – Guest ACL configuration and verification.
- `guest-acl-ping-tests.png` – Guest gateway connectivity and blocked internal access tests.

## 9. Future Enhancements

The following features are planned to extend the project:

- Finalize and implement Management department access policies.
- Review and validate all department-level ACL policies.
- Configure additional security controls and exceptions for approved shared services.
- Restrict and secure access to the Network Management VLAN.
- Explore OSPF and routing redundancy.
- Configure DHCP services for automatic IP assignment.
- Implement NAT and external network connectivity.
- Explore SNMP and Syslog for network monitoring.
- Analyse network traffic using Wireshark.
- Explore Python-based network automation.
- Integrate Ansible for configuration management.
- Perform network failure simulation and troubleshooting.

## 10. Current Project Status

**Status: In Progress**

The initial enterprise network topology, VLAN segmentation, router-on-a-stick inter-VLAN routing, and department-level ACL configurations have been implemented.

Initial connectivity and security validation has been performed for Guest, HR, Finance, Engineering, and IT Support networks.

Further work will focus on finalizing Management access policies, validating additional traffic scenarios, implementing network monitoring, troubleshooting, and automation.

## 11. Author

**Project:** Enterprise Network Infrastructure Design, Security & Monitoring

**GitHub Repository:**  
https://github.com/satishpatil18/Enterprise-Network-Infrastructure-Design
