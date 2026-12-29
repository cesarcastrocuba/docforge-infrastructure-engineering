---
title: Ten images instead of fifty-eight, SSH keys replaced by sessions, and servers that booted without a name
summary: The retailer replaces 2,300 SSH keys and four shared bastions with managed sessions and short-lived certificates, cuts 41 container and 17 server base images to six and four rebuilt on a schedule, and learns from colocation servers that booted without a host name that an image test must use the real provisioning path.
source:
  title: Infrastructure Engineering Handbook
  url: https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch03-base-images-for-servers-and-containers.qmd
  section: "2.5, 2.6, 3.1, 3.5, 3.6, 7.2, 7.4, 7.6"
---
# Ten images instead of fifty-eight, SSH keys replaced by sessions, and servers that booted without a name

This is the brief the cloud foundation, server operations and observability and tooling teams work
from. Facts marked *(handbook 3.6)* or similar come from the section of the *Infrastructure Engineering
Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed in
`assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group is leaving its primary data centre by June 2028. In 2026 it runs about 1,190
servers there, 980 virtual machines and 210 physical, about 70 % of them on Linux across four
distributions and the rest on Windows Server *(handbook 2.1)*. About 450 servers run in the primary
cloud, about 40 in a colocation site and 260 in the stores *(handbook 2.6)*. Six container base images
and four server images are the target the security architecture set *(handbook 3.1, 7.2)*.

## 2. Business context and drivers

- **Access nobody can account for.** Four bastions with shared accounts, and about 2,300 SSH keys in
  authorized key files, about 310 of them belonging to former staff or contractors *(handbook 2.5)*.
- **Images nobody owns.** 41 container base images, about a third from public registries without
  owners, and more than 18,000 findings in running images *(handbook 3.6)*.
- **Server images built three ways.** A machine image builder in the cloud, hand-cloned templates in
  colocation and a supplier tool for the stores, maintained by two engineers *(handbook 7.6)*.
- **A patching target.** Cloud workloads must be redeployed within 14 days of a new base image
  *(handbook 3.5)*.

## 3. Current state

| Area | Early 2026 |
| --- | --- |
| Administrative access | Four bastions with shared accounts; SSH keys copied to servers *(handbook 2.5)* |
| Cloud command line | Single sign-on profiles; read-only by default, write roles by one-hour elevation *(handbook 2.4)* |
| Container base images | 41, about a third from public registries *(handbook 3.6)* |
| Server images | 17, several built by hand *(handbook 7.2)* |
| Configuration | An agentless tool on about 830 data centre servers; weekly runs fail on about 4 %, often unnoticed *(handbook 7.1)* |

## 4. The problem

*How should engineers reach about 1,500 servers in four estates without shared accounts or long-lived
keys, and how should every server and container start from a small set of owned images that are rebuilt
and redeployed on a schedule?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| No standing keys | Authorized SSH keys on servers | None by month 18 *(handbook 2.6)* |
| Few, owned images | Container base images and server images | 6 and 4 by the end of 2027 *(handbook 3.6, 7.6)* |
| Patching by rebuilding | Median age of running images in production | Under the 14-day limit *(handbook 3.6)* |
| Fewer findings | Findings in running images | Down by most of the 18,000 *(handbook 3.6; target assumed)* |
| Faster builds | Configuration time after a new server starts | Minutes, not tens of minutes *(handbook 7.6; target assumed)* |

## 6. Scope

**In scope:** administrative access to servers in the cloud, the data centre, the colocation site and
the stores; container base images; server golden images and the pipeline that builds them.

**Out of scope:** application images built by delivery teams on the bases; the long-lived cloud keys
of pipelines and tools (Chapter 22 of the handbook); the store edge clusters' upgrades (the cluster
operations case of this site).

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Cloud foundation team lead | Access in the cloud through the landing zone | Owns managed sessions (R) |
| Server operations lead | Access and patching in the data centre until the exit | Owns SSH certificates there (R) |
| Observability and tooling team lead | Images and their pipeline, run by two engineers | Owns the image standards (A) |
| Store and edge team lead | Store servers and the edge image | Consulted (C) |
| Security architecture | No shared accounts, no standing keys, few findings | Approves the access decision and the standards (A) |
| Delivery team leads | Bases that do not break their services | Consulted; redeploy within 14 days (R) |

## 8. Requirements

1. A decision on how engineers reach servers in each estate.
2. Standards for container base images and server images: which, who owns them, how often they are
   rebuilt and how they reach production.
3. Learn from the first servers the new image pipeline broke.

## 9. Constraints

- The landing zone denies inbound SSH from the internet *(handbook 2.6)*.
- Data centre servers retire within three years; they are patched in place until the exit *(handbook
  2.6, 3.6)*.
- Two engineers maintain all images *(handbook 7.6)*.

## 10. Assumptions and open questions

The calendar, the dates of the documents, the catalogue entry numbers and the hours of the incident are
illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the engineers

1. A **decision record** on administrative access.
2. **Technology standards** for base images.
3. A **postmortem** of the first failure of the new image pipeline.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Decision record 0001 | Requirement 1 |
| Technology standards | Requirement 2 |
| Postmortem | Requirement 3 |

## Trade-offs accepted

- Two access methods instead of one: managed sessions in the cloud, short-lived SSH certificates
  elsewhere *(handbook 2.6)*.
- Weekly rebuilds that sometimes change what an image contains, in exchange for images days old
  instead of months *(handbook 3.6)*.
- Windows Server images left on the machine image builder while Linux moves to bootable containers
  *(handbook 7.6)*.

## What happened

- **A report without a shell.** In September 2026 a weekly rebuild removed the shell from the Python
  slim image; a report started from a shell script failed for one night *(handbook 3.6; date assumed)*.
- **A broken session agent.** In January 2027 an operating system update stopped the session agent on
  60 cloud servers during a disk incident; break-glass took 40 minutes *(handbook 2.6)*.
- **Servers without a name.** In March 2027 the first colocation servers from the new pipeline booted
  without host names or network settings; eight were rebuilt by hand that night *(handbook 7.6)*.
- **The outcome.** Bastions were retired in April 2027 and no keys remained by June 2027; by the end of
  2027 six container bases and four server images remained, findings were down about 85 % and the
  median running image was six days old *(handbook 2.6, 3.6, 7.6)*.

## Provenance

The facts come from Sections 2.1 to 2.6, 3.1 to 3.6 and 7.1 to 7.6 of the *Infrastructure Engineering
Handbook*, with hardening from Section 22.4.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Secure software delivery cases*: [19 of 19: an emergency patch that was not running](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/site/emergency-patch/index.html)
- *Security architecture cases*: [Day-1 security for the acquired chain](https://cesarcastrocuba.github.io/docforge-security-architecture/site/acquired-chain-day-one/index.html)
- *Enterprise cloud strategy cases*: [Closing the primary data centre and leaving a virtualization contract](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/datacentre-exit/index.html)
