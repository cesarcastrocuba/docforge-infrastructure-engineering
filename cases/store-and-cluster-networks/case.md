---
title: Packets too large for the 5G backup, four clusters on an eBPF plugin, and a camera that took the payments at noon
summary: The network team designs store connectivity to the byte and finds in a failover test that the 5G backup path is 30 bytes smaller than the tunnels assume; the platform team moves four shared clusters to an eBPF network plugin node pool by node pool; and a store loses card payments every noon to a camera upload, because payments were classified by port.
source:
  title: Infrastructure Engineering Handbook
  url: https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch14-tcp-ip-for-infrastructure-engineers.qmd
  section: "14.1, 14.3, 14.5, 14.6, 15.2, 15.3, 15.6, 18.1, 18.2, 18.3, 18.6"
---
# Packets too large for the 5G backup, four clusters on an eBPF plugin, and a camera that took the payments at noon

This is the brief the network team and the Kubernetes platform team work from. Facts marked *(handbook
14.6)* or similar come from the section of the *Infrastructure Engineering Handbook* named in brackets;
figures marked *(assumed)* are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group's 220 stores move from private circuits to fibre or broadband with a 5G backup,
with traffic to two colocation hubs in IPsec tunnels over both links (enterprise cloud strategy cases;
*handbook 14.3*). Each store gets one /22, and the hubs exchange routes with the primary cloud using BGP
over interconnects from each hub to both EU regions *(handbook 14.1, 14.5)*. In the cloud, four shared Kubernetes clusters use the
provider's default network plugin with kube-proxy in iptables mode *(handbook 15.6)*.

## 2. Business context and drivers

- **Stores that trade through any outage.** Card payments, price files and label updates must survive
  the loss of a store's fibre (enterprise cloud strategy cases).
- **A cluster that is slow to learn.** By January 2027 the primary production cluster has about 1,900
  services, and endpoint changes take up to 40 seconds to reach every node *(handbook 15.6)*.
- **Network policies to come.** The order platform's move to default deny and mutual TLS needs flow
  data that the default plugin cannot give *(handbook 15.6)*.
- **New devices in stores.** Facilities and suppliers install devices that share the store's links
  *(handbook 18.6)*.

## 3. Current state

| Area | Late 2026 |
| --- | --- |
| Store links | Fibre or broadband with 5G backup; IPsec tunnels to the hubs over both *(handbook 14.3)* |
| Store addresses | One /22 per store, summarized at the hubs *(handbook 14.1)* |
| Cloud routes | BGP over interconnects from each hub to both regions; each store announces only its /22 *(handbook 14.5)* |
| Cluster networking | Default plugin, kube-proxy in iptables mode; non-routed /16 pod range per cluster *(handbook 15.4, 15.6)* |
| Host firewall | Rules in nftables syntax loaded from the image pipeline from 2027 *(handbook 15.2)* |
| Store monitoring | Router metrics; synthetic tests and flow export planned for 2027 *(handbook 18.1, 18.2)* |

## 4. The problem

*How are store connections built so that every path, including the backup, carries full-size traffic;
how do four shared clusters change their network plugin without an outage; and how does the network
team find a fault that happens fifteen minutes a day in one store?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Backup links that carry everything | Large-file transfer in the monthly failover test | Passes in every store *(handbook 14.6)* |
| Fast service updates | Time for endpoint changes to reach all nodes | Under 2 seconds *(handbook 15.6)* |
| Flow visibility | Pods with flow records and verdicts | All *(handbook 15.6)* |
| Payments protected | Payment loss in a store | Below 2 %, alerted *(handbook 18.6)* |

## 6. Scope

**In scope:** store connectivity from the store router to the hubs; the shared clusters' network plugin;
store network troubleshooting.

**Out of scope:** the WAN contract, the hub design and the address plan (the enterprise cloud strategy
cases); the order platform's network in the cloud, its mesh and its network policies (the cloud and
network architecture cases).

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Network team lead | Store paths that work on every link | Owns the store connectivity design (A) |
| Kubernetes platform team lead | A plugin that scales and shows flows | Owns the plugin migration (A) |
| Store and edge team lead | Store devices and clusters | Consulted (C) |
| Payment team lead | Card payments in every store | Consulted; owns terminals with the vendor (C) |
| Facilities lead | Devices installed in stores | Informed; requests network reviews (I) |
| Managed service provider | Store routers and the SD-WAN controller | Applies templates (R) |

## 8. Requirements

1. A low-level design of store connectivity, with the packet size budget of each path.
2. A plan to move four shared clusters to an eBPF network plugin.
3. Learn from a store that loses its payments at noon.

## 9. Constraints

- The SD-WAN controller of the managed service provider manages the store routers; from 2027 the
  retailer drives its interface from its own repository *(handbook 16.2)*.
- One kernel line across all regional clusters from 2027 *(handbook 15.3)*.
- The order platform's mesh stages use the new plugin's flow logs from 1 March 2027 (cloud and network
  architecture cases).

## 10. Assumptions and open questions

The calendar, the store counts in the failover test, the node pool schedule and the store's link speed
are illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the engineers

1. A **low-level design** of store connectivity.
2. A **migration plan** for the eBPF plugin.
3. A **postmortem** of the noon payment failures.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Low-level design | Requirement 1 |
| Migration plan | Requirement 2 |
| Postmortem | Requirement 3 |

## Trade-offs accepted

- One segment size for both links, the smaller one, at a small cost in throughput on fibre *(handbook
  14.6)*.
- The host firewall kept in nftables while pod traffic moves to eBPF *(handbook 15.6)*.
- A third-party monitoring agent removed from the clusters and replaced by the plugin's flow records
  *(handbook 15.6)*.

## What happened

- **A monitoring agent's own rules.** In February 2027, in non-production, a monitoring agent's iptables
  rules intercepted pod traffic under the new plugin; two services lost connections for 20 minutes
  *(handbook 15.6; date assumed)*.
- **Packets too large.** On 11 May 2027 the monthly failover test stalled the night's price file in 34
  stores of one country; the 5G path was smaller than the tunnel's segment size, and the hub dropped the
  ICMP messages that would have said so *(handbook 14.6)*.
- **Payments at noon.** In May 2028 one large store lost card payments for about 15 minutes most
  weekdays at noon, while a new camera system uploaded at about 180 Mbit/s *(handbook 18.6)*.
- **The outcome.** All four shared clusters ran the new plugin by the end of June 2027, with endpoint
  changes under 2 seconds; the segment fix reached every store on the new WAN in two weeks and is in the template every store receives; payments are now
  classified by application and destination in every store *(handbook 14.6, 15.6, 18.6)*.

## Provenance

The facts come from Sections 14.1 to 14.6, 15.1 to 15.6 and 18.1 to 18.6 of the *Infrastructure
Engineering Handbook*, with the store router automation from Section 16.2.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise cloud strategy cases*: [A new WAN for 220 stores, two colocation hubs and addresses that no longer overlap](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/store-network/index.html)
- *Cloud and network architecture cases*: [A network for the order platform in two regions, private paths to models and an entry that moves checkout in steps](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/two-region-network/index.html)
- *Cloud and network architecture cases*: [Mutual TLS for 38 services without a release freeze, and a night-time agent that may only do six things](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/mesh-and-agents/index.html)
- *Security architecture cases*: [Zero trust access for store and warehouse staff](https://cesarcastrocuba.github.io/docforge-security-architecture/site/store-zero-trust/index.html)
