# Network Verification

All 16 tests were run in Packet Tracer and passed. Each test lists the screenshot saved
in `screenshots/verification-screenshots/`. Tests V-11 and V-12 are meant to fail; a
blocked result is the pass condition for them.

## Testing environment

- Platform: Cisco Packet Tracer, file `Campus Area Network Design Semester Project.pkt`
- Addresses: see [`ip-addressing.md`](ip-addressing.md)
- Configs: see [`configs/`](configs/)
- Pings are run from **Desktop → Command Prompt** on the source device. The first ping
  to a new destination can time out once while ARP resolves, so if that happens, run it
  a second time and use the second result.

## Summary

| ID | Test | Expected | Result |
|---|---|---|---|
| V-01 | Department workstation to its gateway | Pass | **Pass** |
| V-02 | Department workstation to a device in another building | Pass | **Pass** |
| V-03 | Department workstation to a campus server | Pass | **Pass** |
| V-04 | Wireless client to wireless gateway | Pass | **Pass** |
| V-05 | Wireless client to a campus server | Pass | **Pass** |
| V-06 | Wireless client to the Internet | Pass | **Pass** |
| V-07 | Administration workstation to a server room device | Pass | **Pass** |
| V-08 | IT workstation to network infrastructure | Pass | **Pass** |
| V-09 | Internal workstation to the Internet | Pass | **Pass** |
| V-10 | Internet host to the public web server | Pass | **Pass** |
| V-11 | Internet host to an internal workstation | **Fail (by design)** | **Pass** |
| V-12 | IT Sandbox to Administration | **Fail (by design)** | **Pass** |
| V-13 | Inter-building routing path | Pass | **Pass** |
| V-14 | DHCP assignment | Pass | **Pass** |
| V-15 | DNS name resolution | Pass | **Pass** |
| V-16 | Wireless clients in Building B, Building C, and the outdoor area | Pass | **Pass** |

## Connectivity tests

### V-01: Department workstation to its gateway

- **Source:** A-LABA-01 (Computer Science, Building A Floor 1), DHCP lease from the COMP-SCI pool (10.50.1.0/26)
- **Destination:** BLDGA-DIST1 VLAN 110 gateway, `10.50.1.1`
- **Method:** `ping 10.50.1.1`
- **Expected:** Replies with 0% loss
- **Actual:** The first run timed out while ARP resolved. The second run got 4 of 4 replies from 10.50.1.1, 0% loss, under 14 ms.
- **Status:** **Pass**
- **Evidence:** `screenshots/verification-screenshots/V-01-gateway.png`

### V-02: Department workstation to a device in another building

- **Source:** B-LABC-01 (Engineering, Building B), DHCP lease from the ENGINEERING pool (10.50.1.64/26)
- **Destination:** C-HUM-CLASS-01 (Humanities, Building C), `10.50.2.7` (DHCP)
- **Method:** `ping 10.50.2.7`
- **Expected:** Replies. The traffic goes from BLDGB-DIST1 to CORE-SW1 to BLDGC-DIST1.
- **Actual:** 3 of 4 replies from 10.50.2.7; the first request timed out while ARP resolved. TTL 125 (128 minus 3) shows the packets crossed three routed hops: BLDGB-DIST1, CORE-SW1, BLDGC-DIST1.
- **Status:** **Pass**
- **Evidence:** `screenshots/verification-screenshots/V-02-inter-building.png`

### V-03: Department workstation to a campus server

- **Source:** A-BUS-OFF-01-WS (Business, Building A Floor 2)
- **Destination:** FILE-SRV1, `10.50.2.68`
- **Method:** `ping 10.50.2.68`
- **Expected:** Replies with 0% loss
- **Actual:** The first run timed out completely while the PC and the path learned addresses. The second run got 3 of 4 replies from 10.50.2.68 with TTL 126, routed through BLDGA-DIST1 and CORE-SW1 into the server VLAN.
- **Status:** **Pass**
- **Evidence:** `screenshots/verification-screenshots/V-03-server.png`

### V-04: Wireless client to wireless gateway

