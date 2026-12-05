# Campus Area Network Design (Semester Project)

**Student:** Angel Flores-Melendrez

## 1. Project Summary

This repository documents a campus area network for a new college campus with three
two-story academic buildings and a shared outdoor common area. The network was designed
with help from GitHub Copilot and built in Cisco Packet Tracer.

The design covers wired and wireless users in every building, a central server room,
Internet access through a firewall, a DMZ for public services, and traffic restrictions
between departments where the lab requires them. Addressing comes from `10.50.0.0/16`
using VLSM, so each subnet is sized for its real device count plus room to grow.

| File | What it covers |
|---|---|
| [`ip-addressing.md`](ip-addressing.md) | Subnet calculations, addressing table, static addresses |
| [`design-notes/vlan-plan.md`](design-notes/vlan-plan.md) | VLANs, trunks, and the port map for every switch |
| [`design-notes/ospf-plan.md`](design-notes/ospf-plan.md) | OSPF design and verification commands |
| [`design-notes/dhcp-troubleshooting.md`](design-notes/dhcp-troubleshooting.md) | How DHCP works here and how to fix it when it doesn't |
| [`diagrams/campus-topology.png`](diagrams/campus-topology.png) | Screenshot of the full Packet Tracer topology |
| [`configs/`](configs/) | Configuration for every network device |
| [`verification.md`](verification.md) | Connectivity and security test results |
| [`copilot-design-log.md`](copilot-design-log.md) | How Copilot was used and what was accepted, changed, or rejected |
| [`Campus Area Network Design Semester Project.pkt`](Campus%20Area%20Network%20Design%20Semester%20Project.pkt) | The Packet Tracer file |

## 2. Campus Design

![Campus topology in Packet Tracer](diagrams/campus-topology.png)

_Full Packet Tracer topology: ISP and edge at the top, core and server room in the middle, Buildings A, B, and C below, each split into Floor 1 and Floor 2 switch closets._

The network follows a three-layer layout.

- **Core:** CORE-SW1 sits in Building A. It connects the three buildings, the server
  room, the outdoor access point, and the firewall. It also hosts DHCP for the whole campus.
- **Distribution:** each building has its own Layer 3 distribution switch
  (BLDGA-DIST1, BLDGB-DIST1, BLDGC-DIST1). It acts as the default gateway for that
  building's department VLANs and routes to the core with OSPF.
- **Access:** every floor has its own switch closet with one or two 2960 access switches.
  PCs, printers, and the floor's access point plug in there.

Every building is built the same way: distribution switch at the top, Floor 1 closet,
Floor 2 closet. That keeps the topology easy to read and makes troubleshooting the same
in every building.

### Endpoint counts

Counts come straight from the building specifications. Every classroom has one lecture
PC, and every office has one workstation and one network printer.

| Building | Rooms | Endpoints | Departments |
|---|---|---:|---|
| A | Computer Lab A (20), Computer Lab B (10), 10 classrooms, 18 offices | 20 + 10 + 10 + 36 = **76** | Computer Science, Business, Administration, IT Sandbox |
| B | Computer Lab C (15), 9 classrooms, 14 offices | 15 + 9 + 28 = **52** | Engineering, Mathematics and Science |
| C | 8 classrooms, 11 offices | 8 + 22 = **30** | Humanities, Arts and Communication |

How the rooms are split between departments:

| Department | What it has | Endpoints |
|---|---|---:|
| Computer Science | Lab A (20), 5 classrooms, 5 offices | 35 |
| Business | 5 classrooms, 6 offices | 17 |
| Administration | 7 offices | 14 |
| IT Sandbox | Lab B (10) | 10 |
| Engineering | Lab C (15), 5 classrooms, 7 offices | 34 |
| Mathematics and Science | 4 classrooms, 7 offices | 18 |
| Humanities | 4 classrooms, 6 offices | 16 |
| Arts and Communication | 4 classrooms, 5 offices | 14 |

Lab B is the IT Sandbox. It gives the IT department a lab where they can break things
without touching production systems.

### Floor layout

| Closet | Switches | What plugs in |
|---|---|---|
| Building A, Floor 1 | BLDGA-F1-SW1, BLDGA-F1-SW2 | Lab A, Lab B, 10 classrooms, AP-A-F1-01 |
| Building A, Floor 2 | BLDGA-F2-SW1, BLDGA-F2-SW2 | 18 offices, AP-A-F2-01 |
| Building B, Floor 1 | BLDGB-F1-SW1 | Lab C, 5 Engineering classrooms, AP-B-F1-01 |
| Building B, Floor 2 | BLDGB-F2-SW1, BLDGB-F2-SW2 | 4 Math and Science classrooms, 14 offices, AP-B-F2-01 |
| Building C, Floor 1 | BLDGC-F1-SW1 | 8 classrooms, 4 offices, AP-C-F1-01 |
| Building C, Floor 2 | BLDGC-F2-SW1 | 7 offices, AP-C-F2-01 |

