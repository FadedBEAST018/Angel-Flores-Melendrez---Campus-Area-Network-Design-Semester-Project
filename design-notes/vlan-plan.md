# VLAN and Trunk Plan

## VLAN list

| VLAN | Name | Where it exists | Gateway |
|---:|---|---|---|
| 110 | COMP-SCI | Building A | BLDGA-DIST1 `10.50.1.1` |
| 120 | BUSINESS | Building A | BLDGA-DIST1 `10.50.1.129` |
| 130 | ADMIN | Building A | BLDGA-DIST1 `10.50.1.161` |
| 140 | IT-SANDBOX | Building A | BLDGA-DIST1 `10.50.1.193` |
| 210 | ENGINEERING | Building B | BLDGB-DIST1 `10.50.1.65` |
| 220 | MATH-SCI | Building B | BLDGB-DIST1 `10.50.1.225` |
| 310 | HUMANITIES | Building C | BLDGC-DIST1 `10.50.2.1` |
| 320 | ARTS-COMM | Building C | BLDGC-DIST1 `10.50.2.33` |
| 801 | TRANSIT-BLDGA | Core to Building A trunk | routed `/30` |
| 802 | TRANSIT-BLDGB | Core to Building B trunk | routed `/30` |
| 803 | TRANSIT-BLDGC | Core to Building C trunk | routed `/30` |
| 900 | SERVERS | Core and server room | CORE-SW1 `10.50.2.65` |
| 910 | CAMPUS-WIRELESS | Everywhere there's an AP | CORE-SW1 `10.50.0.1` |
| 999 | MANAGEMENT | Every switch | CORE-SW1 `10.50.2.97` |

The department VLANs stay inside their own building. Only VLAN 910 (wireless) and
VLAN 999 (management) stretch across the campus.

## Trunks

| Link | Ports | Allowed VLANs |
|---|---|---|
| CORE-SW1 to BLDGA-DIST1 | Fa0/1 to Fa0/24 | 801, 910, 999 |
| CORE-SW1 to BLDGB-DIST1 | Fa0/2 to Fa0/24 | 802, 910, 999 |
| CORE-SW1 to BLDGC-DIST1 | Fa0/3 to Fa0/24 | 803, 910, 999 |
| CORE-SW1 to SRV-SW1 | Fa0/10 to Gi0/1 | 900, 999 |
| BLDGA-DIST1 to its 4 floor switches | Fa0/1–4 to Gi0/1 | 110, 120, 130, 140, 910, 999 |
| BLDGB-DIST1 to its 3 floor switches | Fa0/1–3 to Gi0/1 | 210, 220, 910, 999 |
| BLDGC-DIST1 to its 2 floor switches | Fa0/1–2 to Gi0/1 | 310, 320, 910, 999 |

All trunks are 802.1Q. The 3560 switches need `switchport trunk encapsulation dot1q`
before `switchport mode trunk`. Switch-to-switch links use crossover cables in
Packet Tracer.

## Port maps

### Core and server room

| Switch | Port | Connects to | Mode / VLAN |
|---|---|---|---|
| CORE-SW1 | Fa0/1 | BLDGA-DIST1 | trunk |
| CORE-SW1 | Fa0/2 | BLDGB-DIST1 | trunk |
| CORE-SW1 | Fa0/3 | BLDGC-DIST1 | trunk |
| CORE-SW1 | Fa0/10 | SRV-SW1 | trunk |
| CORE-SW1 | Fa0/20 | AP-OUTDOOR-01 | access 910 |
| CORE-SW1 | Fa0/24 | CAMPUS-FW1 Eth0/1 | routed, `10.50.2.137/30` |
| SRV-SW1 | Fa0/1–7 | APP-SRV1, APP-SRV2, FILE-SRV1, BACKUP-SRV1, DNS-SRV1, PRINT-SRV1, NAS1 | access 900 |
| SRV-SW1 | Fa0/10 | KMS-ADMIN1 | access 999 |
| SRV-SW1 | Fa0/11 | UPS1 | access 999 |
| SRV-SW1 | Gi0/1 | CORE-SW1 | trunk |

