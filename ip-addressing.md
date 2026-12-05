# IPv4 Addressing and VLAN Plan

The campus uses `10.50.0.0/16`. Every subnet below was sized with VLSM from its own
device count, allocated largest first, and checked for overlaps.

## How the sizes were worked out

For a subnet with `h` host bits:

- Total addresses = `2^h`
- Usable addresses = `2^h - 2` (the network and broadcast addresses can't be assigned)
- Prefix = `32 - h`

For each network:

1. Count the devices it has today.
2. Add growth. Department subnets get 50% more endpoints, rounded up. Infrastructure
   subnets get the specific growth listed in their row.
3. Add 1 for the default gateway.
4. Pick the smallest `h` where `2^h - 2` is at least that total.

## Sizing calculations

### Department subnets (50% growth)

| VLAN | Department | Endpoints now | + 50% growth | + gateway = planned | Host bits | Usable `2^h - 2` | Prefix |
|---:|---|---:|---:|---:|---:|---:|---:|
| 110 | Computer Science | 35 | 53 | 54 | 6 | 62 | `/26` |
| 210 | Engineering | 34 | 51 | 52 | 6 | 62 | `/26` |
| 220 | Mathematics and Science | 18 | 27 | 28 | 5 | 30 | `/27` |
| 120 | Business | 17 | 26 | 27 | 5 | 30 | `/27` |
| 310 | Humanities | 16 | 24 | 25 | 5 | 30 | `/27` |
| 130 | Administration | 14 | 21 | 22 | 5 | 30 | `/27` |
| 320 | Arts and Communication | 14 | 21 | 22 | 5 | 30 | `/27` |
| 140 | IT Sandbox | 10 | 15 | 16 | 5 | 30 | `/27` |

Example, Computer Science: 35 endpoints × 1.5 = 52.5, rounded up to 53. Add the gateway
for 54. Five host bits give 30 usable addresses, which is too few. Six host bits give
`2^6 - 2 = 62`, so the subnet is `/26`.

The IT Sandbox shows why rounding matters. Its planned total is 16. A `/28` only holds
`2^4 - 2 = 14`, so it goes up to `/27`.

### Infrastructure subnets

| VLAN | Network | Devices now | Growth allowed | + gateway = planned | Host bits | Usable | Prefix |
|---:|---|---:|---:|---:|---:|---:|---:|
| 910 | Campus wireless | 150 planned clients + 19 reserved static addresses | 50% more clients (+75) | 245 | 8 | 254 | `/24` |
| 900 | Servers | 7 servers | 10 more servers | 18 | 5 | 30 | `/27` |
| 999 | Network management | 15 managed devices | 8 more devices | 24 | 5 | 30 | `/27` |
| DMZ | DMZ | 2 servers | 2 more servers | 5 | 3 | 6 | `/29` |
| 801–803 | Core-to-building transit links | 2 per link | none, a link only has two ends | 2 | 2 | 2 | `/30` |
| n/a | Core-to-firewall link | 2 | none | 2 | 2 | 2 | `/30` |

The wireless client figure is a planning estimate, since the lab gives no wireless head
count. Wireless has to cover three buildings and the outdoor area. 150 devices is a
reasonable guess for staff laptops and student phones at one time, and a `/25`
(126 usable) would already be too small.

## Addressing table

| VLAN | Department / purpose | Network address | Prefix | Subnet mask | Default gateway | First usable | Last usable | Broadcast |
|---:|---|---|---:|---|---|---|---|---|
| 910 | Campus wireless | `10.50.0.0` | `/24` | `255.255.255.0` | `10.50.0.1` | `10.50.0.1` | `10.50.0.254` | `10.50.0.255` |
| 110 | Computer Science | `10.50.1.0` | `/26` | `255.255.255.192` | `10.50.1.1` | `10.50.1.1` | `10.50.1.62` | `10.50.1.63` |
| 210 | Engineering | `10.50.1.64` | `/26` | `255.255.255.192` | `10.50.1.65` | `10.50.1.65` | `10.50.1.126` | `10.50.1.127` |
| 120 | Business | `10.50.1.128` | `/27` | `255.255.255.224` | `10.50.1.129` | `10.50.1.129` | `10.50.1.158` | `10.50.1.159` |
| 130 | Administration | `10.50.1.160` | `/27` | `255.255.255.224` | `10.50.1.161` | `10.50.1.161` | `10.50.1.190` | `10.50.1.191` |
| 140 | IT Sandbox | `10.50.1.192` | `/27` | `255.255.255.224` | `10.50.1.193` | `10.50.1.193` | `10.50.1.222` | `10.50.1.223` |
| 220 | Mathematics and Science | `10.50.1.224` | `/27` | `255.255.255.224` | `10.50.1.225` | `10.50.1.225` | `10.50.1.254` | `10.50.1.255` |
| 310 | Humanities | `10.50.2.0` | `/27` | `255.255.255.224` | `10.50.2.1` | `10.50.2.1` | `10.50.2.30` | `10.50.2.31` |
| 320 | Arts and Communication | `10.50.2.32` | `/27` | `255.255.255.224` | `10.50.2.33` | `10.50.2.33` | `10.50.2.62` | `10.50.2.63` |
| 900 | Servers | `10.50.2.64` | `/27` | `255.255.255.224` | `10.50.2.65` | `10.50.2.65` | `10.50.2.94` | `10.50.2.95` |
| 999 | Network management | `10.50.2.96` | `/27` | `255.255.255.224` | `10.50.2.97` | `10.50.2.97` | `10.50.2.126` | `10.50.2.127` |
| n/a | DMZ | `10.50.2.128` | `/29` | `255.255.255.248` | `10.50.2.129` | `10.50.2.129` | `10.50.2.134` | `10.50.2.135` |
| n/a | Core to firewall | `10.50.2.136` | `/30` | `255.255.255.252` | n/a | `10.50.2.137` | `10.50.2.138` | `10.50.2.139` |
| 801 | Core to Building A | `10.50.2.140` | `/30` | `255.255.255.252` | n/a | `10.50.2.141` | `10.50.2.142` | `10.50.2.143` |
| 802 | Core to Building B | `10.50.2.144` | `/30` | `255.255.255.252` | n/a | `10.50.2.145` | `10.50.2.146` | `10.50.2.147` |
| 803 | Core to Building C | `10.50.2.148` | `/30` | `255.255.255.252` | n/a | `10.50.2.149` | `10.50.2.150` | `10.50.2.151` |

Every network starts right after the previous broadcast address, so nothing overlaps.
The next free address is `10.50.2.152`.

### Outside addressing (simulated Internet)

| Network | Purpose | Addresses |
|---|---|---|
| `203.0.113.0/29` | Firewall to ISP | ISP-RTR1 `.1`, CAMPUS-FW1 outside `.2`, WEB-DMZ1 public `.3` |
| `192.0.2.0/24` | Simulated Internet LAN | ISP-RTR1 `.1`, INTERNET-PC `.10` |

Both are documentation ranges set aside for examples, not real public allocations.

## DHCP pools and exclusions

CORE-SW1 runs every DHCP pool. The distribution switches forward requests with
`ip helper-address`. The first addresses in each pool are excluded so static devices
can't collide with leases.

| Pool | Network | Excluded (static use) | Leases handed out | DNS |
|---|---|---|---|---|
| WIRELESS | `10.50.0.0/24` | `.1` – `.20` | `.21` – `.254` | `10.50.2.70` |
| COMP-SCI | `10.50.1.0/26` | `.1` – `.10` | `.11` – `.62` | `10.50.2.70` |
| ENGINEERING | `10.50.1.64/26` | `.65` – `.74` | `.75` – `.126` | `10.50.2.70` |
| BUSINESS | `10.50.1.128/27` | `.129` – `.134` | `.135` – `.158` | `10.50.2.70` |
| ADMIN | `10.50.1.160/27` | `.161` – `.166` | `.167` – `.190` | `10.50.2.70` |
| IT-SANDBOX | `10.50.1.192/27` | `.193` – `.198` | `.199` – `.222` | `10.50.2.70` |
| MATH-SCI | `10.50.1.224/27` | `.225` – `.230` | `.231` – `.254` | `10.50.2.70` |
| HUMANITIES | `10.50.2.0/27` | `.1` – `.6` | `.7` – `.30` | `10.50.2.70` |
| ARTS-COMM | `10.50.2.32/27` | `.33` – `.38` | `.39` – `.62` | `10.50.2.70` |

Each department pool has enough leases for today's endpoints. For example, Computer
Science has 52 leases for 35 devices, and Humanities has 24 for 16.

The server, management, and DMZ networks have no DHCP pool. Everything there is static.

## Static addresses

### Gateways and routed interfaces

| Device | Interface | Address |
|---|---|---|
| CORE-SW1 | Vlan910 (wireless gateway) | `10.50.0.1/24` |
| CORE-SW1 | Vlan900 (server gateway) | `10.50.2.65/27` |
| CORE-SW1 | Vlan999 (management gateway) | `10.50.2.97/27` |
| CORE-SW1 | Fa0/24 (routed, to firewall) | `10.50.2.137/30` |
| CORE-SW1 | Vlan801 / Vlan802 / Vlan803 | `10.50.2.141` / `.145` / `.149` (`/30`) |
| BLDGA-DIST1 | Vlan110 / 120 / 130 / 140 | `10.50.1.1` / `.129` / `.161` / `.193` |
| BLDGA-DIST1 | Vlan801 | `10.50.2.142/30` |
| BLDGB-DIST1 | Vlan210 / 220 | `10.50.1.65` / `.225` |
| BLDGB-DIST1 | Vlan802 | `10.50.2.146/30` |
| BLDGC-DIST1 | Vlan310 / 320 | `10.50.2.1` / `.33` |
| BLDGC-DIST1 | Vlan803 | `10.50.2.150/30` |
| CAMPUS-FW1 | inside (Vlan1, Eth0/1) | `10.50.2.138/30` |
| CAMPUS-FW1 | dmz (Vlan3, Eth0/2) | `10.50.2.129/29` |
| CAMPUS-FW1 | outside (Vlan2, Eth0/0) | `203.0.113.2/29` |
| ISP-RTR1 | Gi0/0 / Gi0/1 | `203.0.113.1/29` / `192.0.2.1/24` |

### Servers (VLAN 900, gateway `10.50.2.65`)

| Device | Address |
|---|---|
| APP-SRV1 | `10.50.2.66` |
| APP-SRV2 | `10.50.2.67` |
| FILE-SRV1 | `10.50.2.68` |
| BACKUP-SRV1 | `10.50.2.69` |
| DNS-SRV1 | `10.50.2.70` |
| PRINT-SRV1 | `10.50.2.71` |
| NAS1 | `10.50.2.72` |

### Management (VLAN 999, gateway `10.50.2.97`)

| Device | Address |
|---|---|
| KMS-ADMIN1 | `10.50.2.98` |
| SRV-SW1 | `10.50.2.99` |
| BLDGA-DIST1 | `10.50.2.100` |
| BLDGA-F1-SW1 / F1-SW2 / F2-SW1 / F2-SW2 | `10.50.2.101` / `.102` / `.103` / `.104` |
| BLDGB-DIST1 | `10.50.2.105` |
| BLDGB-F1-SW1 / F2-SW1 / F2-SW2 | `10.50.2.106` / `.107` / `.108` |
| BLDGC-DIST1 | `10.50.2.109` |
| BLDGC-F1-SW1 / F2-SW1 | `10.50.2.110` / `.111` |
| UPS1 (network management card) | `10.50.2.112` |

Addresses `.113` – `.126` are free for new managed devices.

### DMZ (gateway `10.50.2.129`)

| Device | Address | Public (static NAT) |
|---|---|---|
| WEB-DMZ1 | `10.50.2.130` | `203.0.113.3` |
| PROXY-DMZ1 | `10.50.2.131` | none |

### Other

| Device | Address |
|---|---|
| INTERNET-PC | `192.0.2.10/24`, gateway `192.0.2.1` |
| Access points | Layer 2 only in Packet Tracer, no IP address |
| IDS-IPS1 | Inline, no IP address |