Floors with more than 23 devices get a second access switch, since one 2960-24TT only
has 24 FastEthernet ports.

### Backbone media and redundancy

The building-to-core links are the backbone. In a real campus these would be fiber,
because the buildings sit around the common area and copper Ethernet stops at
100 meters. In the Packet Tracer file they run between FastEthernet ports, so they use
copper crossover cables.

Each building has one uplink to the core. That keeps the lab topology readable and avoids
Spanning Tree blocking ports on the trunks. In production I would add a second fiber
uplink from each distribution switch, or a second core switch, so a single cable or
switch failure doesn't cut a building off. Because the buildings already use OSPF,
a second routed path would be picked up automatically.

## 3. Major Devices

| Device | Model | Role |
|---|---|---|
| ISP-RTR1 | Cisco 2911 | Simulated ISP router |
| INTERNET-PC | PC | External test host on the simulated Internet |
| IDS-IPS1 | 2960-24TT (labeled stand-in) | Sits inline between the ISP and the firewall to show where the IDS/IPS goes |
| CAMPUS-FW1 | ASA 5505 | Firewall with inside, outside, and DMZ zones; NAT and PAT |
| DMZ-SW1 | 2960-24TT | Connects the DMZ servers |
| WEB-DMZ1 | Server | Public web server |
| PROXY-DMZ1 | Server | Proxy server |
| CORE-SW1 | 3560-24PS | Campus core, OSPF, DHCP server, gateway for servers, wireless, and management |
| BLDGA-DIST1, BLDGB-DIST1, BLDGC-DIST1 | 3560-24PS | Building gateways, DHCP relay, OSPF |
| Floor switches (9) | 2960-24TT | Access ports for PCs, printers, and APs |
| SRV-SW1 | 2960-24TT | Server room switch |
| AP-A-F1-01 through AP-C-F2-01, AP-OUTDOOR-01 | AccessPoint-PT | Campus wireless |

### Server room

The server room is in Building A, next to the core.

| Required item | Device | Address |
|---|---|---|
| 2 application servers | APP-SRV1, APP-SRV2 | `10.50.2.66`, `10.50.2.67` |
| Primary file server | FILE-SRV1 | `10.50.2.68` |
| Backup file server | BACKUP-SRV1 | `10.50.2.69` |
| Print server | PRINT-SRV1 | `10.50.2.71` |
| NAS | NAS1 | `10.50.2.72` |
| UPS | UPS1 (labeled server with a network management card) | `10.50.2.112` |
| Hardware IDS/IPS | IDS-IPS1 (labeled stand-in) | Inline, no IP |
| KMS administrative access device | KMS-ADMIN1 | `10.50.2.98` |
| Hardware firewall | CAMPUS-FW1 | See Section 8 |
| Extra infrastructure | DNS-SRV1 | `10.50.2.70` |

Packet Tracer has no UPS or IDS/IPS device, so those two are the closest available devices
with labels that say what they represent. The UPS protects against losing power. Backups
of data are the job of BACKUP-SRV1 and NAS1.

## 4. VLAN Strategy

VLAN numbers follow the building they live in, so you can tell where a VLAN belongs from
its number: 1xx is Building A, 2xx is Building B, 3xx is Building C, and 8xx and 9xx
are campus-wide.