### Building A

| Switch | Ports | Connects to | VLAN |
|---|---|---|---|
| BLDGA-F1-SW1 | Fa0/1 | AP-A-F1-01 | 910 |
| BLDGA-F1-SW1 | Fa0/2–21 | Computer Lab A, A-LABA-01 to 20 | 110 |
| BLDGA-F1-SW2 | Fa0/1–10 | Computer Lab B / IT Sandbox, A-LABB-01 to 10 | 140 |
| BLDGA-F1-SW2 | Fa0/11–15 | CS classrooms, A-CS-CLASS-01 to 05 | 110 |
| BLDGA-F1-SW2 | Fa0/16–20 | Business classrooms, A-BUS-CLASS-01 to 05 | 120 |
| BLDGA-F2-SW1 | Fa0/1 | AP-A-F2-01 | 910 |
| BLDGA-F2-SW1 | Fa0/2–11 | CS offices 1–5 (workstation + printer) | 110 |
| BLDGA-F2-SW1 | Fa0/12–19 | Business offices 1–4 | 120 |
| BLDGA-F2-SW2 | Fa0/1–4 | Business offices 5–6 | 120 |
| BLDGA-F2-SW2 | Fa0/5–18 | Administration offices 1–7 | 130 |

### Building B

| Switch | Ports | Connects to | VLAN |
|---|---|---|---|
| BLDGB-F1-SW1 | Fa0/1 | AP-B-F1-01 | 910 |
| BLDGB-F1-SW1 | Fa0/2–16 | Computer Lab C, B-LABC-01 to 15 | 210 |
| BLDGB-F1-SW1 | Fa0/17–21 | Engineering classrooms, B-ENG-CLASS-01 to 05 | 210 |
| BLDGB-F2-SW1 | Fa0/1 | AP-B-F2-01 | 910 |
| BLDGB-F2-SW1 | Fa0/2–5 | Math and Science classrooms, B-MATH-CLASS-01 to 04 | 220 |
| BLDGB-F2-SW1 | Fa0/6–17 | Engineering offices 1–6 | 210 |
| BLDGB-F2-SW2 | Fa0/1–2 | Engineering office 7 | 210 |
| BLDGB-F2-SW2 | Fa0/3–16 | Math and Science offices 1–7 | 220 |

### Building C

| Switch | Ports | Connects to | VLAN |
|---|---|---|---|
| BLDGC-F1-SW1 | Fa0/1 | AP-C-F1-01 | 910 |
| BLDGC-F1-SW1 | Fa0/2–5 | Humanities classrooms, C-HUM-CLASS-01 to 04 | 310 |
| BLDGC-F1-SW1 | Fa0/6–9 | Arts classrooms, C-ARTS-CLASS-01 to 04 | 320 |
| BLDGC-F1-SW1 | Fa0/10–13 | Humanities offices 1–2 | 310 |
| BLDGC-F1-SW1 | Fa0/14–17 | Arts offices 1–2 | 320 |
| BLDGC-F2-SW1 | Fa0/1 | AP-C-F2-01 | 910 |
| BLDGC-F2-SW1 | Fa0/2–9 | Humanities offices 3–6 | 310 |
| BLDGC-F2-SW1 | Fa0/10–15 | Arts offices 3–5 | 320 |

In each office pair, the workstation takes the first port and the printer takes the
next one. For example, A-CS-OFF-01-WS is on Fa0/2 and A-CS-OFF-01-PRN is on Fa0/3.

Every endpoint port is `switchport mode access` with `spanning-tree portfast`, so PCs
get a link right away instead of waiting about 30 seconds for Spanning Tree.

## Checking VLANs and trunks

```
show vlan brief
show interfaces trunk
show interfaces status
```

On a floor switch, `show interfaces trunk` should list Gi0/1 as trunking with that
building's VLANs plus 910 and 999 active. If a VLAN is missing from the "allowed and
active" line, it was never created on that switch.
