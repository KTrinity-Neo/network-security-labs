# Network Topology Guide

A topology describes how devices and links are arranged physically or logically.

- **Star:** endpoints connect to a central switch. Easy to expand and troubleshoot, but the central switch is a critical dependency.
- **Bus:** devices share one backbone. Simple in legacy designs, but backbone failure can affect the entire segment.
- **Ring:** each node connects to two neighbours. Can provide predictable paths, but a basic ring may be disrupted by a break.
- **Mesh:** nodes have multiple interconnections. Offers path redundancy at the cost of additional links and complexity.
- **Hybrid:** combines topologies to meet different requirements. Flexible, but requires careful design and documentation.

Physical topology concerns actual links and device placement. Logical topology concerns how data moves through the network. They are related but not necessarily identical.

For a small modern office LAN, a switched star is common because it is straightforward to manage and expand. Larger networks may combine star access layers with redundant routed or switched links.