| VLAN | Name | Subnet | Gateway | Gateway device |
|---:|---|---|---|---|
| 110 | COMP-SCI | `10.50.1.0/26` | `10.50.1.1` | BLDGA-DIST1 |
| 120 | BUSINESS | `10.50.1.128/27` | `10.50.1.129` | BLDGA-DIST1 |
| 130 | ADMIN | `10.50.1.160/27` | `10.50.1.161` | BLDGA-DIST1 |
| 140 | IT-SANDBOX | `10.50.1.192/27` | `10.50.1.193` | BLDGA-DIST1 |
| 210 | ENGINEERING | `10.50.1.64/26` | `10.50.1.65` | BLDGB-DIST1 |
| 220 | MATH-SCI | `10.50.1.224/27` | `10.50.1.225` | BLDGB-DIST1 |
| 310 | HUMANITIES | `10.50.2.0/27` | `10.50.2.1` | BLDGC-DIST1 |
| 320 | ARTS-COMM | `10.50.2.32/27` | `10.50.2.33` | BLDGC-DIST1 |
| 801 | TRANSIT-BLDGA | `10.50.2.140/30` | n/a | Core to Building A link |
| 802 | TRANSIT-BLDGB | `10.50.2.144/30` | n/a | Core to Building B link |
| 803 | TRANSIT-BLDGC | `10.50.2.148/30` | n/a | Core to Building C link |
| 900 | SERVERS | `10.50.2.64/27` | `10.50.2.65` | CORE-SW1 |
| 910 | CAMPUS-WIRELESS | `10.50.0.0/24` | `10.50.0.1` | CORE-SW1 |
| 999 | MANAGEMENT | `10.50.2.96/27` | `10.50.2.97` | CORE-SW1 |
| DMZ | (firewall interface) | `10.50.2.128/29` | `10.50.2.129` | CAMPUS-FW1 |

Department VLANs never leave their own building. The trunks between the core and each
building only carry that building's transit VLAN, the wireless VLAN, and the management
VLAN. Full trunk and port details are in the [VLAN plan](design-notes/vlan-plan.md).

## 5. Addressing Strategy

Everything comes from `10.50.0.0/16`. Subnets were allocated largest first so they line
up on clean boundaries with no gaps or overlaps. Each department subnet holds its current
devices plus about 50% growth, rounded up to the next prefix. The gateway is always the
first usable address, and the first few addresses in each user subnet are kept out of
DHCP for static use.

Only one subnet is a `/24`: campus wireless. It serves all three buildings and the outdoor
area, so it needs to hold far more devices than any one department. The full calculations
are in [`ip-addressing.md`](ip-addressing.md).

The used space runs from `10.50.0.0` to `10.50.2.151`, which leaves almost all of the
`/16` free for future buildings.

## 6. Routing Design

OSPF process 1, area 0, runs on the core and the three distribution switches.

| Router | Router ID | Neighbors over |
|---|---|---|
| CORE-SW1 | 1.1.1.1 | VLAN 801, 802, 803 |
| BLDGA-DIST1 | 2.2.2.2 | VLAN 801 |
| BLDGB-DIST1 | 3.3.3.3 | VLAN 802 |
| BLDGC-DIST1 | 4.4.4.4 | VLAN 803 |

Each core-to-building link is an 802.1Q trunk. A small `/30` transit VLAN rides on that
trunk, and OSPF forms its neighbor relationship over that VLAN. The same trunk also
carries the wireless and management VLANs, which have to reach every building. Every
other interface is passive, so OSPF advertises the user subnets without sending hellos
toward PCs.

CORE-SW1 has a static default route to the firewall (`10.50.2.138`) and passes it to the
buildings with `default-information originate`. The firewall has a static route for
`10.50.0.0/16` pointing back to the core. More detail is in the
[OSPF plan](design-notes/ospf-plan.md).

## 7. Wireless Design

There are seven access points: one on each floor of every building, plus AP-OUTDOOR-01
for the common area. All of them use the same settings:

- **SSID:** `CampusSecure`
- **Security:** WPA2-PSK with AES, the strongest option on the Packet Tracer access points
- **VLAN:** 910, `10.50.0.0/24`, gateway `10.50.0.1` on CORE-SW1

All the APs sit in one VLAN that stretches across the campus. That way a laptop keeps the
same IP address when it moves from one building to another, which is the point of having
one SSID everywhere. Packet Tracer doesn't model real radio coverage, so coverage is shown
by AP placement and labels.

| Coverage area | AP | Plugs into |
|---|---|---|
| Building A, Floor 1 | AP-A-F1-01 | BLDGA-F1-SW1 Fa0/1 |
| Building A, Floor 2 | AP-A-F2-01 | BLDGA-F2-SW1 Fa0/1 |
| Building B, Floor 1 | AP-B-F1-01 | BLDGB-F1-SW1 Fa0/1 |
| Building B, Floor 2 | AP-B-F2-01 | BLDGB-F2-SW1 Fa0/1 |
| Building C, Floor 1 | AP-C-F1-01 | BLDGC-F1-SW1 Fa0/1 |
| Building C, Floor 2 | AP-C-F2-01 | BLDGC-F2-SW1 Fa0/1 |
| Outdoor common area | AP-OUTDOOR-01 | CORE-SW1 Fa0/20 |

