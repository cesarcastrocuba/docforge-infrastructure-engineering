---
title: "Incident Postmortem: Two Accounts in One Address Range"
subtitle: "The first month of account vending, and a free range read twice"
doc_type: "postmortem"
incident_id: "CF-2026-04"
service: "Account vending pipeline of the landing zone repository"
severity: "sev3"
status: "final"
authors:
  - "Cloud foundation team lead"
  - "Network team lead"
date: "2026-04-30"
started: "2026-04-14T10:16:00+02:00"
detected: "2026-04-14T10:45:00+02:00"
mitigated: "2026-04-14T11:20:00+02:00"
resolved: "2026-04-28T17:00:00+02:00"
language: "en"
diagram_style: outline
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.0.0"
  status: "Final"
  owner: "Cloud foundation team lead"
  reviewers:
    - "Network team lead"
    - "Order platform team lead"
    - "Head of cloud platform"
  approvers:
    - "Head of infrastructure"
---

# Summary {#sec-summary}

On Tuesday 14 April 2026, two account vending requests were approved two minutes apart. Both pipeline runs read the same free range from the address spreadsheet that vending used before the address management system was connected, and both gave their account that range [@iac-handbook-6-6] [@iac-assumptions]. The first account attached to the transit hub. The second could not, because its routes overlapped the first [@iac-handbook-6-6].

No production service was affected. The second account, a test account for the supplier portal, was ready a day late, and four other requests waited two weeks while vending was paused [@iac-assumptions]. Vending now reserves ranges through the address management system's API, which reserves atomically, and runs one request at a time [@iac-handbook-6-6].

<!-- postmortem-metrics -->

Mitigation is recorded when vending was paused and the range marked used; resolution when the pipeline reserved ranges through the API. The impact duration of 1 h 4 min runs from the failure to containment. The service impact was the vending pause, from 11:20 on 14 April to 17:00 on 28 April.

<!-- standards -->

This review names roles and never people.

# Impact {#sec-impact}

| Measure | Value |
| :--- | :--- |
| Accounts with overlapping ranges | 2: order archive production and supplier portal test [@iac-assumptions] |
| Production impact | None; the order archive account had no workloads yet |
| Delay | Supplier portal test account ready on 15 April instead of 14 April; four queued requests released on 28 April instead of within the day [@iac-assumptions] |
| Rework | The second account's empty network destroyed and recreated |

: Impact {#tbl-impact}

The harm was small because the overlap was found at the hub attachment, before any workload ran. Had both accounts attached, for instance to different hubs, the overlap would have appeared later as traffic routed to the wrong account.

# Contributing Factors {#sec-contributing_factors}

| Factor | What the design assumed | What was true on 14 April |
| :--- | :--- | :--- |
| Address source | The address management system reserves ranges | It was bought but not yet connected; the pipeline read the network team's shared spreadsheet through its API [@iac-handbook-6-6] [@iac-assumptions] |
| Concurrency | Requests arrive a few a month, one at a time | Vending had opened that month; six requests had waited for it and were approved in one morning [@iac-assumptions] |
| Reservation | Reading a free range reserves it | Reading a row changed nothing; a person marked the range used by hand after each run [@iac-assumptions] |
| Checks before creation | The hub rejects overlaps | It did, but only at attachment, after the account and its network existed [@iac-assumptions] |

: Factors and the information available {#tbl-factors}

```diagram
type: sequence
id: fig-race
title: "Two runs, one free range"
alt: "Pipeline run 1 and pipeline run 2 both read the address spreadsheet within the same minute and both receive the same first free /23. Run 1 creates its account and attaches its spoke to the transit hub, which accepts it. Run 2 creates its account with the same range; the transit hub rejects the attachment because the routes overlap, and run 2 stops."
participants:
  - id: r1
    kind: container
    label: Run 1, order archive
  - id: r2
    kind: container
    label: Run 2, supplier portal test
  - id: file
    kind: database
    label: Address spreadsheet
  - id: hub
    kind: container
    label: Transit hub
messages:
  - from: r1
    to: file
    label: Read first free /23
  - from: r2
    to: file
    label: Read first free /23
  - from: file
    to: r1
    label: First free /23
    kind: reply
  - from: file
    to: r2
    label: Same range for both
    kind: reply
  - from: r1
    to: hub
    label: Account created; attach spoke
  - from: hub
    to: r1
    label: Attached
    kind: reply
  - from: r2
    to: hub
    label: Account created, same range; attach spoke
  - from: hub
    to: r2
    label: Rejected, routes overlap
    kind: reply
```

# Root Causes {#sec-root_causes}

**A read that was not a reservation.** The pipeline treated the first free range in the spreadsheet as its own. Nothing recorded that it had taken the range until a person updated the spreadsheet after the run [@iac-handbook-6-6]. Any two runs close enough together would take the same range; the first busy morning made them close enough.

**A temporary shortcut that outlived its plan.** Vending was built in the first quarter of 2026 against the spreadsheet so that it could open in April, with the address management system to follow in May [@iac-assumptions]. The design note named the risk of concurrent runs and judged it unlikely at a few requests a month. It did not foresee the queue of requests waiting for vending to open.

# Trigger {#sec-trigger}

Two approvals at 10:12 and 10:14, from a queue of six requests that had waited for vending to open [@iac-assumptions].

# Resolution {#sec-resolution}

The cloud foundation on-call engineer paused vending at 11:20, and the network team marked the range used. The next day the supplier portal test account's empty network was destroyed and recreated in a range the network team reserved by hand [@iac-assumptions]. On 27 April the network team loaded every existing spoke range from the hubs' route tables into the address management system [@iac-assumptions]. On 28 April the pipeline began to reserve ranges through the address management system's API, in one atomic call, and runs were serialized; the four held requests were then released [@iac-handbook-6-6].

# Detection {#sec-detection}

The pipeline failed loudly: the hub attachment error named the overlapping route. The on-call engineer read it seven minutes after the failure and found the same range in both accounts at once; vending was paused 35 minutes later, once the queued requests had been checked [@iac-assumptions]. No alert covered overlapping ranges before an attachment; action AV-03 adds a plan policy that checks before the account is created.

# Action Items {#sec-action_items}

<!-- postmortem-actions -->

# Lessons Learned {#sec-lessons_learned}

## What went well {#sec-went_well}

- The hub refused the overlapping attachment instead of accepting a route that would have split traffic between two accounts.
- The pipeline stopped at the first error and left the second account empty, so the repair destroyed nothing that mattered.
- The network team found no other overlap when it compared the spreadsheet with the hubs' route tables.

## What went wrong {#sec-went_wrong}

- A shortcut meant for a few weeks shared an automated pipeline with a manual spreadsheet.
- Six waiting requests turned the first morning of vending into its busiest.
- The check for overlaps came after the account was created, not before.

## Where we got lucky {#sec-got_lucky}

- The first account had no workloads yet; the order archive is due to move in during May.
- Both runs targeted the same hub, which detected the overlap at once.

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

- *Operating Model: Infrastructure as Products*: account vending as the cloud foundation team's first automation target.
- *Migration Plan: Bringing 31 Cloud Accounts into Code*: the accounts that existed before vending.
- The pipeline logs of both runs and the hub's attachment error are kept with the incident record.
