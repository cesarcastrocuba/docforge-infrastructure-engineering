# Low-Level Design: Store Connectivity to the Hubs

*Addresses, tunnels, routes and the packet size of every path, after the 5G failover test of May 2027*

2027-06-02
<a id="sec-introduction"></a>

# Introduction

Quillmere Retail Group's stores move from private circuits to fibre or broadband with a 5G backup, and their traffic to the colocation hubs runs in IPsec tunnels over both links [1]. This document records how a store connects: its addresses, its tunnels, its routes to the cloud and the size of the packets each path can carry [2]. The SD-WAN templates that the managed service provider applies are generated from it.

This document follows IEEE Std 1016-2009. It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-purpose"></a>

## Purpose

To let the network team, the provider and the store and edge team build and change store connectivity from one description, and to let reviewers check a template change against the reasons for the design.

<a id="sec-scope"></a>

## Scope

From the store router's segments to the hubs, and the hubs' routes to the primary cloud. The WAN contract, the hub fabric and the address plan are decided elsewhere and used here.

<a id="sec-references"></a>

## References

- *Reference Architecture: Store Site, WAN and Hubs* and *Technology Standards: Addressing and Naming* (enterprise cloud strategy cases).
- RFC 1191 (path MTU discovery) and RFC 4821 (packetization layer path MTU discovery), as background.

<a id="sec-stakeholders"></a>

# Design Stakeholders and Concerns

<a id="tbl-stakeholders"></a>**Table 1.** Stakeholders and concerns

| Stakeholder | Concern |
| :--- | :--- |
| Store and edge team | Edge clusters and store servers reach the registry and the cloud on either link |
| Payment team | Card payments keep working, and keep priority, on either link |
| Network team | Few routes in the hubs and the cloud; one template for every store |
| Managed service provider | Templates it can apply in waves and roll back |
| Security architecture | All store traffic to the hubs encrypted; local breakout only for named services |

<a id="sec-context"></a>

# Context

The hubs sit in colocation sites and exchange routes with the primary cloud using BGP, over interconnects from each hub to both EU regions [3]. Web and SaaS traffic leaves the store locally through the security service edge; everything else goes through the tunnels (enterprise cloud strategy cases). Internal services use certificates from an internal authority with 90-day lifetimes from 2027 [4]. VPN tunnels to the cloud back up the interconnects [5].

<a id="sec-composition"></a>

# Composition

Each store receives one /22 from the sites block of the address plan during its WAN move, split into the seven segments of the site template [6] [7].

<a id="tbl-segments"></a>**Table 2.** The seven segments of a store's /22 [7]

| Segment | Size | Purpose |
| :--- | :--- | :--- |
| Tills | /25 | Point-of-sale tills |
| Payment terminals | /26 | Card terminals, in the payment card scope |
| Store kit | /26 | Edge cluster node and store servers |
| Handhelds | /25 | Stock and label handhelds |
| Staff | /25 | Staff devices |
| Building | /26 | Building and facilities devices, cameras included |
| Management | /27 | Router, switches and access points |

