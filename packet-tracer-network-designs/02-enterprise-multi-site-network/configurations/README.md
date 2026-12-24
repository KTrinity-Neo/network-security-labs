# Device Configuration Guidance

Store final configurations exported from your own Packet Tracer topology here.

## Configuration order
1. Set hostnames and interface descriptions.
2. Create VLANs and assign access ports.
3. Configure trunk ports.
4. Configure HQ router subinterfaces and branch LAN interfaces.
5. Address WAN links.
6. Add routes and verify reachability.
7. Apply ACLs only after basic routing works.
8. Save and export running configurations.

## Example VLAN configuration
```text
enable
configure terminal
hostname HQ-SW1
vlan 10
 name ADMIN
vlan 20
 name IT
vlan 99
 name MANAGEMENT
end
show vlan brief
```

## Example access port
```text
configure terminal
interface fastEthernet 0/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
end
```

## Example trunk port
```text
configure terminal
interface gigabitEthernet 0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,99
end
```

These are generic command patterns. Adapt interface names and syntax to your selected Packet Tracer models. Save separate configuration files for HQ router, branch routers, HQ switch, and branch switches. Remove secrets and real environment details before publishing.