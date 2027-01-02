# Continuity Plan: The Shared Kubernetes Clusters

*Backups to the vault, restore tests every month and every quarter, and a regional restore within four hours*

2028-07-28
<a id="sec-scope_and_context"></a>

# Scope and Context

Quillmere Retail Group's four shared clusters, production and non-production in each EU region, run about 180 services from nine of the 14 delivery teams on a managed Kubernetes service [1] [2]. This plan covers the shared production cluster of the primary region, which carries most of them, and its restore into the second region. The objective for a regional loss is 4 hours [3].

The order platform runs in the same cluster but has its own warm standby in the second region and its own continuity plan; it is out of scope here [3]. So are the managed databases, which have their own backups [4]. What remains is 31 namespaces, 9 of them with persistent data, about 2.4 TB [3].

This document follows [ISO 22301:2019](https://www.iso.org/standard/75106.html) and [ISO/TS 22317:2021](https://www.iso.org/standard/79073.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="tbl-classes"></a>**Table 1.** Failure classes

| Failure class | Response |
| :--- | :--- |
| Loss of a node or a zone | Workloads spread across three zones; the cluster carries on [5] |
| A namespace deleted or corrupted | Restore of the namespace and its volumes from the vault, within 4 hours |
| Loss of the primary region | Restore of the cluster into an account of the second region, within 4 hours |
| Attack on the production organization | Restore from the vault, whose copies are immutable for 35 days in a separate cloud organization [6] |

<a id="sec-business_impact_analysis"></a>

# Business Impact Analysis

<a id="tbl-bcdr-bia"></a>**Table 2.** Business impact analysis

| Service | Tier | MTPD | RTO | RPO | Strategy |
| :--- | :--- | ---: | ---: | ---: | :--- |
| Cluster and add-ons from code | 0 | 4h | 1h | 0m | Backup and restore |
| Cluster secrets and workload identities | 0 | 4h | 1h | 24h | Backup and restore |
| Storage driver and cross-region snapshot copies | 0 | 4h | 1h | 24h | Backup and restore |
| Message broker | Tier 1 | 8h | 4h | 24h | Backup and restore |
| Product catalogue services | Tier 1 | 8h | 4h | 24h | Backup and restore |
| Store replenishment service | Tier 1 | 24h | 4h | 24h | Backup and restore |
| Merchandising analytics jobs | Tier 2 | 72h | 24h | 24h | Backup and restore |
| Supplier portal | Tier 2 | 24h | 4h | 24h | Backup and restore |

The store replenishment service sets the plan's most visible deadline. Without it, stores order stock by hand; for most of a day that is possible, for longer it empties shelves [3]. The platform services of tier 0 come first in every restore, because nothing else starts without them.

<a id="sec-risk_assessment"></a>

# Risk Assessment

<a id="tbl-risks"></a>**Table 3.** Risks and controls

| Risk | Found by | Control |
| :--- | :--- | :--- |
| Secrets encrypted with a key held only in the primary region | First regional drill, October 2027 | Keys for cluster secrets replicated to the second region [3] |
| Snapshots of one storage class not copied to the second region | First regional drill | Cross-region copies for every storage class [3] |
| Workloads started before the storage driver was ready | First regional drill | Restore pipeline waits for add-on readiness [3] |
| Backups deleted or encrypted by an attacker | Design | Vault in a separate cloud organization, immutable for 35 days [6] |
| Restores never tested | Design | Monthly and quarterly tests, results to the risk team [7] |

<a id="sec-continuity_strategies"></a>

# Continuity Strategies

The strategy is backup and restore. A warm standby of the whole shared cluster would double its cost for services whose tolerances allow a restore [8]. The backup tool copies cluster objects and volume snapshots daily to the vault, immutable for 35 days [6]. The cluster itself is not backed up: it is rebuilt from code, and its add-ons are synced from Git [3].

The three storage classes, zonal standard, zonal fast and regional replicated, all have snapshot copies in the second region since November 2027 [9] [3]. The message broker runs three replicas and is restored from its volumes; its 24-hour RPO is acceptable because the replenishment service republishes the day's orders to stores from its own database after a restore [8]. Product search is not in the cluster: it is a managed service, and its index is rebuilt from source data in recovery [4].

[Figure 1](#fig-restore) shows the restore in the order the first drill taught.

<a id="fig-restore"></a>

![The restore pipeline builds a fresh cluster from code in an isolated account of the second region. The GitOps agent syncs the add-ons from Git. Secrets and workload identities are restored next, using the key replicated to the second region. The pipeline waits for the storage driver and the other add-ons to be ready, then restores volumes and objects from the vault's cross-region copies. Each service's checks run last.](draft_files/diagram-1.svg)

Figure 1. Deployment diagram: Restoring the shared production cluster into the second region

<a id="sec-recovery_procedures"></a>

# Recovery Procedures

The runbook places volumes and databases after secrets and storage drivers; that order came from the first drill [10].

<a id="tbl-steps"></a>**Table 4.** The regional restore step by step [3]

| Step | Planned | First drill, October 2027 | Second drill, January 2028 |
| :--- | :--- | :--- | :--- |
| Cluster and add-ons from code | 45 min | 1 h 05 min | 50 min |
| Secrets and identities | 15 min | 1 h 40 min | 10 min |
| Volumes and objects restored | 1 h 30 min | 3 h 20 min | 1 h 15 min |
| Checks and fixes | 30 min | 1 h 05 min | 25 min |
| Total | 3 h | 7 h 10 min | 2 h 40 min |

A regional restore is declared by the incident commander. The platform team runs the pipeline; each namespace owner runs the checks of their services and confirms them in the incident channel [8].

<a id="sec-roles_and_communication"></a>

# Roles and Communication

<a id="tbl-roles"></a>**Table 5.** Roles

| Role | During a restore |
| :--- | :--- |
| Incident commander | Declares the restore and sets the order of services if time is short |
| Kubernetes platform on-call | Runs the restore pipeline; owns tier 0 |
| Namespace owners | Run their services' checks; confirm |
| Store replenishment team lead | Decides when stores switch to manual ordering and back |
| Resilience lead | Records times; reports to the risk team |

<a id="sec-exercising_and_testing"></a>

# Exercising and Testing

One volume and one namespace are restored every month, and the shared production cluster every quarter; results go to the risk team [7]. Quarterly drills run in an isolated account and never touch production, so they can run in the peak season too [3].

<a id="tbl-tests"></a>**Table 6.** Tests

| Test | Date | Result |
| :--- | :--- | :--- |
| Quarterly restores in the primary region | January, April and July 2027 | Within 4 hours [8] |
| First regional restore drill (month 22) | 12 October 2027 | 7 h 10 min: a secrets key only in the primary region, zonal fast snapshots not copied, workloads before the storage driver [3] |
| Second regional restore drill (month 25) | 18 January 2028 | 2 h 40 min [3] |
| Regional restore drill | 11 April 2028 | 2 h 55 min [8] |
| Regional restore drill | 11 July 2028 | 2 h 35 min [8] |

Had the region failed in October 2027, two namespaces would have been unreadable for hours. One was the store replenishment service, and stores would have ordered stock by hand for most of a day [3].

<a id="tbl-bcdr-tests"></a>**Table 7.** Continuity exercise record

| Service | Last test | Result |
| :--- | :--- | :--- |
| Cluster and add-ons from code | 2028-07-11 | Pass |
| Cluster secrets and workload identities | 2028-07-11 | Pass |
| Storage driver and cross-region snapshot copies | 2028-07-11 | Pass |
| Message broker | 2028-07-11 | Pass |
| Product catalogue services | 2028-07-11 | Pass |
| Store replenishment service | 2028-07-11 | Pass |
| Merchandising analytics jobs | 2028-07-11 | Pass |
| Supplier portal | 2028-07-11 | Pass |

<a id="sec-maintenance_and_review"></a>

# Maintenance and Review

The plan is reviewed after every drill that misses its objective, after every incident that needs a restore and each January. A namespace that adds persistent data joins the plan before its first production release [8].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 10.1: The Control Plane*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch10-kubernetes-internals.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 11.1: Workload Resources*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch11-workloads-scheduling-and-autoscaling.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 12.6: Worked Example — Restoring a Cluster into Another Region*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch12-storage-backup-and-restore-on-kubernetes.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 12.2: Databases on Kubernetes*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch12-storage-backup-and-restore-on-kubernetes.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 11.3: Affinity, Taints and Topology*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch11-workloads-scheduling-and-autoscaling.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 12.3: Backing up Clusters*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch12-storage-backup-and-restore-on-kubernetes.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 12.5: Restore Drills*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch12-storage-backup-and-restore-on-kubernetes.qmd
8. DocForge infrastructure engineering examples (2026). *A GitOps agent in every cluster, a test environment rebuilt in two hours, and a cluster restored into the other region: illustrative assumptions (cases/rebuild-and-restore/assumptions.yaml)*.
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 12.1: Volumes and the Container Storage Interface*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch12-storage-backup-and-restore-on-kubernetes.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 12.4: Restoring Clusters*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch12-storage-backup-and-restore-on-kubernetes.qmd
