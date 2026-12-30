---
title: "Operating Model: Infrastructure as Products"
doc_type: "operating-model"
subtitle: "From three ticket-driven groups to five product teams and server operations, working as code"
organization: "Quillmere Retail Group, infrastructure engineering"
value_proposition: "Delivery teams get accounts, networks, clusters and servers that are built from code, owned by a named team and changed safely, within hours instead of weeks"
horizon: "30 June 2028, the last hall of the data centre closed"
integration: "high"
standardization: "high"
version: "1.2.0"
status: "Approved"
owner: "Head of infrastructure"
language: "en"
date: "2028-12-15"
diagram_style: outline
data:
  elements: "data/elements.yaml"
document_control:
  version: "1.2.0"
  status: "Approved"
  owner: "Head of infrastructure"
  reviewers:
    - "Cloud foundation team lead"
    - "Network team lead"
    - "Store and edge team lead"
    - "Head of cloud platform"
    - "Security architecture"
  approvers:
    - "Chief information officer"
  history:
    - version: "1.0.0"
      date: "2026-01-20"
      author: "Head of infrastructure"
      changes: "Five product teams and server operations; toil capped at half; first automation targets chosen from two weeks of toil measurement"
    - version: "1.1.0"
      date: "2026-08-18"
      author: "Head of infrastructure"
      changes: "After the store registry outage of 16 July: integration judged high, responsibility table for every shared product, edge review of network changes that reach stores"
    - version: "1.2.0"
      date: "2028-12-15"
      author: "Head of infrastructure"
      changes: "Year 3 review: measures against the targets of 1.0, model kept"
---

# Strategy and Value Proposition {#sec-context}

At the end of 2025 Quillmere Retail Group decided to leave its primary data centre within 30 months and to run most workloads in a primary cloud provider's two EU regions [@iac-handbook-23-4]. Its infrastructure staff then looked after about 1,900 instances across the data centre, a colocation site, the cloud and 220 store back offices [@iac-handbook-1-6]. They worked in three groups, servers, network and cloud, and most work arrived as tickets. A new cloud account took two to three weeks and passed through four tickets; about 40 % of cloud resources had been made by hand in consoles [@iac-handbook-1-6] [@iac-handbook-1-2].

The exit makes that way of working the bottleneck. The waves need new accounts every month, networks for each of them, and servers and clusters built the same way in four estates. Engineers already spent about 55 % of their time on manual tasks, above all account requests, certificate renewals and server patching [@iac-handbook-1-1]. About 14 % of infrastructure changes failed or needed a second attempt [@iac-handbook-1-5].

The value proposition is written for the delivery teams that use the infrastructure, not for the infrastructure groups. They need three things: an answer within hours, the same result every time, and a named team that fixes what breaks. Everything below is judged against those three.

<!-- standards -->

# Operating Model Type {#sec-type}

**Standardization is high.** Every product is built and changed the same way: code in a repository, review, a pipeline, and the same tools on every workstation and runner [@iac-handbook-1-4]. A firewall rule and a cluster add-on follow the same path to production.

**Integration is high.** Version 1.0 judged it low. The products looked independent: accounts, clusters, store networks and images, each with its own users. The store outage of July 2026 showed otherwise. A network change cut the store clusters off their registry, and the team that was paged could neither see nor undo the change [@iac-handbook-1-6]. Products that depend on each other share data and on-call duties, so the model is unification, not replication.

<!-- operating-model-type -->

# Operating Model Canvas {#sec-canvas}

<!-- operating-model-canvas -->

# Current Operating Model {#sec-current}

The three groups were organized by technology. The server group patched and restored data centre servers, the network group changed firewalls, links and DNS, and the cloud group created accounts and resources on request [@iac-handbook-1-6]. Each group kept its own queue and its own on-call rota.

| Symptom | What the delivery teams saw | Cause in the model |
| :--- | :--- | :--- |
| Slow accounts | Two to three weeks for a new account, four tickets | Each ticket waited in another group's queue [@iac-handbook-1-5] |
| Inconsistent results | Each account set up slightly differently | Steps done by hand from a wiki page [@iac-handbook-6-6] |
| Unknown resources | Resources without owner tags; nobody could say which method made them | Consoles, scripts and code used side by side [@iac-handbook-5-1] |
| Toil | Requests answered late; projects slipped | About 55 % of time on manual work [@iac-handbook-1-1] |
| Failed changes | About one change in seven retried | No review or plan before a change [@iac-handbook-1-5] |

