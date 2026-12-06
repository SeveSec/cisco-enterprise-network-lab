# Cisco Enterprise Network Lab

A hands-on enterprise networking lab utilizing physical Cisco Catalyst hardware to develop practical skills in network infrastructure, switching, routing, network security, troubleshooting, and automation.

**Status:** In Progress

## Overview

This project focuses on designing, implementing, securing, and maintaining a simulated enterprise network using a physical Cisco Catalyst 2960-CX switch.

The environment will incorporate departmental network segmentation, secure network administration, Layer 2 security controls, network traffic analysis, and infrastructure automation.

## Network Architecture

The proposed network architecture simulates a small enterprise environment with dedicated VLANs for IT, employees, guests, and infrastructure management.

```mermaid
flowchart TD
    RTR["Router / Firewall"]
    SW["SW01<br/>Cisco Catalyst 2960-CX"]
    RTR -.->|802.1Q Trunk| SW

    SW --> IT["VLAN 10<br/>IT Department<br/>10.10.10.0/24"]
    SW --> EMP["VLAN 20<br/>Employees<br/>10.10.20.0/24"]
    SW --> GST["VLAN 30<br/>Guest Network<br/>10.10.30.0/24"]
    SW --> MGT["VLAN 99<br/>Management<br/>10.10.99.0/24"]

    IT --> PC1["IT Workstations"]
    EMP --> PC2["Employee Workstations"]
    GST --> PC3["Guest Devices"]
    MGT --> ADM["Network Administration"]

    SW -.->|SPAN| WI["Wireshark"]
    SW -.->|SSH| PY["Python / Netmiko"]

    classDef router fill:#334155,stroke:#94a3b8,color:#fff
    classDef switch fill:#164e63,stroke:#22d3ee,color:#fff
    classDef it fill:#1d4ed8,stroke:#60a5fa,color:#fff
    classDef employee fill:#166534,stroke:#4ade80,color:#fff
    classDef guest fill:#9a3412,stroke:#fb923c,color:#fff
    classDef management fill:#6b21a8,stroke:#c084fc,color:#fff
    classDef tools fill:#374151,stroke:#9ca3af,color:#fff

    class RTR router
    class SW switch
    class IT,PC1 it
    class EMP,PC2 employee
    class GST,PC3 guest
    class MGT,ADM management
    class WI,PY tools
```

## Lab Environment

| Technology | Purpose |
|---|---|
| Cisco Catalyst 2960-CX | Physical network infrastructure |
| Cisco IOS 15.2(5)E1 | Network administration |
| PuTTY | Console and remote administration |
| VMware Workstation | Virtual network infrastructure |
| Windows | Endpoint connectivity testing |
| Kali Linux | Network security testing |
| Wireshark | Packet capture and traffic analysis |
| Python | Network automation |
| Netmiko | Automated network device administration |
| Virtual Router / Firewall | Inter-VLAN routing and traffic control |

## Hardware Specifications

| Component | Specification |
|---|---|
| Hostname | SW01 |
| Model | Cisco WS-C2960CX-8TC-L |
| Software | Cisco IOS 15.2(5)E1 |
| License | LAN Base |
| Memory | 512 MB |
| Access Ports | 8 Gigabit Ethernet |
| Copper Uplinks | 2 Gigabit Ethernet |
| Fiber Uplinks | 2 SFP |

## VLAN and IP Addressing Plan

| VLAN ID | Name | Subnet | Purpose |
|---|---|---|---|
| 10 | IT | 10.10.10.0/24 | IT department |
| 20 | EMPLOYEES | 10.10.20.0/24 | Employee devices |
| 30 | GUEST | 10.10.30.0/24 | Guest network |
| 99 | MANAGEMENT | 10.10.99.0/24 | Infrastructure administration |
| 999 | UNUSED | N/A | Unused switch ports |

## Project Roadmap

### Phase 1 - Network Administration

- [ ] Secure administrative access
- [ ] SSH configuration
- [ ] Management interface configuration
- [ ] Interface configuration and descriptions
- [ ] Configuration management and backups

### Phase 2 - Layer 2 Switching

- [ ] MAC address learning and CAM table analysis
- [ ] VLAN creation and assignment
- [ ] Access port configuration
- [ ] 802.1Q trunk configuration
- [ ] Native and allowed VLAN configuration
- [ ] Spanning Tree Protocol

### Phase 3 - Network Security

- [ ] Switch port security
- [ ] Sticky MAC address configuration
- [ ] DHCP snooping
- [ ] Dynamic ARP Inspection
- [ ] BPDU Guard and PortFast
- [ ] Unused interface hardening
- [ ] Management network isolation

### Phase 4 - Routing and Network Services

- [ ] IP addressing and subnetting
- [ ] Inter-VLAN routing
- [ ] Router-on-a-stick
- [ ] DHCP configuration
- [ ] Access control lists
- [ ] Network connectivity validation

### Phase 5 - Network Monitoring and Analysis

- [ ] SPAN port mirroring
- [ ] Wireshark packet captures
- [ ] Ethernet frame analysis
- [ ] ARP and DHCP traffic analysis
- [ ] TCP/IP traffic analysis
- [ ] Syslog configuration
- [ ] SNMP monitoring
- [ ] Interface performance analysis

### Phase 6 - Network Troubleshooting

- [ ] Physical connectivity troubleshooting
- [ ] VLAN configuration troubleshooting
- [ ] Trunk configuration troubleshooting
- [ ] DHCP connectivity issues
- [ ] Port security violations
- [ ] Interface error analysis
- [ ] Root cause analysis and remediation

### Phase 7 - Network Automation

- [ ] Python and Netmiko integration
- [ ] Automated configuration backups
- [ ] Interface inventory reporting
- [ ] VLAN configuration auditing
- [ ] Automated network health checks
- [ ] Configuration compliance validation

## Documentation

Technical documentation, network configurations, packet captures, troubleshooting case studies, and automation scripts will be added as the project progresses.

## Technical Focus Areas

- Enterprise network architecture
- Cisco IOS administration
- TCP/IP and the OSI model
- Layer 2 switching
- Network segmentation
- Routing and subnetting
- Network infrastructure security
- Packet analysis
- Network troubleshooting
- Infrastructure automation

## Related Projects

[Enterprise SOC Home Lab](https://github.com/SeveSec/enterprise-soc-lab)

A complementary cybersecurity project focused on Active Directory, centralized security monitoring, Splunk Enterprise, detection engineering, threat hunting, and incident response.

Future integration between both environments will explore centralized network monitoring and Cisco syslog ingestion into Splunk Enterprise.