[Figure 1](#fig-site) shows the components of a store's connectivity.

<a id="fig-site"></a>

![Inside the store, the segments of the site template connect to the SD-WAN router. The router holds two IPsec tunnels to the colocation hubs, one over the fibre or broadband link and one over the 5G backup link. Both tunnels clamp the TCP segment size. The hubs summarize store routes and exchange them with the primary cloud over interconnects to both regions.](draft_files/diagram-1.svg)

Figure 1. Component diagram: A store's connectivity to the hubs

<a id="sec-logical_structure"></a>

# Logical Structure

Every store is the same, apart from its /22 and its links. The router carries both tunnels at all times and moves traffic to the 5G tunnel when the fibre tunnel fails its probes; payment traffic keeps its priority class on both [1] [7]. The hubs accept from each store only its own /22 and pass it to the cloud over BGP; towards the stores they summarize the cloud prefixes, so a store router holds a few summary routes instead of every cloud subnet [6] [3].

<a id="sec-interfaces"></a>

# Interfaces

<a id="tbl-interfaces"></a>**Table 3.** Interfaces

| Interface | Peer | Design |
| :--- | :--- | :--- |
| Fibre or broadband | Local carrier | 100 to 500 Mbit/s; tunnel to both hubs |
| 5G backup | Mobile carrier | Carrier tunnel inside the link; tunnel to both hubs |
| Hubs to cloud | Primary cloud | BGP over interconnects from each hub to both regions; VPN tunnels as backup [3] [5] |
| Router management | SD-WAN controller of the provider | Templates from the retailer's repository [8] |

<a id="sec-information"></a>

# Information

The source of truth holds each store's /22, its segments, its links and its router; templates are rendered from it [9]. Packet size settings belong to the template, not to a store: one value for every tunnel.

<a id="sec-interaction"></a>

# Interaction

A sender that sends packets too large for a path learns the path's size from an ICMP "fragmentation needed" message sent back by the router that could not forward them [1]. That is path MTU discovery, and it only works if the message arrives. [Figure 2](#fig-pmtu) shows the path as built in version 1.0 and as fixed.

<a id="fig-pmtu"></a>

![A server behind the hub sends a full-size packet towards a store over the 5G tunnel. The tunnel gateway cannot forward it and sends an ICMP fragmentation-needed message, which the hub firewall drops under a policy from year 0. The server never learns and keeps sending full-size packets, so the transfer stalls. After the fix, tunnels clamp the TCP segment size to 1,340 bytes, so packets fit, and the hub firewall lets ICMP fragmentation-needed messages through for any other case.](draft_files/diagram-2.svg)

Figure 2. Sequence diagram: A full-size packet on the 5G path, before and after the fix

<a id="sec-state_dynamics"></a>

# State Dynamics

A store's connectivity has three states: both links up, fibre down and 5G carrying everything, and both down, when the store trades offline (enterprise cloud strategy cases). The monthly failover test moves a whole country's stores into the second state for an evening [2].

<a id="sec-algorithms"></a>

# Algorithms

<a id="sec-mtu_budget"></a>

## The packet size budget

The segment size must fit the smallest path a store can use, not the usual one [2].

<a id="tbl-budget"></a>**Table 4.** Packet size budget per path [2]

| Item | Fibre path | 5G backup path |
| :--- | :--- | :--- |
| Link MTU | 1,500 bytes | 1,500 bytes, carrier tunnel inside |
| IPsec overhead | About 70 bytes | About 70 bytes |
| Carrier overhead | None | About 30 bytes |
| Path MTU | About 1,430 bytes | About 1,400 bytes |
| TCP segment size, version 1.0 | 1,390 bytes | 1,390 bytes (too large) |
| TCP segment size, version 1.1 | 1,340 bytes | 1,340 bytes |

A TCP segment of 1,390 bytes plus 40 bytes of IP and TCP headers is 1,430 bytes: exactly the fibre path, 30 bytes too many for 5G. Version 1.1 clamps to 1,340, leaving 20 bytes of margin on the 5G path for header options and carriers whose overhead differs [2] [7].

<a id="sec-resources"></a>

# Resources

Each router carries two tunnels to each of two hubs, four in all. The /22 leaves room for about 1,000 addresses; the largest store uses about 300 [7].

<a id="sec-error_handling"></a>

# Error Handling

<a id="tbl-errors"></a>**Table 5.** Error handling

| Failure | Handling |
| :--- | :--- |
| Fibre down | Traffic moves to the 5G tunnel; payments keep priority |
| One hub down | Tunnels to the other hub carry the store |
| A path smaller than the segment size | Path MTU discovery, with ICMP allowed at hubs and stores since version 1.1 |
| Both links down | Tills sell offline; terminals use offline limits (enterprise cloud strategy cases) |

<a id="sec-configuration"></a>

# Configuration

Segment size, tunnel parameters and quality-of-service classes are in the store template in the retailer's repository and are applied through the SD-WAN controller in waves [8]. A store-specific value is an exception with an owner.

<a id="sec-test_approach"></a>

# Test Approach

The monthly failover test switches every store of one country to its 5G link for an evening. Until May 2027 it checked card payments and stock lookups, which use small packets [2].

On 11 May 2027 the test passed those checks, but the night's price file download stalled in 34 stores and label images failed to load on handhelds [2]. Captures at a store router and at the hub during a repeat test showed small packets passing both ways, full-size packets from the hub never arriving, and no ICMP coming back [2]. In a real fibre outage those stores would have opened with yesterday's prices; promotions starting that day would have shown wrong shelf prices [2].

Since version 1.1 the test also transfers a large file over the 5G tunnel in every store [2]. A repeat test in the same country on 25 May passed in every store, and the change reached every store on the new WAN within two weeks, by 1 June; stores still moving receive it with the template [2] [7]. The 34 stores were those whose backup carrier adds its own tunnel; stores of the same country on another carrier passed with no margin to spare, as the fibre path does [7].

<a id="sec-traceability"></a>

# Traceability

<a id="tbl-lld-traceability"></a>**Table 6.** Requirements traceability matrix

| ID | Requirement | Design element | Test |
| :--- | :--- | :--- | :--- |
| SC-01 | Every store keeps card payments, stock lookups, price files and label updates when its fibre fails. | Tunnels over fibre and 5G; segment size that fits the smaller path | Monthly failover test per country, with a large-file transfer since June 2027 |
| SC-02 | Store routes stay small and stable in the hubs and the cloud. | One /22 per store, summarized at the hubs; each store announces only its /22 | Route count check in the hubs' pipeline; BGP session alarms |
| SC-03 | Full-size packets never depend on fragmentation inside a tunnel. | TCP segment size clamped on both tunnels to 1,340 bytes | Large-file transfer over each link in the store lab and in failover tests |
| SC-04 | Senders learn the path size when a path is smaller than expected. | ICMP fragmentation-needed and packet-too-big allowed at the hubs and stores | Pipeline check of the hub firewall policy; probe with full-size packets |
| SC-05 | A change to the store template reaches stores in waves and can be rolled back. | Templates in the retailer's repository applied through the SD-WAN controller | Lab test of each router model; wave of pilot stores first |
| SC-06 | Card payment traffic keeps priority over other store traffic on both links. | Quality-of-service class for payments in the store template | Synthetic payment test from every store every minute |

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 14.3: MTU, Fragmentation and NAT*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch14-tcp-ip-for-infrastructure-engineers.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 14.6: Worked Example — The Packets That Were Too Large*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch14-tcp-ip-for-infrastructure-engineers.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 14.5: Routing Protocols in Practice*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch14-tcp-ip-for-infrastructure-engineers.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 14.4: TLS on the Wire*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch14-tcp-ip-for-infrastructure-engineers.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 17.3: VPNs with IPsec and WireGuard*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch17-dns-proxies-vpns-and-certificates.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 14.1: Addresses, Routes and Packets*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch14-tcp-ip-for-infrastructure-engineers.qmd
7. DocForge infrastructure engineering examples (2026). *Packets too large for the 5G backup, four clusters on an eBPF plugin, and a camera that took the payments at noon: illustrative assumptions (cases/store-and-cluster-networks/assumptions.yaml)*.
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 16.2: Automating Network Devices*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch16-networks-as-code.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 16.3: Network Source of Truth*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch16-networks-as-code.qmd
