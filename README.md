# Northbridge: Two-Site Company Network (Cisco Packet Tracer)

A small company network with a head office (HQ) and a branch office, built and configured from scratch in Cisco Packet Tracer. It covers the switching, security and routing a junior network or support technician works with every day, and lines up with the CCNA 200-301 exam topics.

**Status:** in progress. Phase A (HQ switching) is done. Phase B (connecting HQ, the branch and the internet) is underway: routing is done, and DHCP, NAT, ACLs and device management are next.

## Network diagram

![Northbridge topology](screenshots/topology.png)

```
              ISP (internet, 203.0.113.1)
                 |
 HQ-Core --- HQ-R1 ------------- BR-R1 --- BR-SW1 --- branch PCs
   |  \      (HQ edge router)    (branch router)
 HQ-SW1 HQ-SW2
   |      |
 HQ PCs  HQ PCs
```

## Devices

| Device | Model | Role |
| --- | --- | --- |
| HQ-Core | Catalyst 3650-24PS | Multilayer core switch: inter-VLAN routing, STP root |
| HQ-SW1, HQ-SW2 | Catalyst 2960-24TT | HQ access switches |
| HQ-R1 | ISR 4331 | HQ edge router, links to the ISP and the branch |
| BR-R1 | ISR 4331 | Branch router (router-on-a-stick) |
| BR-SW1 | Catalyst 2960 | Branch access switch |
| ISP | ISR 4331 | Simulated internet provider |

## Addressing plan

| Network | VLAN | Subnet | Gateway |
| --- | --- | --- | --- |
| HQ Staff | 10 | 10.1.10.0/24 | 10.1.10.1 (HQ-Core) |
| HQ Guest | 20 | 10.1.20.0/24 | 10.1.20.1 (HQ-Core) |
| HQ Voice | 30 | 10.1.30.0/24 | 10.1.30.1 (HQ-Core) |
| HQ Management | 99 | 10.1.99.0/28 | 10.1.99.1 (HQ-Core) |
| Native (unused) | 999 | none | none |
| Branch Staff | 10 | 10.2.10.0/24 | 10.2.10.1 (BR-R1) |
| Branch Guest | 20 | 10.2.20.0/24 | 10.2.20.1 (BR-R1) |
| HQ-Core to HQ-R1 | | 10.0.0.0/30 | |
| HQ-R1 to BR-R1 | | 10.0.0.4/30 | |
| HQ-R1 to ISP | | 203.0.113.0/30 | |

The second octet shows the site (10.1 = HQ, 10.2 = branch) and the third matches the VLAN number, so any address tells you where it lives.

## What I configured

### Phase A: HQ switching (done)
- VLANs for Staff, Guest, Voice and Management, with unused ports parked in a shutdown VLAN
- 802.1Q trunks with a non-default native VLAN (999) and only the needed VLANs allowed
- LACP EtherChannel uplinks from each access switch to the core, for redundancy and more bandwidth
- Rapid PVST+ with HQ-Core as the root bridge, plus PortFast and BPDU Guard on user ports
- Port security with sticky MAC addresses on access ports
- DHCP snooping to block rogue DHCP servers
- Inter-VLAN routing with SVIs on the Catalyst 3650

### Phase B: connecting the sites (in progress)
- [x] Point-to-point /30 links between HQ-Core, HQ-R1, BR-R1 and the ISP (with an SFP module added for the router-to-router link)
- [x] Router-on-a-stick at the branch (802.1Q subinterfaces on BR-R1)
- [x] Static routes first, then single-area OSPF with a default route shared from HQ-R1
- [ ] DHCP and Dynamic ARP Inspection
- [ ] NAT/PAT to the internet
- [ ] ACLs so guests can browse but can't reach staff networks
- [ ] SSH, NTP and Syslog for secure management
- [ ] IPv6
- [ ] Wireless (controller and access point)

## How I tested it
- `show vlan brief`, `show interfaces trunk` and `show etherchannel summary` to confirm VLANs, trunks and EtherChannel
- `show spanning-tree` to confirm HQ-Core is root
- `show ip interface brief` on every router before routing (all links up/up)
- `show ip ospf neighbor` shows both neighbours FULL; `show ip route` on BR-R1 shows every HQ network and the `O*E2` default route
- Ping from an HQ staff PC to a branch staff PC: 4/4 replies over OSPF

## Problems I solved
- **EtherChannel wouldn't come up:** a channel-group number didn't match and a member port was disabled. Found it with `show etherchannel summary`, `show interfaces status` and CDP, then fixed the group and re-enabled the port.
- **Router-to-router cable refused:** port G0/0/2 on the ISR 4331 is an SFP slot. I powered the routers down, installed a GLC-TE copper SFP module, and updated the addressing table before cabling.
- **Every router link was down:** router ports start shut down, and unsaved config was lost when I powered off to add the SFPs. Re-applied the config with `no shutdown` and saved with `write memory`.

## What I learned
- The addressing table is the plan: match the cables to the table, never the IPs to the cables.
- Verify each layer (cables, IPs, neighbours, routes) before building the next one.
- Routers choose routes by longest prefix match first, then administrative distance, then metric.

## Files
- `Northbridge-P1.pkt`: the Packet Tracer file (open it with Cisco Packet Tracer 8.x)
- `configs/`: running configs for each device
- `screenshots/`: topology and verification output