: Symptoms of the year 0 model {#tbl-symptoms}

**Options compared.** Three ways forward were considered in December 2025 [@iac-assumptions].

| Option | Approach | Main drawback |
| :--- | :--- | :--- |
| Keep the groups, add automation | Each group scripts its own tickets | Hand-offs between groups stay; nobody owns a product end to end |
| One central platform team | All 48 engineers in one team with one backlog | Too large to run as one team; store and data centre work would crowd out the cloud |
| Product teams | Five teams by product, plus server operations until the exit | Needs product owners and agreed responsibilities between teams |

: Options for the infrastructure organization {#tbl-options}

The product teams were chosen because only they give each delivery team one owner to ask, and because server operations can shrink with the data centre without reorganizing the rest.

# Target Operating Model {#sec-target}

**Products and teams.** The head of infrastructure reorganized the groups into five product teams and a server operations team, about 48 engineers in all [@iac-handbook-1-6]. Each team has an owner, a backlog, users and service levels.

| Team | Engineers | Main products | Largest source of toil in year 1 |
| :--- | :--- | :--- | :--- |
| Cloud foundation | 8 | Accounts, guardrails, identity integration, modules | Account requests |
| Kubernetes platform | 6 | Shared clusters, add-ons | Cluster upgrades |
| Network | 12 | Hubs, links, DNS, store networks | Firewall rule changes |
| Store and edge | 10 | Store servers and edge clusters | Store server patching |
| Observability and tooling | 6 | Pipelines, monitoring, diagnosis tools, images | Certificate renewals |
| Server operations | 6 | Data centre servers until the exit | Patching and restores |

: Teams, products and toil {#tbl-teams}

@fig-teams shows the change in numbers. The server group kept six engineers as server operations and sent 14 to store and edge and to observability and tooling. Two network engineers joined those teams and two joined cloud foundation. The cloud group became cloud foundation and the Kubernetes platform. No one was hired or let go for the reorganization; the year 0 split is the head of infrastructure's count [@iac-assumptions].

The server group's 20 engineers were the five data centre engineers and nine server administrators of the data centre exit, and six engineers for store and colocation servers (enterprise cloud strategy cases). Server operations kept the five data centre engineers and one administrator until the exit [@iac-assumptions].

```diagram
type: units
id: fig-teams
title: "Infrastructure engineers by team, year 0 and year 1"
unit: "two engineers"
steps: ["Year 0 groups", "Year 1 teams"]
series: [{label: "Servers", counts: [10, 3]}, {label: "Network", counts: [8, 6]}, {label: "Cloud and platform", counts: [6, 7]}, {label: "Store, edge, tooling", counts: [0, 8]}]
```

**Working as code.** Every product is defined in code and changed through review and a pipeline [@iac-handbook-1-4]. From May 2027 the pipeline is the only writer to production accounts; engineers keep read access and elevate through break-glass roles for incidents [@iac-handbook-1-4]. Every infrastructure repository has a development container with the same pinned tools as the pipeline runners [@iac-handbook-1-3].

**Toil, measured and capped.** Before choosing what to automate, every engineer recorded manual work for two weeks [@iac-handbook-1-6]. The three largest sources became the first automation targets: account vending, certificate renewal and image rebuilds. Toil is capped at half of each engineer's time; above the cap, the team stops new feature work and spends that time automating its largest source of toil until it is back under the cap [@iac-handbook-1-6].

**Responsibility tables.** Since version 1.1, every shared product has a table of who builds it, who runs it and who repairs it, and which other teams can break it [@iac-handbook-1-6]. Teams that can be broken by a change get read access to that change and its rollback. Two rows of the tables show the form [@iac-assumptions].

| Shared product | Builds | Runs | Repairs | Can be broken by a change |
| :--- | :--- | :--- | :--- | :--- |
| Store network | Network team | Managed service provider; the pipeline through the controller from 2027 | Network on-call | Store and edge: read access to the change and its rollback |
| Shared clusters and add-ons | Kubernetes platform | Kubernetes platform | Kubernetes platform on-call | Solution teams and store and edge: upgrade notices and test clusters first |

: Two rows of the responsibility tables {#tbl-responsibility}

Each team also publishes its service levels. For example, cloud foundation vends a non-production account in under an hour and a production account in a day [@iac-handbook-6-6]. The network team makes a standard firewall rule change within one working day, and the Kubernetes platform upgrades the shared clusters three times a year [@iac-assumptions].

@fig-store-change shows the path of a network change that reaches the stores once the pipeline drove the store routers' controller in 2027; in 2026 the same review led to a ticket for the managed service provider, with rollback instructions.

```diagram
type: swimlane
orientation: landscape
id: fig-store-change
title: "A network change that reaches the stores, from 2027"
alt: "Swimlane with three lanes. The network team opens a pull request for a store network change. The pipeline checks whether the change touches store subnets or the paths to the registry and the hubs. If it does, the store and edge team reviews it. The pipeline applies the change in a pilot store first, then in waves. If store clusters lose the registry, the store and edge on-call can see the change and run its rollback."
lanes:
  - {id: net, label: Network team}
  - {id: pipe, label: Pipeline}
  - {id: edge, label: Store and edge team}
steps:
  - {id: pr, lane: net, kind: task, label: "Pull request", at: 0}
  - {id: touch, lane: pipe, kind: decision, label: "Touches stores?", at: 1}
  - {id: review, lane: edge, kind: task, label: "Edge review", at: 2}
  - {id: pilot, lane: pipe, kind: task, label: "Pilot store, then waves", at: 3}
  - {id: watch, lane: edge, kind: task, label: "Sees change, can roll back", at: 4}
flows:
  - {from: pr, to: touch}
  - {from: touch, to: review, label: "yes"}
  - {from: touch, to: pilot, label: "no"}
  - {from: review, to: pilot}
  - {from: pilot, to: watch}
```

**Suppliers.** A managed service provider still operates the store routers and their controller; from 2027 the retailer drives store network changes from its own repository through the controller's interface [@iac-handbook-16-2]. The migration partner of the exit works in the retailer's repositories under the same review rules.

# Changes and Transition {#sec-changes}

<!-- operating-model-changes -->

The changes ran in three steps [@iac-assumptions]:

1. **January to March 2026: teams and measures.** Teams formed with their owners; two weeks of toil measurement; one default infrastructure tool; the landing zone, module library and shared network repositories created [@iac-handbook-5-3] [@iac-handbook-6-1].
2. **March 2026 to April 2027: code and self-service.** Account vending from a pull request, live in April 2026; the import of the 31 existing accounts in four batches; certificate renewal automated [@iac-handbook-6-6] [@iac-handbook-5-6].
3. **From May 2027: pipeline only.** From April 2026 console write access was removed for each account on the day its code was merged. The last organization-wide console write roles, not tied to one account, were removed on 30 April 2027. The pipeline is the only writer to production [@iac-handbook-1-4]. Development containers reached every repository during 2027 [@iac-handbook-1-3].

**The July 2026 outage.** On 16 July 2026 a store network change broke the store edge clusters' access to the registry. The network team had requested it, and the managed service provider applied it. The outage lasted 2 hours 10 minutes in the 12 pilot stores, which sold through offline tills [@iac-handbook-1-6]. The store and edge team was paged within minutes, but could not see the change or run its rollback; the network on-call found it. Version 1.1 added the responsibility tables, read access to changes for the teams they can break, and the edge review of store network changes.

# Governance {#sec-governance}

The head of infrastructure owns the model and reviews it every year with the team leads. Four measures are reported every quarter to the chief information officer, with toil by team [@iac-handbook-1-5]:

| Measure | Start (January 2026) | Targets in 1.0 (year 1 / year 3) | Year 3 (2028) |
| :--- | :--- | :--- | :--- |
| Lead time for a new account | Two to three weeks | Under one day | Under an hour for non-production; one day for production, after security review, which is kept deliberately: target met for non-production only [@iac-handbook-6-6] |
| Cloud resources from code | About 60 % not made by hand, much of it scripts or code without remote state, which the measure does not count | About 90 % by end of 2027 | About 97 %; the rest documented exceptions [@iac-handbook-1-2] |
| Infrastructure change failure rate | About 14 % | Under 7 % / about 5 % | About 5 % [@iac-handbook-1-5] |
| Toil | About 55 % | Below the cap of half / about 30 % | About 30 % [@iac-handbook-1-6] |

: Measures of the model {#tbl-measures}

The 2028 review kept the model. Server operations shrank as the data centre's halls closed, the last in June 2028: four of its six engineers moved to other teams, and two remain for the colocation servers until they are retired [@iac-handbook-23-4] [@iac-assumptions]. A new engineer's setup fell from about eight days to one day with the development containers [@iac-handbook-1-3].
