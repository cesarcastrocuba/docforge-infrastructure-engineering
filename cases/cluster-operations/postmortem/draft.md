---
title: "Incident Postmortem: Peak Day Autoscaling That Did Not Scale"
subtitle: "One metrics adapter replica, one consolidation, and 35 minutes at 24 pods"
doc_type: "postmortem"
incident_id: "KP-2027-12"
service: "Order platform web tier on the shared production cluster of the primary region"
severity: "sev2"
status: "final"
authors:
  - "Kubernetes platform team lead"
  - "Order platform team lead"
date: "2027-12-17"
started: "2027-12-04T08:40:00+01:00"
detected: "2027-12-04T08:52:00+01:00"
mitigated: "2027-12-04T09:30:00+01:00"
resolved: "2027-12-10T17:00:00+01:00"
language: "en"
diagram_style: outline
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.0.0"
  status: "Final"
  owner: "Kubernetes platform team lead"
  reviewers:
    - "Order platform team lead"
    - "Cloud and network architect, order platform"
    - "Head of digital commerce"
  approvers:
    - "Head of infrastructure"
---

# Summary {#sec-summary}

On Saturday 4 December 2027 the retailer ran a one-day sale, with load expected at about three times a normal Saturday [@co-handbook-11-6]. At 08:40 node consolidation replaced the node that held the single replica of the custom metrics adapter. The order platform's web autoscaler lost its only metric and kept the current count. For **35 minutes**, during the busiest morning of the month, web pods stayed at 24 [@co-handbook-11-6].

Checkout latency reached 2.1 seconds at the 95th percentile, and about 3 % of checkouts were abandoned at the payment step [@co-handbook-11-6]. Headroom was available the whole time; nothing asked for it [@co-handbook-11-6]. At 09:15 an engineer switched the autoscaler to CPU, and web pods went from 24 to 52 in six minutes.

<!-- postmortem-metrics -->

Mitigation is recorded when checkout latency returned below 800 ms; resolution when the adapter, autoscaler and consolidation changes were in place.

<!-- standards -->

This review names roles and never people.

# Impact {#sec-impact}

| Measure | Value |
| :--- | :--- |
| Web pods | Frozen at 24 from 08:40 to 09:15 [@co-handbook-11-6] |
| Checkout latency, 95th percentile | Up to 2.1 seconds, against 800 ms [@co-handbook-11-6] |
| Checkouts abandoned at the payment step | About 3 % during the window [@co-handbook-11-6] |
| Other services | Basket and search slower; no errors [@co-assumptions] |

: Impact {#tbl-impact}

The sale's revenue for the day still exceeded the plan, because the window was short and early. The cost was the customers who left at payment and did not return [@co-assumptions].

# Contributing Factors {#sec-contributing_factors}

| Factor | What the preparation assumed | What was true on 4 December |
| :--- | :--- | :--- |
| Metrics adapter | It runs like any add-on | One replica, no disruption budget, default priority [@co-handbook-11-6] |
| Autoscaler | It scales on requests per second | Requests per second was its only metric; without it, it keeps the current count [@co-handbook-11-6] |
| Consolidation | It saves cost at night and on quiet days | It ran on the busiest morning and moved the adapter's node [@co-handbook-11-6] |
| Load test | The scaling path was tested a week earlier | It was, with the adapter running normally [@co-handbook-11-6] |
| Readiness review | The scaling path was reviewed | Its review asked whether pods scale, not what they scale on [@co-assumptions] |

: Factors and the information available {#tbl-factors}

```diagram
type: sequence
id: fig-freeze
title: "An autoscaler that kept its count"
alt: "Node consolidation removes the node that holds the single metrics adapter replica. The replacement adapter pod starts on another node at once but fails its readiness check: on start it loads its metric series from the metrics backend, which times out under sale-day load, and the pod restarts with back-off. The pod autoscaler asks for requests per second, finds the metric missing and keeps 24 web pods while load rises. An engineer switches the autoscaler to CPU, and it raises web pods to 52 in six minutes."
participants:
  - id: cons
    kind: container
    label: Node consolidation
  - id: adapter
    kind: container
    label: Metrics adapter, one replica
  - id: hpa
    kind: container
    label: Web pod autoscaler
  - id: web
    kind: container
    label: Web pods
messages:
  - from: cons
    to: adapter
    label: Pod moved, not ready
  - from: hpa
    to: adapter
    label: Requests per second?
  - from: adapter
    to: hpa
    label: Missing
    kind: reply
  - from: hpa
    to: web
    label: Keep 24 for 35 minutes
  - from: hpa
    to: web
    label: On CPU at 09:15, 52 in 6 minutes
```

# Root Causes {#sec-root_causes}

**A single point on the scaling path.** The autoscaler was only as available as the adapter that fed it, and the adapter had one replica that nothing protected from disruption [@co-handbook-11-6]. Any eviction, upgrade or node failure would have frozen scaling; consolidation happened to be the one that came.

**A failure that looks like stability.** When its only metric disappears, an autoscaler keeps its current count rather than guess [@co-handbook-11-6]. That is a safe default on a quiet day and the wrong one at 08:40 on a sale day. With a second metric, it would have kept scaling on CPU.

# Trigger {#sec-trigger}

Node consolidation, enabled all year to remove under-used nodes, replaced the general pool node that held the adapter's pod [@co-handbook-11-6]. Both open conditions of the readiness review had closed on time: the two order services had their disruption budgets by 19 November (RE-04), and headroom was raised to 25 % on 25 November (PE-02) [@co-assumptions]. Neither covered the adapter, a cluster add-on outside the order platform.

# Resolution {#sec-resolution}

At 09:15 an engineer switched the web autoscaler to CPU through a pipeline change approved by the incident commander; web pods reached 52 by 09:21 and checkout latency was below 800 ms by 09:30 [@co-handbook-11-6] [@co-assumptions]. On 10 December the adapter moved to three replicas with a disruption budget and a higher priority class, every autoscaler gained CPU as a second metric, and consolidation was paused for the order platform until early January [@co-handbook-11-6].

# Detection {#sec-detection}

The checkout latency alert paged at 08:52, twelve minutes after the freeze began [@co-assumptions]. The autoscaler had reported the missing metric from 08:41, but no alert watched that status (AS-04). Engineers first looked at nodes and quotas, which showed free capacity, and lost about ten minutes before reading the autoscaler's status [@co-assumptions].

# Action Items {#sec-action_items}

<!-- postmortem-actions -->

# Lessons Learned {#sec-lessons_learned}

## What went well {#sec-went_well}

- Minimum replicas raised the evening before kept the web tier at 24 pods rather than the weekday minimum.
- The switch to CPU through the pipeline took minutes once the cause was clear.
- Headroom and quotas were in place, so pods started as soon as something asked.

## What went wrong {#sec-went_wrong}

- The scaling test exercised the path, not the failure of anything on it.
- The autoscaler's own status was not alerted on.
- A cost feature ran unchanged through the busiest morning of the year.

## Where we got lucky {#sec-got_lucky}

- The freeze began at 08:40, before the peak hour.
- CPU tracked load closely enough to be a usable second metric.

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

- *Production Readiness Review: The Shared Clusters for the Peak Season of 2027*: the scaling path as reviewed.
- *Roadmap: The Cluster Fleet in 2028*, in preparation: the consolidation pause and the scaling checks for the next peak.
- The autoscaler events, the adapter pod's history and the checkout latency series are kept with the incident record.
