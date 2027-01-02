# Incident Postmortem: Peak Day Autoscaling That Did Not Scale

*One metrics adapter replica, one consolidation, and 35 minutes at 24 pods*

2027-12-17
<a id="sec-summary"></a>

# Summary

On Saturday 4 December 2027 the retailer ran a one-day sale, with load expected at about three times a normal Saturday [1]. At 08:40 node consolidation replaced the node that held the single replica of the custom metrics adapter. The order platform's web autoscaler lost its only metric and kept the current count. For **35 minutes**, during the busiest morning of the month, web pods stayed at 24 [1].

Checkout latency reached 2.1 seconds at the 95th percentile, and about 3 % of checkouts were abandoned at the payment step [1]. Headroom was available the whole time; nothing asked for it [1]. At 09:15 an engineer switched the autoscaler to CPU, and web pods went from 24 to 52 in six minutes.

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 12m |
| Time to mitigate | Detected → Mitigated | 38m |
| Time to resolve | Mitigated → Resolved | 6d 7h 30m |
| Total duration | Started → Resolved | 6d 8h 20m |
| Impact duration | Started → Mitigated | 50m |

Mitigation is recorded when checkout latency returned below 800 ms; resolution when the adapter, autoscaler and consolidation changes were in place.

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

This review names roles and never people.

<a id="sec-impact"></a>

# Impact

<a id="tbl-impact"></a>**Table 2.** Impact

| Measure | Value |
| :--- | :--- |
| Web pods | Frozen at 24 from 08:40 to 09:15 [1] |
| Checkout latency, 95th percentile | Up to 2.1 seconds, against 800 ms [1] |
| Checkouts abandoned at the payment step | About 3 % during the window [1] |
| Other services | Basket and search slower; no errors [2] |

The sale's revenue for the day still exceeded the plan, because the window was short and early. The cost was the customers who left at payment and did not return [2].

<a id="sec-contributing_factors"></a>

# Contributing Factors

<a id="tbl-factors"></a>**Table 3.** Factors and the information available

| Factor | What the preparation assumed | What was true on 4 December |
| :--- | :--- | :--- |
| Metrics adapter | It runs like any add-on | One replica, no disruption budget, default priority [1] |
| Autoscaler | It scales on requests per second | Requests per second was its only metric; without it, it keeps the current count [1] |
| Consolidation | It saves cost at night and on quiet days | It ran on the busiest morning and moved the adapter's node [1] |
| Load test | The scaling path was tested a week earlier | It was, with the adapter running normally [1] |
| Readiness review | The scaling path was reviewed | Its review asked whether pods scale, not what they scale on [2] |

<a id="fig-freeze"></a>

