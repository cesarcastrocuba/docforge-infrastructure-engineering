# Incident Postmortem: The Store That Lost Its Payments at Noon

*A camera upload, a port that moved, and a quality-of-service policy that trusted port numbers*

2028-06-16
<a id="sec-summary"></a>

# Summary

In May 2028 one large store reported that card payments failed for about 15 minutes most days around noon. Terminals fell back to offline limits, and some customers left [1]. Other stores in the same city were fine. The store's synthetic tests showed loss to the payment processor at those times [1].

A new camera system, installed by the facilities team in April, uploaded its recordings to its cloud service at noon at about 180 Mbit/s and filled the store's fibre [1]. The store's quality-of-service policy classified payment traffic by port, and new terminal firmware had moved payments to another port, so payments sat in the default class with the upload [1]. The template now classifies payments by application signature and destination, and camera uploads run at 02:00 with a rate limit [1].

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 14d 1h 28m |
| Time to mitigate | Detected → Mitigated | 2d 12h 30m |
| Time to resolve | Mitigated → Resolved | 29d 15h |
| Total duration | Started → Resolved | 46d 4h 58m |
| Impact duration | Started → Mitigated | 16d 13h 58m |

The incident starts at the first loss in the synthetic test history and is detected at the store manager's report. Mitigation is recorded when the store's uploads moved to the night; resolution when the template and the alert were live in every store.

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

This review names roles and never people.

<a id="sec-impact"></a>

# Impact

<a id="tbl-impact"></a>**Table 2.** Impact

| Measure | Value |
| :--- | :--- |
| Stores affected | One large store [1] |
| Window | About 12:00 to 12:20 on most weekdays, for about two weeks [1] [2] |
| Payment loss at the worst minute | About 6 % [1] |
| Effect on customers | Terminals on offline limits; payments above the limits declined; some customers left [1] |
| Exposure | The same firmware in 60 stores; the camera system due in 80 more that quarter [1] |

The harm in one store was small. The exposure was not: without the fix, noon payment failures would have spread with every camera installation [1].

<a id="sec-contributing_factors"></a>

# Contributing Factors

<a id="tbl-factors"></a>**Table 3.** Factors and the information available

| Factor | What the design assumed | What was true in May 2028 |
| :--- | :--- | :--- |
| Classification | Payment traffic is recognized by its port | New terminal firmware had moved payments to another port [1] |
| New devices | Store devices are reviewed by the network team | Facilities installed the camera system through its own supplier [1] |
| Bandwidth | Store links have room at midday | A store link at about 35 % rose to 100 % for 20 minutes [1] |
| Detection | The synthetic payment test alerts on loss | It recorded loss but had no alert threshold [2] |

<a id="tbl-link"></a>**Table 4.** The store's link on 9 May [1]

| Time | Fibre link use | Largest flow | Payment loss |
| :--- | :--- | :--- | :--- |
| 11:55 | 35 % | Normal mix | 0 % |
| 12:02 | 100 % | Camera system upload, about 180 Mbit/s | 6 % |
| 12:18 | 100 % | Camera system upload | 4 % |
| 12:24 | 40 % | Normal mix | 0 % |

<a id="fig-queue"></a>

