# 02 – Network Topology Concepts

## What is a network topology?
A network topology describes how network devices and links are arranged, physically or logically. The choice affects cost, performance, fault isolation, and resilience.

## Common topologies
| Topology | Structure | Advantages | Limitations / use |
|---|---|---|---|
| Star | Endpoints connect to a central switch | Easy to manage and expand; one endpoint link failure is isolated | Central device is a single point of failure; common in modern LANs |
| Bus | Devices share one backbone | Simple and low-cost in legacy designs | Backbone failure affects all; collisions and difficult troubleshooting |
| Ring | Each node connects to two neighbours | Predictable path in some designs | A break can disrupt a basic ring; used in selected specialised networks |
| Mesh | Nodes have multiple interconnections | High path redundancy and resilience | More cabling, ports, and complexity |
| Hybrid | Combines two or more topologies | Flexible and scalable | Design and troubleshooting can be more complex |

## Reference diagrams
### Star
```mermaid
flowchart TB
  SW[Central Switch] --- A[Host A]
  SW --- B[Host B]
  SW --- C[Host C]
  SW --- D[Host D]
```

### Partial mesh
```mermaid
graph TD
  A[Router A] --- B[Router B]
  A --- C[Router C]
  B --- C
  B --- D[Router D]
  C --- D
```

## Practical comparison task
In Packet Tracer, build a small star topology with a switch and at least three PCs. Then modify the design to demonstrate a second topology supported by the devices available in your version.

For each design, document:
- Number and type of devices.
- Number of links.
- What happens if one endpoint cable is disconnected.
- What happens if the central switch or a critical link fails.
- Which topology is more suitable for a small office and why.

## Key distinction
Physical topology describes actual device and cable connections. Logical topology describes how data flows through the network. They are related but not always identical.

**Status:** Reference material prepared; practical comparison and screenshots pending.