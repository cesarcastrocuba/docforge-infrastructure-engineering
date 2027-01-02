# Incident Postmortem: Two Accounts in One Address Range

*The first month of account vending, and a free range read twice*

2026-04-30
<a id="sec-summary"></a>

# Summary

On Tuesday 14 April 2026, two account vending requests were approved two minutes apart. Both pipeline runs read the same free range from the address spreadsheet that vending used before the address management system was connected, and both gave their account that range [1] [2]. The first account attached to the transit hub. The second could not, because its routes overlapped the first [1].

No production service was affected. The second account, a test account for the supplier portal, was ready a day late, and four other requests waited two weeks while vending was paused [2]. Vending now reserves ranges through the address management system's API, which reserves atomically, and runs one request at a time [1].

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 29m |
| Time to mitigate | Detected → Mitigated | 35m |
| Time to resolve | Mitigated → Resolved | 14d 5h 40m |
| Total duration | Started → Resolved | 14d 6h 44m |
| Impact duration | Started → Mitigated | 1h 4m |

Mitigation is recorded when vending was paused and the range marked used; resolution when the pipeline reserved ranges through the API. The impact duration of 1 h 4 min runs from the failure to containment. The service impact was the vending pause, from 11:20 on 14 April to 17:00 on 28 April.

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

This review names roles and never people.

<a id="sec-impact"></a>

# Impact

<a id="tbl-impact"></a>**Table 2.** Impact

| Measure | Value |
| :--- | :--- |
| Accounts with overlapping ranges | 2: order archive production and supplier portal test [2] |
| Production impact | None; the order archive account had no workloads yet |
| Delay | Supplier portal test account ready on 15 April instead of 14 April; four queued requests released on 28 April instead of within the day [2] |
| Rework | The second account's empty network destroyed and recreated |

The harm was small because the overlap was found at the hub attachment, before any workload ran. Had both accounts attached, for instance to different hubs, the overlap would have appeared later as traffic routed to the wrong account.

<a id="sec-contributing_factors"></a>

# Contributing Factors

<a id="tbl-factors"></a>**Table 3.** Factors and the information available

| Factor | What the design assumed | What was true on 14 April |
| :--- | :--- | :--- |
| Address source | The address management system reserves ranges | It was bought but not yet connected; the pipeline read the network team's shared spreadsheet through its API [1] [2] |
| Concurrency | Requests arrive a few a month, one at a time | Vending had opened that month; six requests had waited for it and were approved in one morning [2] |
| Reservation | Reading a free range reserves it | Reading a row changed nothing; a person marked the range used by hand after each run [2] |
| Checks before creation | The hub rejects overlaps | It did, but only at attachment, after the account and its network existed [2] |

<a id="fig-race"></a>

