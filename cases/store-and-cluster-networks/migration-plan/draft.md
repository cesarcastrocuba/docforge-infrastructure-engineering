# Migration Plan: The Shared Clusters onto an eBPF Network Plugin

*From iptables kube-proxy to eBPF with flow records, node pool by node pool, without an outage*

2027-07-09
<a id="sec-context_and_scope"></a>

# Context and Scope

Quillmere Retail Group's four shared clusters, production and non-production in each EU region, use the provider's default network plugin with kube-proxy in iptables mode [1]. In January 2027 the primary production cluster had about 1,900 services and endpoints objects. Endpoint changes took up to 40 seconds to reach every node, and each node carried about 31,000 netfilter rules [1]. When a pod moved, some nodes kept sending traffic to its old address for most of a minute.

There was a second reason. The order platform will move to default deny network policies and mutual TLS from March 2027, and its architects want to build the policies from the calls that really happen (cloud and network architecture cases). The default plugin gives no flow visibility [1]. This plan moves the four shared clusters to an eBPF plugin with kube-proxy replacement and flow records.

**In scope:** the four shared clusters. **Out of scope:** the dedicated data and AI clusters, which change plugin at their next rebuild, and the store clusters, whose lightweight distribution keeps its own plugin [2].

This document follows [AWS 7 Rs migration strategies](https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html) and [TOGAF Standard, 10th Edition, ADM phase F](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline"></a>

# Baseline

<a id="tbl-baseline"></a>**Table 1.** Baseline

| Item | January 2027 |
| :--- | :--- |
| Network plugin | Provider default, with kube-proxy in iptables mode [1] |
| Services and endpoints objects, primary production | About 1,900 [1] |
| Endpoint propagation to all nodes | Up to 40 seconds [1] |
| Netfilter rules per node | About 31,000 [1] |
| Flow visibility | None [1] |
| Pod addresses | Non-routed /16 per cluster [3] |
| Host firewall | nftables rules from the image pipeline [4] |
| Kernel | One kernel line across all regional clusters [5] |

<a id="sec-target"></a>

# Target

- Pod traffic and service load balancing in eBPF; kube-proxy removed [1].
- Flow records for every pod, with policy verdicts, exported to the central platform [1].
- The host firewall stays in nftables, loaded from the image pipeline; hand edits on nodes are drift [4].
- Network policies of every namespace enforced by the new plugin, starting from default deny with DNS and telemetry allowed [6].
- The image pipeline tests the plugin's kernel feature checks on every rebuild [5].

<a id="sec-strategy_by_workload"></a>

# Strategy by Workload

The units of this plan are clusters and node pools. A cluster or pool that moves to the new plugin is classed as *replatform*; a component removed is *retire*; the host firewall, which stays as it is, is *retain* [2].

<a id="tbl-migration-inventory"></a>**Table 2.** Workload inventory

| ID | Workload | Strategy | Wave | Complexity | Owner | Target | Depends on |
| :--- | :--- | :--- | ---: | :--- | :--- | :--- | :--- |
| P-01 | Sandbox cluster for the four-week trial | Replatform | 1 | Low | Kubernetes platform team lead | New plugin with kube-proxy replacement and flow records; feature checks in the image pipeline | — |
| P-10 | Host firewall rules in nftables from the image pipeline | Retain | 1 | Low | Observability and tooling team lead | Kept for host traffic; pod traffic leaves netfilter | — |
| P-02 | Non-production cluster in the second region | Replatform | 2 | Medium | Kubernetes platform team lead | Rebuilt from code with the new plugin | P-01 |
| P-03 | Non-production cluster in the primary region | Replatform | 2 | Medium | Kubernetes platform team lead | Rebuilt from code with the new plugin | P-02 |
| P-04 | Third-party monitoring agent that captures traffic with its own iptables rules | Retire | 2 | Medium | Observability and tooling team lead | Removed from all clusters; replaced by the plugin's flow records | — |
| P-05 | General node pool of the production cluster in the second region | Replatform | 3 | High | Kubernetes platform team lead | Migrated zone by zone in migration mode; order platform namespaces with flow records | P-03, P-04 |
| P-06 | General node pool of the production cluster in the primary region | Replatform | 3 | High | Kubernetes platform team lead | Migrated zone by zone; flow records ready for the mesh's first stage on 1 March | P-05 |
| P-07 | Memory and spot node pools of the production cluster in the second region | Replatform | 4 | Medium | Kubernetes platform team lead | One pool per night, on nights without a mesh change | P-05 |
| P-08 | Memory and spot node pools of the production cluster in the primary region | Replatform | 4 | Medium | Kubernetes platform team lead | One pool per night, on nights without a mesh change | P-06, P-07 |
| P-09 | Old plugin and kube-proxy in both production clusters | Retire | 5 | Low | Kubernetes platform team lead | Removed; one network component per node | P-08 |

<a id="tbl-migration-strategies"></a>**Table 3.** Workloads per migration strategy

| Strategy | Workloads | Share |
| :--- | ---: | ---: |
| Retire | 2 | 20.0% |
| Retain | 1 | 10.0% |
| Rehost | 0 | 0.0% |
| Relocate | 0 | 0.0% |
| Repurchase | 0 | 0.0% |
| Replatform | 7 | 70.0% |
| Refactor | 0 | 0.0% |
| **Total** | **10** | **100.0%** |

Non-production clusters were rebuilt from code with the new plugin, because a rebuild is the cleanest change and takes a day [1]. Production clusters could not be rebuilt without moving every tenant, so they were migrated node pool by node pool, using the plugin's migration mode to run both plugins side by side [1].

<a id="sec-waves_and_schedule"></a>

# Waves and Schedule

<a id="tbl-waves"></a>**Table 4.** Waves [1] [2]

| Wave | Scope | Planned | Actual |
| :--- | :--- | :--- | :--- |
| 1 | Sandbox trial | 4 to 29 January 2027 | As planned |
| 2 | Non-production clusters rebuilt; monitoring agent retired | 1 to 12 February | Agent retired 11 February, after the failure of 9 February |
| 3 | General pools of both production clusters, second region first | 15 to 26 February | As planned; flow records on every order platform namespace from 26 February |
| 4 | Memory and spot pools of both production clusters | March to June | One pool per zone per night, twelve pool-zones in all, on nights without a mesh change and outside the two promotion freezes of spring; finished 17 June |
| 5 | Old plugin and kube-proxy removed | June | 24 June |

<a id="tbl-migration-waves"></a>**Table 5.** Migration waves

| Wave | Workloads | Count |
| ---: | :--- | ---: |
| 1 | P-01 — Sandbox cluster for the four-week trial; P-10 — Host firewall rules in nftables from the image pipeline | 2 |
| 2 | P-02 — Non-production cluster in the second region; P-03 — Non-production cluster in the primary region; P-04 — Third-party monitoring agent that captures traffic with its own iptables rules | 3 |
| 3 | P-05 — General node pool of the production cluster in the second region; P-06 — General node pool of the production cluster in the primary region | 2 |
| 4 | P-07 — Memory and spot node pools of the production cluster in the second region; P-08 — Memory and spot node pools of the production cluster in the primary region | 2 |
| 5 | P-09 — Old plugin and kube-proxy in both production clusters | 1 |

The order inside production follows two rules from the handbook and one from the calendar. The second region goes first, because it carries the order platform's standby, not its traffic [1]. One node pool moves per night [1]. And the general pools, where the order platform's services run, go first, because the order platform's mesh begins on 1 March with flow logs on every one of its namespaces (cloud and network architecture cases). From March the plugin and the mesh shared the production clusters' change nights: one change per cluster per night, never both [2].

[Figure 1](#fig-night) shows one migration night.

<a id="fig-night"></a>

![The platform engineer creates new nodes for the pool with the eBPF plugin in migration mode, so that both plugins route between old and new nodes. Old nodes are cordoned and drained one zone at a time; pods start on new nodes and keep their connections to pods on old nodes through the migration mode. When the old nodes are empty they are deleted, and the engineer checks flow records and endpoint propagation before closing the night.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: One node pool's migration night

<a id="sec-dependencies"></a>

# Dependencies

<a id="tbl-dependencies"></a>**Table 6.** Dependencies

| Dependency | Needed by | Provided |
| :--- | :--- | :--- |
| Kernel features of the plugin tested by the image pipeline | Wave 1 | January 2027 [5] |
| Non-routed pod range per cluster, unchanged by the plugin | Wave 1 | Since 2026 [3] |
| Flow export to the central platform | Wave 3 | February 2027 [2] |
| No third-party component that writes netfilter rules for pod traffic | Wave 3 | 11 February, after the failure in wave 2 [1] |
| The order platform's mesh calendar | Waves 3 and 4 | Agreed with the order platform's architects [2] |

[Figure 2](#fig-agent) shows the dependency nobody had listed.

<a id="fig-agent"></a>

![On a non-production node rebuilt with the eBPF plugin, a third-party monitoring agent installs its own iptables rules to capture traffic. A pod calls another service. The eBPF plugin delivers the packet, but the agent's rules redirect it to the agent's capture path, which drops connections it cannot match. Two services lose connections for 20 minutes until the agent is stopped.](draft_files/diagram-2.svg)

Figure 2. Sequence diagram: A monitoring agent's rules on a node with the new plugin

<a id="sec-data_migration"></a>

# Data Migration

No data moved. Pod addresses stayed in each cluster's non-routed /16, so nothing outside the clusters saw a change [3].

<a id="sec-cutover"></a>

# Cutover

A node pool's cutover was one night, between 22:00 and 05:00, on a weekday, never on Friday or before a promotion [2]. The cluster's change for the night was the plugin and nothing else. Teams were told a week ahead which pools would move, so that their on-call engineers knew why pods were restarting [2].

<a id="sec-rollback"></a>

# Rollback

Until the old nodes of a pool were deleted, rollback was to uncordon them and delete the new ones; migration mode kept both plugins routing. After deletion, rollback was a new pool with the old plugin, which the pipeline could create in about 20 minutes [2]. Neither was needed in production.

<a id="sec-validation_and_acceptance"></a>

# Validation and Acceptance

Each night closed with three checks: endpoint changes reaching all nodes of the pool within 2 seconds, flow records arriving for every pod of the pool, and no rise in connection errors in the next hour [2].

<a id="tbl-results"></a>**Table 7.** Results

| Measure | Before (January 2027) | After (June 2027) |
| :--- | :--- | :--- |
| Time for endpoint changes to reach all nodes | Up to 40 s | Under 2 s [1] |
| Netfilter rules per node | About 31,000 | About 600, the host firewall [1] |
| Flow visibility | None | All pods, with verdicts [1] |
| Network plugin and kube-proxy components | 2 | 1 [1] |

<a id="sec-decommissioning"></a>

# Decommissioning

On 24 June kube-proxy and the old plugin were removed from both production clusters; the non-production clusters never had them after their rebuild [2]. The monitoring agent's licence was not renewed.

<a id="sec-v11"></a>

## A monitoring agent's own rules

On 9 February, the day after the non-production cluster of the primary region was rebuilt, two services there lost connections for 20 minutes [1] [2]. A third-party monitoring agent wrote its own iptables rules to capture traffic. Under the old plugin they sat beside kube-proxy's rules and did no harm; under the new plugin they intercepted pod traffic [1]. Had the same agent been on production nodes, checkout would have failed the same way [1]. Version 1.1 retired the agent from every cluster before production and added a node check that lists netfilter rules written by anything other than the host firewall [1] [2].

<a id="sec-v12"></a>

## What the flow records were for

All four shared clusters ran the new plugin by June 2027 [1]. From the end of February, flow records from the order platform's namespaces supplied the call graph from which its default deny policies were generated [1].

<a id="sec-risks"></a>

# Risks

<a id="tbl-risks"></a>**Table 8.** Risks

| Risk | Effect | Response |
| :--- | :--- | :--- |
| A component depends on iptables for pod traffic | Lost connections after migration | Node check for third-party rules (from 1.1); non-production first |
| Kernel lacks a plugin feature | Plugin fails to start | Feature checks in the image pipeline [5] |
| Migration mode misroutes between old and new nodes | Errors during the night | One pool per night; old nodes kept until checks pass |
| Mesh and plugin changes on the same night | Failures that cannot be told apart | One change per cluster per night [2] |

<a id="sec-communication"></a>

# Communication

The platform team published the schedule of nights in the platform channel a week ahead and posted the result of each night the next morning. The order platform's architects received the flow export from 26 February, with the call graph of each namespace [2].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 15.6: Worked Example — Moving Clusters to an eBPF Network Plugin*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch15-linux-and-container-networking.qmd
2. DocForge infrastructure engineering examples (2026). *Packets too large for the 5G backup, four clusters on an eBPF plugin, and a camera that took the payments at noon: illustrative assumptions (cases/store-and-cluster-networks/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 15.4: Container Network Interfaces*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch15-linux-and-container-networking.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 15.2: Packet Filtering with nftables*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch15-linux-and-container-networking.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 15.3: eBPF in the Network Path*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch15-linux-and-container-networking.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 15.5: Kubernetes Services and Network Policies*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch15-linux-and-container-networking.qmd
