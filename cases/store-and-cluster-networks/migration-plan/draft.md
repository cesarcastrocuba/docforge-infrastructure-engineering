---
title: "Migration Plan: The Shared Clusters onto an eBPF Network Plugin"
subtitle: "From iptables kube-proxy to eBPF with flow records, node pool by node pool, without an outage"
doc_type: "migration-plan"
program: "Shared cluster networking 2027"
version: "1.2.0"
status: "Approved"
owner: "Kubernetes platform team lead"
start: "2027-01-04"
end: "2027-06-30"
language: "en"
date: "2027-07-09"
diagram_style: outline
data:
  workloads: "data/workloads.csv"
document_control:
  version: "1.2.0"
  status: "Approved"
  owner: "Kubernetes platform team lead"
  reviewers:
    - "Observability and tooling team lead"
    - "Cloud and network architect, order platform"
    - "Network team lead"
    - "Security architecture"
  approvers:
    - "Head of infrastructure"
  history:
    - version: "1.0.0"
      date: "2026-12-14"
      author: "Kubernetes platform team lead"
      changes: "Five waves; the order platform's node pools first in production, so that the mesh can use flow records from 1 March"
    - version: "1.1.0"
      date: "2027-02-19"
      author: "Kubernetes platform team lead"
      changes: "After the non-production failure of 9 February: the monitoring agent retired from every cluster before production (P-04); a check for third-party netfilter rules on every node"
    - version: "1.2.0"
      date: "2027-07-09"
      author: "Kubernetes platform team lead"
      changes: "Closing version: all four shared clusters on the new plugin by 24 June; measured results"
---

# Context and Scope {#sec-context_and_scope}

Quillmere Retail Group's four shared clusters, production and non-production in each EU region, use the provider's default network plugin with kube-proxy in iptables mode [@net-handbook-15-6]. In January 2027 the primary production cluster had about 1,900 services and endpoints objects. Endpoint changes took up to 40 seconds to reach every node, and each node carried about 31,000 netfilter rules [@net-handbook-15-6]. When a pod moved, some nodes kept sending traffic to its old address for most of a minute.

There was a second reason. The order platform will move to default deny network policies and mutual TLS from March 2027, and its architects want to build the policies from the calls that really happen (cloud and network architecture cases). The default plugin gives no flow visibility [@net-handbook-15-6]. This plan moves the four shared clusters to an eBPF plugin with kube-proxy replacement and flow records.

**In scope:** the four shared clusters. **Out of scope:** the dedicated data and AI clusters, which change plugin at their next rebuild, and the 220 store clusters, whose lightweight distribution keeps its own plugin [@net-assumptions].

<!-- standards -->

# Baseline {#sec-baseline}

| Item | January 2027 |
| :--- | :--- |
| Network plugin | Provider default, with kube-proxy in iptables mode [@net-handbook-15-6] |
| Services and endpoints objects, primary production | About 1,900 [@net-handbook-15-6] |
| Endpoint propagation to all nodes | Up to 40 seconds [@net-handbook-15-6] |
| Netfilter rules per node | About 31,000 [@net-handbook-15-6] |
| Flow visibility | None [@net-handbook-15-6] |
| Pod addresses | Non-routed /16 per cluster [@net-handbook-15-4] |
| Host firewall | nftables rules from the image pipeline [@net-handbook-15-2] |
| Kernel | One kernel line across all regional clusters [@net-handbook-15-3] |