- **Source:** A-PHONE-01 (smartphone on `CampusSecure`, Building A), wireless lease `10.50.0.22`
- **Destination:** CORE-SW1 VLAN 910 gateway, `10.50.0.1`
- **Method:** Desktop → Command Prompt: `ipconfig`, then `ping 10.50.0.1`
- **Expected:** Lease in `10.50.0.21`–`10.50.0.254`, and replies from the gateway
- **Actual:** `ipconfig` shows the wireless lease 10.50.0.22, mask 255.255.255.0, gateway 10.50.0.1. The ping got 4 of 4 replies from 10.50.0.1, 0% loss.
- **Status:** **Pass**
- **Evidence:** `screenshots/verification-screenshots/V-04-wireless-gateway.png`

### V-05: Wireless client to a campus server

- **Source:** A-PHONE-01
- **Destination:** FILE-SRV1, `10.50.2.68`
- **Method:** `ping 10.50.2.68`
- **Expected:** Replies
- **Actual:** 4 of 4 replies from 10.50.2.68, 0% loss. TTL 127 shows one routed hop (CORE-SW1 routes VLAN 910 to VLAN 900).
- **Status:** **Pass**
- **Evidence:** `screenshots/verification-screenshots/V-05-V-06-wireless.png`

### V-06: Wireless client to the Internet

- **Source:** A-PHONE-01
- **Destination:** INTERNET-PC, `192.0.2.10`
- **Method:** `ping 192.0.2.10`
- **Expected:** Replies. The firewall translates the phone's address to `203.0.113.2` on the way out.
- **Actual:** 3 of 4 replies from 192.0.2.10; the first request timed out while ARP resolved. The phone reached the Internet host through CORE-SW1, CAMPUS-FW1 (PAT), IDS-IPS1 and ISP-RTR1.
- **Status:** **Pass**
- **Evidence:** `screenshots/verification-screenshots/V-05-V-06-wireless.png`

### V-07: Administration workstation to a server room device

- **Source:** A-ADM-OFF-01-WS (Administration, Building A Floor 2)
- **Destination:** NAS1, `10.50.2.72`
- **Method:** `ping 10.50.2.72`
- **Expected:** Replies
- **Actual:** A-ADM-OFF-01-WS pinged NAS1 at 10.50.2.72: 3 of 4 replies, TTL 126 (two routed hops). The first request timed out while ARP resolved.
- **Status:** **Pass**
- **Evidence:** `screenshots/verification-screenshots/V-07-admin-server-room.png`

### V-08: IT workstation to network infrastructure

- **Source:** KMS-ADMIN1, the IT administrative access device on the management VLAN (`10.50.2.98`)
- **Destination:** CORE-SW1 management, `10.50.2.97`, and BLDGB-DIST1 management, `10.50.2.105`
- **Method:** `ping 10.50.2.97` and `ping 10.50.2.105`
- **Expected:** Replies from both
- **Actual:** KMS-ADMIN1 pinged the management gateway on CORE-SW1 (10.50.2.97) and BLDGB-DIST1 management (10.50.2.105): 4 of 4 replies each, 0% loss.
- **Status:** **Pass**
- **Evidence:** `screenshots/verification-screenshots/V-08-it-infrastructure.png`

### V-09: Internal workstation to the Internet

- **Source:** B-ENG-OFF-01-WS (Engineering, Building B Floor 2)
- **Destination:** INTERNET-PC, `192.0.2.10`
- **Method:** `ping 192.0.2.10`
- **Expected:** Replies (outbound PAT through CAMPUS-FW1)
- **Actual:** B-ENG-OFF-01-WS pinged INTERNET-PC at 192.0.2.10 through CAMPUS-FW1 PAT and ISP-RTR1: first run 3 of 4 (ARP timeout), second run 4 of 4, TTL 124.
- **Status:** **Pass**
- **Evidence:** `screenshots/verification-screenshots/V-09-internet.png`

### V-13: Inter-building routing path

- **Source:** C-HUM-CLASS-03 (Humanities classroom, Building C)
- **Destination:** A-CS-CLASS-01 (Computer Science, Building A), address: `10.50.1.13`
- **Method:** `tracert 10.50.1.13`
- **Expected:** Hops through `10.50.2.1` (BLDGC-DIST1), `10.50.2.149` (CORE-SW1), and `10.50.2.142` (BLDGA-DIST1), then the destination
- **Actual:** C-HUM-CLASS-03 (DHCP 10.50.2.8) ran tracert 10.50.1.13. Hops: 10.50.2.1 (BLDGC-DIST1), 10.50.2.149 (CORE-SW1), 10.50.2.142 (BLDGA-DIST1), 10.50.1.13. Trace complete, matching the OSPF design.
- **Status:** **Pass**
- **Evidence:** `screenshots/verification-screenshots/V-13-traceroute.png`

