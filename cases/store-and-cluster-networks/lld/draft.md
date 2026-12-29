---
title: "Low-Level Design: Store Connectivity to the Hubs"
subtitle: "Addresses, tunnels, routes and the packet size of every path, after the 5G failover test of May 2027"
doc_type: lld
system: "Store network"
component: "Connectivity from the store router to the colocation hubs"
version: "1.1.0"
status: "approved"
owner: "Network team lead"
requirements: "data/requirements.csv"
language: en
date: "2027-06-02"
diagram_style: outline
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Network team lead"
  reviewers:
    - "Store and edge team lead"
    - "Payment team lead"
    - "Security architecture"
    - "Managed service provider's network lead"
  approvers:
    - "Head of infrastructure"
  history:
    - version: "1.0.0"
      date: "2026-09-25"
      author: "Network team lead"
      changes: "First approved version, before the first stores moved: /22 per store, tunnels over both links, segment size 1,390 bytes"
    - version: "1.1.0"
      date: "2027-06-02"
      author: "Network team lead"
      changes: "After the failover test of 11 May 2027: segment size 1,340 bytes on every tunnel; ICMP needed for path MTU discovery allowed at the hubs; large-file check in failover tests"
---

# Introduction {#sec-introduction}

Quillmere Retail Group's stores move from private circuits to fibre or broadband with a 5G backup, and their traffic to the colocation hubs runs in IPsec tunnels over both links [@net-handbook-14-3]. This document records how a store connects: its addresses, its tunnels, its routes to the cloud and the size of the packets each path can carry [@net-handbook-14-6]. The SD-WAN templates that the managed service provider applies are generated from it.

<!-- standards -->

## Purpose {#sec-purpose}

To let the network team, the provider and the store and edge team build and change store connectivity from one description, and to let reviewers check a template change against the reasons for the design.

## Scope {#sec-scope}

From the store router's segments to the hubs, and the hubs' routes to the primary cloud. The WAN contract, the hub fabric and the address plan are decided elsewhere and used here.

## References {#sec-references}

- *Reference Architecture: Store Site, WAN and Hubs* and *Technology Standards: Addressing and Naming* (enterprise cloud strategy cases).
- RFC 1191 (path MTU discovery) and RFC 4821 (packetization layer path MTU discovery), as background.

# Design Stakeholders and Concerns {#sec-stakeholders}

| Stakeholder | Concern |
| :--- | :--- |
| Store and edge team | Edge clusters and store servers reach the registry and the cloud on either link |
| Payment team | Card payments keep working, and keep priority, on either link |
| Network team | Few routes in the hubs and the cloud; one template for every store |
| Managed service provider | Templates it can apply in waves and roll back |
| Security architecture | All store traffic to the hubs encrypted; local breakout only for named services |

