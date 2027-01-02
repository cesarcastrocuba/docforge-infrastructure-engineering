# One GitOps Agent per Cluster, with Add-ons Promoted in Four Steps

2026-10-20
<a id="sec-context"></a>

# Context and Problem Statement

In September 2026, when the shared clusters were rebuilt with their final address plan, the Kubernetes platform team installed one GitOps agent in the non-production cluster of the primary region and pointed it at all four shared clusters [1] [2]. Within a month it reverted about 40 changes that engineers had made by hand during incidents and load tests [1]. GitOps was working; the question was how to run it for 2027.

Two more clusters arrive with the data and AI platforms. The store clusters, in 12 pilot stores now and in all 220 stores by 2028, are configured by a script per store [3] [2]. The central agent holds administrator credentials for production clusters in a non-production cluster, and when it stops, no cluster is reconciled. Where should the agents run, and how should a change reach production?

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-drivers"></a>

# Decision Drivers

- Blast radius: one agent's failure or compromise should reach one cluster, not all of them [4].
- No production credentials outside production [2].
- A change to a shared add-on reaches primary production last, after it has run elsewhere [5].
- Six engineers run the platform; the agents themselves must be cheap to operate [6] [2].
- Up to 220 store clusters behind store links that can be offline for hours [3].

<a id="sec-options"></a>

# Considered Options

- Keep one central agent for all clusters
- Push from pipelines with cluster credentials
- One agent per cluster, pulling from Git, and a fleet tool for the stores

<a id="sec-outcome"></a>

# Decision Outcome

Chosen option: "One agent per cluster, pulling from Git, and a fleet tool for the stores", because each cluster then reconciles itself with credentials that never leave it, and a failed agent stops one cluster's syncs, not six [4].

<a id="tbl-options"></a>**Table 1.** The options compared [4] [2]

| Option | Blast radius | Production credentials | Work to run |
| :--- | :--- | :--- | :--- |
| One central agent | All clusters | In the non-production cluster | One agent |
| Push from pipelines | All clusters the pipeline reaches | In the pipeline | No agents; no drift correction |
| Agent per cluster, fleet tool for stores | One cluster | Inside each cluster only | Six regional agents, one per sandbox cluster, and one fleet tool |

- **Regional clusters.** One agent in each of the four shared and two dedicated clusters, pulling from the platform repository with read-only access [4].
- **Store clusters.** The fleet tool applies the same repositories to the store clusters, up to 220, in waves by country; a store that is offline catches up when its link returns [4] [3].
- **Promotion.** Shared add-ons move through four folders: sandbox, non-production, production in the second region and production in the primary region. Each step waits 24 hours without new alerts [5]. [Figure 1](#fig-promotion) shows the path.
- **Emergency changes.** Break-glass access stays for incidents. A break-glass change pauses the agent's sync for that resource; the pause expires after two working days, by when the change is written back to Git or the agent restores what Git says [7] [2].

<a id="fig-promotion"></a>

![The platform engineer merges an add-on change into the sandbox folder. The sandbox cluster's agent syncs it. After 24 hours without new alerts, the pipeline opens a pull request that copies the change to the non-production folder; its agent syncs. The same happens for production in the second region and, last, production in the primary region, each after 24 hours without new alerts.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: An add-on change on its way to primary production

<a id="sec-consequences"></a>

## Consequences

- Good, because compromising one agent gives access to one cluster.
- Good, because the second region's production cluster sees every add-on change a day before the primary one, which carries most traffic.
- Bad, because the six regional agents and those of the sandbox clusters must be upgraded with their clusters and watched, and the promotion takes at least three days from sandbox to primary production.
- Bad, because an urgent fix needs break-glass or a skip of the waits, which the platform team lead must approve and record [2].

<a id="sec-confirmation"></a>

## Confirmation

Confirmed when all six regional clusters and the store fleet reconcile from Git, the central agent is removed, and every break-glass change of the first quarter of 2027 has been written back within two working days [7] [2].

<a id="sec-pros-cons"></a>

# Pros and Cons of the Options

<a id="sec-option-central"></a>

## Keep one central agent for all clusters

- Good, because one agent to run and one place to see every cluster's state.
- Bad, because production administrator credentials live in a non-production cluster, and one failure stops every sync.

<a id="sec-option-push"></a>

## Push from pipelines with cluster credentials

- Good, because no agents to run.
- Bad, because nothing corrects drift between deployments, and the pipeline needs standing credentials to every cluster.

<a id="sec-option-agent-per-cluster"></a>

## One agent per cluster, pulling from Git, and a fleet tool for the stores

- Good, because each cluster reconciles itself, and stores catch up after an outage of their link.
- Bad, because more agents to operate.

<a id="sec-more"></a>

# More Information

Appended on 25 January 2028: in 2027 the clusters recorded 19 break-glass changes. All were written back to Git within two working days, and three led to pipeline improvements [7]. The same repositories let the platform team rebuild the order platform's test environment from code every month; the gap analysis of this case records how. The decision stands.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 9.1: Reconciliation Loops*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch09-gitops-for-infrastructure.qmd
2. DocForge infrastructure engineering examples (2026). *A GitOps agent in every cluster, a test environment rebuilt in two hours, and a cluster restored into the other region: illustrative assumptions (cases/rebuild-and-restore/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 13.5: Fleet Operations*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch13-extending-and-operating-clusters.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 9.2: GitOps Tools*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch09-gitops-for-infrastructure.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 9.3: Promotion between Environments*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch09-gitops-for-infrastructure.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 1.6: Worked Example — The Infrastructure Team of the Retailer*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch01-infrastructure-engineering-foundations.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 9.5: Emergency Changes*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch09-gitops-for-infrastructure.qmd
