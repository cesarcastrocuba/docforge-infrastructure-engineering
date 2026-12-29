---
title: "Roadmap: The Cluster Fleet in 2028"
subtitle: "Three upgrades in five rings, 228 clusters in a quarter, and a fleet ready for the peak"
doc_type: "roadmap"
baseline: "Six regional clusters upgraded three times a year in five rings, two sandbox clusters, about 150 store clusters joining the fleet as the store kit rolls out; one fleet upgrade cost about 400 engineer-hours in 2026; 14 operators, 3 of them owned outside the platform team; a scaling freeze on sale day in December 2027"
target: "Every cluster, regional and store, on each new Kubernetes version within a quarter of its arrival on the managed service and before the December freeze; add-ons and operators owned per version; the scaling path of the order platform free of single points"
horizon: "2028-Q1 to 2028-Q4"
language: "en"
date: "2028-11-10"
diagram_style: "outline"
data:
  work_packages: "data/work_packages.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Kubernetes platform team lead"
  reviewers:
    - "Store and edge team lead"
    - "Order platform team lead"
    - "Cloud foundation team lead"
  approvers:
    - "Head of infrastructure"
  history:
    - version: "1.0.0"
      date: "2028-01-20"
      author: "Kubernetes platform team lead"
      changes: "Nine work packages in three plateaus; the third upgrade to finish before the freeze"
    - version: "1.1.0"
      date: "2028-11-10"
      author: "Kubernetes platform team lead"
      changes: "Third upgrade done in ten weeks; disk check added after three stores failed in wave 2 (WP-08)"
---

# Context and Drivers {#sec-context_and_drivers}

Quillmere Retail Group runs four shared clusters and two dedicated ones for the data and AI platforms on a managed Kubernetes service, two sandbox clusters for upgrade tests, and a growing fleet of store clusters [@co-handbook-10-1] [@co-handbook-13-6]. Each store cluster runs a lightweight distribution on one node, two in the 12 largest stores, and one fleet tool applies the same repository to them in waves by country [@co-handbook-13-5]. By mid-2028 all 220 stores have one.

In 2026 the clusters ran two minor versions behind, and one upgrade of the fleet took about 400 engineer-hours [@co-handbook-10-5] [@co-handbook-13-6]. From 2027 the platform team upgraded three times a year in five rings, each healthy for 48 hours before the next [@co-handbook-13-4]. Two things press on 2028. Store clusters can only change between 22:00 and 06:00 local time, and there are about to be 220 of them [@co-handbook-13-6]. And the December 2027 sale showed that a cost feature and a single replica can undo a peak's preparation [@co-handbook-11-6].

<!-- standards -->

# Baseline Architecture {#sec-baseline_architecture}

| Area | January 2028 |
| :--- | :--- |
| Regional clusters | Four shared, two dedicated; production upgraded within two months of a new version [@co-handbook-10-5] |
| Sandbox clusters | Two, for upgrade tests [@co-handbook-13-6] |
| Store clusters | About 150 of 220, one node each, two in the largest stores [@co-handbook-13-5] [@co-assumptions] |
| Add-ons | 16 on regional clusters and 7 on store clusters, pinned in Git [@co-handbook-13-3] |
| Operators | 14; the platform team owns 11, data and AI teams 3 with a named contact each [@co-handbook-13-1] |
| Cloud resources from clusters | Databases and networks only from infrastructure code pipelines [@co-handbook-13-2] |