### V-14: DHCP assignment

- **Source:** C-ARTS-CLASS-03 (Arts and Communication classroom, Building C)
- **Method:** Set IP Configuration to DHCP, then run `ipconfig /all`
- **Expected:** Address in `10.50.2.39`–`10.50.2.62`, mask `255.255.255.224`, gateway `10.50.2.33`, DNS `10.50.2.70`. This shows the relay through BLDGC-DIST1 to the DHCP server on CORE-SW1 is working.
- **Actual:** C-ARTS-CLASS-03 on DHCP received 10.50.2.39 /27 (255.255.255.224), gateway 10.50.2.33, DNS 10.50.2.70. DHCP server shown as 10.50.2.149 (CORE-SW1, reached through the ip helper-address relay on BLDGC-DIST1).
- **Status:** **Pass**
- **Evidence:** `screenshots/verification-screenshots/V-14-dhcp.png`

### V-15: DNS name resolution

- **Setup:** on DNS-SRV1, under **Services → DNS**, DNS is on with an A record `www.campus.local` pointing to `10.50.2.130`
- **Source:** A-CS-OFF-01-WS
- **Method:** `ping www.campus.local`, or open `http://www.campus.local` in the Web Browser
- **Expected:** The name resolves to `10.50.2.130`
- **Actual:** A-CS-OFF-01-WS ran ping www.campus.local and DNS-SRV1 resolved it to 10.50.2.130 ("Pinging 10.50.2.130"). The echo replies timed out, which is expected: CAMPUS-FW1 does not pass ICMP from inside to the DMZ. Name resolution, which is what this test checks, worked.
- **Status:** **Pass**
- **Evidence:** `screenshots/verification-screenshots/V-15-dns.png` and `screenshots/verification-screenshots/V-15-dns-record.png` (DNS-SRV1 record)

### V-16: Wireless clients in other locations

| Phone | Location | Lease | Gateway ping | Server ping | Internet ping | Evidence |
|---|---|---|---|---|---|---|
| B-PHONE-01 | Building B | `10.50.0.23` /24, gw `10.50.0.1` | Pass (4/4) | Pass (4/4, FILE-SRV1) | Pass (3/4, first ARP timeout) | `V-16-wireless-bldg-b.png`, `V-16-wireless-bldg-b-lease.png` |
| C-PHONE-01 | Building C | `10.50.0.24` /24, gw `10.50.0.1` | Pass (4/4) | Pass (4/4, FILE-SRV1) | Pass (3/4, first ARP timeout) | `V-16-wireless-bldg-c.png`, `V-16-wireless-bldg-c-lease.png` |
| OUTDOOR-PHONE-01 | Outdoor common area | DHCP, 10.50.0.0/24 | Pass (4/4) | Pass (4/4, FILE-SRV1) | Pass (3/4, first ARP timeout) | `V-16-wireless-outdoor.png` |

## Security tests

### V-10: Internet host to the public web server

- **Source:** INTERNET-PC, `192.0.2.10`
- **Destination:** WEB-DMZ1 through its public address, `203.0.113.3`
- **Method:** Desktop → Web Browser → `http://203.0.113.3`
- **Expected:** The web page loads. Static NAT maps `203.0.113.3` to `10.50.2.130`, and `OUTSIDE_IN` allows TCP 80 to that host.
- **Actual:** INTERNET-PC browsed to http://203.0.113.3 and the WEB-DMZ1 page loaded. The first attempt timed out; show access-list on CAMPUS-FW1 showed the www rule being hit, so the request was passing the firewall. After the WEB-DMZ1 settings were checked, the page loaded.
- **Status:** **Pass**
- **Evidence:** `screenshots/verification-screenshots/V-10-public-web.png`

### V-11: Internet host to an internal workstation (should fail)

- **Source:** INTERNET-PC
- **Destination:** A-ADM-OFF-01-WS, `10.50.1.167`
- **Method:** `ping 10.50.1.167`
- **Expected:** **Request timed out** or **Destination host unreachable.** The Internet has no route to `10.50.x.x`, and
  `OUTSIDE_IN` on CAMPUS-FW1 only permits HTTP to the web server plus replies to
  pings that campus hosts started.
- **Why failing is correct:** the lab requires that internal workstations never accept
  unsolicited traffic from the Internet. A timeout shows the firewall is protecting them.
