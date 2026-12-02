# Campus Network Design — Qassim University

An academic network engineering project for COE 492, designed and implemented in Cisco Packet Tracer. The topology connects eight college networks and an IT Data Center using a three-layer hierarchical architecture.

> Repository setup: the simulation, diagrams and report are pending upload.

## Network architecture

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

## Project files

| File | Description |
| --- | --- |
| `simulation/QU_Network.pkt` | Configured network project |
| `diagrams/QU_Logical.drawio` | Editable three-layer diagram |
| `diagrams/QU_Physical.drawio` | Editable geographic design |
| `diagrams/QU_Physical_Map.png` | Campus map with link legend |
| `docs/QU_Design_Report.pdf` | Addressing plan, implementation, verification captures and design benefits |

## Running the simulation

1. Open `simulation/QU_Network.pkt` in Cisco Packet Tracer (8.x or compatible later version).
2. Inspect VLAN assignments, trunk ports and core SVIs.
3. Test connectivity between the IT, CS and CE VLANs and the Data Center server at `197.12.23.52`.
4. Review HSRP with `show standby brief` and test a redundant link in a saved copy of the project.

## Verification and limitations

The report documents observed connectivity, VLAN/trunk status and redundancy tests. Some earlier inter-college pings showed packet loss, and not all required screenshots were retained. Repeat the tests before claiming complete zero-loss verification. The simulation has not been independently rerun during repository packaging.

## Design benefits

The layered architecture supports future growth, easier troubleshooting, department separation and reduced disruption from individual link failures. Redundancy increases initial equipment costs but may reduce downtime; financial savings were not measured.

## Privacy

The portfolio copy omits the student ID. It presents an academic simulation rather than an official university network deployment.
