# Incident Postmortem: Servers That Booted Without a Name

*The new image pipeline's first colocation servers, and a boot test that skipped provisioning*

2027-03-31
<a id="sec-summary"></a>

# Summary

On the evening of Wednesday 10 March 2027, server operations built eight new servers for a warehouse integration on the colocation cluster, the first colocation servers from the new image pipeline [1] [2]. They started without host names or network settings. The first-boot tool had no data source enabled for the colocation hypervisor, so it found no configuration; the boot tests had not noticed, because on that platform they used a pre-configured test network [1].

The eight servers were rebuilt by hand that night from the last cloned template, and the warehouse integration's weekend cutover kept its date [1] [2]. Boot tests now use each platform's real provisioning path, including first-boot data, and each image lists the data sources it enables [1].

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 24m |
| Time to mitigate | Detected → Mitigated | 7h 35m |
| Time to resolve | Mitigated → Resolved | 4d 14h 20m |
| Total duration | Started → Resolved | 4d 22h 19m |
| Impact duration | Started → Mitigated | 7h 59m |

Mitigation is recorded when the last hand-built server passed its tests; resolution when the corrected image and the new boot test were in place.

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

This review names roles and never people.

<a id="sec-impact"></a>

# Impact

<a id="tbl-impact"></a>**Table 2.** Impact

| Measure | Value |
| :--- | :--- |
| Servers affected | 8 new warehouse integration servers; no running server [1] |
| Customer or store impact | None; the integration was not yet live |
| Work | About 16 engineer-hours overnight across three people [2] |
| Drift | Eight hand-built servers in production for two weeks, until replaced on 24 March [2] |

The cost was a night of work and two weeks of servers built outside the pipeline. The same image was due on the colocation cluster for about 40 servers that year; had the warehouse servers not gone first, the gap would have reached servers already in use [3] [2].

<a id="sec-contributing_factors"></a>

# Contributing Factors

<a id="tbl-factors"></a>**Table 3.** Factors and the information available

| Factor | What the pipeline assumed | What was true on 10 March |
| :--- | :--- | :--- |
| First-boot data | Each platform's data source is enabled | Only the cloud metadata service was enabled; the old templates had carried their settings by hand [1] |
| Boot test | A test boot proves a real boot | The colocation test used a pre-configured network, so the server never needed first-boot data [1] |
| Channels | A week in the candidate channel catches faults | No server on the colocation cluster had used the image in that week; the cloud ones had [2] |
| One definition, three formats | Converting an image keeps its behaviour | The conversion kept the files; the hypervisor needed a setting the cloud never did [4] |

<a id="fig-boot"></a>

