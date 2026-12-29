---
title: "Incident Postmortem: Servers That Booted Without a Name"
subtitle: "The new image pipeline's first colocation servers, and a boot test that skipped provisioning"
doc_type: "postmortem"
incident_id: "SO-2027-03"
service: "Linux golden image on the colocation cluster"
severity: "sev3"
status: "final"
authors:
  - "Observability and tooling team lead"
  - "Server operations lead"
date: "2027-03-31"
started: "2027-03-10T18:41:00+01:00"
detected: "2027-03-10T19:05:00+01:00"
mitigated: "2027-03-11T02:40:00+01:00"
resolved: "2027-03-15T17:00:00+01:00"
language: "en"
diagram_style: outline
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.0.0"
  status: "Final"
  owner: "Observability and tooling team lead"
  reviewers:
    - "Server operations lead"
    - "Warehouse integration team lead"
    - "Security architecture"
  approvers:
    - "Head of infrastructure"
---

# Summary {#sec-summary}

On the evening of Wednesday 10 March 2027, server operations built eight new servers for a warehouse integration on the colocation cluster, the first colocation servers from the new image pipeline [@ima-handbook-7-6] [@ima-assumptions]. They started without host names or network settings. The first-boot tool had no data source enabled for the colocation hypervisor, so it found no configuration; the boot tests had not noticed, because on that platform they used a pre-configured test network [@ima-handbook-7-6].

The eight servers were rebuilt by hand that night from the last cloned template, and the warehouse integration's weekend cutover kept its date [@ima-handbook-7-6] [@ima-assumptions]. Boot tests now use each platform's real provisioning path, including first-boot data, and each image lists the data sources it enables [@ima-handbook-7-6].

<!-- postmortem-metrics -->

Mitigation is recorded when the last hand-built server passed its tests; resolution when the corrected image and the new boot test were in place.

<!-- standards -->

This review names roles and never people.

# Impact {#sec-impact}

| Measure | Value |
| :--- | :--- |
| Servers affected | 8 new warehouse integration servers; no running server [@ima-handbook-7-6] |
| Customer or store impact | None; the integration was not yet live |
| Work | About 16 engineer-hours overnight across three people [@ima-assumptions] |
| Drift | Eight hand-built servers in production for two weeks, until replaced on 24 March [@ima-assumptions] |

: Impact {#tbl-impact}

The cost was a night of work and two weeks of servers built outside the pipeline. The same image was due on the colocation cluster for about 40 servers that year; had the warehouse servers not gone first, the gap would have reached servers already in use [@ima-handbook-2-6] [@ima-assumptions].

# Contributing Factors {#sec-contributing_factors}

| Factor | What the pipeline assumed | What was true on 10 March |
| :--- | :--- | :--- |
| First-boot data | Each platform's data source is enabled | Only the cloud metadata service was enabled; the old templates had carried their settings by hand [@ima-handbook-7-6] |
| Boot test | A test boot proves a real boot | The colocation test used a pre-configured network, so the server never needed first-boot data [@ima-handbook-7-6] |
| Channels | A week in the candidate channel catches faults | No server on the colocation cluster had used the image in that week; the cloud ones had [@ima-assumptions] |
| One definition, three formats | Converting an image keeps its behaviour | The conversion kept the files; the hypervisor needed a setting the cloud never did [@ima-handbook-7-4] |

: Factors and the information available {#tbl-factors}

```diagram
type: sequence
id: fig-boot
title: "A boot test that passed and a real boot that did not"
alt: "In the boot test, the test harness starts a virtual machine on the colocation cluster with a pre-configured network; the first-boot tool finds nothing to do, the server is reachable and the test passes. In the real build, the provisioning service starts a virtual machine and offers host name and network through the hypervisor's data source; the first-boot tool, which only looks for the cloud metadata service, finds no configuration, and the server keeps its default name and has no address."
participants:
  - id: test
    kind: container
    label: Boot test harness
  - id: prov
    kind: container
    label: Provisioning service
  - id: vm
    kind: container
    label: New server
  - id: fb
    kind: container
    label: First-boot tool
messages:
  - from: test
    to: vm
    label: Start with pre-configured network
  - from: vm
    to: test
    label: Reachable; test passes
    kind: reply
  - from: prov
    to: vm
    label: Start; name and network in hypervisor data source
  - from: vm
    to: fb
    label: Run first boot
  - from: fb
    to: vm
    label: Cloud metadata only; nothing found
    kind: reply
```

# Root Causes {#sec-root_causes}

**The test did not take the path production takes.** A boot test that hands the server its network proves the image boots; it does not prove the image configures itself [@ima-handbook-7-6]. On the cloud the two coincide, because the metadata service is always there. On the colocation hypervisor they differ, and the test chose the easier one.

**Settings the old templates carried by hand.** The hand-cloned colocation templates had the first-boot data source set years earlier by a server engineer. Nobody listed it when the image moved to a bootable container definition, because nobody knew it was there [@ima-handbook-7-4] [@ima-assumptions].

# Trigger {#sec-trigger}

The first build of new colocation servers from the pipeline's production channel, for the warehouse integration [@ima-handbook-7-6].

# Resolution {#sec-resolution}

At 20:30 the incident lead decided to rebuild the eight servers by hand from the last cloned template, so that the weekend cutover could stay, and withdrew the new image from the colocation production channel [@ima-assumptions]. The last server passed its tests at 02:40. On 15 March the image definition enabled the hypervisor's data source and the colocation boot test began to use the real provisioning path; on 24 March the hand-built servers were replaced one at a time [@ima-handbook-7-6] [@ima-assumptions].

# Detection {#sec-detection}

Nothing alerted. The hypervisor reported the servers running, and the integration engineer noticed 24 minutes later that they could not be reached [@ima-assumptions]. Action FB-06 adds an alert when a new server does not register in the inventory within 15 minutes.

# Action Items {#sec-action_items}

<!-- postmortem-actions -->

# Lessons Learned {#sec-lessons_learned}

## What went well {#sec-went_well}

- The cause was found within 45 minutes from the first-boot tool's own log.
- The new image was withdrawn from the colocation channel before anyone else used it.
- The cloned template still existed, so the rebuild had a known starting point.

## What went wrong {#sec-went_wrong}

- The boot test proved less than its name said.
- The candidate week counted days, not servers on each platform.
- A server could run for 24 minutes with no name and no address without an alert.

## Where we got lucky {#sec-got_lucky}

- The first servers were new ones for a project, not replacements for running servers.
- The cutover was at the weekend, which left a night to rebuild.

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

- *Technology Standards: Base Images for Servers and Containers*: IMG-16 and the channels.
- *Decision record 0001*: how engineers reached the servers' consoles that night.
- The first-boot logs of the eight servers and the image definition's change history are kept with the incident record.
