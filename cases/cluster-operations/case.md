---
title: A slow API server, an autoscaler that froze on sale day, and 228 clusters upgraded in ten weeks
summary: The platform team prepares six regional clusters for the 2027 peak after a reporting tool flooded the API server, sees the order platform's web pods freeze at 24 for 35 minutes of a December sale because its only metrics adapter was moved, and plans 2028 so that a Kubernetes upgrade reaches 228 clusters in ten weeks instead of a year's heroics.
source:
  title: Infrastructure Engineering Handbook
  url: https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch11-workloads-scheduling-and-autoscaling.qmd
  section: "10.2, 10.6, 11.4, 11.5, 11.6, 13.3, 13.4, 13.5, 13.6"
---
# A slow API server, an autoscaler that froze on sale day, and 228 clusters upgraded in ten weeks

This is the brief the Kubernetes platform team works from with the order platform team and the store
and edge team. Facts marked *(handbook 11.6)* or similar come from the section of the *Infrastructure
Engineering Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed in
`assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group runs four shared and two dedicated clusters on a managed Kubernetes service, two
sandbox clusters for upgrade tests and store clusters of one node, two in the 12 largest stores: about
150 at the end of 2027 and all 220 in 2028 *(handbook 10.1, 13.5, 13.6; enterprise cloud strategy
cases)*. The shared clusters run about 180 services from nine of the 14 delivery teams *(handbook 11.1)*. The order platform's web pods scale on requests per second and its workers on queue
depth *(handbook 11.4)*. December trading carries the year.

## 2. Business context and drivers

- **A peak with no room for error.** A one-day sale on the first Saturday of December, with load about
  three times a normal Saturday *(handbook 11.6)*.
- **A control plane that slowed.** In July 2027 a reporting tool flooded the primary production
  cluster's API server; a checkout fix waited 25 minutes for its deployment *(handbook 10.6; date
  assumed)*.
- **Upgrades that ate the year.** In 2026 the clusters ran two minor versions behind, and one upgrade
  of the fleet took about 400 engineer-hours *(handbook 10.5, 13.6)*.
- **Stores that upgrade at night.** Store clusters can only change between 22:00 and 06:00 local time
  *(handbook 13.6)*.

## 3. Current state

| Area | Autumn 2027 |
| --- | --- |
| Objects in the primary production cluster | About 120,000 after the clean-up of July, from about 210,000 *(handbook 10.6)* |
| Node memory reserved for the system | About 8 % *(handbook 10.4)* |
| Node scaling | About seven minutes to add a node; placeholder pods hold 10 % headroom, 25 % in December *(handbook 11.5)* |
| Operators | 14, of which the platform team owns 11 *(handbook 13.1)* |
| Add-ons | 16 on regional clusters, 7 on store clusters *(handbook 13.3)* |
| Upgrades | Three a year in five rings, 48 hours each *(handbook 13.4)* |

## 4. The problem

*Are the shared clusters ready for the 2027 peak, what failed on sale day despite the preparation, and
how should 2028 be planned so that each Kubernetes version reaches every regional and store cluster
within a quarter?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Checkout at the peak | Checkout latency, 95th percentile | Below 800 ms (cloud and network architecture cases) |
| Scaling that works | Web pods following load during the sale | No freeze *(handbook 11.6; target assumed)* |
| A responsive control plane | API latency, 99th percentile | About 0.3 s *(handbook 10.6)* |
| Upgrades in a quarter | Clusters on a new version | All 228 before the December freeze *(handbook 13.6)* |
| Less upgrade work | Engineer-hours per fleet upgrade | Well below the 400 of 2026 *(handbook 13.6; target assumed)* |

## 6. Scope

**In scope:** the readiness of the six regional clusters for the 2027 peak; the sale-day incident; the
cluster fleet's plan for 2028.

**Out of scope:** the order platform's database and its December query regression, and its network
limits at the peak (the cloud and network architecture cases); cluster backups (the rebuild and restore
case of this site).

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Kubernetes platform team lead | Clusters that hold the peak and upgrade on time | Owns readiness and the fleet plan (A) |
| Order platform team lead | Checkout that scales | Owns the order platform's autoscalers (R) |
| Store and edge team lead | Store clusters that come back after an upgrade | Owns store waves (R) |
| Head of digital commerce | Sales on the busiest days | Approves the peak decision (A) |
| Delivery team leads | Upgrades that do not break their services | Fix blockers found in early rings (R) |

## 8. Requirements

1. A readiness review of the shared clusters before the 2027 peak.
2. A postmortem of the sale-day incident.
3. A roadmap for the cluster fleet in 2028.

## 9. Constraints

- A managed control plane, with limited access *(handbook 10.6)*.
- A change freeze through the peak *(handbook 13.6)*.
- A platform team of six *(handbook 1.6)*.

## 10. Assumptions and open questions

The calendar, the readiness checklist beyond the handbook's facts, the times of the incident beyond
the handbook's and the roadmap's work packages are illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the engineers

1. A **readiness review** for the 2027 peak.
2. A **postmortem** of the sale-day freeze.
3. A **roadmap** for the fleet in 2028.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Readiness review | Requirement 1 |
| Postmortem | Requirement 2 |
| Roadmap | Requirement 3 |

## Trade-offs accepted

- Node consolidation, which saves cost all year, moved pods on sale day; it is now paused for the order
  platform from mid-November to early January *(handbook 11.6)*.
- Five rings and 48 hours between them make an upgrade slow, in exchange for finding blockers outside
  production *(handbook 13.4)*.
- Store nodes keep the previous image on disk so that a failed upgrade can boot the old one, at the cost
  of disk space *(handbook 13.6)*.

## What happened

- **A slow API server.** In July 2027 a cost-reporting tool listed every pod and config map every 30
  seconds; API latency rose from about 0.3 to about 4 seconds *(handbook 10.6; date assumed)*.
- **A freeze on sale day.** On 4 December 2027 the single metrics adapter replica was moved by
  consolidation; web pods stayed at 24 for 35 minutes, checkout reached 2.1 seconds and about 3 % of
  checkouts were abandoned *(handbook 11.6)*.
- **Disks full of old images.** In October 2028 three stores failed to come back from their upgrade; they
  took card payments through their fallback path until a rebuild at 05:10 *(handbook 13.6; month
  assumed)*.
- **The outcome.** In 2028 all 228 clusters reached the new version in ten weeks, two weeks before the
  freeze, for about 60 engineer-hours. On Black Friday 2028 checkout ran at 620 ms; the next day a
  regional outage moved it to the second region (enterprise cloud strategy cases) *(handbook 11.6,
  13.6)*.

## Provenance

The facts come from Sections 10.1 to 10.6, 11.1 to 11.6 and 13.1 to 13.6 of the *Infrastructure
Engineering Handbook*.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Cloud and network architecture cases*: [Six clusters for 180 services, five compute platforms, and a report that evicted checkout](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/shared-clusters/index.html)
- *Cloud and network architecture cases*: [Halving the transfer bill and getting through Black Friday, where the network hides its costs and limits](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/peak-and-transfer/index.html)
- *Cloud and network architecture cases*: [The infrastructure design of the new order platform, and a sign-in that lived in one region](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/order-platform-design/index.html)
