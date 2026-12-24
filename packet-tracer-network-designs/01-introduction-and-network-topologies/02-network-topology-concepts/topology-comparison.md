# Network Topology Comparison

| Topology | Resilience | Cost / complexity | Typical consideration |
|---|---|---|---|
| Star | Low if central switch fails; endpoint link failures isolated | Low to moderate | Common office LAN |
| Bus | Backbone is a major failure point | Low in simple legacy networks | Mostly historical |
| Ring | Depends on ring protection and implementation | Moderate | Selected specialised networks |
| Mesh | High when multiple independent paths exist | High | Critical links and WAN designs |
| Hybrid | Depends on the components and design | Variable | Enterprise networks |

## Practical assessment
Build at least two topologies in Packet Tracer where supported. Record:
- Device and link counts.
- Behaviour after disconnecting one endpoint link.
- Behaviour after failure of a central or critical link.
- Ease of adding another endpoint.
- Your recommended topology for a small office and the reasons.

Do not assume that a topology is resilient merely because it has multiple devices; verify that independent alternate paths actually exist.