: Baseline {#tbl-baseline}

# Target {#sec-target}

- Pod traffic and service load balancing in eBPF; kube-proxy removed [@net-handbook-15-6].
- Flow records for every pod, with policy verdicts, exported to the central platform [@net-handbook-15-6].
- The host firewall stays in nftables, loaded from the image pipeline; hand edits on nodes are drift [@net-handbook-15-2].
- Network policies of every namespace enforced by the new plugin, starting from default deny with DNS and telemetry allowed [@net-handbook-15-5].
- The image pipeline tests the plugin's kernel feature checks on every rebuild [@net-handbook-15-3].

# Strategy by Workload {#sec-strategy_by_workload}

The units of this plan are clusters and node pools. A cluster or pool that moves to the new plugin is classed as *replatform*; a component removed is *retire*; the host firewall, which stays as it is, is *retain* [@net-assumptions].

<!-- migration-inventory -->

<!-- migration-strategy-summary -->

Non-production clusters were rebuilt from code with the new plugin, because a rebuild is the cleanest change and takes a day [@net-handbook-15-6]. Production clusters could not be rebuilt without moving every tenant, so they were migrated node pool by node pool, using the plugin's migration mode to run both plugins side by side [@net-handbook-15-6].

# Waves and Schedule {#sec-waves_and_schedule}

| Wave | Scope | Planned | Actual |
| :--- | :--- | :--- | :--- |
| 1 | Sandbox trial | 4 to 29 January 2027 | As planned |
| 2 | Non-production clusters rebuilt; monitoring agent retired | 1 to 12 February | Agent retired 11 February, after the failure of 9 February |
| 3 | General pools of both production clusters, second region first | 15 to 26 February | As planned; flow records on every order platform namespace from 26 February |
| 4 | Memory and spot pools of both production clusters | March to June | One pool per zone per night, twelve pool-zones in all, on nights without a mesh change and outside the two promotion freezes of spring; finished 17 June |
| 5 | Old plugin and kube-proxy removed | June | 24 June |

: Waves [@net-handbook-15-6] [@net-assumptions] {#tbl-waves}

<!-- migration-waves -->

The order inside production follows two rules from the handbook and one from the calendar. The second region goes first, because it carries the order platform's standby, not its traffic [@net-handbook-15-6]. One node pool moves per night [@net-handbook-15-6]. And the general pools, where the order platform's services run, go first, because the order platform's mesh begins on 1 March with flow logs on every one of its namespaces (cloud and network architecture cases). From March the plugin and the mesh shared the production clusters' change nights: one change per cluster per night, never both [@net-assumptions].

@fig-night shows one migration night.

```diagram
type: sequence
id: fig-night
title: "One node pool's migration night"
alt: "The platform engineer creates new nodes for the pool with the eBPF plugin in migration mode, so that both plugins route between old and new nodes. Old nodes are cordoned and drained one zone at a time; pods start on new nodes and keep their connections to pods on old nodes through the migration mode. When the old nodes are empty they are deleted, and the engineer checks flow records and endpoint propagation before closing the night."
participants:
  - id: eng
    kind: person
    label: Platform engineer
  - id: old
    kind: container
    label: Old nodes, default plugin
  - id: new
    kind: container
    label: New nodes, eBPF plugin
  - id: pods
    kind: container
    label: Pods of the pool
messages:
  - from: eng
    to: new
    label: Add nodes in migration mode
  - from: eng
    to: old
    label: Cordon and drain, zone by zone
  - from: pods
    to: new
    label: Start on new nodes
  - from: new
    to: old
    label: Route between plugins during the night
  - from: eng
    to: old
    label: Delete empty nodes
  - from: new
    to: eng
    label: Flow records and propagation checked
    kind: reply
```

# Dependencies {#sec-dependencies}

| Dependency | Needed by | Provided |
| :--- | :--- | :--- |
| Kernel features of the plugin tested by the image pipeline | Wave 1 | January 2027 [@net-handbook-15-3] |
| Non-routed pod range per cluster, unchanged by the plugin | Wave 1 | Since 2026 [@net-handbook-15-4] |
| Flow export to the central platform | Wave 3 | February 2027 [@net-assumptions] |
| No third-party component that writes netfilter rules for pod traffic | Wave 3 | 11 February, after the failure in wave 2 [@net-handbook-15-6] |
| The order platform's mesh calendar | Waves 3 and 4 | Agreed with the order platform's architects [@net-assumptions] |

: Dependencies {#tbl-dependencies}

@fig-agent shows the dependency nobody had listed.

```diagram
type: sequence
id: fig-agent
title: "A monitoring agent's rules on a node with the new plugin"
alt: "On a non-production node rebuilt with the eBPF plugin, a third-party monitoring agent installs its own iptables rules to capture traffic. A pod calls another service. The eBPF plugin delivers the packet, but the agent's rules redirect it to the agent's capture path, which drops connections it cannot match. Two services lose connections for 20 minutes until the agent is stopped."
participants:
  - id: pod
    kind: container
    label: Calling pod
  - id: ebpf
    kind: container
    label: eBPF plugin
  - id: agent
    kind: container
    label: Monitoring agent rules
  - id: svc
    kind: container
    label: Called service
messages:
  - from: pod
    to: ebpf
    label: Call service
  - from: ebpf
    to: agent
    label: Packet meets the agent's iptables rules
  - from: agent
    to: pod
    label: Connection dropped
    kind: reply
  - from: ebpf
    to: svc
    label: Delivered after the agent stopped
```

# Data Migration {#sec-data_migration}

No data moved. Pod addresses stayed in each cluster's non-routed /16, so nothing outside the clusters saw a change [@net-handbook-15-4].

# Cutover {#sec-cutover}

A node pool's cutover was one night, between 22:00 and 05:00, on a weekday, never on Friday or before a promotion [@net-assumptions]. The cluster's change for the night was the plugin and nothing else. Teams were told a week ahead which pools would move, so that their on-call engineers knew why pods were restarting [@net-assumptions].

# Rollback {#sec-rollback}

Until the old nodes of a pool were deleted, rollback was to uncordon them and delete the new ones; migration mode kept both plugins routing. After deletion, rollback was a new pool with the old plugin, which the pipeline could create in about 20 minutes [@net-assumptions]. Neither was needed in production.

# Validation and Acceptance {#sec-validation_and_acceptance}

Each night closed with three checks: endpoint changes reaching all nodes of the pool within 2 seconds, flow records arriving for every pod of the pool, and no rise in connection errors in the next hour [@net-assumptions].

| Measure | Before (January 2027) | After (June 2027) |
| :--- | :--- | :--- |
| Time for endpoint changes to reach all nodes | Up to 40 s | Under 2 s [@net-handbook-15-6] |
| Netfilter rules per node | About 31,000 | About 600, the host firewall [@net-handbook-15-6] |
| Flow visibility | None | All pods, with verdicts [@net-handbook-15-6] |
| Network plugin and kube-proxy components | 2 | 1 [@net-handbook-15-6] |

: Results {#tbl-results}

# Decommissioning {#sec-decommissioning}

On 24 June kube-proxy and the old plugin were removed from both production clusters; the non-production clusters never had them after their rebuild [@net-assumptions]. The monitoring agent's licence was not renewed.

## A monitoring agent's own rules {#sec-v11}

On 9 February, the day after the non-production cluster of the primary region was rebuilt, two services there lost connections for 20 minutes [@net-handbook-15-6] [@net-assumptions]. A third-party monitoring agent wrote its own iptables rules to capture traffic. Under the old plugin they sat beside kube-proxy's rules and did no harm; under the new plugin they intercepted pod traffic [@net-handbook-15-6]. Had the same agent been on production nodes, checkout would have failed the same way [@net-handbook-15-6]. Version 1.1 retired the agent from every cluster before production and added a node check that lists netfilter rules written by anything other than the host firewall [@net-handbook-15-6] [@net-assumptions].

## What the flow records were for {#sec-v12}

All four shared clusters ran the new plugin by June 2027 [@net-handbook-15-6]. From the end of February, flow records from the order platform's namespaces supplied the call graph from which its default deny policies were generated [@net-handbook-15-6].

# Risks {#sec-risks}

| Risk | Effect | Response |
| :--- | :--- | :--- |
| A component depends on iptables for pod traffic | Lost connections after migration | Node check for third-party rules (from 1.1); non-production first |
| Kernel lacks a plugin feature | Plugin fails to start | Feature checks in the image pipeline [@net-handbook-15-3] |
| Migration mode misroutes between old and new nodes | Errors during the night | One pool per night; old nodes kept until checks pass |
| Mesh and plugin changes on the same night | Failures that cannot be told apart | One change per cluster per night [@net-assumptions] |

: Risks {#tbl-risks}

# Communication {#sec-communication}

The platform team published the schedule of nights in the platform channel a week ahead and posted the result of each night the next morning. The order platform's architects received the flow export from 26 February, with the call graph of each namespace [@net-assumptions].
