---
title: A GitOps agent in every cluster, a test environment rebuilt in two hours, and a cluster restored into the other region
summary: The retailer moves its shared clusters from one central GitOps agent to one agent per cluster with add-ons promoted in four steps, rebuilds the order platform's test environment every month until it takes two hours with no manual step, and restores its primary shared cluster into the second region, first in 7 hours 10 minutes and then within the 4-hour objective.
source:
  title: Infrastructure Engineering Handbook
  url: https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch09-gitops-for-infrastructure.qmd
  section: "9.1, 9.2, 9.3, 9.4, 9.5, 9.6, 12.3, 12.4, 12.5, 12.6"
---
# A GitOps agent in every cluster, a test environment rebuilt in two hours, and a cluster restored into the other region

This is the brief the Kubernetes platform team works from with the order platform team and the
resilience team. Facts marked *(handbook 9.6)* or similar come from the section of the *Infrastructure
Engineering Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed in
`assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group runs four shared Kubernetes clusters, production and non-production in each of
two EU regions, and two dedicated clusters for its data and AI platforms, on a managed Kubernetes
service *(handbook 10.1)*. The shared clusters serve about 180 services from nine of the 14 delivery teams
*(handbook 11.1)*. The order platform, the largest tenant, has its own warm standby in the second region
(cloud and network architecture cases). Store clusters run a lightweight distribution on one node
each, two in the 12 largest stores: 12 pilot stores in 2026, about 150 at the end of 2027 and all 220 in
2028 *(handbook 13.5; enterprise cloud strategy cases)*.

## 2. Business context and drivers

- **Hand changes that come back.** In its first month, GitOps reverted about 40 changes that engineers
  had made by hand during incidents *(handbook 9.1)*.
- **Proof of rebuild.** The resilience team wants proof that environments can be rebuilt from code; the
  first full rebuild of the order platform's test environment took about two days and stopped at 14
  manual steps *(handbook 9.4)*.
- **A regional objective.** Recovery of the shared production cluster in the second region within 4
  hours *(handbook 12.6)*.
- **Data in the clusters.** A message broker with three replicas runs in the shared clusters; product
  search uses 12 virtual machines until month 20, then a managed search service, and the order database
  stays on a managed service *(handbook 12.2)*.

## 3. Current state

| Area | Late 2026 |
| --- | --- |
| GitOps | One central agent, installed in September 2026, syncing the four shared clusters *(handbook 9.1; model assumed)* |
| Store clusters | Configured by hand from a script per store *(assumed)* |
| Test environment | One cluster, a managed database, queues and DNS; never rebuilt *(handbook 9.6)* |
| Backups | Database backups only; no copies of cluster objects or volumes *(assumed)* |
| Storage classes | Zonal standard, zonal fast and regional replicated *(handbook 12.1)* |

## 4. The problem

*How should the platform team keep six regional clusters and 220 store clusters equal to their
repositories, and show, before an incident does, that an environment can be rebuilt from code and a
cluster restored into the other region within its objective?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Clusters equal to Git | Break-glass changes written back to Git | All, within two working days *(handbook 9.5)* |
| Safe add-on changes | Steps an add-on passes before primary production | Four, each 24 hours without new alerts *(handbook 9.3)* |
| Rebuild from code | Rebuild of the test environment | About two hours, no manual step *(handbook 9.6)* |
| Regional restore | Restore of the primary shared production cluster in the second region | Within 4 hours *(handbook 12.6)* |
| Tested backups | Restore tests | A volume and a namespace monthly; the cluster quarterly *(handbook 12.5)* |

## 6. Scope

**In scope:** the GitOps model of the regional and store clusters; the monthly rebuild of the order
platform's test environment; backup and restore of the shared clusters.

**Out of scope:** the order platform's own regional failover and its rebuild from the vault (the cloud
and network architecture cases); the managed databases' backups; cluster upgrades (the cluster
operations case of this site).

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Kubernetes platform team lead | Clusters that match Git and can be rebuilt | Owns the GitOps model and the restore plan (A) |
| Order platform team lead | A test environment that is like production | Owns the rebuild with the platform team (R) |
| Resilience lead | Proof of rebuild and restore | Consulted; receives results (C) |
| Store and edge team lead | Store clusters, all 220 by 2028 | Consulted on the fleet tool (C) |
| Risk team | Restore results | Informed (I) |
| Security architecture | No standing write access to clusters | Approves break-glass rules (A) |

## 8. Requirements

1. A decision on how GitOps agents are placed and how changes are promoted.
2. A gap analysis between the first rebuild of the test environment and a rebuild with no manual step.
3. A continuity plan for the shared clusters, with the restore drills.

## 9. Constraints

- A managed Kubernetes service with limited control plane access *(handbook 10.6)*.
- Backups in a separate cloud organization, immutable for 35 days *(handbook 12.3)*.
- No production failover or production change for a test during the peak season, from October to early
  January (cloud and network architecture cases).

## 10. Assumptions and open questions

The calendar, the central agent of 2026, the list of manual steps and the services in the plan are
illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the engineers

1. A **decision record** on the GitOps model.
2. A **gap analysis** for the test environment rebuild.
3. A **continuity plan** for the shared clusters.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Decision record 0001 | Requirement 1 |
| Gap analysis | Requirement 2 |
| Continuity plan | Requirement 3 |

## Trade-offs accepted

- Six agents to upgrade and watch instead of one *(handbook 9.2)*.
- A rebuild every month, with the cost of a second test environment for a day, to keep the rebuild
  short *(handbook 9.6)*.
- Restore drills in an isolated account of the second region, not a failover of production, so that
  they can run in any quarter *(handbook 12.6)*.

## What happened

- **A rebuild that passed but pulled from production.** In April 2027 the third rebuild passed, but two
  add-ons had pulled their images from the production registry *(handbook 9.6; date assumed)*.
- **Two hours.** From June 2027 the monthly rebuild took about two hours with no manual step *(handbook
  9.6)*.
- **A restore that read nothing.** In October 2027 the first regional restore drill took 7 hours 10
  minutes; secrets in two namespaces were encrypted with a key held only in the primary region
  *(handbook 12.6)*.
- **The outcome.** The second drill, in January 2028, took 2 hours 40 minutes, and quarterly drills
  since stayed below three hours; in 2027 all 19 break-glass changes were written back within two
  working days *(handbook 9.5, 12.6)*.

## Provenance

The facts come from Sections 9.1 to 9.6 and 12.1 to 12.6 of the *Infrastructure Engineering
Handbook*, with the clusters from Sections 10.1, 11.1 and 13.5.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Cloud and network architecture cases*: [Finding the single zone in a multi-zone design, and rebuilding the order platform from the vault](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/zone-and-region-recovery/index.html)
- *Security architecture cases*: [Cyber recovery vault for important business services](https://cesarcastrocuba.github.io/docforge-security-architecture/site/cyber-recovery-vault/index.html)
- *Detection and response cases*: [Restoring click and collect from the recovery vault](https://cesarcastrocuba.github.io/docforge-detection-response/site/click-and-collect-vault/index.html)
- *Enterprise cloud strategy cases*: [An exit plan the auditors accepted, and a region outage on a Saturday](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/exit-region-outage/index.html)
