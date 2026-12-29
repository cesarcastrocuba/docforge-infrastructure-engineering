---
title: "Continuity Plan: The Shared Kubernetes Clusters"
doc_type: bcdr
subtitle: "Backups to the vault, restore tests every month and every quarter, and a regional restore within four hours"
organisation: "Quillmere Retail Group"
version: "1.2.0"
status: Approved
owner: "Kubernetes platform team lead"
review_date: "2029-01-31"
language: en
date: "2028-07-28"
diagram_style: outline
data:
  services: "data/services.csv"
document_control:
  version: "1.2.0"
  status: "Approved"
  owner: "Kubernetes platform team lead"
  reviewers:
    - "Resilience lead"
    - "Store replenishment team lead"
    - "Security architecture"
    - "Cloud foundation team lead"
  approvers:
    - "Head of infrastructure"
  history:
    - version: "1.0.0"
      date: "2027-01-15"
      author: "Kubernetes platform team lead"
      changes: "Daily copies of objects and volume snapshots to the vault; monthly and quarterly restore tests; regional objective of 4 hours"
    - version: "1.1.0"
      date: "2027-11-05"
      author: "Kubernetes platform team lead"
      changes: "After the first regional drill of 12 October 2027: secrets keys in both regions, cross-region copies for every storage class, restore order"
    - version: "1.2.0"
      date: "2028-07-28"
      author: "Kubernetes platform team lead"
      changes: "After the drills of January, April and July 2028: all within 4 hours; services and last tests updated"
---

# Scope and Context {#sec-scope_and_context}

Quillmere Retail Group's four shared clusters, production and non-production in each EU region, run about 180 services from 14 delivery teams on a managed Kubernetes service [@rr-handbook-10-1] [@rr-handbook-11-1]. This plan covers the shared production cluster of the primary region, which carries most of them, and its restore into the second region. The objective for a regional loss is 4 hours [@rr-handbook-12-6].

The order platform runs in the same cluster but has its own warm standby in the second region and its own continuity plan; it is out of scope here [@rr-handbook-12-6]. So are the managed databases, which have their own backups [@rr-handbook-12-2]. What remains is 31 namespaces, 9 of them with persistent data, about 2.4 TB [@rr-handbook-12-6].

<!-- standards -->

| Failure class | Response |
| :--- | :--- |
| Loss of a node or a zone | Workloads spread across three zones; the cluster carries on [@rr-handbook-11-3] |
| A namespace deleted or corrupted | Restore of the namespace and its volumes from the vault, within 4 hours |
| Loss of the primary region | Restore of the cluster into an account of the second region, within 4 hours |
| Attack on the production organization | Restore from the vault, whose copies are immutable for 35 days in a separate cloud organization [@rr-handbook-12-3] |

