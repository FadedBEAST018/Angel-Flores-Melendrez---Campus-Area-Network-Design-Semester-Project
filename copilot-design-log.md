# GitHub Copilot Design Log

This log records how GitHub Copilot was used while designing and configuring the
campus network, and what I accepted, changed, or rejected.

All six interactions used GitHub Copilot Chat. Each one has screenshots of Copilot's
answer in `screenshots/copilot-interaction-screenshots/`.

| # | Topic | Decision | Main reason |
|---:|---|---|---|
| 1 | VLSM subnet sizing | Modified | Sizing was correct; moved department subnets to `10.50.1.0` to reserve `10.50.0.0/24` for campus wireless |
| 2 | VLAN and trunk design | Modified | Kept strict allowed lists; no wireless controller in Packet Tracer, so VLAN 910 is trunked to every building |
| 3 | OSPF configuration | Modified | Corrected trunk advice that would have cut off wireless and management; added the firewall link and core subnets |
| 4 | ASA firewall, NAT, DMZ | Modified | Added `no forward interface Vlan1` for the DMZ and ICMP inspection so campus pings to the Internet work |
| 5 | IT Sandbox ACL | Modified | Same denies and placement; simpler final permit that already covers DHCP |
| 6 | DHCP relay troubleshooting | Modified | Added the Packet Tracer setup-dialog check, client renewal, and pool option checks |

---

## Interaction 1: Sizing subnets with VLSM

### Prompt

> I'm designing a campus network using 10.50.0.0/16. These departments have these
> endpoint counts: Computer Science 35, Engineering 34, Mathematics and Science 18,
> Business 17, Humanities 16, Administration 14, Arts and Communication 14, IT Sandbox 10.
> Each subnet needs room for 50% growth plus a default gateway. Using VLSM, allocated
> largest first with no overlaps, give me the prefix, subnet mask, network address,
> usable range, broadcast address, and gateway for each one. Show the host-bit math.

### Copilot's recommendation

Copilot added 50% growth to each department, rounded up, and added one address for the
gateway (for example, Computer Science: 35 × 1.5 = 52.5, rounded to 53, plus 1 = 54). It
gave Computer Science and Engineering a `/26` (62 usable) and every other department a
`/27` (30 usable), including the IT Sandbox. It started at `10.50.0.0` and packed the
subnets back to back: Computer Science `10.50.0.0/26` up through IT Sandbox
`10.50.1.32/27`, with the first usable address as the gateway.

### Decision

**Modified**

### Technical evaluation

The sizing was right. I checked the math for each department and every prefix matches
what I used. It also didn't fall into the `/28` trap for the IT Sandbox: 10 × 1.5 + 1 = 16,
and a `/28` only has 14 usable addresses, so `/27` is correct. None of its subnets
overlap, and none of the gateways are network or broadcast addresses.

I changed where the subnets start. Copilot put Computer Science at `10.50.0.0`, but the
prompt only covered the eight wired departments. The campus also needs one wireless
subnet shared across all three buildings and the outdoor area. I planned about 150
wireless clients, which with growth needs a `/24`, so I reserved `10.50.0.0/24` for
wireless (VLAN 910) and moved the department subnets up to start at `10.50.1.0`. If I had
used Copilot's table as-is, the wireless `/24` would have been pushed out to `10.50.2.0`
(a `/24` has to start on a `.0` boundary), leaving the end of `10.50.1.x` unused.

I also put the `/27`s in a slightly different order (Business, Administration, and IT
Sandbox right after the two `/26`s, then Mathematics and Science). Since they're all the
same size, the order doesn't waste any space. Copilot also didn't include the servers,
management, DMZ, or transit links because the prompt didn't ask for them. I added those
after the department subnets (`10.50.2.64` and up), as shown in `ip-addressing.md`.

### Evidence

`screenshots/copilot-interaction-screenshots/interaction-01-vlsm.png`

---

## Interaction 2: VLAN and trunk design for a single campus SSID

### Prompt

> Three buildings each have a Layer 3 distribution switch connected to one core switch.
> Department VLANs should stay inside their own building and be routed at the
> distribution switch. But I need one wireless SSID across the whole campus where
> clients keep the same subnet when they move between buildings, and a management VLAN
> that reaches every switch. How should I design the VLANs and the trunks between the
> core and each building? Which VLANs should be allowed on each trunk?

### Copilot's recommendation

