# Campus Network Design — Qassim University

**Domain:** Network Engineering · **Status:** Academic simulation

An academic network engineering project for COE 492, designed and implemented in Cisco Packet Tracer. The topology connects eight college networks and an IT Data Center using a three-layer hierarchical architecture.

> [Design report](docs/QU_Design_Report.pdf) · [Simulation](simulation/QU_Network.pkt) · [Implemented topology](diagrams/QU_Implemented.drawio)

## Architecture

| Layer | Implementation |
| --- | --- |
| Core | Two multilayer switches, inter-VLAN routing and HSRP |
| Distribution | Four switches aggregating redundant Layer 2 trunks |
| Access | Ten college access switches and one Data Center switch |
| End devices | 13 PCs and one server |

## Technologies

- Cisco Packet Tracer and diagrams.net
- Hierarchical campus network design
- VLAN segmentation and IEEE 802.1Q trunking
- IPv4 subnetting using VLSM within the assigned `197.12.23.0/24` lab block
- Switch virtual interfaces (SVIs) and inter-VLAN routing
- HSRP gateway redundancy and STP loop prevention

## Addressing overview

| Network | VLAN | Subnet |
| --- | ---: | --- |
| Computer — IT | 10 | 197.12.23.0/28 |
| Computer — CS | 20 | 197.12.23.16/28 |
| Computer — CE | 30 | 197.12.23.32/28 |
| Data Center | 100 | 197.12.23.48/28 |
| Engineering | 40 | 197.12.23.64/29 |
| Arabic Language | 50 | 197.12.23.72/29 |
| Applied Medical Sciences | 60 | 197.12.23.80/29 |
| Business and Economics | 70 | 197.12.23.88/29 |
| Dentistry | 80 | 197.12.23.96/29 |
| Sharia | 90 | 197.12.23.104/29 |
| Architecture and Planning | 110 | 197.12.23.112/29 |

The remaining 136 addresses are reserved for future expansion. This is an academic simulation, not a production deployment.

## Repository Contents

| File | Description |
| --- | --- |
| `simulation/QU_Network.pkt` | Configured network project |
| `diagrams/QU_Implemented.drawio` | Editable topology with 47 Ethernet links |
| [Site links](diagrams/QU_Site_Links.drawio) | Editable conceptual overlay without the private map background |
| `verification/` | Addressing, link inventory, path matrix and individual ICMP events |
| `docs/QU_Design_Report.pdf` | Addressing plan, implementation, verification captures and design benefits |

## Getting Started

1. Open `simulation/QU_Network.pkt` in Cisco Packet Tracer (tested in 9.0.0).
2. Inspect VLAN assignments, trunk ports and core SVIs.
3. Test connectivity between the IT, CS and CE VLANs and the Data Center server at `197.12.23.52`.
4. Review HSRP with `show standby brief` and test a redundant link in a saved copy of the project.

## Results & Validation

On 12 December 2026, 27 of 30 required paths answered the first ICMP Simple PDU. Three answered on retry. Each probe represents one packet. IT1 also reached the server over HTTP.

IT1 reached CS1 with the IT access switch's Fa0/23 down and again after restoration. During CORE-SW1 isolation, CORE-SW2 became active for all 11 HSRP groups. IT1 to CS1 failed three times during isolation and twice after restoration (events 40–44). A follow-up on 13 December confirmed recovery during isolation and after restoration. The saved simulation preserves the original port states.

### Core retest on 13 December 2026

[Eight four-echo runs](verification/Core_retest.csv) from PC-IT1 to PC-CS1 in Packet Tracer 9.0.0

| CORE-SW1 state | Replies by run | Total |
| --- | --- | --- |
| Baseline | 3/4, 4/4 | 7/8 |
| Fa0/1–5 and Gi0/1 disabled | 0/4, 3/4, 4/4 | 7/12 |
| Six interfaces restored | 0/4, 3/4, 4/4 | 7/12 |

CORE-SW2 became active for all 11 HSRP groups and the spanning-tree root for VLANs 10 and 20. Both client networks were connected routes. Both hosts appeared in ARP. CORE-SW1 returned to Active for VLANs 10 and 20 after restoration. The test confirms forwarding recovery with transient loss. It does not establish the exact convergence time or isolate the cause of each timeout. No permanent configuration change was needed. VLAN, trunk and interface checks were completed on the IT, CS and CE access switches.

The public report includes cropped simulator captures. Evidence filenames in the CSV files refer to the private archive. The [site register](verification/Site_links.csv) identifies a primary and a distinct backup aggregation node for all eight colleges. These numbers identify objects in the site drawing, separate from the Packet Tracer switch numbering. The Arabic Language links now terminate on the switch symbol, with the label self-loop removed. Solid blue and dashed red distinguish the two paths. Physical routes and building locations remain unverified.

## Engineering Benefits

The layered architecture supports future growth, easier troubleshooting, department separation and reduced disruption from individual link failures. Redundancy increases initial equipment costs but may reduce downtime; financial savings were not measured.

## Limitations & Privacy

The portfolio copy omits the student ID. It presents an academic simulation rather than an official university network deployment.

## Author

[Adel Bin Ateeq](https://github.com/AdelAteeq) · Computer Engineering, Qassim University.
