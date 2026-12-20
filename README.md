&#x20;Enterprise Network Infrastructure \& Security Lab



&#x20;Project Overview



This project demonstrates the design, configuration, and security of an enterprise network using Cisco Packet Tracer.



The simulated organization, \*\*Nexora Technologies\*\*, has multiple departments that require secure communication and access to shared network resources.



The network uses VLAN segmentation, inter-VLAN routing, and Extended Access Control Lists (ACLs) to manage communication between departments and improve network security.



\## Objectives



\- Design a structured enterprise network.

\- Separate departments using VLANs.

\- Enable communication between VLANs through router-on-a-stick.

\- Configure IP addressing and default gateways.

\- Implement ACLs to restrict unauthorized interdepartmental communication.

\- Test network connectivity and security policies.



\## Network Topology



The network consists of:



\- 1 Cisco 2911 Router

\- 2 Cisco 2960 Switches

\- 8 End-user PCs

\- 1 Central Server



\## VLAN and IP Addressing Plan



| Department | VLAN | Network | Default Gateway |

|---|---:|---|---|

| Administration | 10 | 192.168.10.0/24 | 192.168.10.1 |

| HR | 20 | 192.168.20.0/24 | 192.168.20.1 |

| Finance | 30 | 192.168.30.0/24 | 192.168.30.1 |

| IT | 40 | 192.168.40.0/24 | 192.168.40.1 |

| Servers | 50 | 192.168.50.0/24 | 192.168.50.1 |



\## Technologies and Concepts



\- Cisco Packet Tracer

\- VLAN Configuration

\- Inter-VLAN Routing

\- Router-on-a-Stick

\- IEEE 802.1Q Trunking

\- IPv4 Static Addressing

\- Extended Access Control Lists (ACLs)

\- Network Connectivity Testing

\- Basic Network Security



\## Security Implementation



Extended ACLs were configured on the router to restrict communication between HR and Finance.



| Source | Destination | Policy |

|---|---|---|

| HR | Finance | Denied |

| Finance | HR | Denied |

| HR | Other Networks | Permitted |

| Finance | Other Networks | Permitted |

| IT | Other Networks | Permitted |



ACL 101 controls traffic from HR, while ACL 102 controls traffic from Finance.



\## Testing and Results



The following connectivity and security tests were performed:



| Test | Result |

|---|---|

| HR → Finance | Blocked |

| Finance → HR | Blocked |

| HR → Administration | Successful |

| HR → Server | Successful |

| IT → Server | Successful |

| IT → Administration | Successful before ACL implementation |



The results demonstrate successful inter-VLAN routing and the effectiveness of the configured department-level restrictions.



\## Project Files



```text

Enterprise-Network-Security-Lab/

│

├── docs/

│   └── security-policies.md

│

├── Enterprise-Network-Security.pkt

│

└── README.md

```



\## Learning Outcomes



Through this project, I gained practical experience in:



\- Designing and configuring an enterprise network.

\- Understanding VLAN segmentation and trunking.

\- Implementing inter-VLAN communication.

\- Configuring router interfaces and IP addressing.

\- Applying ACL-based network access restrictions.

\- Troubleshooting connectivity issues using Cisco IOS commands.



\## Future Improvements



\- Implement DHCP for automated IP address assignment.

\- Configure DNS services.

\- Introduce switch port security.

\- Expand network monitoring and security controls.

\- Improve network documentation and topology visualization.



\---



\*\*Project Domain:\*\* Computer Networking \& Cybersecurity  

\*\*Simulation Tool:\*\* Cisco Packet Tracer

### Switch Port Security

Implemented Cisco Switch Port Security on nine access ports across both switches.

**Security configurations:**
- Maximum MAC addresses per port: 1
- Sticky MAC learning: Enabled
- Violation mode: Restrict
- Unauthorised MAC traffic: Dropped

**Verification results:**
- Switch0: 4 protected ports
- Switch1: 5 protected ports
- Total protected ports: 9
- Security violations recorded: 0

This configuration helps prevent unauthorised devices from connecting through protected switch access ports.