: Stakeholders and concerns {#tbl-stakeholders}

# Context {#sec-context}

The hubs sit in colocation sites and exchange routes with the primary cloud using BGP, over interconnects from each hub to both EU regions [@net-handbook-14-5]. Web and SaaS traffic leaves the store locally through the security service edge; everything else goes through the tunnels (enterprise cloud strategy cases). Internal services use certificates from an internal authority with 90-day lifetimes from 2027 [@net-handbook-14-4]. VPN tunnels to the cloud back up the interconnects [@net-handbook-17-3].

# Composition {#sec-composition}

Each store receives one /22 from the sites block of the address plan during its WAN move, split into the seven segments of the site template [@net-handbook-14-1] [@net-assumptions].

| Segment | Size | Purpose |
| :--- | :--- | :--- |
| Tills | /25 | Point-of-sale tills |
| Payment terminals | /26 | Card terminals, in the payment card scope |
| Store kit | /26 | Edge cluster node and store servers |
| Handhelds | /25 | Stock and label handhelds |
| Staff | /25 | Staff devices |
| Building | /26 | Building and facilities devices, cameras included |
| Management | /27 | Router, switches and access points |

: The seven segments of a store's /22 [@net-assumptions] {#tbl-segments}

@fig-site shows the components of a store's connectivity.

```diagram
type: c4-component
id: fig-site
title: "A store's connectivity to the hubs"
alt: "Inside the store, the segments of the site template connect to the SD-WAN router. The router holds two IPsec tunnels to the colocation hubs, one over the fibre or broadband link and one over the 5G backup link. Both tunnels clamp the TCP segment size. The hubs summarize store routes and exchange them with the primary cloud over interconnects to both regions."
relation_labels: technology
elements:
  - {id: seg, kind: component, label: "Site segments", technology: "Seven, in one /22", description: "Tills, terminals, kit", at: [0, 0]}
  - {id: router, kind: component, label: "SD-WAN router", technology: "Template from repository", description: "Two tunnels", at: [0, 1]}
  - {id: fibre, kind: component, label: "Fibre tunnel", technology: "IPsec", description: "Path about 1,430 bytes", at: [0, 2]}
  - {id: g5, kind: component, label: "5G tunnel", technology: "IPsec", description: "Path about 1,400 bytes", at: [1, 2]}
  - {id: hub, kind: system, external: true, label: "Colocation hubs", description: "Summarize store /22s", at: [0, 3]}
  - {id: cloud, kind: system, external: true, label: "Primary cloud", description: "BGP over interconnects", at: [1, 3]}
boundaries:
  - {id: store, label: "Store", contains: [seg, router, fibre, g5]}
relations:
  - {from: seg, to: router, label: "Site traffic", technology: "Segments"}
  - {from: router, to: fibre, label: "Primary", technology: "MSS 1,340"}
  - {from: router, to: g5, label: "Backup", technology: "MSS 1,340"}
  - {from: fibre, to: hub, label: "Tunnel", technology: "IPsec"}
  - {from: g5, to: hub, label: "Tunnel", technology: "IPsec"}
  - {from: hub, to: cloud, label: "Routes", technology: "BGP"}
```

# Logical Structure {#sec-logical_structure}

Every store is the same, apart from its /22 and its links. The router carries both tunnels at all times and moves traffic to the 5G tunnel when the fibre tunnel fails its probes; payment traffic keeps its priority class on both [@net-handbook-14-3] [@net-assumptions]. The hubs accept from each store only its own /22 and pass it to the cloud over BGP; towards the stores they summarize the cloud prefixes, so a store router holds a few summary routes instead of every cloud subnet [@net-handbook-14-1] [@net-handbook-14-5].

# Interfaces {#sec-interfaces}

| Interface | Peer | Design |
| :--- | :--- | :--- |
| Fibre or broadband | Local carrier | 100 to 500 Mbit/s; tunnel to both hubs |
| 5G backup | Mobile carrier | Carrier tunnel inside the link; tunnel to both hubs |
| Hubs to cloud | Primary cloud | BGP over interconnects from each hub to both regions; VPN tunnels as backup [@net-handbook-14-5] [@net-handbook-17-3] |
| Router management | SD-WAN controller of the provider | Templates from the retailer's repository [@net-handbook-16-2] |

: Interfaces {#tbl-interfaces}

# Information {#sec-information}

The source of truth holds each store's /22, its segments, its links and its router; templates are rendered from it [@net-handbook-16-3]. Packet size settings belong to the template, not to a store: one value for every tunnel.

# Interaction {#sec-interaction}

A sender that sends packets too large for a path learns the path's size from an ICMP "fragmentation needed" message sent back by the router that could not forward them [@net-handbook-14-3]. That is path MTU discovery, and it only works if the message arrives. @fig-pmtu shows the path as built in version 1.0 and as fixed.

```diagram
type: sequence
id: fig-pmtu
title: "A full-size packet on the 5G path, before and after the fix"
alt: "A server behind the hub sends a full-size packet towards a store over the 5G tunnel. The tunnel gateway cannot forward it and sends an ICMP fragmentation-needed message, which the hub firewall drops under a policy from year 0. The server never learns and keeps sending full-size packets, so the transfer stalls. After the fix, tunnels clamp the TCP segment size to 1,340 bytes, so packets fit, and the hub firewall lets ICMP fragmentation-needed messages through for any other case."
participants:
  - id: srv
    kind: container
    label: Server behind the hub
  - id: fw
    kind: container
    label: Hub firewall
  - id: gw
    kind: container
    label: Tunnel on 5G
  - id: store
    kind: container
    label: Store device
messages:
  - from: srv
    to: gw
    label: Full-size packet, MSS 1,390
  - from: gw
    to: fw
    label: ICMP fragmentation needed
  - from: fw
    to: srv
    label: Dropped (version 1.0)
    kind: reply
  - from: srv
    to: store
    label: Since 1.1, MSS 1,340 fits
```

# State Dynamics {#sec-state_dynamics}

A store's connectivity has three states: both links up, fibre down and 5G carrying everything, and both down, when the store trades offline (enterprise cloud strategy cases). The monthly failover test moves a whole country's stores into the second state for an evening [@net-handbook-14-6].

# Algorithms {#sec-algorithms}

## The packet size budget {#sec-mtu_budget}

The segment size must fit the smallest path a store can use, not the usual one [@net-handbook-14-6].

| Item | Fibre path | 5G backup path |
| :--- | :--- | :--- |
| Link MTU | 1,500 bytes | 1,500 bytes, carrier tunnel inside |
| IPsec overhead | About 70 bytes | About 70 bytes |
| Carrier overhead | None | About 30 bytes |
| Path MTU | About 1,430 bytes | About 1,400 bytes |
| TCP segment size, version 1.0 | 1,390 bytes | 1,390 bytes (too large) |
| TCP segment size, version 1.1 | 1,340 bytes | 1,340 bytes |

: Packet size budget per path [@net-handbook-14-6] {#tbl-budget}

A TCP segment of 1,390 bytes plus 40 bytes of IP and TCP headers is 1,430 bytes: exactly the fibre path, 30 bytes too many for 5G. Version 1.1 clamps to 1,340, leaving 20 bytes of margin on the 5G path for header options and carriers whose overhead differs [@net-handbook-14-6] [@net-assumptions].

# Resources {#sec-resources}

Each router carries two tunnels to each of two hubs, four in all. The /22 leaves room for about 1,000 addresses; the largest store uses about 300 [@net-assumptions].

# Error Handling {#sec-error_handling}

| Failure | Handling |
| :--- | :--- |
| Fibre down | Traffic moves to the 5G tunnel; payments keep priority |
| One hub down | Tunnels to the other hub carry the store |
| A path smaller than the segment size | Path MTU discovery, with ICMP allowed at hubs and stores since version 1.1 |
| Both links down | Tills sell offline; terminals use offline limits (enterprise cloud strategy cases) |

: Error handling {#tbl-errors}

# Configuration {#sec-configuration}

Segment size, tunnel parameters and quality-of-service classes are in the store template in the retailer's repository and are applied through the SD-WAN controller in waves [@net-handbook-16-2]. A store-specific value is an exception with an owner.

# Test Approach {#sec-test_approach}

The monthly failover test switches every store of one country to its 5G link for an evening. Until May 2027 it checked card payments and stock lookups, which use small packets [@net-handbook-14-6].

On 11 May 2027 the test passed those checks, but the night's price file download stalled in 34 stores and label images failed to load on handhelds [@net-handbook-14-6]. Captures at a store router and at the hub during a repeat test showed small packets passing both ways, full-size packets from the hub never arriving, and no ICMP coming back [@net-handbook-14-6]. In a real fibre outage those stores would have opened with yesterday's prices; promotions starting that day would have shown wrong shelf prices [@net-handbook-14-6].

Since version 1.1 the test also transfers a large file over the 5G tunnel in every store [@net-handbook-14-6]. A repeat test in the same country on 25 May passed in every store, and the change reached every store on the new WAN within two weeks, by 1 June; stores still moving receive it with the template [@net-handbook-14-6] [@net-assumptions]. The 34 stores were those whose backup carrier adds its own tunnel; stores of the same country on another carrier passed with no margin to spare, as the fibre path does [@net-assumptions].

# Traceability {#sec-traceability}

<!-- lld-traceability -->
