---
title: "One GitOps Agent per Cluster, with Add-ons Promoted in Four Steps"
doc_type: "adr"
adr_id: 1
status: "accepted"
date: "2026-10-20"
decision_makers:
  - "Kubernetes platform team lead"
  - "Security architecture"
consulted:
  - "Store and edge team lead"
  - "Order platform team lead"
  - "Observability and tooling team lead"
informed:
  - "All delivery teams"
  - "Head of infrastructure"
tags:
  - "gitops"
  - "kubernetes"
  - "promotion"
language: "en"
diagram_style: outline
---

# Context and Problem Statement {#sec-context}

In September 2026, when the shared clusters were rebuilt with their final address plan, the Kubernetes platform team installed one GitOps agent in the non-production cluster of the primary region and pointed it at all four shared clusters [@rr-handbook-9-1] [@rr-assumptions]. Within a month it reverted about 40 changes that engineers had made by hand during incidents and load tests [@rr-handbook-9-1]. GitOps was working; the question was how to run it for 2027.

Two more clusters arrive with the data and AI platforms. The store clusters, in 12 pilot stores now and in all 220 stores by 2028, are configured by a script per store [@rr-handbook-13-5] [@rr-assumptions]. The central agent holds administrator credentials for production clusters in a non-production cluster, and when it stops, no cluster is reconciled. Where should the agents run, and how should a change reach production?

<!-- standards -->

# Decision Drivers {#sec-drivers}

- Blast radius: one agent's failure or compromise should reach one cluster, not all of them [@rr-handbook-9-2].
- No production credentials outside production [@rr-assumptions].
- A change to a shared add-on reaches primary production last, after it has run elsewhere [@rr-handbook-9-3].
- Six engineers run the platform; the agents themselves must be cheap to operate [@rr-handbook-1-6] [@rr-assumptions].
- Up to 220 store clusters behind store links that can be offline for hours [@rr-handbook-13-5].

# Considered Options {#sec-options}

- Keep one central agent for all clusters
- Push from pipelines with cluster credentials
- One agent per cluster, pulling from Git, and a fleet tool for the stores

# Decision Outcome {#sec-outcome}

Chosen option: "One agent per cluster, pulling from Git, and a fleet tool for the stores", because each cluster then reconciles itself with credentials that never leave it, and a failed agent stops one cluster's syncs, not six [@rr-handbook-9-2].

| Option | Blast radius | Production credentials | Work to run |
| :--- | :--- | :--- | :--- |
| One central agent | All clusters | In the non-production cluster | One agent |
| Push from pipelines | All clusters the pipeline reaches | In the pipeline | No agents; no drift correction |
| Agent per cluster, fleet tool for stores | One cluster | Inside each cluster only | Six regional agents, one per sandbox cluster, and one fleet tool |

: The options compared [@rr-handbook-9-2] [@rr-assumptions] {#tbl-options}

- **Regional clusters.** One agent in each of the four shared and two dedicated clusters, pulling from the platform repository with read-only access [@rr-handbook-9-2].
- **Store clusters.** The fleet tool applies the same repositories to the store clusters, up to 220, in waves by country; a store that is offline catches up when its link returns [@rr-handbook-9-2] [@rr-handbook-13-5].
- **Promotion.** Shared add-ons move through four folders: sandbox, non-production, production in the second region and production in the primary region. Each step waits 24 hours without new alerts [@rr-handbook-9-3]. @fig-promotion shows the path.
- **Emergency changes.** Break-glass access stays for incidents. A break-glass change pauses the agent's sync for that resource; the pause expires after two working days, by when the change is written back to Git or the agent restores what Git says [@rr-handbook-9-5] [@rr-assumptions].

```diagram
type: sequence
id: fig-promotion
title: "An add-on change on its way to primary production"
alt: "The platform engineer merges an add-on change into the sandbox folder. The sandbox cluster's agent syncs it. After 24 hours without new alerts, the pipeline opens a pull request that copies the change to the non-production folder; its agent syncs. The same happens for production in the second region and, last, production in the primary region, each after 24 hours without new alerts."
participants:
  - id: eng
    kind: person
    label: Platform engineer
  - id: git
    kind: database
    label: Platform repository
  - id: second
    kind: container
    label: Agents, sandbox to second region
  - id: primary
    kind: container
    label: Agent, primary production
messages:
  - from: eng
    to: git
    label: Merge into sandbox folder
  - from: second
    to: git
    label: Sync sandbox, then non-production
  - from: git
    to: second
    label: 24 h without new alerts each
    kind: reply
  - from: second
    to: git
    label: Sync production, second region
  - from: primary
    to: git
    label: Sync after 24 h without new alerts
```

## Consequences {#sec-consequences}

- Good, because compromising one agent gives access to one cluster.
- Good, because the second region's production cluster sees every add-on change a day before the primary one, which carries most traffic.
- Bad, because the six regional agents and those of the sandbox clusters must be upgraded with their clusters and watched, and the promotion takes at least three days from sandbox to primary production.
- Bad, because an urgent fix needs break-glass or a skip of the waits, which the platform team lead must approve and record [@rr-assumptions].

## Confirmation {#sec-confirmation}

Confirmed when all six regional clusters and the store fleet reconcile from Git, the central agent is removed, and every break-glass change of the first quarter of 2027 has been written back within two working days [@rr-handbook-9-5] [@rr-assumptions].

# Pros and Cons of the Options {#sec-pros-cons}

## Keep one central agent for all clusters {#sec-option-central}

- Good, because one agent to run and one place to see every cluster's state.
- Bad, because production administrator credentials live in a non-production cluster, and one failure stops every sync.

## Push from pipelines with cluster credentials {#sec-option-push}

- Good, because no agents to run.
- Bad, because nothing corrects drift between deployments, and the pipeline needs standing credentials to every cluster.

## One agent per cluster, pulling from Git, and a fleet tool for the stores {#sec-option-agent-per-cluster}

- Good, because each cluster reconciles itself, and stores catch up after an outage of their link.
- Bad, because more agents to operate.

# More Information {#sec-more}

Appended on 25 January 2028: in 2027 the clusters recorded 19 break-glass changes. All were written back to Git within two working days, and three led to pipeline improvements [@rr-handbook-9-5]. The same repositories let the platform team rebuild the order platform's test environment from code every month; the gap analysis of this case records how. The decision stands.