![At noon the camera system starts uploading recordings to its cloud service at about 180 Mbit/s through the store router. The payment terminal sends a payment on its new port. The router's policy does not recognize the port and puts the payment in the default class with the upload. The fibre link is full, packets in the default class are dropped, and the terminal falls back to offline limits.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: Payments behind a camera upload

<a id="sec-root_causes"></a>

# Root Causes

**Classification by port number.** A port says where traffic is going on a host, not what it is. When the terminal vendor moved payments to another port, the store's policy stopped recognizing them, and nothing told anyone [1]. Classification by application signature and destination survives such a change.

**Devices that bypass the network team.** The camera system was a facilities project with its own supplier. Its schedule and bandwidth were never compared with the store's link [1].

<a id="sec-trigger"></a>

# Trigger

The camera system's daily upload at noon, from its installation in April 2028 [1].

<a id="sec-resolution"></a>

# Resolution

The network team followed its troubleshooting template: symptom, scope, layers checked, hypotheses, tests and result [3]. Scope narrowed the fault to one store, weekdays, 12:00 to 12:20. One-minute link metrics showed the fibre at 100 % in that window, and flow records from the store router showed what filled it [1] [4]. Facilities moved the store's camera uploads to 02:00 with a rate limit, and noon payments recovered the next day [1] [2].

<a id="sec-detection"></a>

# Detection

The synthetic payment test, which runs every minute from every store, had recorded loss at noon for two weeks before the store manager called [5] [2]. It had no alert threshold. Action NP-04 adds an alert at 2 % loss in every store [1].

<a id="sec-action_items"></a>

# Action Items

<a id="tbl-postmortem-actions"></a>**Table 5.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| NP-01 · Camera uploads in the affected store moved to 02:00 with a rate limit | P0 · Mitigate |
| NP-02 · Store template classifies payment traffic by application signature and destination instead of port; lab test on every router model; rolled out in waves | P0 · Prevent |
| NP-03 · Camera system installations in the 80 stores due this quarter upload at 02:00 with a rate limit by default | P0 · Prevent |
| NP-04 · Synthetic payment test alerts at 2 % loss in every store | P1 · Detect |
| NP-05 · New store devices need a network review before installation: bandwidth and schedule and traffic class | P1 · Process |
| NP-06 · Terminal vendor announces port or protocol changes to the network team before a firmware rollout | P2 · Process |

<a id="tbl-postmortem-action-owners"></a>**Table 6.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| NP-01 | Facilities lead | 2028-05-11 | Done | FAC-77 |
| NP-02 | Network team lead | 2028-05-24 | Done | NET-512 |
| NP-03 | Facilities lead | 2028-05-31 | Done | FAC-79 |
| NP-04 | Network team lead | 2028-06-09 | Done | NET-515 |
| NP-05 | Network team lead | 2028-06-09 | Done | NET-516 |
| NP-06 | Payment team lead | 2028-07-31 | Open | PAY-233 |

<a id="sec-lessons_learned"></a>

# Lessons Learned

<a id="sec-went_well"></a>

## What went well

- The troubleshooting template took the team from a vague report to the cause in a day.
- Flow records from the store router named the upload at once.
- Terminals fell back to offline limits, so most customers could still pay.

<a id="sec-went_wrong"></a>

## What went wrong

- The synthetic test saw the loss for two weeks and told no one.
- A policy that trusted port numbers broke silently with a firmware update.
- A device that shares the store's links was installed without a network review.

<a id="sec-got_lucky"></a>

## Where we got lucky

- The upload ran at a fixed time, which made the pattern easy to see.
- The camera rollout had reached one store when the fault was found, not 80.

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 7.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| -324:02 2028-04-11 00:00+02:00 | Payment terminal firmware update rolled out by the vendor to 60 stores including this one; payments move to another port | Vendor release record |
| +0:00 12:02+02:00 | First weekday on which the store's synthetic payment test shows loss around noon after the camera system's installation the week before | Synthetic test history |
| +337:28 2028-05-08 13:30+02:00 | Store manager reports card payments failing around noon most days; terminals falling back to offline limits | Service desk |
| +357:58 2028-05-09 10:00+02:00 | Network team opens a fault record using the troubleshooting template: symptom and scope | Fault record |
| +360:00 2028-05-09 12:02+02:00 | One-minute link metrics: store fibre at 100 % from 12:02; synthetic payment loss 6 % | Observability platform |
| +360:28 2028-05-09 12:30+02:00 | Flow records show the camera system uploading at about 180 Mbit/s to its cloud service; payments marked in the default class | Flow collector |
| +380:58 2028-05-10 09:00+02:00 | Facilities confirms the camera system installed in April uploads recordings at noon; terminal vendor confirms the port change | Fault record |
| +397:58 2028-05-11 02:00+02:00 | Camera uploads in this store moved to 02:00 with a rate limit; no payment loss at noon the same day | Change record |
| +724:58 2028-05-24 17:00+02:00 | Store template classifies payments by application signature and destination; rolled out in waves | Change record |
| +1108:58 2028-06-09 17:00+02:00 | Synthetic payment test alert at 2 % loss live in every store; network review required for new store devices | Change record |

<a id="sec-supporting_information"></a>

# Supporting Information

- *Low-Level Design: Store Connectivity to the Hubs*: the payment traffic class in the store template (SC-06).
- The fault record, the link metrics and the flow records of 9 May are kept with the incident record.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 18.6: Worked Example — The Store That Lost Its Payments at Noon*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch18-network-monitoring-and-troubleshooting.qmd
2. DocForge infrastructure engineering examples (2026). *Packets too large for the 5G backup, four clusters on an eBPF plugin, and a camera that took the payments at noon: illustrative assumptions (cases/store-and-cluster-networks/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 18.3: A Method for Finding the Fault*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch18-network-monitoring-and-troubleshooting.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 18.2: Flow Logs and Packet Capture*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch18-network-monitoring-and-troubleshooting.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 18.1: Monitoring Networks*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch18-network-monitoring-and-troubleshooting.qmd
