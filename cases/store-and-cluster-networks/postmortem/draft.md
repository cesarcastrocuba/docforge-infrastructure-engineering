---
title: "Incident Postmortem: The Store That Lost Its Payments at Noon"
subtitle: "A camera upload, a port that moved, and a quality-of-service policy that trusted port numbers"
doc_type: "postmortem"
incident_id: "NET-2028-05"
service: "Card payments in one large store"
severity: "sev3"
status: "final"
authors:
  - "Network team lead"
  - "Payment team lead"
date: "2028-06-16"
started: "2028-04-24T12:02:00+02:00"
detected: "2028-05-08T13:30:00+02:00"
mitigated: "2028-05-11T02:00:00+02:00"
resolved: "2028-06-09T17:00:00+02:00"
language: "en"
diagram_style: outline
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.0.0"
  status: "Final"
  owner: "Network team lead"
  reviewers:
    - "Payment team lead"
    - "Facilities lead"
    - "Store and edge team lead"
  approvers:
    - "Head of infrastructure"
---

# Summary {#sec-summary}

In May 2028 one large store reported that card payments failed for about 15 minutes most days around noon. Terminals fell back to offline limits, and some customers left [@net-handbook-18-6]. Other stores in the same city were fine. The store's synthetic tests showed loss to the payment processor at those times [@net-handbook-18-6].

A new camera system, installed by the facilities team in April, uploaded its recordings to its cloud service at noon at about 180 Mbit/s and filled the store's fibre [@net-handbook-18-6]. The store's quality-of-service policy classified payment traffic by port, and new terminal firmware had moved payments to another port, so payments sat in the default class with the upload [@net-handbook-18-6]. The template now classifies payments by application signature and destination, and camera uploads run at 02:00 with a rate limit [@net-handbook-18-6].

<!-- postmortem-metrics -->

The incident starts at the first loss in the synthetic test history and is detected at the store manager's report. Mitigation is recorded when the store's uploads moved to the night; resolution when the template and the alert were live in every store.

<!-- standards -->

This review names roles and never people.

# Impact {#sec-impact}

| Measure | Value |
| :--- | :--- |
| Stores affected | One large store [@net-handbook-18-6] |
| Window | About 12:00 to 12:20 on most weekdays, for about two weeks [@net-handbook-18-6] [@net-assumptions] |
| Payment loss at the worst minute | About 6 % [@net-handbook-18-6] |
| Effect on customers | Terminals on offline limits; payments above the limits declined; some customers left [@net-handbook-18-6] |
| Exposure | The same firmware in 60 stores; the camera system due in 80 more that quarter [@net-handbook-18-6] |

: Impact {#tbl-impact}

The harm in one store was small. The exposure was not: without the fix, noon payment failures would have spread with every camera installation [@net-handbook-18-6].

# Contributing Factors {#sec-contributing_factors}

| Factor | What the design assumed | What was true in May 2028 |
| :--- | :--- | :--- |
| Classification | Payment traffic is recognized by its port | New terminal firmware had moved payments to another port [@net-handbook-18-6] |
| New devices | Store devices are reviewed by the network team | Facilities installed the camera system through its own supplier [@net-handbook-18-6] |
| Bandwidth | Store links have room at midday | A store link at about 35 % rose to 100 % for 20 minutes [@net-handbook-18-6] |
| Detection | The synthetic payment test alerts on loss | It recorded loss but had no alert threshold [@net-assumptions] |

: Factors and the information available {#tbl-factors}

| Time | Fibre link use | Largest flow | Payment loss |
| :--- | :--- | :--- | :--- |
| 11:55 | 35 % | Normal mix | 0 % |
| 12:02 | 100 % | Camera system upload, about 180 Mbit/s | 6 % |
| 12:18 | 100 % | Camera system upload | 4 % |
| 12:24 | 40 % | Normal mix | 0 % |

: The store's link on 9 May [@net-handbook-18-6] {#tbl-link}

```diagram
type: sequence
id: fig-queue
title: "Payments behind a camera upload"
alt: "At noon the camera system starts uploading recordings to its cloud service at about 180 Mbit/s through the store router. The payment terminal sends a payment on its new port. The router's policy does not recognize the port and puts the payment in the default class with the upload. The fibre link is full, packets in the default class are dropped, and the terminal falls back to offline limits."
participants:
  - id: cam
    kind: container
    label: Camera system
  - id: term
    kind: container
    label: Payment terminal
  - id: router
    kind: container
    label: Store router
  - id: proc
    kind: container
    label: Payment processor
messages:
  - from: cam
    to: router
    label: Upload at noon, about 180 Mbit/s
  - from: term
    to: router
    label: Payment on the new port
  - from: router
    to: proc
    label: Default class, behind the upload
  - from: router
    to: term
    label: Packets dropped; offline limits
    kind: reply
```

# Root Causes {#sec-root_causes}

**Classification by port number.** A port says where traffic is going on a host, not what it is. When the terminal vendor moved payments to another port, the store's policy stopped recognizing them, and nothing told anyone [@net-handbook-18-6]. Classification by application signature and destination survives such a change.

**Devices that bypass the network team.** The camera system was a facilities project with its own supplier. Its schedule and bandwidth were never compared with the store's link [@net-handbook-18-6].

# Trigger {#sec-trigger}

The camera system's daily upload at noon, from its installation in April 2028 [@net-handbook-18-6].

# Resolution {#sec-resolution}

The network team followed its troubleshooting template: symptom, scope, layers checked, hypotheses, tests and result [@net-handbook-18-3]. Scope narrowed the fault to one store, weekdays, 12:00 to 12:20. One-minute link metrics showed the fibre at 100 % in that window, and flow records from the store router showed what filled it [@net-handbook-18-6] [@net-handbook-18-2]. Facilities moved the store's camera uploads to 02:00 with a rate limit, and noon payments recovered the next day [@net-handbook-18-6] [@net-assumptions].

# Detection {#sec-detection}

The synthetic payment test, which runs every minute from every store, had recorded loss at noon for two weeks before the store manager called [@net-handbook-18-1] [@net-assumptions]. It had no alert threshold. Action NP-04 adds an alert at 2 % loss in every store [@net-handbook-18-6].

# Action Items {#sec-action_items}

<!-- postmortem-actions -->

# Lessons Learned {#sec-lessons_learned}

## What went well {#sec-went_well}

- The troubleshooting template took the team from a vague report to the cause in a day.
- Flow records from the store router named the upload at once.
- Terminals fell back to offline limits, so most customers could still pay.

## What went wrong {#sec-went_wrong}

- The synthetic test saw the loss for two weeks and told no one.
- A policy that trusted port numbers broke silently with a firmware update.
- A device that shares the store's links was installed without a network review.

## Where we got lucky {#sec-got_lucky}

- The upload ran at a fixed time, which made the pattern easy to see.
- The camera rollout had reached one store when the fault was found, not 80.

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

- *Low-Level Design: Store Connectivity to the Hubs*: the payment traffic class in the store template (SC-06).
- The fault record, the link metrics and the flow records of 9 May are kept with the incident record.
