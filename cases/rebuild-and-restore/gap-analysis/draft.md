---
title: "Gap Analysis: Rebuilding the Order Platform's Test Environment from Code"
doc_type: "gap-analysis"
subtitle: "From two days and 14 manual steps to two hours and none, one rebuild at a time"
scope: "Everything the order platform's test environment needs to be rebuilt from code, images and backups: cluster, add-ons, database, queues, DNS, certificates and secrets"
baseline_date: "2027-02-01"
target_date: "2027-06-07"
version: "1.1.0"
status: "Approved"
owner: "Kubernetes platform team lead"
language: "en"
date: "2027-06-18"
diagram_style: outline
data:
  blocks: "data/blocks.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Kubernetes platform team lead"
  reviewers:
    - "Order platform team lead"
    - "Resilience lead"
    - "Network team lead"
  approvers:
    - "Head of infrastructure"
  history:
    - version: "1.0.0"
      date: "2027-02-12"
      author: "Kubernetes platform team lead"
      changes: "After the first rebuild: 14 manual steps grouped in four work packages, one closed per rebuild"
    - version: "1.1.0"
      date: "2027-06-18"
      author: "Kubernetes platform team lead"
      changes: "After the fifth rebuild: all work packages closed; the registry gap found in April added (G-09, G-10)"
---

# Purpose and Scope {#sec-purpose_scope}

The resilience team asked for proof that the order platform could be rebuilt from code [@rr-handbook-9-6]. The Kubernetes platform team and the order platform team chose its test environment, one cluster, a managed database, queues and DNS, and rebuilt it in a separate account on Monday 1 February 2027 [@rr-handbook-9-6] [@rr-assumptions]. It took about two days and stopped at 14 manual steps, among them a DNS zone delegation and a certificate created by hand [@rr-handbook-9-4].

This analysis compares that first rebuild with the target: a rebuild that uses only code, images and backups from the vault, with no manual step, in about two hours [@rr-handbook-9-6]. The method was to rebuild every month and remove, each time, the two or three steps that cost most time [@rr-handbook-9-6].

<!-- standards -->

# Baseline Architecture {#sec-baseline}

At the first rebuild the cluster, its node pools and the queues came from code, and the cluster's GitOps agent synced the add-ons and services [@rr-handbook-9-2]. Everything around them was done by hand.

| Group | Manual steps in the first rebuild |
| :--- | :--- |
| DNS | Delegate the test subdomain from the parent zone; create the database endpoint record; update the gateway records |
| Certificates | Request the certificate for the test names; install it in the gateway; add the internal trust bundle; renew the one that expired during the rebuild |
| Database | Restore from a snapshot in the console; load masked data; write the new credentials into the secrets manager |
| Secrets | Grant the cluster access to its secrets encryption key; seed the agent's repository credential |
| Capacity | Scale node pools by hand when restore jobs stayed pending; rerun the syncs that had failed meanwhile |

