# Gap Analysis: Rebuilding the Order Platform's Test Environment from Code

*From two days and 14 manual steps to two hours and none, one rebuild at a time*

2027-06-18
<a id="sec-purpose_scope"></a>

# Purpose and Scope

The resilience team asked for proof that the order platform could be rebuilt from code [1]. The Kubernetes platform team and the order platform team chose its test environment, one cluster, a managed database, queues and DNS, and rebuilt it in a separate account on Monday 1 February 2027 [1] [2]. It took about two days and stopped at 14 manual steps, among them a DNS zone delegation and a certificate created by hand [3].

This analysis compares that first rebuild with the target: a rebuild that uses only code, images and backups from the vault, with no manual step, in about two hours [1]. The method was to rebuild every month and remove, each time, the two or three steps that cost most time [1].

This document follows The TOGAF Standard, 10th Edition: ADM Techniques, Gap Analysis (The Open Group, 2022) and [TOGAF 9.2, chapter 23 Gap Analysis (The Open Group, 2018)](https://pubs.opengroup.org/architecture/togaf9-doc/arch/chap23.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline"></a>

# Baseline Architecture

At the first rebuild the cluster, its node pools and the queues came from code, and the cluster's GitOps agent synced the add-ons and services [4]. Everything around them was done by hand.

<a id="tbl-steps"></a>**Table 1.** The 14 manual steps of the first rebuild [3] [2]

| Group | Manual steps in the first rebuild |
| :--- | :--- |
| DNS | Delegate the test subdomain from the parent zone; create the database endpoint record; update the gateway records |
| Certificates | Request the certificate for the test names; install it in the gateway; add the internal trust bundle; renew the one that expired during the rebuild |
| Database | Restore from a snapshot in the console; load masked data; write the new credentials into the secrets manager |
| Secrets | Grant the cluster access to its secrets encryption key; seed the agent's repository credential |
| Capacity | Scale node pools by hand when restore jobs stayed pending; rerun the syncs that had failed meanwhile |

The two days were mostly waiting: for the network team to delegate the subdomain, for a certificate, for an engineer who knew the database restore [2].

<a id="sec-target"></a>

# Target Architecture

The rebuild pulls nothing that a real recovery after an attack on production could not use. [Figure 1](#fig-rebuild) shows the path.

<a id="fig-rebuild"></a>

![The bootstrap pipeline, stored in the vault, creates the account, cluster and node pools from infrastructure code, delegates DNS and issues certificates, seeds secrets from the vault and starts the GitOps agent. The agent syncs add-ons and services from the platform repository, pulling images from the environment's registry setting, never from the production registry. A restore job loads the weekly masked copy of the database.](draft_files/diagram-1.svg)

Figure 1. Deployment diagram: A rebuild from code, images and backups

<a id="sec-gap_matrix"></a>

# Gap Matrices

<a id="tbl-gap-summary"></a>**Table 2.** Gap summary by architecture domain

| Architecture domain | Included | Eliminated | New | Gaps |
| :--- | ---: | ---: | ---: | ---: |
| Business | 0 | 0 | 1 | 1 |
| Data | 0 | 1 | 1 | 2 |
| Application | 1 | 1 | 0 | 1 |
| Technology | 2 | 2 | 3 | 5 |
| **Total** | **3** | **4** | **5** | **9** |

<a id="tbl-gap-matrix-business"></a>**Table 3.** Gap matrix: Business Architecture

| Baseline ↓ / Target → | Rebuild duration as a team measure | Eliminated |
| :--- | :--- | :--- |
| **New** | Develop |   |

<a id="tbl-gap-matrix-data"></a>**Table 4.** Gap matrix: Data Architecture

| Baseline ↓ / Target → | Masked copy of production data refreshed weekly | Eliminated |
| :--- | :--- | :--- |
| **Database restored from a snapshot in the console (3 steps)** |   | Correctly eliminated |
| **New** | Develop |   |

<a id="tbl-gap-matrix-application"></a>**Table 5.** Gap matrix: Application Architecture

| Baseline ↓ / Target → | Add-ons and services synced by the cluster's GitOps agent | Eliminated |
| :--- | :--- | :--- |
| **Add-ons and services synced by the cluster's GitOps agent** | Included |   |
| **Add-on manifests that name the production registry** |   | Correctly eliminated |
| **New** |   |   |

<a id="tbl-gap-matrix-technology"></a>**Table 6.** Gap matrix: Technology Architecture

| Baseline ↓ / Target → | Cluster and node pools from infrastructure code | Queues and buckets from the solution repository | Secrets bootstrap from the vault (2 steps) | Admission policy rejecting production registries in rebuild environments | Node pools sized for the restore (2 steps) | Eliminated |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Cluster and node pools from infrastructure code** | Included |   |   |   |   |   |
| **Queues and buckets from the solution repository** |   | Included |   |   |   |   |
| **DNS zone delegation and records created by hand (3 steps)** |   |   |   |   |   | Correctly eliminated |
| **Certificates requested and installed by hand (4 steps)** |   |   |   |   |   | Correctly eliminated |
| **New** |   |   | Develop | Develop | Develop |   |

<a id="sec-consolidated"></a>

# Consolidated Gaps, Solutions and Dependencies

<a id="tbl-gap-consolidated"></a>**Table 7.** Consolidated gaps, solutions and dependencies

| No. | Architecture | Gap | Potential solutions | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Business | New: Rebuild duration as a team measure (measurement) | Develop. Rebuild on the first Monday of each month; duration and manual steps reported (work package WP-04) | — |
| 2 | Data | Eliminated: Database restored from a snapshot in the console (3 steps) (tools) | Correctly eliminated. Restore job in the bootstrap pipeline from the latest masked copy (work package WP-02) | — |
| 3 | Data | New: Masked copy of production data refreshed weekly (information) | Develop. Weekly masking job writes the copy the rebuild restores (work package WP-02) | — |
| 4 | Application | Eliminated: Add-on manifests that name the production registry (tools) | Correctly eliminated. Registry setting per environment in every manifest (work package WP-03) | — |
| 5 | Technology | Eliminated: DNS zone delegation and records created by hand (3 steps) (tools) | Correctly eliminated. Subdomain delegation and records in the shared DNS stack; the rebuild creates them (work package WP-01) | — |
| 6 | Technology | Eliminated: Certificates requested and installed by hand (4 steps) (tools) | Correctly eliminated. Certificates issued automatically for the environment's names; trust bundle in the cluster's code (work package WP-01) | DNS zone delegation and records created by hand (3 steps) |
| 7 | Technology | New: Secrets bootstrap from the vault (2 steps) (tools) | Develop. Bootstrap pipeline stored in the vault seeds the agent's credentials and the secrets key access (work package WP-03) | — |
| 8 | Technology | New: Admission policy rejecting production registries in rebuild environments (tools) | Develop. Policy in the rebuild cluster's baseline (work package WP-03) | Add-on manifests that name the production registry |
| 9 | Technology | New: Node pools sized for the restore (2 steps) (tools) | Develop. Node pools pre-sized for the restore jobs and scaled down after (work package WP-04) | — |

<a id="tbl-work-packages"></a>**Table 8.** Work packages and the rebuilds that proved them [1] [2]

| Work package | Content | Rebuild that proved it | Duration | Manual steps left |
| :--- | :--- | :--- | :--- | :--- |
| — | First rebuild | 1 February 2027 | About 2 days | 14 |
| WP-01 Names and certificates | DNS delegation and certificates into code | 1 March 2027 | 9 hours | 7 |
| WP-02 Data | Database restore automated from the weekly masked copy | 5 April 2027 | 5 hours | 4 |
| WP-03 Secrets and registry | Secrets bootstrap from the vault; registry setting per environment; admission policy | 3 May 2027 | 3 hours | 2 |
| WP-04 Capacity and measure | Node pools pre-sized for the restore; duration as a team measure | 7 June 2027 | 2 hours | 0 |

**The gap a passing rebuild hid.** The rebuild of 5 April passed, but a check found that two add-ons had pulled their images from the production registry [1]. Their manifests named the registry directly instead of using the environment's setting. In a real recovery after an attack on production, the production registry could not be trusted, and those add-ons would not have started [1]. G-09 and G-10 were added in this version: every manifest now takes its registry from the environment, and an admission policy in rebuild environments rejects images from production registries [1]. The registries this covers are the environment registries that exist today; whether a separate registry in the recovery vault is needed is a question for the order platform's rebuild exercises of 2028 [2].

<a id="sec-impact"></a>

# Stakeholder Concerns and Impact

- **Order platform team.** Test data comes from a masked copy refreshed weekly, never from production itself [1]. The rebuilt environment replaces the test environment for the day and is then destroyed.
- **Network team.** Delegations for rebuild environments are made by the shared DNS stack's code, not by request [5].
- **Resilience team.** The rebuild runs on the first Monday of each month and its duration is reported with the platform's measures [1].
- **Security architecture.** The bootstrap pipeline is stored in the vault, so a rebuild does not depend on the production pipeline [1].

<a id="sec-next_steps"></a>

# Transition and Next Steps

All four work packages closed by the fifth rebuild, on 7 June 2027: about two hours and no manual step [1]. The rebuild continues every month. The same method shapes the order platform's rebuild exercises from the vault, planned for months 27 and 33 [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 9.6: Worked Example — Rebuilding the Test Environment in Two Hours*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch09-gitops-for-infrastructure.qmd
2. DocForge infrastructure engineering examples (2026). *A GitOps agent in every cluster, a test environment rebuilt in two hours, and a cluster restored into the other region: illustrative assumptions (cases/rebuild-and-restore/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 9.4: Rebuilding an Environment from Code*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch09-gitops-for-infrastructure.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 9.2: GitOps Tools*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch09-gitops-for-infrastructure.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 17.1: Running DNS*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch17-dns-proxies-vpns-and-certificates.qmd