: Baseline {#tbl-baseline}

# Target Architecture {#sec-target_architecture}

- A new Kubernetes version reaches every cluster within one quarter, through five rings: sandbox, non-production, production in the second region with data, production in the primary region with AI, and the stores in waves by country [@co-handbook-13-6].
- Each cluster version has its own Git folder with its pinned add-on set, so that upgrading a cluster means moving it to another folder [@co-handbook-13-3].
- Every operator has an owner who upgrades it with the cluster [@co-handbook-13-1].
- A cloud resource created from Kubernetes exists only in development accounts; production resources stay in infrastructure code [@co-handbook-13-2].
- The order platform's scaling path survives the loss of any one component during the peak [@co-handbook-11-6].

# Gap Analysis {#sec-gap_analysis}

| Gap | From | To | Closed by |
| :--- | :--- | :--- | :--- |
| Add-on versions | Pinned, but shared across cluster versions | One folder per cluster version | WP-01 |
| Operator ownership | 3 operators with a contact but no upgrade duty | Owner upgrades with the cluster | WP-02 |
| Upgrade reach | Regional clusters only within a quarter | All 228 clusters within a quarter | WP-03, WP-05, WP-07 |
| Node images | Promoted to production after tests | 72 hours on a canary node pool first | WP-06 |
| Peak scaling | Single metrics adapter, consolidation on all year | Redundant adapter, consolidation paused | WP-09 |

: Gaps {#tbl-gaps}

# Transition Plateaus {#sec-transition_plateaus}

## T1 The fleet as code {#sec-plateau-t1}

By the end of the first quarter: add-on sets per cluster version, an owner and an upgrade rule for each operator, and the first upgrade of the year through the five rings [@co-handbook-13-1] [@co-handbook-13-3].

## T2 Upgrades without heroics {#sec-plateau-t2}

By the end of the third quarter: the second upgrade, with services that block node drains found and fixed in ring 1; a controller for queues and buckets in development accounts only; node images on a canary pool for 72 hours before production, after a node image with a leaking security agent restarted a node pool in July [@co-handbook-13-2] [@co-handbook-19-6] [@co-assumptions].

## T3 A peak-ready fleet {#sec-plateau-t3}

By the December freeze: the third upgrade through every cluster, and the peak changes in place [@co-handbook-13-6] [@co-handbook-11-6]. @fig-rings shows the third upgrade's rings.

```diagram
type: swimlane
orientation: landscape
id: fig-rings
title: "The third upgrade of 2028: five rings in ten weeks"
alt: "Swimlane with three lanes: tests, regional production and stores. In week 1 the two sandbox clusters upgrade and two add-ons are updated. In week 2 the two non-production clusters upgrade and six services that block node drains are fixed by their teams. In week 4 production in the second region and the data cluster upgrade, and in week 5 production in the primary region and the AI cluster, each healthy for 48 hours. From week 6 to week 10 the 220 store clusters upgrade in five waves by country, between 22:00 and 06:00, starting with the two smallest countries."
lanes:
  - {id: test, label: Tests}
  - {id: reg, label: Regional production}
  - {id: st, label: Stores}
steps:
  - {id: r0, lane: test, kind: task, label: "Ring 0: 2 sandbox, week 1", at: 0}
  - {id: r1, lane: test, kind: task, label: "Ring 1: 2 non-production, week 2", at: 1}
  - {id: r2, lane: reg, kind: task, label: "Ring 2: second region and data, week 4", at: 2}
  - {id: r3, lane: reg, kind: task, label: "Ring 3: primary region and AI, week 5", at: 3}
  - {id: r4, lane: st, kind: task, label: "Ring 4: 220 stores, five waves, weeks 6-10", at: 4}
flows:
  - {from: r0, to: r1}
  - {from: r1, to: r2, label: "drain blockers fixed"}
  - {from: r2, to: r3, label: "48 h healthy"}
  - {from: r3, to: r4, label: "48 h healthy"}
```

# Work Packages {#sec-work_packages}

The packages below come from `data/work_packages.csv`: the packages in start order, then the quarters in which each runs.

<!-- roadmap-plan -->

The owners and quarters are illustrative; the rings, the clusters and the results of the third upgrade follow the handbook [@co-assumptions] [@co-handbook-13-6].

## Critical path {#sec-critical-path}

The critical path runs through the stores. Ring 4 cannot start before the primary production cluster has been healthy for 48 hours, and five country waves at night take five weeks [@co-handbook-13-6]. A new minor version that reaches the managed service after August therefore cannot reach every store before the freeze; the third upgrade began on 28 August [@co-assumptions].

# Temporary Architecture {#sec-temporary_architecture}

| Temporary element | Why | Removed |
| :--- | :--- | :--- |
| Previous node image kept on every store device | A failed upgrade can boot the old image | Never; it is the store's fallback [@co-handbook-13-6] |
| Two cluster versions in the fleet at once | Rings take ten weeks | At the end of each upgrade |
| Consolidation off for the order platform's pools | Peak scaling | Early January, each year [@co-handbook-11-6] |

: Temporary architecture {#tbl-temporary}

# Dependencies and Risks {#sec-dependencies_and_risks}

- **The managed service sets the clock.** Each upgrade starts when a version reaches the service; production stays within two months of it [@co-handbook-10-5].
- **Teams fix what blocks drains.** Services with one replica or strict disruption budgets stop a node from draining; ring 1 is where they are found [@co-handbook-13-6].
- **Stores have little disk.** Old images accumulate on store devices [@co-handbook-13-6].

**Update of November 2028.** The third upgrade ran from 28 August. Ring 0 needed two add-on updates, and ring 1 found six services with one replica or strict disruption budgets, which their teams fixed before production [@co-handbook-13-6]. In wave 2 of the stores, on the night of 10 October, three stores failed to come back because their disks were nearly full with old images. The fallback image booted, but local sync had stopped, and the stores took card payments through their fallback path until a rebuild at 05:10 [@co-handbook-13-6] [@co-assumptions]. WP-08 added a disk space check and image clean-up before every store upgrade. All 228 clusters were on the new version in ten weeks, two weeks before the freeze, for about 60 engineer-hours against about 400 in 2026 [@co-handbook-13-6].

# Governance {#sec-governance}

The Kubernetes platform team lead owns the roadmap and reviews it each quarter with the store and edge team. Each upgrade closes with a short record: rings, blockers found, engineer-hours [@co-assumptions].

# Related Documents {#sec-references}

- Production readiness review, shared clusters, peak season of 2027 (this case).
- Postmortem of 4 December 2027, peak day autoscaling (this case).