![Pipeline run 1 and pipeline run 2 both read the address spreadsheet within the same minute and both receive the same first free /23. Run 1 creates its account and attaches its spoke to the transit hub, which accepts it. Run 2 creates its account with the same range; the transit hub rejects the attachment because the routes overlap, and run 2 stops.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: Two runs, one free range

<a id="sec-root_causes"></a>

# Root Causes

**A read that was not a reservation.** The pipeline treated the first free range in the spreadsheet as its own. Nothing recorded that it had taken the range until a person updated the spreadsheet after the run [1]. Any two runs close enough together would take the same range; the first busy morning made them close enough.

**A temporary shortcut that outlived its plan.** Vending was built in the first quarter of 2026 against the spreadsheet so that it could open in April, with the address management system to follow in May [2]. The design note named the risk of concurrent runs and judged it unlikely at a few requests a month. It did not foresee the queue of requests waiting for vending to open.

<a id="sec-trigger"></a>

# Trigger

Two approvals at 10:12 and 10:14, from a queue of six requests that had waited for vending to open [2].

<a id="sec-resolution"></a>

# Resolution

The cloud foundation on-call engineer paused vending at 11:20, and the network team marked the range used. The next day the supplier portal test account's empty network was destroyed and recreated in a range the network team reserved by hand [2]. On 27 April the network team loaded every existing spoke range from the hubs' route tables into the address management system [2]. On 28 April the pipeline began to reserve ranges through the address management system's API, in one atomic call, and runs were serialized; the four held requests were then released [1].

<a id="sec-detection"></a>

# Detection

The pipeline failed loudly: the hub attachment error named the overlapping route. The on-call engineer read it seven minutes after the failure and found the same range in both accounts at once; vending was paused 35 minutes later, once the queued requests had been checked [2]. No alert covered overlapping ranges before an attachment; action AV-03 adds a plan policy that checks before the account is created.

<a id="sec-action_items"></a>

# Action Items

<a id="tbl-postmortem-actions"></a>**Table 4.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| AV-01 · Pipeline reserves each range through the address management system's API in one atomic call; verified by two test runs started in the same second | P0 · Prevent |
| AV-02 · Vending runs serialized with a lock in the pipeline; a second run waits until the first releases it | P0 · Prevent |
| AV-04 · All existing spoke ranges loaded into the address management system from the hubs' route tables before the pipeline reserves through its API | P0 · Process |
| AV-03 · Hub attachment checked by a plan policy for overlapping routes before the account is created; verified with an overlapping test request | P1 · Detect |
| AV-05 · Vending runbook lists what to do when a run fails half way: which resources to keep and which to destroy | P2 · Process |
| AV-06 · Address spreadsheet retired; ranges reserved by hand go through the address management system too | P2 · Process |

<a id="tbl-postmortem-action-owners"></a>**Table 5.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| AV-01 | Cloud foundation team lead | 2026-04-28 | Done | CF-118 |
| AV-02 | Cloud foundation team lead | 2026-04-28 | Done | CF-119 |
| AV-04 | Network team lead | 2026-04-27 | Done | NET-208 |
| AV-03 | Network team lead | 2026-05-29 | Open | NET-207 |
| AV-05 | Cloud foundation team lead | 2026-06-12 | Open | CF-124 |
| AV-06 | Network team lead | 2026-05-29 | Open | NET-209 |

<a id="sec-lessons_learned"></a>

# Lessons Learned

<a id="sec-went_well"></a>

## What went well

- The hub refused the overlapping attachment instead of accepting a route that would have split traffic between two accounts.
- The pipeline stopped at the first error and left the second account empty, so the repair destroyed nothing that mattered.
- The network team found no other overlap when it compared the spreadsheet with the hubs' route tables.

<a id="sec-went_wrong"></a>

## What went wrong

- A shortcut meant for a few weeks shared an automated pipeline with a manual spreadsheet.
- Six waiting requests turned the first morning of vending into its busiest.
- The check for overlaps came after the account was created, not before.

<a id="sec-got_lucky"></a>

## Where we got lucky

- The first account had no workloads yet; the order archive is due to move in during May.
- Both runs targeted the same hub, which detected the overlap at once.

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 6.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| -0:04 10:12+02:00 | Vending request for the order archive production account approved by the requester's manager and the cloud foundation team; pipeline run 1 starts | Pipeline log |
| -0:02 10:14+02:00 | Vending request for the supplier portal test account approved; pipeline run 2 starts | Pipeline log |
| +0:00 10:16+02:00 | Both runs read the address spreadsheet and take the first free /23 in the primary region's spoke block | Pipeline log |
| +0:15 10:31+02:00 | Run 1 creates the order archive account and attaches its spoke to the transit hub | Pipeline log |
| +0:22 10:38+02:00 | Run 2 creates the supplier portal test account; hub attachment fails because the route overlaps the order archive spoke; run stops | Pipeline log |
| +0:29 10:45+02:00 | The cloud foundation on-call engineer reads the failure and finds the same range in both accounts | Incident channel |
| +1:04 11:20+02:00 | Vending paused; the network team marks the range used in the spreadsheet; four queued requests held | Incident channel |
| +28:44 2026-04-15 15:00+02:00 | Supplier portal test account's empty network destroyed and recreated from a range the network team reserved by hand; attachment succeeds | Change record |
| +77:44 2026-04-17 16:00+02:00 | Spreadsheet checked against the hubs' route tables: no other overlap | Audit record |
| +317:44 2026-04-27 16:00+02:00 | Network team loads every existing spoke range from the hubs' route tables into the address management system | Change record |
| +342:44 2026-04-28 17:00+02:00 | Pipeline reserves ranges through the address management system's API; vending runs serialized; queued requests released | Change record |

<a id="sec-supporting_information"></a>

# Supporting Information

- *Operating Model: Infrastructure as Products*: account vending as the cloud foundation team's first automation target.
- *Migration Plan: Bringing 31 Cloud Accounts into Code*: the accounts that existed before vending.
- The pipeline logs of both runs and the hub's attachment error are kept with the incident record.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 6.6: Worked Example — Vending a New Account from a Pull Request*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch06-modules-environments-and-repositories.qmd
2. DocForge infrastructure engineering examples (2026). *Forty-eight engineers as product teams, 7,400 resources brought into code, and two accounts vended into one range: illustrative assumptions (cases/infrastructure-as-code/assumptions.yaml)*.
