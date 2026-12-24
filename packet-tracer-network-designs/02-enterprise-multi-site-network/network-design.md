# Network Design – Enterprise Multi-Site Network

## 1. Purpose
Design a small enterprise network connecting headquarters (HQ) and two branch offices. The proposed lab uses segmentation and routed connectivity to support business communication while limiting unnecessary lateral access.

## 2. Requirements
**Functional:** local connectivity at all sites; separate HQ departments with VLANs; authorised inter-site communication; management network; basic routing and connectivity verification.

**Security:** separate user groups; restrict infrastructure management to authorised administrators; permit only required inter-site flows with ACLs; document permitted and denied traffic.

## 3. Logical topology
```mermaid
flowchart LR
  subgraph HQ["HQ"]
    R[HQ Router] --- SW[HQ Switch]
    SW --- V10[Admin VLAN 10]
    SW --- V20[IT VLAN 20]
    SW --- V99[Management VLAN 99]
  end
  R --- W((Routed WAN))
  W --- B1[Branch 1 Router] --- S1[Branch 1 Switch] --- U1[Branch 1 Users]
  W --- B2[Branch 2 Router] --- S2[Branch 2 Switch] --- U2[Branch 2 Users]
```

## 4. Proposed IPv4 addressing
| Segment | Network | Suggested gateway / link endpoints |
|---|---|---|
| HQ Admin VLAN 10 | 192.168.10.0/24 | 192.168.10.1 |
| HQ IT VLAN 20 | 192.168.20.0/24 | 192.168.20.1 |
| HQ Management VLAN 99 | 192.168.99.0/24 | 192.168.99.1 |
| Branch 1 users | 192.168.110.0/24 | 192.168.110.1 |
| Branch 2 users | 192.168.120.0/24 | 192.168.120.1 |
| HQ–Branch 1 routed link | 10.0.0.0/30 | HQ 10.0.0.1; B1 10.0.0.2 |
| HQ–Branch 2 routed link | 10.0.0.4/30 | HQ 10.0.0.5; B2 10.0.0.6 |

A /30 point-to-point subnet provides two usable IPv4 addresses. Confirm the selected Packet Tracer router models and interfaces support the chosen link type.

## 5. VLAN plan
| VLAN | Name | Purpose |
|---|---|---|
| 10 | ADMIN | HQ administration endpoints |
| 20 | IT | HQ IT endpoints |
| 99 | MANAGEMENT | Infrastructure management |

Do not connect ordinary user devices to the management VLAN. Administratively disable unused switch ports where practical.

## 6. Routing approach
Use router-on-a-stick at HQ if the selected router and switch support 802.1Q trunking. Configure one router subinterface per HQ VLAN. Use routed interfaces between HQ and each branch. Static routes are suitable for this small learning topology; dynamic routing can be explored as an extension.

HQ requires routes to both branch networks. Each branch requires routes to the HQ VLANs. Branch-to-branch reachability should exist only if the final policy allows it.

## 7. Access policy
- Permit branch users to reach specifically approved HQ services.
- Deny branch-to-branch access unless a business requirement exists.
- Restrict management access to designated IT administration hosts.
- Document ACL direction and entry order; IOS ACLs use first-match processing.
- Test permitted and prohibited traffic after applying the ACLs.

## 8. Operational considerations
Use descriptive hostnames and interface descriptions; save final configurations; record device models and interface mapping. Production environments would also require secure management protocols, centralised logging, configuration backups, identity controls, and resilience planning.

## 9. Assumptions and limitations
The organisation and scenario are fictional. This is a simulated learning design, not a production deployment. Interface names and supported commands depend on selected device models. No implementation or test outcome is asserted here.

## 10. Design acceptance checklist
- [ ] No overlapping IPv4 subnets.
- [ ] VLAN IDs and names are consistent.
- [ ] Trunk and access ports are documented.
- [ ] Routed link addressing matches at both ends.
- [ ] Routing and ACL requirements are testable.