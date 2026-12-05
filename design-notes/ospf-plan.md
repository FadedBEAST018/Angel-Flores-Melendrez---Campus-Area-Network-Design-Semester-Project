# OSPF Plan

## Design

- Process 1, single area 0. Four routers is far too small to need multiple areas.
- Neighbors form only over the transit VLANs (801, 802, 803). Everything else is passive.
- Each distribution switch advertises its own department subnets.
- CORE-SW1 advertises the server, wireless, and management subnets, and sends a default
  route to the buildings.

| Router | Router ID | Active OSPF interface | Advertised networks |
|---|---|---|---|
| CORE-SW1 | 1.1.1.1 | Vlan801, Vlan802, Vlan803 | `10.50.0.0/24`, `10.50.2.64/27`, `10.50.2.96/27`, the three `/30` links, default route |
| BLDGA-DIST1 | 2.2.2.2 | Vlan801 | `10.50.1.0/26`, `10.50.1.128/27`, `10.50.1.160/27`, `10.50.1.192/27`, `10.50.2.140/30` |
| BLDGB-DIST1 | 3.3.3.3 | Vlan802 | `10.50.1.64/26`, `10.50.1.224/27`, `10.50.2.144/30` |
| BLDGC-DIST1 | 4.4.4.4 | Vlan803 | `10.50.2.0/27`, `10.50.2.32/27`, `10.50.2.148/30` |

## Why the links are transit VLANs and not routed ports

The core-to-building links also have to carry VLAN 910 (wireless) and VLAN 999
(management) to every building. A routed port can't carry VLANs, so each link is a
trunk with a small `/30` transit VLAN on it for OSPF. The building's department VLANs
are not allowed on that trunk, so they stay local and get routed.

## Commands

CORE-SW1:

```
router ospf 1
 router-id 1.1.1.1
 network 10.50.2.140 0.0.0.3 area 0
 network 10.50.2.144 0.0.0.3 area 0
 network 10.50.2.148 0.0.0.3 area 0
 network 10.50.2.64 0.0.0.31 area 0
 network 10.50.0.0 0.0.0.255 area 0
 network 10.50.2.96 0.0.0.31 area 0
 passive-interface default
 no passive-interface Vlan801
 no passive-interface Vlan802
 no passive-interface Vlan803
 default-information originate
!
ip route 0.0.0.0 0.0.0.0 10.50.2.138
```

BLDGA-DIST1 (B and C follow the same pattern with their own networks):

```
router ospf 1
 router-id 2.2.2.2
 network 10.50.2.140 0.0.0.3 area 0
 network 10.50.1.0 0.0.0.63 area 0
 network 10.50.1.128 0.0.0.31 area 0
 network 10.50.1.160 0.0.0.31 area 0
 network 10.50.1.192 0.0.0.31 area 0
 passive-interface default
 no passive-interface Vlan801
```

Wildcard mask = 255.255.255.255 minus the subnet mask. So a `/26`
(`255.255.255.192`) is `0.0.0.63`, a `/27` is `0.0.0.31`, and a `/30` is `0.0.0.3`.

## Verifying

| Command | Where | What a good result looks like |
|---|---|---|
| `show ip ospf neighbor` | CORE-SW1 | Three neighbors (2.2.2.2, 3.3.3.3, 4.4.4.4), all FULL |
| `show ip ospf neighbor` | a distribution switch | One neighbor, 1.1.1.1, FULL |
| `show ip route ospf` | CORE-SW1 | `O` routes for every department subnet |
| `show ip route` | a distribution switch | `O*E2 0.0.0.0/0` via the core, plus the other buildings' subnets |
| `traceroute` | from a PC | Building gateway, then core, then the other building's gateway |

## Common problems

- **No neighbor:** check that the transit VLAN exists on both switches, is allowed on
  the trunk, and that both SVIs are up (`show ip interface brief`). Check the IPs are in
  the same `/30`.
- **Neighbor stuck before FULL:** usually a mismatched area or subnet mask.
- **Buildings can talk to each other but not the Internet:** check that the core has
  `ip route 0.0.0.0 0.0.0.0 10.50.2.138` and `default-information originate`.
- **A 3560 ignored the config:** a fresh 3560 boots into the "initial configuration
  dialog". Answer `no` first, then enter the config.