: The 14 manual steps of the first rebuild [@rr-handbook-9-4] [@rr-assumptions] {#tbl-steps}

The two days were mostly waiting: for the network team to delegate the subdomain, for a certificate, for an engineer who knew the database restore [@rr-assumptions].

# Target Architecture {#sec-target}

The rebuild pulls nothing that a real recovery after an attack on production could not use. @fig-rebuild shows the path.

```diagram
type: deployment
id: fig-rebuild
title: "A rebuild from code, images and backups"
alt: "The bootstrap pipeline, stored in the vault, creates the account, cluster and node pools from infrastructure code, delegates DNS and issues certificates, seeds secrets from the vault and starts the GitOps agent. The agent syncs add-ons and services from the platform repository, pulling images from the environment's registry setting, never from the production registry. A restore job loads the weekly masked copy of the database."
relation_labels: technology
elements:
  - {id: boot, kind: container, label: "Bootstrap pipeline", technology: "Stored in the vault", description: "Account, cluster, DNS, certificates, secrets", at: [0, 0]}
  - {id: git, kind: database, label: "Platform repository", technology: "Git", description: "Add-ons and services", at: [1, 1]}
  - {id: agent, kind: container, label: "GitOps agent", technology: "In the cluster", description: "Syncs from Git", at: [0, 1]}
  - {id: reg, kind: database, label: "Environment registry", technology: "Signed images", description: "Set per environment", at: [1, 2]}
  - {id: db, kind: database, label: "Test database", technology: "Managed service", description: "Weekly masked copy", at: [0, 2]}
  - {id: copy, kind: database, label: "Masked copy", technology: "Backup storage", description: "Refreshed weekly", at: [0, 3]}
nodes:
  - {id: env, label: "Rebuilt test environment", technology: "Separate account", contains: [agent, db]}
relations:
  - {from: boot, to: agent, label: "Creates and seeds", technology: "Pipeline"}
  - {from: agent, to: git, label: "Syncs", technology: "Read-only"}
  - {from: agent, to: reg, label: "Pulls images", technology: "Registry setting"}
  - {from: boot, to: db, label: "Restore job", technology: "Pipeline"}
  - {from: copy, to: db, label: "Data", technology: "Restore"}
```

# Gap Matrices {#sec-gap_matrix}

<!-- gap-summary -->

<!-- gap-matrix -->

# Consolidated Gaps, Solutions and Dependencies {#sec-consolidated}

<!-- gap-consolidated -->

| Work package | Content | Rebuild that proved it | Duration | Manual steps left |
| :--- | :--- | :--- | :--- | :--- |
| — | First rebuild | 1 February 2027 | About 2 days | 14 |
| WP-01 Names and certificates | DNS delegation and certificates into code | 1 March 2027 | 9 hours | 7 |
| WP-02 Data | Database restore automated from the weekly masked copy | 5 April 2027 | 5 hours | 4 |
| WP-03 Secrets and registry | Secrets bootstrap from the vault; registry setting per environment; admission policy | 3 May 2027 | 3 hours | 2 |
| WP-04 Capacity and measure | Node pools pre-sized for the restore; duration as a team measure | 7 June 2027 | 2 hours | 0 |

: Work packages and the rebuilds that proved them [@rr-handbook-9-6] [@rr-assumptions] {#tbl-work-packages}

**The gap a passing rebuild hid.** The rebuild of 5 April passed, but a check found that two add-ons had pulled their images from the production registry [@rr-handbook-9-6]. Their manifests named the registry directly instead of using the environment's setting. In a real recovery after an attack on production, the production registry could not be trusted, and those add-ons would not have started [@rr-handbook-9-6]. G-09 and G-10 were added in this version: every manifest now takes its registry from the environment, and an admission policy in rebuild environments rejects images from production registries [@rr-handbook-9-6]. The registries this covers are the environment registries that exist today; whether a separate registry in the recovery vault is needed is a question for the order platform's rebuild exercises of 2028 [@rr-assumptions].

# Stakeholder Concerns and Impact {#sec-impact}

- **Order platform team.** Test data comes from a masked copy refreshed weekly, never from production itself [@rr-handbook-9-6]. The rebuilt environment replaces the test environment for the day and is then destroyed.
- **Network team.** Delegations for rebuild environments are made by the shared DNS stack's code, not by request [@rr-handbook-17-1].
- **Resilience team.** The rebuild runs on the first Monday of each month and its duration is reported with the platform's measures [@rr-handbook-9-6].
- **Security architecture.** The bootstrap pipeline is stored in the vault, so a rebuild does not depend on the production pipeline [@rr-handbook-9-6].

# Transition and Next Steps {#sec-next_steps}

All four work packages closed by the fifth rebuild, on 7 June 2027: about two hours and no manual step [@rr-handbook-9-6]. The rebuild continues every month. The same method shapes the order platform's rebuild exercises from the vault, planned for months 27 and 33 [@rr-handbook-9-6].