: Failure classes {#tbl-classes}

# Business Impact Analysis {#sec-business_impact_analysis}

<!-- bcdr-bia -->

The store replenishment service sets the plan's most visible deadline. Without it, stores order stock by hand; for most of a day that is possible, for longer it empties shelves [@rr-handbook-12-6]. The platform services of tier 0 come first in every restore, because nothing else starts without them.

# Risk Assessment {#sec-risk_assessment}

| Risk | Found by | Control |
| :--- | :--- | :--- |
| Secrets encrypted with a key held only in the primary region | First regional drill, October 2027 | Keys for cluster secrets replicated to the second region [@rr-handbook-12-6] |
| Snapshots of one storage class not copied to the second region | First regional drill | Cross-region copies for every storage class [@rr-handbook-12-6] |
| Workloads started before the storage driver was ready | First regional drill | Restore pipeline waits for add-on readiness [@rr-handbook-12-6] |
| Backups deleted or encrypted by an attacker | Design | Vault in a separate cloud organization, immutable for 35 days [@rr-handbook-12-3] |
| Restores never tested | Design | Monthly and quarterly tests, results to the risk team [@rr-handbook-12-5] |

: Risks and controls {#tbl-risks}

# Continuity Strategies {#sec-continuity_strategies}

The strategy is backup and restore. A warm standby of the whole shared cluster would double its cost for services whose tolerances allow a restore [@rr-assumptions]. The backup tool copies cluster objects and volume snapshots daily to the vault, immutable for 35 days [@rr-handbook-12-3]. The cluster itself is not backed up: it is rebuilt from code, and its add-ons are synced from Git [@rr-handbook-12-6].

The three storage classes, zonal standard, zonal fast and regional replicated, all have snapshot copies in the second region since November 2027 [@rr-handbook-12-1] [@rr-handbook-12-6]. The message broker runs three replicas and is restored from its volumes; its 24-hour RPO is acceptable because the replenishment service republishes the day's orders to stores from its own database after a restore [@rr-assumptions]. The search engine's index is rebuilt from its source data rather than restored; its snapshots are kept only to shorten that rebuild, which is why it is listed with the restored services [@rr-handbook-12-2] [@rr-assumptions].

@fig-restore shows the restore in the order the first drill taught.

```diagram
type: deployment
id: fig-restore
title: "Restoring the shared production cluster into the second region"
alt: "The restore pipeline builds a fresh cluster from code in an isolated account of the second region. The GitOps agent syncs the add-ons from Git. Secrets and workload identities are restored next, using the key replicated to the second region. The pipeline waits for the storage driver and the other add-ons to be ready, then restores volumes and objects from the vault's cross-region copies. Each service's checks run last."
relation_labels: technology
elements:
  - {id: pipe, kind: container, label: "Restore pipeline", technology: "From code", description: "Cluster and node pools", at: [0, 0]}
  - {id: git, kind: database, label: "Platform repository", technology: "Git", description: "Add-ons", at: [1, 0]}
  - {id: addons, kind: container, label: "Add-ons", technology: "GitOps agent", description: "Storage driver first", at: [0, 1]}
  - {id: secrets, kind: container, label: "Secrets and identities", technology: "Key in both regions", description: "Before workloads", at: [1, 1]}
  - {id: work, kind: container, label: "31 namespaces", technology: "Workloads", description: "9 with data", at: [0, 2]}
  - {id: vault, kind: database, label: "Backup vault", technology: "Separate organization", description: "Immutable 35 days", at: [1, 3]}
nodes:
  - {id: rec, label: "Isolated account, second region", technology: "Managed Kubernetes", contains: [addons, secrets, work]}
relations:
  - {from: pipe, to: addons, label: "Builds", technology: "Code"}
  - {from: git, to: addons, label: "Syncs", technology: "GitOps"}
  - {from: addons, to: secrets, label: "Then", technology: "Readiness gate"}
  - {from: secrets, to: work, label: "Then", technology: "Readiness gate"}
  - {from: vault, to: work, label: "Volumes", technology: "Copies"}
```

# Recovery Procedures {#sec-recovery_procedures}

The runbook places volumes and databases after secrets and storage drivers; that order came from the first drill [@rr-handbook-12-4].

| Step | Planned | First drill, October 2027 | Second drill, January 2028 |
| :--- | :--- | :--- | :--- |
| Cluster and add-ons from code | 45 min | 1 h 05 min | 50 min |
| Secrets and identities | 15 min | 1 h 40 min | 10 min |
| Volumes and objects restored | 1 h 30 min | 3 h 20 min | 1 h 15 min |
| Checks and fixes | 30 min | 1 h 05 min | 25 min |
| Total | 3 h | 7 h 10 min | 2 h 40 min |

: The regional restore step by step [@rr-handbook-12-6] {#tbl-steps}

A regional restore is declared by the incident commander. The platform team runs the pipeline; each namespace owner runs the checks of their services and confirms them in the incident channel [@rr-assumptions].

# Roles and Communication {#sec-roles_and_communication}

| Role | During a restore |
| :--- | :--- |
| Incident commander | Declares the restore and sets the order of services if time is short |
| Kubernetes platform on-call | Runs the restore pipeline; owns tier 0 |
| Namespace owners | Run their services' checks; confirm |
| Store replenishment team lead | Decides when stores switch to manual ordering and back |
| Resilience lead | Records times; reports to the risk team |

: Roles {#tbl-roles}

# Exercising and Testing {#sec-exercising_and_testing}

One volume and one namespace are restored every month, and the shared production cluster every quarter; results go to the risk team [@rr-handbook-12-5]. Quarterly drills run in an isolated account and never touch production, so they can run in the peak season too [@rr-handbook-12-6].

| Test | Date | Result |
| :--- | :--- | :--- |
| Quarterly restores in the primary region | January, April and July 2027 | Within 4 hours [@rr-assumptions] |
| First regional restore drill (month 22) | 12 October 2027 | 7 h 10 min: a secrets key only in the primary region, zonal fast snapshots not copied, workloads before the storage driver [@rr-handbook-12-6] |
| Second regional restore drill (month 25) | 18 January 2028 | 2 h 40 min [@rr-handbook-12-6] |
| Regional restore drill | 11 April 2028 | 2 h 55 min [@rr-assumptions] |
| Regional restore drill | 11 July 2028 | 2 h 35 min [@rr-assumptions] |

: Tests {#tbl-tests}

Had the region failed in October 2027, two namespaces would have been unreadable for hours. One was the store replenishment service, and stores would have ordered stock by hand for most of a day [@rr-handbook-12-6].

<!-- bcdr-tests -->

# Maintenance and Review {#sec-maintenance_and_review}

The plan is reviewed after every drill that misses its objective, after every incident that needs a restore and each January. A namespace that adds persistent data joins the plan before its first production release [@rr-assumptions].
