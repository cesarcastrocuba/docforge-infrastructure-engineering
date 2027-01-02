# Roadmap: The Cluster Fleet in 2028

*Three upgrades in five rings, 228 clusters in a quarter, and a fleet ready for the peak*

2028-11-10
<a id="sec-context_and_drivers"></a>

# Context and Drivers

Quillmere Retail Group runs four shared clusters and two dedicated ones for the data and AI platforms on a managed Kubernetes service, two sandbox clusters for upgrade tests, and 220 store clusters [1] [2]. Each store cluster runs a lightweight distribution on one node, two in the 12 largest stores, and one fleet tool applies the same repository to them in waves by country [3].

In 2026 the clusters ran two minor versions behind, and one upgrade of the fleet took about 400 engineer-hours [4] [2]. From 2027 the platform team upgraded three times a year in five rings, each healthy for 48 hours before the next [5]. Two things press on 2028. Store clusters can only change between 22:00 and 06:00 local time, and there are 220 of them [2]. And the December 2027 sale showed that a cost feature and a single replica can undo a peak's preparation [6].

This document follows [TOGAF Standard, 10th Edition, ADM phases E and F](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline_architecture"></a>

# Baseline Architecture

<a id="tbl-baseline"></a>**Table 1.** Baseline

| Area | January 2028 |
| :--- | :--- |
| Regional clusters | Four shared, two dedicated; production upgraded within two months of a new version [4] |
| Sandbox clusters | Two, for upgrade tests [2] |
| Store clusters | 220, one node each, two in the 12 largest stores [3] |
| Add-ons | 16 on regional clusters and 7 on store clusters, pinned in Git [7] |
| Operators | 14; the platform team owns 11, data and AI teams 3 with a named contact each [8] |
| Cloud resources from clusters | Databases and networks only from infrastructure code pipelines [9] |

<a id="sec-target_architecture"></a>

# Target Architecture

- A new Kubernetes version reaches every cluster within one quarter, through five rings: sandbox, non-production, production in the second region with data, production in the primary region with AI, and the stores in waves by country [2].
- Each cluster version has its own Git folder with its pinned add-on set, so that upgrading a cluster means moving it to another folder [7].
- Every operator has an owner who upgrades it with the cluster [8].
- A cloud resource created from Kubernetes exists only in development accounts; production resources stay in infrastructure code [9].
- The order platform's scaling path survives the loss of any one component during the peak [6].

<a id="sec-gap_analysis"></a>

# Gap Analysis

<a id="tbl-gaps"></a>**Table 2.** Gaps

| Gap | From | To | Closed by |
| :--- | :--- | :--- | :--- |
| Add-on versions | Pinned, but shared across cluster versions | One folder per cluster version | WP-01 |
| Operator ownership | 3 operators with a contact but no upgrade duty | Owner upgrades with the cluster | WP-02 |
| Upgrade reach | Regional clusters only within a quarter | All 228 clusters within a quarter | WP-03, WP-05, WP-07 |
| Node images | Promoted to production after tests | 72 hours on a canary node pool first | WP-06 |
| Peak scaling | Single metrics adapter, consolidation on all year | Redundant adapter, consolidation paused | WP-09 |

<a id="sec-transition_plateaus"></a>

# Transition Plateaus

<a id="sec-plateau-t1"></a>

## T1 The fleet as code

By the end of the first quarter: add-on sets per cluster version, an owner and an upgrade rule for each operator, and the first upgrade of the year through the five rings [8] [7].

<a id="sec-plateau-t2"></a>

## T2 Upgrades without heroics

By the end of the third quarter: the second upgrade, with services that block node drains found and fixed in ring 1; a controller for queues and buckets in development accounts only; node images on a canary pool for 72 hours before production, after a node image with a leaking security agent restarted a node pool in July [9] [10] [11].

<a id="sec-plateau-t3"></a>

## T3 A peak-ready fleet

By the December freeze: the third upgrade through every cluster, and the peak changes in place [2] [6]. [Figure 1](#fig-rings) shows the third upgrade's rings.

<a id="fig-rings"></a>

![Swimlane with three lanes: tests, regional production and stores. In week 1 the two sandbox clusters upgrade and two add-ons are updated. In week 2 the two non-production clusters upgrade and six services that block node drains are fixed by their teams. In week 4 production in the second region and the data cluster upgrade, and in week 5 production in the primary region and the AI cluster, each healthy for 48 hours. From week 6 to week 10 the 220 store clusters upgrade in five waves by country, between 22:00 and 06:00, starting with the two smallest countries.](draft_files/diagram-1.svg)

Figure 1. Swimlane diagram: The third upgrade of 2028: five rings in ten weeks

<a id="sec-work_packages"></a>

# Work Packages

The packages below come from `data/work_packages.csv`: the packages in start order, then the quarters in which each runs.

<a id="tbl-roadmap-packages"></a>**Table 3.** Work packages, in start order

| Work package | Plateau | Start | End | Depends on | Owner |
| :--- | :--- | :---: | :---: | :--- | :--- |
| WP-01 — Add-on sets pinned per cluster version: 16 regional and 7 store add-ons in one Git folder per version | T1 The fleet as code | 2028 Q1 | 2028 Q1 | — | Kubernetes platform team lead |
| WP-02 — Named owner and upgrade rule for each of the 14 operators | T1 The fleet as code | 2028 Q1 | 2028 Q1 | — | Kubernetes platform team lead |
| WP-03 — First upgrade of 2028 through the five rings | T1 The fleet as code | 2028 Q1 | 2028 Q1 | WP-01 | Kubernetes platform team lead |
| WP-04 — Controller for queues and buckets allowed in development accounts only | T2 Upgrades without heroics | 2028 Q1 | 2028 Q2 | WP-02 | Cloud foundation team lead |
| WP-05 — Second upgrade of 2028; services that block node drains fixed in ring 1 | T2 Upgrades without heroics | 2028 Q2 | 2028 Q2 | WP-03 | Kubernetes platform team lead |
| WP-06 — Canary node pool for 72 hours before a node image reaches production | T2 Upgrades without heroics | 2028 Q3 | 2028 Q3 | — | Kubernetes platform team lead |
| WP-07 — Third upgrade: 2 sandbox and 6 regional clusters and 220 store clusters in ten weeks | T3 A peak-ready fleet | 2028 Q3 | 2028 Q4 | WP-05 | Kubernetes platform team lead |
| WP-08 — Disk space check and image clean-up before every store upgrade | T3 A peak-ready fleet | 2028 Q4 | 2028 Q4 | WP-07 | Store and edge team lead |
| WP-09 — Peak changes: consolidation paused for the order platform and scaling dependencies tested by removing replicas | T3 A peak-ready fleet | 2028 Q4 | 2028 Q4 | — | Order platform team lead |

<a id="tbl-roadmap-timeline"></a>**Table 4.** Transition timeline

| ID | 2028 Q1 | 2028 Q2 | 2028 Q3 | 2028 Q4 |
| :--- | :---: | :---: | :---: | :---: |
| WP-01 | ■ |  |  |  |
| WP-02 | ■ |  |  |  |
| WP-03 | ■ |  |  |  |
| WP-04 | ■ | ■ |  |  |
| WP-05 |  | ■ |  |  |
| WP-06 |  |  | ■ |  |
| WP-07 |  |  | ■ | ■ |
| WP-08 |  |  |  | ■ |
| WP-09 |  |  |  | ■ |

The owners and quarters are illustrative; the rings, the clusters and the results of the third upgrade follow the handbook [11] [2].

<a id="sec-critical-path"></a>

## Critical path

The critical path runs through the stores. Ring 4 cannot start before the primary production cluster has been healthy for 48 hours, and five country waves at night take five weeks [2]. A new minor version that reaches the managed service after August therefore cannot reach every store before the freeze; the third upgrade began on 28 August [11].

<a id="sec-temporary_architecture"></a>

# Temporary Architecture

<a id="tbl-temporary"></a>**Table 5.** Temporary architecture

| Temporary element | Why | Removed |
| :--- | :--- | :--- |
| Previous node image kept on every store device | A failed upgrade can boot the old image | Never; it is the store's fallback [2] |
| Two cluster versions in the fleet at once | Rings take ten weeks | At the end of each upgrade |
| Consolidation off for the order platform's pools | Peak scaling | Early January, each year [6] |

<a id="sec-dependencies_and_risks"></a>

# Dependencies and Risks

- **The managed service sets the clock.** Each upgrade starts when a version reaches the service; production stays within two months of it [4].
- **Teams fix what blocks drains.** Services with one replica or strict disruption budgets stop a node from draining; ring 1 is where they are found [2].
- **Stores have little disk.** Old images accumulate on store devices [2].

**Update of November 2028.** The third upgrade ran from 28 August. Ring 0 needed two add-on updates, and ring 1 found six services with one replica or strict disruption budgets, which their teams fixed before production [2]. In wave 2 of the stores, on the night of 10 October, three stores failed to come back because their disks were nearly full with old images. The fallback image booted, but local sync had stopped, and the stores took card payments through their fallback path until a rebuild at 05:10 [2] [11]. WP-08 added a disk space check and image clean-up before every store upgrade. All 228 clusters were on the new version in ten weeks, two weeks before the freeze, for about 60 engineer-hours against about 400 in 2026 [2].

<a id="sec-governance"></a>

# Governance

The Kubernetes platform team lead owns the roadmap and reviews it each quarter with the store and edge team. Each upgrade closes with a short record: rings, blockers found, engineer-hours [11].

<a id="sec-references"></a>

# Related Documents

- Production readiness review, shared clusters, peak season of 2027 (this case).
- Postmortem of 4 December 2027, peak day autoscaling (this case).

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 10.1: The Control Plane*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch10-kubernetes-internals.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 13.6: Worked Example — Upgrading the Fleet in One Quarter*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch13-extending-and-operating-clusters.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 13.5: Fleet Operations*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch13-extending-and-operating-clusters.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 10.5: Upgrades and Versions*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch10-kubernetes-internals.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 13.4: Upgrading Clusters*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch13-extending-and-operating-clusters.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 11.6: Worked Example — Peak Day Autoscaling That Did Not Scale*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch11-workloads-scheduling-and-autoscaling.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 13.3: Cluster Add-ons*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch13-extending-and-operating-clusters.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 13.1: Custom Resources and Operators*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch13-extending-and-operating-clusters.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 13.2: Managing Cloud Resources from Kubernetes*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch13-extending-and-operating-clusters.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 19.6: Worked Example — A Node Pool That Kept Restarting*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch19-diagnosing-infrastructure.qmd
11. DocForge infrastructure engineering examples (2026). *A slow API server, an autoscaler that froze on sale day, and 228 clusters upgraded in ten weeks: illustrative assumptions (cases/cluster-operations/assumptions.yaml)*.