Copilot's main recommendation was to make each core-to-building link a routed
point-to-point link instead of a trunk, so nothing but routed traffic crosses it. For the
campus-wide SSID it suggested central or tunneled wireless through a wireless controller,
so roaming clients keep one subnet without stretching that VLAN across the buildings. For
management it suggested a management VRF with a separate management subnet per building.
If trunks have to be used anyway, it said to allow only the management VLAN, add the
wireless VLAN only if the access points bridge wireless traffic locally, never carry
department VLANs on the uplinks, and use a strict allowed list instead of allowing all VLANs.

### Decision

**Modified**

### Technical evaluation

I kept the rules Copilot got right. Department VLANs never cross the uplinks; each one
ends at its own building's distribution switch, which routes it. Each uplink also has a
strict allowed list instead of the default "all VLANs" (see the trunk table in
`design-notes/vlan-plan.md`).

I didn't use the controller-based wireless design. The Packet Tracer `AccessPoint-PT`
units in this lab are standalone access points with no wireless LAN controller, so there
is nothing to tunnel client traffic to. They bridge wireless clients straight onto
whatever VLAN their switch port is in. That's exactly the "locally bridged" case Copilot
mentioned, so VLAN 910 has to be carried to every building for clients to keep the same
`10.50.0.0/24` address when they move. I also didn't build a management VRF or a
management subnet per building. One management VLAN (999) is simpler for a lab with 15
managed devices, and VTY access is still restricted with an access list.

I also didn't use pure routed links. Each uplink is a trunk that carries a `/30` transit
VLAN (801, 802, or 803) for OSPF, plus VLANs 910 and 999. The transit VLAN gives the
same routed core-to-building path Copilot described, while the same cable still carries
the two campus-wide VLANs. The trade-off Copilot pointed out is real: 910 and 999 form one
Layer 2 domain across campus. That's acceptable here because each building has a single
uplink, so there are no switching loops for spanning tree to deal with.

### Evidence

`screenshots/copilot-interaction-screenshots/interaction-02-vlans.png`

---

## Interaction 3: OSPF over transit VLANs

### Prompt

> Write Cisco IOS OSPF configuration for a 3560 core switch (router ID 1.1.1.1) and
> three 3560 distribution switches (2.2.2.2, 3.3.3.3, 4.4.4.4). Each distribution switch
> connects to the core with a trunk carrying a /30 transit VLAN: VLAN 801 is
> 10.50.2.140/30, VLAN 802 is 10.50.2.144/30, VLAN 803 is 10.50.2.148/30. The core should
> advertise a default route toward a firewall at 10.50.2.138. OSPF hellos should only go
> out the transit VLANs. Use area 0.

### Copilot's recommendation

Copilot gave the core `ip routing`, transit SVIs `10.50.2.141`, `.145`, and `.149`, a
static default route to `10.50.2.138`, and `router ospf 1` with router ID `1.1.1.1`,
`passive-interface default`, `no passive-interface` on Vlan801–803, and
`default-information originate`. It turned OSPF on with `ip ospf 1 area 0` under each
interface instead of `network` statements. It gave Distribution 1 in full (`10.50.2.142`,
router ID `2.2.2.2`) and described the other two. It pointed out that the core needs its
own interface in `10.50.2.136/30` to reach the firewall but didn't configure one. It said
to enable OSPF on each department SVI, and to allow only the matching transit VLAN on
each core-to-distribution trunk.

### Decision

**Modified**

### Technical evaluation

Most of the OSPF logic was right and matches my configs. The router IDs and transit
addresses are correct, `passive-interface default` with `no passive-interface` on the
transit SVIs keeps hellos off the user VLANs, and `default-information originate` without
`always` means the core only advertises a default while it actually has its static route
to the firewall. That's the behavior I wanted, so I kept it.

What I changed:

- **The trunk advice was wrong for this design.** Copilot said to allow only the
  transit VLAN on each core-to-distribution trunk. That would cut off VLAN 910 and VLAN 999,
  so wireless clients in Buildings A, B, and C couldn't reach their gateway on the core
  and the management VLAN couldn't reach the building switches. Each uplink allows
  `801/802/803, 910, 999`. Tests V-04 to V-06, V-08, and V-16 depend on that.
- **The firewall link was missing.** I configured CORE-SW1 Fa0/24 as a routed port
  (`no switchport`, `10.50.2.137/30`) so the static default route has a next hop it can
  actually reach.
- **The core's own subnets weren't advertised.** Copilot only put the transit SVIs into
  OSPF on the core. I also advertise the server (`10.50.2.64/27`), wireless
  (`10.50.0.0/24`), and management (`10.50.2.96/27`) subnets so the buildings learn them
  as OSPF routes instead of relying on the default route.