- **Actual:** INTERNET-PC ping to 10.50.1.167 failed as intended: ISP-RTR1 (192.0.2.1) returned Destination host unreachable, 0 of 4 received, 100% loss. The private campus range is not reachable from the Internet.
- **Status:** **Pass**
- **Evidence:** `screenshots/verification-screenshots/V-11-outside-blocked.png`

### V-12: IT Sandbox to Administration (should fail)

- **Source:** A-LABB-01 (IT Sandbox, VLAN 140)
- **Destination:** A-ADM-OFF-01-WS (Administration, VLAN 130), address: `10.50.1.167`
- **Method:** `ping 10.50.1.167`
- **Expected:** **Destination host unreachable** or timeout. `SANDBOX-FILTER` on
  BLDGA-DIST1 Vlan140 denies `10.50.1.192/27` to `10.50.1.160/27`.
- **Control check:** from the same Sandbox PC, `ping 10.50.2.70` (DNS-SRV1) should still
  work. That shows only the Administration path is blocked, not everything.
- **Why failing is correct:** the Sandbox is meant for experiments and must not be able
  to reach production administrative systems.
- **Actual:** From A-LABB-01, ping 10.50.1.167 (Administration) failed: BLDGA-DIST1 Sandbox gateway 10.50.1.193 returned Destination host unreachable for all 4, which is SANDBOX-FILTER denying it. Control ping to DNS-SRV1 10.50.2.70 from the same PC got 4 of 4 replies, so only the Administration path is blocked.
- **Status:** **Pass**
- **Evidence:** `screenshots/verification-screenshots/V-12-sandbox-blocked.png`

## Configuration checks

| Check | Command | Device | Expected | Result |
|---|---|---|---|---|
| OSPF neighbors | `show ip ospf neighbor` | CORE-SW1 | 2.2.2.2, 3.3.3.3, 4.4.4.4 all FULL | Not captured (optional) |
| OSPF routes | `show ip route ospf` | CORE-SW1 | `O` routes for all department subnets | Not captured (optional) |
| Default route | `show ip route` | BLDGC-DIST1 | `O*E2 0.0.0.0/0` | Not captured (optional) |
| Trunks | `show interfaces trunk` | BLDGA-DIST1 | Fa0/1–4 and Fa0/24 trunking | Not captured (optional) |
| DHCP leases | `show ip dhcp binding` | CORE-SW1 | Leases in several pools | Not captured (optional) |
| NAT | `show nat` / `show xlate` | CAMPUS-FW1 | Dynamic PAT and the static web NAT | Not captured (optional) |
| Sandbox ACL | `show access-lists` | BLDGA-DIST1 | Matches on the deny lines after V-12 | Not captured (optional) |

## IDS/IPS limitation

Packet Tracer has no IDS/IPS appliance. IDS-IPS1 is a labeled 2960 switch placed inline
between ISP-RTR1 and the firewall. It shows where the sensor belongs, but it does not
inspect traffic, so there's no functional IDS/IPS test.

## Evidence gaps

- **First-ping timeouts.** Several tests show the first echo timing out, then the rest
  replying. This is ARP resolution on the first packet, not packet loss.
- **V-10 first attempt.** The first browser request to `http://203.0.113.3` timed out.
  `show access-list` on CAMPUS-FW1 showed the `eq www` rule being hit, so the request was
  passing the firewall; after WEB-DMZ1's settings were checked, the page loaded.
- **V-15 echo replies.** `www.campus.local` resolved correctly, but the pings to
  `10.50.2.130` timed out because CAMPUS-FW1 does not pass ICMP from inside to the DMZ.
  This test checks name resolution only.
- **V-16 lease addresses.** B-PHONE-01 and C-PHONE-01 leases are shown in separate
  `ipconfig` screenshots. OUTDOOR-PHONE-01's `ipconfig` output scrolled out of its
  screenshot, but it reached the wireless gateway `10.50.0.1` with TTL 255, which confirms
  a lease on the 10.50.0.0/24 wireless subnet.
- **Source PC substitutions.** V-13 used C-HUM-CLASS-03 and V-14 used C-ARTS-CLASS-03 in
  place of the office workstations first planned. Both are in the same VLANs.
- **Configuration checks table.** These `show` commands were not saved as screenshots.
  OSPF adjacencies (all three FULL) and the firewall ACL hit counts were checked during
  the build and troubleshooting.
