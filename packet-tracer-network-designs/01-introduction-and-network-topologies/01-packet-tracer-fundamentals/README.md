# 01 – Packet Tracer Fundamentals

## Learning goals
Become comfortable with the Packet Tracer interface, device selection, cabling, basic host configuration, and simple connectivity checks.

## Key workspace areas
- **Logical workspace:** arrange devices and create the network layout.
- **Physical workspace:** explore physical locations and device placement where supported.
- **Device-Type Selection:** choose routers, switches, end devices, and connections.
- **Device Configuration:** use Config, Desktop, and CLI tabs depending on device type.
- **Simulation / Realtime:** observe traffic events or work in normal real-time mode.

## Device roles
| Device | Main role |
|---|---|
| PC / Laptop | End-user host |
| Switch | Connects devices within a LAN |
| Router | Connects different IP networks |
| Server | Provides network services |
| Wireless access point | Connects wireless clients to a LAN |

## First practical exercise
1. Open Cisco Packet Tracer and create a new project.
2. Add one switch and two PCs to the logical workspace.
3. Connect each PC to the switch using copper straight-through Ethernet.
4. Assign PC 1: 192.168.1.10 /24; PC 2: 192.168.1.11 /24.
5. Leave the default gateway blank because this first exercise uses one local subnet only.
6. Wait for link indicators to become active.
7. From PC 1, open Command Prompt and ping 192.168.1.11.
8. Save the file as 01-packet-tracer-fundamentals.pkt.

## Verification
```text
ipconfig
ping 192.168.1.11
```

Expected: both hosts have addresses in the same /24 network and the ping succeeds after the simulated links become active. Record the actual output; if it fails, troubleshoot cabling, interfaces, and addressing.

## Evidence to capture
- Full logical workspace showing both PCs and the switch.
- PC 1 IP configuration.
- Successful ping output, or failed output plus troubleshooting notes.
- Saved Packet Tracer project file.

**Status:** Guide prepared; perform the exercise and add evidence before marking complete.