![Node consolidation removes the node that holds the single metrics adapter replica. The replacement adapter pod starts on another node at once but fails its readiness check: on start it loads its metric series from the metrics backend, which times out under sale-day load, and the pod restarts with back-off. The pod autoscaler asks for requests per second, finds the metric missing and keeps 24 web pods while load rises. An engineer switches the autoscaler to CPU, and it raises web pods to 52 in six minutes.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: An autoscaler that kept its count

<a id="sec-root_causes"></a>

# Root Causes

**A single point on the scaling path.** The autoscaler was only as available as the adapter that fed it, and the adapter had one replica that nothing protected from disruption [1]. Any eviction, upgrade or node failure would have frozen scaling; consolidation happened to be the one that came.

**A failure that looks like stability.** When its only metric disappears, an autoscaler keeps its current count rather than guess [1]. That is a safe default on a quiet day and the wrong one at 08:40 on a sale day. With a second metric, it would have kept scaling on CPU.

<a id="sec-trigger"></a>

# Trigger

Node consolidation, enabled all year to remove under-used nodes, replaced the general pool node that held the adapter's pod [1]. Both open conditions of the readiness review had closed on time: the two order services had their disruption budgets by 19 November (RE-04), and headroom was raised to 25 % on 25 November (PE-02) [2]. Neither covered the adapter, a cluster add-on outside the order platform.

<a id="sec-resolution"></a>

# Resolution

At 09:15 an engineer switched the web autoscaler to CPU through a pipeline change approved by the incident commander; web pods reached 52 by 09:21 and checkout latency was below 800 ms by 09:30 [1] [2]. On 10 December the adapter moved to three replicas with a disruption budget and a higher priority class, every autoscaler gained CPU as a second metric, and consolidation was paused for the order platform until early January [1].

<a id="sec-detection"></a>

# Detection

The checkout latency alert paged at 08:52, twelve minutes after the freeze began [2]. The autoscaler had reported the missing metric from 08:41, but no alert watched that status (AS-04). Engineers first looked at nodes and quotas, which showed free capacity, and lost about ten minutes before reading the autoscaler's status [2].

<a id="sec-action_items"></a>

# Action Items

<a id="tbl-postmortem-actions"></a>**Table 4.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| AS-01 · Metrics adapter runs three replicas across zones with a disruption budget and a priority class above application pods; verified by draining the node of one replica in non-production | P0 · Prevent |
| AS-02 · Every pod autoscaler has CPU as a second metric so that it keeps scaling when a custom metric is missing; verified by a policy that rejects autoscalers with one custom metric only | P0 · Mitigate |
| AS-03 · Node consolidation paused for the order platform's node pools and the general pool that holds the scaling add-ons from mid-November to early January every year | P0 · Prevent |
| AS-04 · Alert when a pod autoscaler reports a missing metric for more than two minutes | P1 · Detect |
| AS-05 · Peak scaling tests remove one replica of every scaling dependency during the test | P1 · Process |
| AS-06 · Readiness review checklist asks for redundancy and disruption budgets of supporting components on the scaling path | P2 · Process |

<a id="tbl-postmortem-action-owners"></a>**Table 5.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| AS-01 | Kubernetes platform team lead | 2027-12-10 | Done | KP-611 |
| AS-02 | Order platform team lead | 2027-12-10 | Done | OP-388 |
| AS-03 | Kubernetes platform team lead | 2027-12-10 | Done | KP-612 |
| AS-04 | Kubernetes platform team lead | 2028-01-14 | Open | KP-618 |
| AS-05 | Kubernetes platform team lead | 2028-03-31 | Open | KP-620 |
| AS-06 | Kubernetes platform team lead | 2028-06-30 | Open | KP-624 |

<a id="sec-lessons_learned"></a>

# Lessons Learned

<a id="sec-went_well"></a>

## What went well

- Minimum replicas raised the evening before kept the web tier at 24 pods rather than the weekday minimum.
- The switch to CPU through the pipeline took minutes once the cause was clear.
- Headroom and quotas were in place, so pods started as soon as something asked.

<a id="sec-went_wrong"></a>

## What went wrong

- The scaling test exercised the path, not the failure of anything on it.
- The autoscaler's own status was not alerted on.
- A cost feature ran unchanged through the busiest morning of the year.

<a id="sec-got_lucky"></a>

## Where we got lucky

- The freeze began at 08:40, before the peak hour.
- CPU tracked load closely enough to be a usable second metric.

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 6.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| -12:40 2027-12-03 20:00+01:00 | Minimum web replicas raised to 24 for the sale; quotas checked | Change record |
| -0:40 08:00+01:00 | Sale opens; load rising towards three times a normal Saturday | Order platform dashboard |
| +0:00 08:40+01:00 | Node consolidation replaces the general pool node that holds the single metrics adapter replica; the replacement pod starts on another node but times out loading its series from the busy metrics backend and restarts with back-off | Cluster events |
| +0:01 08:41+01:00 | The pod autoscaler reports the requests-per-second metric missing and keeps 24 web pods | Cluster events |
| +0:12 08:52+01:00 | Checkout latency at the 95th percentile passes 1 second; the order platform on-call is paged | Alerting |
| +0:22 09:02+01:00 | Platform on-call joins; nodes and quotas show free headroom; checkout latency 2.1 seconds | Incident channel |
| +0:30 09:10+01:00 | The autoscaler's status shows the missing metric; the adapter pod is still restarting and not ready | Incident channel |
| +0:35 09:15+01:00 | An engineer switches the web autoscaler to CPU by a pipeline change approved by the incident commander | Change record |
| +0:41 09:21+01:00 | Web pods at 52 | Cluster events |
| +0:50 09:30+01:00 | Checkout latency back below 800 ms | Order platform dashboard |
| +0:54 09:34+01:00 | The metrics adapter replica ready after a slower start completes | Cluster events |
| +152:20 2027-12-10 17:00+01:00 | Adapter at three replicas with a disruption budget and priority class; CPU as a second metric on every autoscaler; consolidation paused for the order platform until 7 January | Change record |

<a id="sec-supporting_information"></a>

# Supporting Information

- *Production Readiness Review: The Shared Clusters for the Peak Season of 2027*: the scaling path as reviewed.
- *Roadmap: The Cluster Fleet in 2028*, in preparation: the consolidation pause and the scaling checks for the next peak.
- The autoscaler events, the adapter pod's history and the checkout latency series are kept with the incident record.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 11.6: Worked Example — Peak Day Autoscaling That Did Not Scale*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch11-workloads-scheduling-and-autoscaling.qmd
2. DocForge infrastructure engineering examples (2026). *A slow API server, an autoscaler that froze on sale day, and 228 clusters upgraded in ten weeks: illustrative assumptions (cases/cluster-operations/assumptions.yaml)*.