- **I used `network` statements instead of `ip ospf 1 area 0` on each interface.** Both
  work. I picked `network` statements so the whole OSPF setup sits in one block under
  `router ospf 1`, and I checked each wildcard: `0.0.0.3` for the `/30`s, `0.0.0.31` for
  the `/27`s, `0.0.0.63` for the `/26`s, and `0.0.0.255` for the wireless `/24`.

### Evidence

`screenshots/copilot-interaction-screenshots/interaction-03-ospf-a.png` and `interaction-03-ospf-b.png`

---

## Interaction 4: ASA 5505 firewall, NAT, and DMZ

### Prompt

> Write a Cisco ASA 5505 configuration (ASA 8.4 syntax) with three zones: inside
> 10.50.2.138/30 (next hop to the campus 10.50.2.137), outside 203.0.113.2/29 (ISP at
> 203.0.113.1), and dmz 10.50.2.129/29. All campus networks in 10.50.0.0/22 should use
> PAT out the outside interface. A web server at 10.50.2.130 in the DMZ needs static NAT
> to 203.0.113.3, and Internet users should only be able to reach it on HTTP. Nothing
> from the Internet should reach inside, and the DMZ should not be able to start
> connections to inside.

### Copilot's recommendation

Copilot gave a full ASA 8.4 configuration: Ethernet0/0 in VLAN 2 (outside), Ethernet0/1 in
VLAN 1 (inside), Ethernet0/2 in VLAN 3 (dmz), with security levels 100, 0, and 50 and the
addresses from the prompt. It added a default route to the ISP and `route inside
10.50.0.0 255.255.252.0 10.50.2.137`. It used object NAT for PAT
(`nat (inside,outside) dynamic interface` on `10.50.0.0/22`) and for the web server
(`nat (dmz,outside) static 203.0.113.3`). The outside ACL permits only TCP 80 to the
server's real address `10.50.2.130`, applied inbound on outside. It said security levels
alone stop the DMZ from starting connections to inside, and it warned that some ASA 5505
licenses restrict the third VLAN interface.

### Decision

**Modified**

### Technical evaluation

The core of this was correct, and most of it is in my CAMPUS-FW1 config almost line for
line: the interface and VLAN layout, the security levels, PAT on the `/22`, the static
NAT for the web server, and the ASA 8.3+ rule that the outside ACL uses the server's real
address (`10.50.2.130`), not the public one. Test V-10 shows that working.

What I changed:

- **The license warning needed an actual command.** Copilot mentioned the ASA 5505
  base license limits the third VLAN but didn't say what to do. In Packet Tracer the DMZ
  interface wouldn't come up until I added `no forward interface Vlan1` under
  `interface Vlan3`. That command also enforces the requirement that the DMZ can't start
  connections to inside, so it does more than security levels alone.
- **Pings from campus to the Internet failed with this config.** Copilot said
  inside-initiated traffic is allowed back automatically. That's true for TCP and UDP,
  which the ASA tracks, but ICMP replies were dropped by the outside ACL. I found this
  during testing when V-09 failed. I fixed it by adding `inspect icmp` to the global
  policy and permitting `echo-reply` and `unreachable` in `OUTSIDE_IN`. Those two only let
  replies back in; the Internet still can't start a ping into campus (V-11).
- **I widened the inside route to `/16`.** Copilot's `/22` covers every subnet I'm using
  now, but `10.50.0.0/16` means new subnets added later don't need a firewall change. PAT
  stays on the `/22` because that's all the campus actually uses.

### Evidence

`screenshots/copilot-interaction-screenshots/interaction-04-asa-a.png` and `interaction-04-asa-b.png`

---

## Interaction 5: Isolating the IT Sandbox

### Prompt

> The IT Sandbox is VLAN 140 (10.50.1.192/27) on a 3560 whose SVI is 10.50.1.193.
> Write an ACL so Sandbox computers can't reach the Administration subnet
> (10.50.1.160/27) or the management network (10.50.2.96/27), but can still reach
> servers, the Internet, and DHCP. Tell me which interface and direction to apply it on.

### Copilot's recommendation

Copilot wrote a named extended ACL, `IT-SANDBOX-IN`, applied inbound on `interface
Vlan140`. It starts with `permit udp any eq bootpc any eq bootps` so DHCP requests get
through, then denies `10.50.1.192/27` to `10.50.1.160/27` and to `10.50.2.96/27`, and ends
with `permit ip 10.50.1.192 0.0.0.31 any` for everything else. It explained that inbound
on the Sandbox SVI filters traffic the Sandbox starts. It also noticed that these
addresses don't match the VLSM table it gave me in Interaction 1 and told me to confirm
they were intentional.

