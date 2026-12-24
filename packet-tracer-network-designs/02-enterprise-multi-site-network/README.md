# 02 – Enterprise Multi-Site Network

## Scenario
A fictional organisation operates a headquarters (HQ) and two branch offices. The proposed design provides segmented user networks, routed site connectivity, and basic traffic restrictions.

## Conceptual architecture
```mermaid
flowchart TB
  subgraph HQ["Headquarters"]
    HQR[HQ Router] --- HQS[HQ Switch]
    HQS --- A[Admin VLAN 10]
    HQS --- I[IT VLAN 20]
    HQS --- M[Management VLAN 99]
  end
  HQR --- WAN((Routed WAN))
  WAN --- B1[Branch 1 Router]
  WAN --- B2[Branch 2 Router]
  B1 --- S1[Branch 1 Switch] --- U1[Branch 1 Users]
  B2 --- S2[Branch 2 Switch] --- U2[Branch 2 Users]
```

## Project files
- [Network design](network-design.md): requirements, topology, addressing, VLANs, and security design.
- [Configurations](configurations/): suggested configuration templates.
- [Packet Tracer file](packet-tracer-file/): editable simulation file.
- [Screenshots](screenshots/): practical evidence checklist.
- [Testing and results](testing-and-results.md): verification plan and results record.

## Implementation sequence
1. Review requirements and addressing.
2. Build HQ and both branches in Packet Tracer.
3. Configure VLANs and access/trunk ports.
4. Configure HQ inter-VLAN routing.
5. Configure routed connectivity between sites.
6. Apply ACLs after basic routing works.
7. Run positive and negative tests; capture evidence.

## Completion criteria
- [ ] HQ and both branches implemented in the .pkt file.
- [ ] VLANs and addressing match the design.
- [ ] Required inter-VLAN and inter-site routes work.
- [ ] ACLs enforce the documented policy.
- [ ] Positive and negative tests recorded.
- [ ] Configuration evidence and screenshots included.

**Status:** Design documentation prepared; implementation and test evidence pending.