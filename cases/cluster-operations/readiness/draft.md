# Production Readiness Review: The Shared Clusters for the Peak Season of 2027

*Control plane, tenancy, scaling and headroom of six regional clusters, four months after the API server slowed*

2027-11-09
<a id="sec-summary_and_decision"></a>

# Summary and Decision

The panel recommends **go with conditions** for the peak season that starts with Black Friday on 26 November 2027 and includes the one-day sale on Saturday 4 December [1] [2]. The fixes from the slow API server of July are in place, every namespace has requests, limits and a quota, and the scaling path passed its test at three times a normal Saturday [3] [4] [2].

Two conditions remain: disruption budgets and priority classes for two order services, and the December headroom of 25 % [5]. Both have owners and dates before the start. The statuses beyond the handbook's facts are illustrative [2].

This document follows [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) and [Google SRE production readiness review](https://sre.google/sre-book/evolving-sre-engagement-model/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-go_no_go"></a>

# Go/No-Go Rule

- **Go** if every `high` and `medium` item is `met`.
- **Go with conditions** if the open `high` items have an owner and a date before 26 November and a fallback if they slip.
- **No-go** if a `high` item has no owner, or if the control plane fixes of July are not in place in both regions.

<a id="sec-scope_and_service"></a>

# Scope and Service Description

The review covers the two shared production clusters, one per EU region, and the order platform's workloads on them. The order platform's database, network limits and edge belong to its own review [2]. The shared clusters run about 180 services from 14 delivery teams on a managed Kubernetes service, with control plane metrics and audit logs in the central platform [6] [7].

<a id="tbl-clusters"></a>**Table 1.** The clusters under review

| Item | November 2027 |
| :--- | :--- |
| Objects in the primary production cluster | About 120,000, down from 210,000 [3] |
| Node memory reserved for the system | About 8 % [8] |
| Default zone spread | Deployments with more than two replicas [9] |
| Node scaling | About seven minutes to add a node [5] |
| Headroom | 10 % in placeholder pods, 25 % planned for December [5] |

<a id="sec-review_method"></a>

# Review Method

The panel walked the checklist with evidence from the clusters, not from documents. Each item was shown on a cluster or in a test record [2].

<a id="sec-slowdown"></a>

## The July slowdown, closed

On 13 July 2027 the primary production cluster became slow: syncs timed out, deployments took minutes to start, and API latency at the 99th percentile rose from about 0.3 to about 4 seconds [3] [2]. The audit log showed a cost-reporting tool, installed two days earlier, listing all pods and config maps in every namespace every 30 seconds without watches; it shared the default priority level with GitOps agents and controllers and starved them [3]. Scaling it to zero brought latency back within ten minutes.

<a id="tbl-slowdown"></a>**Table 2.** The signals of the slowdown [3]

| Signal | Normal | 13 July |
| :--- | :--- | :--- |
| API latency, 99th percentile | About 0.3 s | About 4 s |
| List requests per minute | About 900 | About 14,000 |
| Requests rejected by fairness rules | Near zero | About 2,000 a minute |

Three fixes followed, and the panel checked each: reporting and inventory tools in their own low-priority level, the vendor's watch-based mode, and a load test plus API review for every new controller or tool (OE-01, OE-02). Events and old replica sets were cleaned, cutting objects to about 120,000 (OE-03) [3].

<a id="sec-scaling"></a>

## Scaling for the sale

The order platform's web pods scale on requests per second through a custom metrics adapter, and its workers on queue depth [10]. The night before the sale the teams raise minimum replicas; the cluster keeps 25 % headroom for December [1]. [Figure 1](#fig-scaling) shows the path the panel reviewed.

<a id="fig-scaling"></a>

![Requests reach the web pods. The metrics adapter reads requests per second and serves them to the pod autoscaler. The autoscaler raises the number of web pods. When pods cannot be placed, the scheduler preempts the placeholder pods that hold the headroom, and the node autoscaler adds nodes for the displaced placeholders in about seven minutes.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: How web pods follow load, as reviewed

The scaling test of 2 November ran at three times a normal Saturday, the expected sale load, and the web pods followed it (PE-01) [2]. A second run is planned for the week before the sale.

<a id="sec-results_by_pillar"></a>

# Results by Pillar

<a id="tbl-readiness-summary"></a>**Table 3.** Results by pillar

| Pillar | Items | Met | Partial | Not met | % met |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Operational excellence | 5 | 5 | 0 | 0 | 100.0% |
| Security | 1 | 1 | 0 | 0 | 100.0% |
| Reliability | 4 | 3 | 1 | 0 | 75.0% |
| Performance efficiency | 4 | 3 | 1 | 0 | 75.0% |
| Cost optimization | 1 | 1 | 0 | 0 | 100.0% |
| Sustainability | 1 | 1 | 0 | 0 | 100.0% |
| **Total** | **16** | **14** | **2** | **0** | **87.5%** |

<a id="sec-open_items"></a>

# Open Items and Conditions

<a id="tbl-readiness-open-items"></a>**Table 4.** Open items and conditions

| ID | Pillar | Question | Status | Risk | Owner | Due |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| RE-04 | Reliability | Do the order platform's critical services have disruption budgets and priority classes above batch? | Partial | High | Order platform team lead | 2027-11-19 |
| PE-02 | Performance efficiency | Is placeholder headroom raised from 10 % to 25 % for December? | Partial | High | Platform team | 2027-11-25 |

If RE-04 slips, the two order services keep their current replicas and the freeze applies to them unchanged. If PE-02 slips, the platform team adds fixed node capacity for the sale day by a scheduled change [2].

<a id="sec-rollback"></a>

# Rollback and Launch Plan

There is no launch: the clusters run through the season. Changes stop at the freeze on 15 November, apart from the two conditions and emergency fixes [2].

- **The evening before the sale:** minimum web replicas raised to 24; quotas checked [1].
- **During the sale:** the platform on-call watches the order platform dashboard and the API server's latency and rejected requests.
- **If scaling lags:** engineers raise minimum replicas by a pipeline change approved by the incident commander [2].
- **If the API server slows:** the platform on-call scales down tools in the low-priority level first [3].

<a id="sec-sign_off"></a>

# Sign-off

<a id="tbl-signoff"></a>**Table 5.** Sign-off

| Role | Decision | Date |
| :--- | :--- | :--- |
| Kubernetes platform team lead | Go with conditions | 9 November 2027 |
| Order platform team lead | Go with conditions | 9 November 2027 |
| Security architecture | Go | 9 November 2027 |
| Head of digital commerce | Approved with the two conditions | 10 November 2027 |

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 11.6: Worked Example — Peak Day Autoscaling That Did Not Scale*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch11-workloads-scheduling-and-autoscaling.qmd
2. DocForge infrastructure engineering examples (2026). *A slow API server, an autoscaler that froze on sale day, and 228 clusters upgraded in ten weeks: illustrative assumptions (cases/cluster-operations/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 10.6: Worked Example — Diagnosing a Slow API Server*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch10-kubernetes-internals.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 11.2: Requests, Limits and Quality of Service*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch11-workloads-scheduling-and-autoscaling.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 11.5: Node Autoscaling*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch11-workloads-scheduling-and-autoscaling.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 11.1: Workload Resources*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch11-workloads-scheduling-and-autoscaling.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 10.1: The Control Plane*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch10-kubernetes-internals.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 10.4: Nodes and the Container Runtime*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch10-kubernetes-internals.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 11.3: Affinity, Taints and Topology*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch11-workloads-scheduling-and-autoscaling.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 11.4: Pod Autoscaling*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch11-workloads-scheduling-and-autoscaling.qmd
