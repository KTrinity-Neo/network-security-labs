# 01 – Introduction and Network Topologies

## Overview
A foundational project introducing network components and Cisco Packet Tracer. Work progresses from simulator fundamentals to topology concepts and a small, tested LAN.

## Objectives
- Navigate the Packet Tracer workspace.
- Identify end devices, switches, routers, and connection media.
- Explain LAN, WAN, and WLAN.
- Compare star, bus, ring, mesh, and hybrid topologies.
- Apply IPv4 addressing and subnet masks.
- Verify connectivity using ICMP ping.
- Save the Packet Tracer project and document findings.

## Sections
| Section | Contents |
|---|---|
| [01 – Packet Tracer Fundamentals](01-packet-tracer-fundamentals/) | Workspace, device categories, cabling, first network |
| [02 – Network Topology Concepts](02-network-topology-concepts/) | Types, strengths, limitations, use cases |
| [03 – Practical Labs](03-practical-labs/) | Guided hands-on exercises |
| [04 – Screenshots](04-screenshots/) | Evidence checklist |
| [05 – Final Report](05-final-report/) | Report structure and completion record |

## Conceptual starter topology
Re-create this design in Packet Tracer. It is a reference diagram, not evidence of a completed simulation.

```mermaid
flowchart TB
  R[Router] --- S[Access Switch]
  S --- PC1[PC 1]
  S --- PC2[PC 2]
  S --- PC3[PC 3]
  S --- P[Printer]
```

## Proposed starter IPv4 plan
| Device | IPv4 address | Subnet mask | Default gateway |
|---|---|---|---|
| Router LAN interface | 192.168.10.1 | 255.255.255.0 | — |
| PC 1 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC 2 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| PC 3 | 192.168.10.12 | 255.255.255.0 | 192.168.10.1 |
| Printer | 192.168.10.20 | 255.255.255.0 | 192.168.10.1 |

## Completion checklist
- [ ] Topology built and saved.
- [ ] Devices connected using appropriate interfaces.
- [ ] IPv4 settings configured.
- [ ] Intended ping tests performed and recorded.
- [ ] Genuine screenshots captured.
- [ ] Final report updated with actual results.

**Status:** Documentation prepared; practical implementation and evidence pending.