### Decision

**Modified**

### Technical evaluation

The important parts match what I built and tested. The two deny lines are the same as
mine, the wildcards are right (`0.0.0.31` for each `/27`), and inbound on Vlan140 is the
right place for it: the ACL sits on the Sandbox's own gateway, so blocked packets are
dropped before they're routed anywhere. Test V-12 shows the result. The ping to
Administration comes back "Destination host unreachable" from `10.50.1.193`, and the
same PC can still reach DNS-SRV1.

The difference is the last line. Copilot ended with `permit ip 10.50.1.192 0.0.0.31 any`,
which only allows Sandbox source addresses. Because of that it needed the separate
DHCP line, since a DHCP Discover comes from `0.0.0.0` and would otherwise be dropped. My
`SANDBOX-FILTER` ends with `permit ip any any`, which already lets DHCP through, so I
didn't need that extra line. Copilot's version is a little stricter because it also drops
traffic with spoofed source addresses. That's a reasonable improvement, but the
requirement was only to block Administration and management, and the simpler version
passed testing.

Copilot's note about the addresses not matching its earlier table was a good catch. They
don't match because I moved the department subnets up to `10.50.1.0` to make room for
wireless (see Interaction 1), and the addresses in this prompt are the ones in my final
plan.

### Evidence

`screenshots/copilot-interaction-screenshots/interaction-05-sandbox-acl.png`

---

## Interaction 6: DHCP relay troubleshooting

### Prompt

> PCs in VLAN 110 on a distribution switch get 169.254.x.x addresses. The DHCP server
> is on the core switch, reached over a /30 transit VLAN with OSPF. The SVI has
> `ip helper-address 10.50.2.141`. Give me a step-by-step troubleshooting procedure with
> the IOS show commands to use at each step.

### Copilot's recommendation

Copilot laid out five steps that follow the DHCP request from the PC to the server and
back:

1. Check the PC's access port and VLAN (`show interfaces status`, `show vlan brief`,
   `show spanning-tree vlan 110`).
2. Check that the Vlan110 SVI is up/up with the right address and has the helper
   (`show ip interface brief`, `show running-config interface Vlan110`).
3. Check reachability to the core and the return route (`show ip route 10.50.2.141`,
   `ping`, `show ip ospf neighbor`), and confirm the core has a route back to VLAN 110,
   because the relay puts the SVI's address in the request (`giaddr`).
4. Check the pool on the core (`show ip dhcp pool`, `show ip dhcp binding`,
   `show ip dhcp conflict`, server statistics).
5. Check for ACLs or DHCP snooping dropping the traffic.

It finished with a short guide: no requests reaching the server means a client-side or
relay problem, requests with no offers means a pool problem, and offers that never land
means a return-route or filtering problem.

### Decision

**Modified**

### Technical evaluation

This is a good procedure and I kept its order in `design-notes/dhcp-troubleshooting.md`.
The `giaddr` point in step 3 matters in this design: the core only knows which pool to use
because the relay stamps the request with the SVI's address, so the core needs an OSPF
route back to that subnet. Step 2 would have caught one real problem from my build, where
BLDGA-DIST1's Vlan110 had the wrong address (`10.50.2.100` instead of `10.50.1.1`).

What it missed was the actual cause of most of my DHCP failures. In Packet Tracer a new
3560 starts at the initial configuration dialog, and anything pasted before answering
`no` gets thrown away. The core and all three distribution switches looked configured
but weren't, so DHCP failed everywhere. Copilot's steps would eventually show missing
SVIs, but the first thing I check now is whether the config is actually there:
`show ip interface brief | include Vlan` should list every SVI in the design. I added
that as a first step.

I added two other things from testing:

- **Renewing the client.** After fixing the network, PCs that had already failed kept
  their `169.254.x.x` addresses. Switching them from DHCP to Static and back to DHCP
  forced a new request. Without that, it looks like the fix didn't work.
- **Pool settings beyond the range.** Copilot checks that the pool's network matches the
  VLAN. I also check that `default-router` matches the SVI address for that VLAN and that
  `dns-server` is `10.50.2.70`, because a PC can get an address and still not work if
  those are wrong.

Some of Copilot's commands, such as `| section` and DHCP snooping, may not be available
in Packet Tracer's IOS. `show running-config`, `show ip dhcp binding`, and
`show ip dhcp pool` were enough for this lab.

### Evidence

`screenshots/copilot-interaction-screenshots/interaction-06-dhcp-a.png` and `interaction-06-dhcp-b.png`
