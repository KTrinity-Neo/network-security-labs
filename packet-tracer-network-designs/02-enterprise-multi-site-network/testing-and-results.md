# Testing and Results – Enterprise Multi-Site Network

## Purpose
Use this plan to validate the HQ and two-branch Packet Tracer network. Replace each **Not tested** status only after performing the test. The expected outcome is not an actual result.

## Test environment
| Item | Record |
|---|---|
| Packet Tracer version | To be recorded |
| Router / switch models | To be recorded |
| Implementation file | To be saved in packet-tracer-file |
| Test date | To be recorded |

## Test cases
| ID | Test | Method | Expected outcome | Actual result |
|---|---|---|---|---|
| T01 | HQ Admin addressing | Inspect host IP settings | Address, mask, gateway match plan | Not tested |
| T02 | Admin gateway | Ping 192.168.10.1 | Replies received | Not tested |
| T03 | HQ inter-VLAN access | Ping approved IT host | Matches policy | Not tested |
| T04 | Branch 1 to approved HQ service | Ping / application test | Permitted traffic succeeds | Not tested |
| T05 | Branch 2 to approved HQ service | Ping / application test | Permitted traffic succeeds | Not tested |
| T06 | Branch 1 to Branch 2 restricted flow | Attempt connection | Denied by policy | Not tested |
| T07 | Management restriction | Try from authorised and unauthorised hosts | Only approved source permitted | Not tested |
| T08 | Routing table | show ip route | Required routes present | Not tested |
| T09 | VLAN and trunks | show vlan brief; show interfaces trunk | Match design | Not tested |
| T10 | ACL verification | show access-lists | Entries and counters align with tests | Not tested |

## Useful verification commands
```text
show ip interface brief
show ip route
show running-config
show vlan brief
show interfaces trunk
show access-lists
ping <destination-ip>
traceroute <destination-ip>
```

## Results log
For each test, record the source device/IP, destination device/IP, command or action, observed output, pass/fail decision, explanation, and screenshot filename.

## Troubleshooting sequence
1. Check simulated link state and cabling.
2. Verify IP address, subnet mask, and default gateway.
3. Check VLAN membership and trunk configuration.
4. Check router interface state and addressing.
5. Inspect routes and next-hop reachability.
6. Check ACL direction, order, and match conditions.

## Final outcome
**Overall status:** Pending practical implementation and validation.

**Issues identified:** To be completed after testing.

**Remediation performed:** To be completed after troubleshooting.

**Residual limitations:** To be completed after validation.

A failed test is useful evidence when its cause and remediation are documented honestly. Do not replace failed or unperformed tests with assumed success.