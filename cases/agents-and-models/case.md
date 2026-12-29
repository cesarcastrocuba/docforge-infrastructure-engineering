---
title: A sandbox that could read its host's credentials, an agent that removed a deletion protection, and a model that cost less after its first week
summary: The Kubernetes platform team builds a microVM sandbox where coding agents run builds and tests, and closes a path to the host's credentials that a security test found; the cloud foundation team puts an agent to work on 600 infrastructure modules and learns from a development queue it replaced; and the AI platform team decides, after four months, where its self-hosted translation model belongs.
source:
  title: Infrastructure Engineering Handbook
  url: https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch21-infrastructure-for-self-hosted-models-and-agents.qmd
  section: "4.3, 4.4, 4.6, 20.2, 20.3, 20.4, 20.5, 20.6, 21.3, 21.4, 21.5, 21.6"
---
# A sandbox that could read its host's credentials, an agent that removed a deletion protection, and a model that cost less after its first week

This is the brief the Kubernetes platform team, the cloud foundation team and the AI platform team work from.
Facts marked *(handbook 4.6)* or similar come from the section of the *Infrastructure Engineering
Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed in
`assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group lets coding agents open pull requests from 2027 *(handbook 4.4)*. The agents
must build code and run tests against internal repositories and package mirrors, and code and test data
must stay in the EU regions *(handbook 4.6)*. The retailer has about 600 infrastructure modules, one
pipeline that applies every change, and plan summaries on every pull request *(handbook 20.2, 20.6)*.
Its AI platform reaches catalogue models through a model gateway, and it buys no accelerators: it uses
the cloud's *(handbook 21.6; cloud and network architecture cases)*.

## 2. Business context and drivers

- **Agents need somewhere safe to run code.** Managed sandbox services cannot reach the internal mirrors
  without exposing them *(handbook 4.6)*.
- **A backlog that grows.** Provider and module upgrades wait weeks and drift findings pile up; the
  oldest pending provider upgrade is 14 weeks old in early 2028 *(handbook 20.6)*.
- **Translation costs.** Product texts for nine countries reach about 1.8 million a month in 2028, and
  the catalogue model's bill rises with them *(handbook 21.6)*.

## 3. Current state

| Area | Early 2027 |
| --- | --- |
| Agent runtime | Read-only diagnostic agent; analysis agent in a sandboxed runtime on the AI cluster *(handbook 4.3)* |
| Infrastructure changes | Pipeline applies after review; plan summaries on every pull request *(handbook 20.2)* |
| Models | Catalogue models through the model gateway *(handbook 21.6)* |
| Accelerators | None owned; cloud accelerator pools on the AI cluster *(handbook 21.1)* |
| Engineers' test benches | Sandbox accounts with a monthly budget of EUR 300 *(handbook 4.5)* |

## 4. The problem

*Where do agents run the code they write without reaching anything they were not given; how does an
agent share the infrastructure backlog without the power to destroy; and which translation work belongs
on a model the retailer serves itself?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Isolated agent tasks | Sandboxes that reach anything outside the allow list | None *(handbook 4.6)* |
| Fast sandboxes | Median start time | Under 2 seconds *(handbook 4.6)* |
| A shorter backlog | Age of the oldest pending provider upgrade | Under 4 weeks *(assumed)* |
| Review effort held | Median review time of agent pull requests | About 10 minutes or less *(assumed)* |
| Cheaper translation | Cost per 1,000 texts against the catalogue model | Below 60 % at the same quality band *(assumed)* |

## 6. Scope

**In scope:** the microVM sandbox service; agents that change infrastructure code; serving an
open-weight translation model.

**Out of scope:** the developer platform that assigns coding tasks (the AI software engineering cases);
agents that operate production (the cloud and network architecture cases); the choice and governance of
models (the AI governance and AI systems cases).

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Kubernetes platform team lead | Sandbox hosts and their isolation | Owns the sandbox service (A) |
| Cloud foundation team lead | Infrastructure modules and their pipeline | Owns the agent pilot (A) |
| AI platform team lead | Model serving and accelerator capacity | Owns the translation service (A) |
| Security architecture | Isolation, identities and tests | Consulted; runs the security tests (C) |
| Developer platform lead | Coding agents that use the sandboxes | Consulted (C) |
| E-commerce content lead | Product texts in nine languages | Consulted on quality (C) |
| Legal | Model licences | Approves each open-weight model (A) |

## 8. Requirements

1. A reference architecture for agent sandboxes that every agent uses.
2. Learn from the first incident caused by an agent change.
3. A decision on where the translation model is served after four months of use.

## 9. Constraints

- Agents never hold apply rights or production credentials; the pipeline stays the only way to apply
  *(handbook 20.4)*.
- Code, test data and weights stay in the EU regions *(handbook 4.6, 21.4)*.
- Every open-weight model is approved by legal and registered with checksums *(handbook 21.4, 21.6)*.

## 10. Assumptions and open questions

The calendar, the sandbox capacity plan, the pilot's start date, the tickets, the criteria weights and
the scores are illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the engineers

1. A **reference architecture** for agent sandboxes.
2. A **postmortem** of the replaced development queue.
3. A **technology evaluation** of the translation model after four months.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Reference architecture | Requirement 1 |
| Postmortem | Requirement 2 |
| Technology evaluation | Requirement 3 |

## Trade-offs accepted

- MicroVMs on the retailer's own bare-metal hosts instead of a managed sandbox service: more to run, but
  internal mirrors stay private *(handbook 4.4, 4.6)*.
- Agents kept away from network exposure and identity changes, even where they could help *(handbook
  20.6)*.
- Online customer-facing models stay on the catalogue service; only batch translation is self-hosted
  *(handbook 21.6)*.

## What happened

- **The metadata path.** In August 2027 a security test ran a script in a sandbox that reached the
  link-local metadata address through the host and obtained the host's temporary credentials, which
  could list every task's results *(handbook 4.6; date per the book's month 20)*.
- **The first week of a model.** In January 2028 new replicas downloaded weights from the public hub for
  25 minutes each; a Monday batch went to the fallback and cost more than the catalogue model alone
  *(handbook 21.6; dates assumed)*.
- **The deletion protection.** On 18 April 2028 an agent upgrading a queue module removed a deletion
  protection flag; a reviewer approved a long diff, and the apply replaced a development message queue
  *(handbook 20.6; date assumed)*.
- **The outcome.** About 4,000 sandboxes a working day in 2028 with median start below two seconds;
  about 1,100 agent pull requests in the pilot's first six months, about 78 % merged without major
  rework, and the oldest pending provider upgrade down from 14 weeks to 2; translation at about 45 % of
  the catalogue model's cost *(handbook 4.6, 20.6, 21.6)*.

## Provenance

The facts come from Sections 4.3, 4.4, 4.6, 20.2 to 20.6, 21.3, 21.4, 21.5 and 21.6 of the
*Infrastructure Engineering Handbook*.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Secure software delivery cases*: [A coding agent that opens pull requests](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/site/coding-agent/index.html)
- *Secure software delivery cases*: [An open model in product search](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/site/open-model-search/index.html)
- *Cloud and network architecture cases*: [Mutual TLS for 38 services without a release freeze, and a night-time agent that may only do six things](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/mesh-and-agents/index.html)
- *Detection and response cases*: [When the agent is the incident](https://cesarcastrocuba.github.io/docforge-detection-response/site/agent-incident/index.html)
