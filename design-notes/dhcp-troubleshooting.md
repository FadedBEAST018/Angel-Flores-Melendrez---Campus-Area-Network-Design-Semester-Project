# DHCP Design and Troubleshooting

## How DHCP works on this campus

CORE-SW1 is the only DHCP server. It has one pool per department VLAN plus the wireless
pool (see [`ip-addressing.md`](../ip-addressing.md) for the pools and exclusions).

- **Wireless clients** are on VLAN 910, and CORE-SW1 is their gateway. Their requests
  reach the core directly.
- **Wired clients** are on department VLANs whose gateway is a distribution switch.
  A DHCP request is a broadcast and won't cross a router, so each department SVI has
  `ip helper-address` pointing at the core's transit address:

| Distribution switch | Helper address |
|---|---|
| BLDGA-DIST1 | `10.50.2.141` |
| BLDGB-DIST1 | `10.50.2.145` |
| BLDGC-DIST1 | `10.50.2.149` |

The distribution switch puts its own SVI address in the request (the "giaddr"). That's
how the core knows which pool to use. The reply goes back to that address over OSPF, so
**DHCP for wired clients depends on OSPF being up.**

## What a working lease looks like

On a PC, go to **Desktop → IP Configuration → DHCP**. A Computer Science PC should show:

- IP address: something from `10.50.1.11` to `10.50.1.62`
- Subnet mask: `255.255.255.192`
- Default gateway: `10.50.1.1`
- DNS server: `10.50.2.70`

## Troubleshooting steps

Work from the PC toward the core and stop at the first thing that's wrong.

1. **Does the PC get `169.254.x.x` or "DHCP request failed"?** The request isn't
   getting answered. Keep going.
2. **Is the PC's port in the right VLAN?** On the floor switch, run `show vlan brief`
   and check the port is listed under the department VLAN.
3. **Is the uplink trunking?** Run `show interfaces trunk` on the floor switch. Gi0/1
   should be trunking with the VLAN active.
4. **Can a static address reach the gateway?** Set the PC to a static address in its
   subnet, with the correct mask and gateway, and ping the gateway. If that fails, the
   problem is Layer 2 (VLANs or trunks), not DHCP.
5. **Is the gateway SVI up and relaying?** On the distribution switch, run
   `show ip interface brief` (the Vlan interface should be up/up) and
   `show running-config interface vlan 110` (it should have `ip helper-address`).
6. **Is OSPF up?** Run `show ip ospf neighbor` on the distribution switch. 1.1.1.1
   should be FULL. Without it, the core can't send the reply back.
7. **Does the core have the pool?** Run `show running-config | section dhcp` on CORE-SW1.
8. **Did the core hand out a lease?** Run `show ip dhcp binding` on CORE-SW1.

## Known issue: 3560 setup dialog

A brand-new 3560 in Packet Tracer starts at "Would you like to enter the initial
configuration dialog? [yes/no]". Anything typed before answering `no` gets swallowed,
so the switch can look configured when it isn't. During this build CORE-SW1 and
all three distribution switches, the firewall, and the ISP router had to be configured
again for this reason. If DHCP fails everywhere, check the core's running config first.
A quick way to spot it: `show ip interface brief | include Vlan` lists far fewer Vlan
interfaces than the design has.

## Static devices

Servers, switches, firewall interfaces, KMS-ADMIN1, and UPS1 all use static addresses
outside the DHCP pools, so they can never be handed out by mistake.