![In the boot test, the test harness starts a virtual machine on the colocation cluster with a pre-configured network; the first-boot tool finds nothing to do, the server is reachable and the test passes. In the real build, the provisioning service starts a virtual machine and offers host name and network through the hypervisor's data source; the first-boot tool, which only looks for the cloud metadata service, finds no configuration, and the server keeps its default name and has no address.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: A boot test that passed and a real boot that did not

<a id="sec-root_causes"></a>

# Root Causes

**The test did not take the path production takes.** A boot test that hands the server its network proves the image boots; it does not prove the image configures itself [1]. On the cloud the two coincide, because the metadata service is always there. On the colocation hypervisor they differ, and the test chose the easier one.

**Settings the old templates carried by hand.** The hand-cloned colocation templates had the first-boot data source set years earlier by a server engineer. Nobody listed it when the image moved to a bootable container definition, because nobody knew it was there [4] [2].

<a id="sec-trigger"></a>

# Trigger

The first build of new colocation servers from the pipeline's production channel, for the warehouse integration [1].

<a id="sec-resolution"></a>

# Resolution

At 20:30 the incident lead decided to rebuild the eight servers by hand from the last cloned template, so that the weekend cutover could stay, and withdrew the new image from the colocation production channel [2]. The last server passed its tests at 02:40. On 15 March the image definition enabled the hypervisor's data source and the colocation boot test began to use the real provisioning path; on 24 March the hand-built servers were replaced one at a time [1] [2].

<a id="sec-detection"></a>

# Detection

Nothing alerted. The hypervisor reported the servers running, and the integration engineer noticed 24 minutes later that they could not be reached [2]. Action FB-06 adds an alert when a new server does not register in the inventory within 15 minutes.

<a id="sec-action_items"></a>

# Action Items

<a id="tbl-postmortem-actions"></a>**Table 4.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| FB-01 · Enable the hypervisor's first-boot data source in the Linux image definitions; verified by building one server through the real provisioning path | P0 · Mitigate |
| FB-02 · Boot tests on the cloud and the colocation cluster and the store test node use each platform's real provisioning path with first-boot data; no pre-configured networks | P0 · Prevent |
| FB-03 · Each image lists its enabled first-boot data sources and the pipeline checks the list against the platforms it publishes to | P1 · Detect |
| FB-04 · Replace the eight hand-built servers with servers from the corrected image | P1 · Mitigate |
| FB-05 · A new image reaches a platform's production channel only after one real server on that platform has run it for a week | P1 · Process |
| FB-06 · Inventory alert when a new server does not register within 15 minutes of starting | P2 · Detect |

<a id="tbl-postmortem-action-owners"></a>**Table 5.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| FB-01 | Observability and tooling team lead | 2027-03-15 | Done | IMG-301 |
| FB-02 | Observability and tooling team lead | 2027-03-15 | Done | IMG-302 |
| FB-03 | Observability and tooling team lead | 2027-03-31 | Done | IMG-305 |
| FB-04 | Server operations lead | 2027-03-26 | Done | SO-412 |
| FB-05 | Observability and tooling team lead | 2027-04-30 | Open | IMG-309 |
| FB-06 | Server operations lead | 2027-05-28 | Open | SO-418 |

<a id="sec-lessons_learned"></a>

# Lessons Learned

<a id="sec-went_well"></a>

## What went well

- The cause was found within 45 minutes from the first-boot tool's own log.
- The new image was withdrawn from the colocation channel before anyone else used it.
- The cloned template still existed, so the rebuild had a known starting point.

<a id="sec-went_wrong"></a>

## What went wrong

- The boot test proved less than its name said.
- The candidate week counted days, not servers on each platform.
- A server could run for 24 minutes with no name and no address without an alert.

<a id="sec-got_lucky"></a>

## Where we got lucky

- The first servers were new ones for a project, not replacements for running servers.
- The cutover was at the weekend, which left a night to rebuild.

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 6.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| -0:21 18:20+01:00 | Server operations starts the build of eight warehouse integration servers on the colocation cluster from the new Linux golden image in the production channel | Change record |
| +0:00 18:41+01:00 | All eight virtual machines report running on the hypervisor; none registers in the inventory | Hypervisor console |
| +0:24 19:05+01:00 | The warehouse integration engineer cannot reach the servers and calls the server operations on-call | Incident channel |
| +0:39 19:20+01:00 | The on-call opens a console: servers have the image's default host name and no network address; the first-boot tool ran and found no configuration | Incident channel |
| +1:09 19:50+01:00 | The image engineer joins; the first-boot tool's enabled data sources list only the cloud metadata service | Incident channel |
| +1:49 20:30+01:00 | Decision: rebuild the eight servers by hand from the last cloned template so the weekend cutover can stay; the new image is withdrawn from the colocation production channel | Incident channel |
| +7:59 2027-03-11 02:40+01:00 | Eighth server rebuilt by hand and registered; warehouse integration tests pass | Change record |
| +118:19 2027-03-15 17:00+01:00 | Image definition enables the hypervisor's data source; boot test on the colocation cluster changed to use the real provisioning path | Change record |
| +333:19 2027-03-24 16:00+01:00 | The eight hand-built servers replaced one at a time by servers from the corrected image; the hand-built ones deleted | Change record |

<a id="sec-supporting_information"></a>

# Supporting Information

- *Technology Standards: Base Images for Servers and Containers*: IMG-16 and the channels.
- *Decision record 0001*: how engineers reached the servers' consoles that night.
- The first-boot logs of the eight servers and the image definition's change history are kept with the incident record.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 7.6: Worked Example — One Pipeline for Server and Container Images*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch07-configuration-management-and-image-pipelines.qmd
2. DocForge infrastructure engineering examples (2026). *Ten images instead of fifty-eight, SSH keys replaced by sessions, and servers that booted without a name: illustrative assumptions (cases/images-and-access/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 2.6: Worked Example — Replacing SSH Keys with Managed Sessions*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch02-linux-and-cloud-administration.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 7.4: Operating System Images as Code*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch07-configuration-management-and-image-pipelines.qmd