The wireless passphrase is not written anywhere in this repository.

## 8. Internet Connection

The path out is CORE-SW1, then CAMPUS-FW1, then IDS-IPS1, then ISP-RTR1.

| Link | Network | Addresses |
|---|---|---|
| CORE-SW1 to CAMPUS-FW1 inside | `10.50.2.136/30` | core `.137`, firewall `.138` |
| CAMPUS-FW1 outside to ISP-RTR1 | `203.0.113.0/29` | ISP `.1`, firewall `.2` |
| Simulated Internet LAN | `192.0.2.0/24` | ISP `.1`, INTERNET-PC `.10` |

`203.0.113.0/29` and `192.0.2.0/24` are documentation ranges set aside for examples, so
they stand in for real public addresses in this lab.

All campus traffic going out is translated to the firewall's outside address with PAT
(`10.50.0.0/22` covers every campus subnet). The firewall's default route points at the
ISP router.

## 9. DMZ Design

The DMZ is its own firewall interface (Ethernet0/2) with subnet `10.50.2.128/29`.

| Device | Address | Public address |
|---|---|---|
| CAMPUS-FW1 DMZ interface | `10.50.2.129` | n/a |
| WEB-DMZ1 | `10.50.2.130` | `203.0.113.3` (static NAT) |
| PROXY-DMZ1 | `10.50.2.131` | none |

The web server is published through static NAT. The outside access list allows only HTTP
(TCP 80) to it, and nothing else on the outside can start a connection inward. The proxy
has no public address. Public servers live only in the DMZ, never on a department VLAN.

## 10. Security Strategy

| Requirement | How it's handled |
|---|---|
| Internet users can reach the public web server | Static NAT to `203.0.113.3` plus `access-list OUTSIDE_IN permit tcp any host 10.50.2.130 eq www` |
| Internet users can't reach campus VLANs | The outside interface is security level 0. Inbound, `OUTSIDE_IN` only allows HTTP to the web server, plus ICMP echo-reply and unreachable messages so replies to pings that campus hosts started can return. Nothing from outside can start a connection inward. |
| The DMZ can't reach the campus | `no forward interface Vlan1` on the ASA DMZ interface |
| The IT Sandbox is separated from Administration | ACL `SANDBOX-FILTER` inbound on BLDGA-DIST1 VLAN 140 denies `10.50.1.192/27` to Administration (`10.50.1.160/27`) and to management (`10.50.2.96/27`) |
| Management access is limited | `access-list 10` on CORE-SW1 and each distribution switch lets only the management VLAN and Administration open VTY sessions |
| IDS/IPS is in a position to inspect traffic | IDS-IPS1 sits inline between ISP-RTR1 and the firewall's outside interface, so all Internet traffic passes through it |
| Departments are separated | Each department has its own VLAN and subnet, and trunks only carry the VLANs each path needs |

Normal traffic between departments is allowed, since students and staff need shared
servers and the Internet. The restrictions are aimed at the risky paths: the Internet,
the DMZ, and the Sandbox.

### IDS/IPS limitation

Packet Tracer has no IDS/IPS appliance. IDS-IPS1 is a 2960 switch placed inline and
labeled as the IDS/IPS. It shows where the sensor belongs and passes traffic, but it
does not inspect anything.

## 11. Configuration Files

[`configs/`](configs/) holds one file per network device with the commands used to build
it. After testing, these should be replaced with the `show running-config` output from
each device so they match the `.pkt` file exactly.

## 12. Testing and Verification

[`verification.md`](verification.md) lists every test the lab requires: the source,
destination, expected result, actual result, and screenshot for each. Tests that are
supposed to fail (Internet to campus, Sandbox to Administration) explain why the failure
shows the network is working correctly.

## 13. Packet Tracer Limitations

- There's no IDS/IPS or UPS device, so labeled stand-ins are used.
- The access points don't model real radio range, so coverage is shown by placement and labels.
- Backbone links are copper in the file; the production design calls for fiber.
- Command support depends on the Packet Tracer version and device model.
- The ASA 5505 config uses ASA 8.4 object NAT syntax.

## Repository Structure

```
README.md
ip-addressing.md
verification.md
copilot-design-log.md
Campus Area Network Design Semester Project.pkt
configs/                  one config file per device
design-notes/             VLAN plan, OSPF plan, DHCP troubleshooting
diagrams/                 topology screenshots and diagrams
screenshots/
  verification-screenshots/
  copilot-interaction-screenshots/
  configuration-screenshots/
```
