---
title: "Production Readiness Review: The Shared Clusters for the Peak Season of 2027"
subtitle: "Control plane, tenancy, scaling and headroom of six regional clusters, four months after the API server slowed"
doc_type: "readiness"
service: "Shared production clusters of both EU regions and the order platform's workloads on them"
review_date: "2027-11-09"
launch_date: "2027-11-26"
decision: "go-with-conditions"
reviewers:
  - "Kubernetes platform team lead"
  - "Order platform team lead"
  - "Cloud and network architect, order platform"
  - "Security architecture"
language: "en"
date: "2027-11-09"
diagram_style: outline
data:
  checklist: "data/checklist.csv"
document_control:
  version: "1.0.0"
  status: "Reviewed"
  owner: "Kubernetes platform team lead"
  reviewers:
    - "Order platform team lead"
    - "Security architecture"
  approvers:
    - "Head of digital commerce"
---

# Summary and Decision {#sec-summary_and_decision}

The panel recommends **go with conditions** for the peak season that starts with Black Friday on 26 November 2027 and includes the one-day sale on Saturday 4 December [@co-handbook-11-6] [@co-assumptions]. The fixes from the slow API server of July are in place, every namespace has requests, limits and a quota, and the scaling path passed its test at three times a normal Saturday [@co-handbook-10-6] [@co-handbook-11-2] [@co-assumptions].

Two conditions remain: disruption budgets and priority classes for two order services, and the December headroom of 25 % [@co-handbook-11-5]. Both have owners and dates before the start. The statuses beyond the handbook's facts are illustrative [@co-assumptions].

<!-- standards -->

# Go/No-Go Rule {#sec-go_no_go}

- **Go** if every `high` and `medium` item is `met`.
- **Go with conditions** if the open `high` items have an owner and a date before 26 November and a fallback if they slip.
- **No-go** if a `high` item has no owner, or if the control plane fixes of July are not in place in both regions.

# Scope and Service Description {#sec-scope_and_service}

The review covers the two shared production clusters, one per EU region, and the order platform's workloads on them. The order platform's database, network limits and edge belong to its own review [@co-assumptions]. The shared clusters run about 180 services from 14 delivery teams on a managed Kubernetes service, with control plane metrics and audit logs in the central platform [@co-handbook-11-1] [@co-handbook-10-1].

| Item | November 2027 |
| :--- | :--- |
| Objects in the primary production cluster | About 120,000, down from 210,000 [@co-handbook-10-6] |
| Node memory reserved for the system | About 8 % [@co-handbook-10-4] |
| Default zone spread | Deployments with more than two replicas [@co-handbook-11-3] |
| Node scaling | About seven minutes to add a node [@co-handbook-11-5] |
| Headroom | 10 % in placeholder pods, 25 % planned for December [@co-handbook-11-5] |

: The clusters under review {#tbl-clusters}

# Review Method {#sec-review_method}

The panel walked the checklist with evidence from the clusters, not from documents. Each item was shown on a cluster or in a test record [@co-assumptions].

## The July slowdown, closed {#sec-slowdown}

On 13 July 2027 the primary production cluster became slow: syncs timed out, deployments took minutes to start, and API latency at the 99th percentile rose from about 0.3 to about 4 seconds [@co-handbook-10-6] [@co-assumptions]. The audit log showed a cost-reporting tool, installed two days earlier, listing all pods and config maps in every namespace every 30 seconds without watches; it shared the default priority level with GitOps agents and controllers and starved them [@co-handbook-10-6]. Scaling it to zero brought latency back within ten minutes.

| Signal | Normal | 13 July |
| :--- | :--- | :--- |
| API latency, 99th percentile | About 0.3 s | About 4 s |
| List requests per minute | About 900 | About 14,000 |
| Requests rejected by fairness rules | Near zero | About 2,000 a minute |

: The signals of the slowdown [@co-handbook-10-6] {#tbl-slowdown}

Three fixes followed, and the panel checked each: reporting and inventory tools in their own low-priority level, the vendor's watch-based mode, and a load test plus API review for every new controller or tool (OE-01, OE-02). Events and old replica sets were cleaned, cutting objects to about 120,000 (OE-03) [@co-handbook-10-6].

## Scaling for the sale {#sec-scaling}

The order platform's web pods scale on requests per second through a custom metrics adapter, and its workers on queue depth [@co-handbook-11-4]. The night before the sale the teams raise minimum replicas; the cluster keeps 25 % headroom for December [@co-handbook-11-6]. @fig-scaling shows the path the panel reviewed.

```diagram
type: sequence
id: fig-scaling
title: "How web pods follow load, as reviewed"
alt: "Requests reach the web pods. The metrics adapter reads requests per second and serves them to the pod autoscaler. The autoscaler raises the number of web pods. When pods cannot be placed, the scheduler preempts the placeholder pods that hold the headroom, and the node autoscaler adds nodes for the displaced placeholders in about seven minutes."
participants:
  - id: web
    kind: container
    label: Web pods
  - id: adapter
    kind: container
    label: Metrics adapter
  - id: hpa
    kind: container
    label: Pod autoscaler
  - id: nodes
    kind: container
    label: Node autoscaler
messages:
  - from: web
    to: adapter
    label: Requests per second, via metrics
  - from: hpa
    to: adapter
    label: Fetch custom metric
  - from: hpa
    to: web
    label: Raise replicas
  - from: nodes
    to: web
    label: Headroom, then new nodes in about 7 min
```

The scaling test of 2 November ran at three times a normal Saturday, the expected sale load, and the web pods followed it (PE-01) [@co-assumptions]. A second run is planned for the week before the sale.

# Results by Pillar {#sec-results_by_pillar}

<!-- readiness-summary -->

# Open Items and Conditions {#sec-open_items}

<!-- readiness-open-items -->

If RE-04 slips, the two order services keep their current replicas and the freeze applies to them unchanged. If PE-02 slips, the platform team adds fixed node capacity for the sale day by a scheduled change [@co-assumptions].

# Rollback and Launch Plan {#sec-rollback}

There is no launch: the clusters run through the season. Changes stop at the freeze on 15 November, apart from the two conditions and emergency fixes [@co-assumptions].

- **The evening before the sale:** minimum web replicas raised to 24; quotas checked [@co-handbook-11-6].
- **During the sale:** the platform on-call watches the order platform dashboard and the API server's latency and rejected requests.
- **If scaling lags:** engineers raise minimum replicas by a pipeline change approved by the incident commander [@co-assumptions].
- **If the API server slows:** the platform on-call scales down tools in the low-priority level first [@co-handbook-10-6].

# Sign-off {#sec-sign_off}

| Role | Decision | Date |
| :--- | :--- | :--- |
| Kubernetes platform team lead | Go with conditions | 9 November 2027 |
| Order platform team lead | Go with conditions | 9 November 2027 |
| Security architecture | Go | 9 November 2027 |
| Head of digital commerce | Approved with the two conditions | 10 November 2027 |

: Sign-off {#tbl-signoff}
