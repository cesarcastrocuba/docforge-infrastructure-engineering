# Operating Model: Infrastructure as Products

*From three ticket-driven groups to five product teams and server operations, working as code*

2028-12-15
<a id="sec-context"></a>

# Strategy and Value Proposition

At the end of 2025 Quillmere Retail Group decided to leave its primary data centre within 30 months and to run most workloads in a primary cloud provider's two EU regions [1]. Its infrastructure staff then looked after about 1,900 instances across the data centre, a colocation site, the cloud and 220 store back offices [2]. They worked in three groups, servers, network and cloud, and most work arrived as tickets. A new cloud account took two to three weeks and passed through four tickets; about 40 % of cloud resources had been made by hand in consoles [2] [3].

The exit makes that way of working the bottleneck. The waves need new accounts every month, networks for each of them, and servers and clusters built the same way in four estates. Engineers already spent about 55 % of their time on manual tasks, above all account requests, certificate renewals and server patching [4]. About 14 % of infrastructure changes failed or needed a second attempt [5].

The value proposition is written for the delivery teams that use the infrastructure, not for the infrastructure groups. They need three things: an answer within hours, the same result every time, and a named team that fixes what breaks. Everything below is judged against those three.

This document follows [Andrew Campbell, Mikel Gutierrez and Mark Lancelott, Operating Model Canvas (Van Haren, 2017)](https://www.vanharen.net/blog/operating-model-canvas-3-minutes/) and Jeanne W. Ross, Peter Weill and David C. Robertson, Enterprise Architecture as Strategy (Harvard Business School Press, 2006). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-type"></a>

# Operating Model Type

**Standardization is high.** Every product is built and changed the same way: code in a repository, review, a pipeline, and the same tools on every workstation and runner [6]. A firewall rule and a cluster add-on follow the same path to production.

**Integration is high.** Version 1.0 judged it low. The products looked independent: accounts, clusters, store networks and images, each with its own users. The store outage of July 2026 showed otherwise. A network change cut the store clusters off their registry, and the team that was paged could neither see nor undo the change [2]. Products that depend on each other share data and on-call duties, so the model is unification, not replication.

<a id="tbl-operating-model-type"></a>**Table 1.** Operating model type

| Integration | Low standardization | High standardization |
| :--- | :--- | :--- |
| High integration | Coordination | **Unification** (chosen) |
| Low integration | Diversification | Replication |

<a id="sec-canvas"></a>

# Operating Model Canvas

<a id="tbl-operating-model-canvas"></a>**Table 2.** Operating Model Canvas

| Area | Covers | Elements |
| :--- | :--- | :--- |
| **Value proposition** | What is offered, to whom | Delivery teams get accounts, networks, clusters and servers that are built from code, owned by a named team and changed safely, within hours instead of weeks |
| **Processes** | The work, as value delivery chains | Standard requests; Changes to production; Toil; On-call and repair |
| **Organisation** | Who does the work: structure, roles and decision rights | Teams; Product ownership |
| **Locations** | Where the work is done, and the assets it needs | Estates |
| **Information** | Information systems and data that support the work | Inventory and lifecycle; Address allocation |
| **Suppliers** | Who supplies the inputs, and the relationships with them | Store network operation; Migration engineering partner |
| **Management system** | Planning, budgeting, performance, risk and governance | Measures; Workstations and tools |

<a id="sec-current"></a>

# Current Operating Model

The three groups were organized by technology. The server group patched and restored data centre servers, the network group changed firewalls, links and DNS, and the cloud group created accounts and resources on request [2]. Each group kept its own queue and its own on-call rota.

<a id="tbl-symptoms"></a>**Table 3.** Symptoms of the year 0 model

| Symptom | What the delivery teams saw | Cause in the model |
| :--- | :--- | :--- |
| Slow accounts | Two to three weeks for a new account, four tickets | Each ticket waited in another group's queue [5] |
| Inconsistent results | Each account set up slightly differently | Steps done by hand from a wiki page [7] |
| Unknown resources | Resources without owner tags; nobody could say which method made them | Consoles, scripts and code used side by side [8] |
| Toil | Requests answered late; projects slipped | About 55 % of time on manual work [4] |
| Failed changes | About one change in seven retried | No review or plan before a change [5] |

**Options compared.** Three ways forward were considered in December 2025 [9].

<a id="tbl-options"></a>**Table 4.** Options for the infrastructure organization

| Option | Approach | Main drawback |
| :--- | :--- | :--- |
| Keep the groups, add automation | Each group scripts its own tickets | Hand-offs between groups stay; nobody owns a product end to end |
| One central platform team | All 48 engineers in one team with one backlog | Too large to run as one team; store and data centre work would crowd out the cloud |
| Product teams | Five teams by product, plus server operations until the exit | Needs product owners and agreed responsibilities between teams |

The product teams were chosen because only they give each delivery team one owner to ask, and because server operations can shrink with the data centre without reorganizing the rest.

<a id="sec-target"></a>

# Target Operating Model

**Products and teams.** The head of infrastructure reorganized the groups into five product teams and a server operations team, about 48 engineers in all [2]. Each team has an owner, a backlog, users and service levels.

<a id="tbl-teams"></a>**Table 5.** Teams, products and toil

| Team | Engineers | Main products | Largest source of toil in year 1 |
| :--- | :--- | :--- | :--- |
| Cloud foundation | 8 | Accounts, guardrails, identity integration, modules | Account requests |
| Kubernetes platform | 6 | Shared clusters, add-ons | Cluster upgrades |
| Network | 12 | Hubs, links, DNS, store networks | Firewall rule changes |
| Store and edge | 10 | Store servers and edge clusters | Store server patching |
| Observability and tooling | 6 | Pipelines, monitoring, diagnosis tools, images | Certificate renewals |
| Server operations | 6 | Data centre servers until the exit | Patching and restores |

[Figure 1](#fig-teams) shows the change in numbers. The server group kept six engineers as server operations and sent 14 to store and edge and to observability and tooling. Two network engineers joined those teams and two joined cloud foundation. The cloud group became cloud foundation and the Kubernetes platform. No one was hired or let go for the reorganization; the year 0 split is the head of infrastructure's count [9].

The server group's 20 engineers were the five data centre engineers and nine server administrators of the data centre exit, and six engineers for store and colocation servers (enterprise cloud strategy cases). Server operations kept the five data centre engineers and one administrator until the exit [9].

<a id="fig-teams"></a>

![Elements: units-rule (units), unit-1-1-1 (units), unit-1-1-2 (units), unit-1-1-3 (units), unit-1-1-4 (units), unit-1-1-5 (units), unit-1-1-6 (units), unit-1-1-7 (units), unit-1-1-8 (units), unit-1-1-9 (units), unit-1-1-10 (units), unit-2-1-1 (units), unit-2-1-2 (units), unit-2-1-3 (units), unit-2-1-4 (units), unit-2-1-5 (units), unit-2-1-6 (units), unit-2-1-7 (units), unit-2-1-8 (units), unit-3-1-1 (units), unit-3-1-2 (units), unit-3-1-3 (units), unit-3-1-4 (units), unit-3-1-5 (units), unit-3-1-6 (units), unit-1-2-1 (units), unit-1-2-2 (units), unit-1-2-3 (units), unit-2-2-1 (units), unit-2-2-2 (units), unit-2-2-3 (units), unit-2-2-4 (units), unit-2-2-5 (units), unit-2-2-6 (units), unit-3-2-1 (units), unit-3-2-2 (units), unit-3-2-3 (units), unit-3-2-4 (units), unit-3-2-5 (units), unit-3-2-6 (units), unit-3-2-7 (units), unit-4-2-1 (units), unit-4-2-2 (units), unit-4-2-3 (units), unit-4-2-4 (units), unit-4-2-5 (units), unit-4-2-6 (units), unit-4-2-7 (units), unit-4-2-8 (units).](draft_files/diagram-1.svg)

Figure 1. Units diagram: Infrastructure engineers by team, year 0 and year 1

**Working as code.** Every product is defined in code and changed through review and a pipeline [6]. From May 2027 the pipeline is the only writer to production accounts; engineers keep read access and elevate through break-glass roles for incidents [6]. Every infrastructure repository has a development container with the same pinned tools as the pipeline runners [10].

**Toil, measured and capped.** Before choosing what to automate, every engineer recorded manual work for two weeks [2]. The three largest sources became the first automation targets: account vending, certificate renewal and image rebuilds. Toil is capped at half of each engineer's time; above the cap, the team stops new feature work and spends that time automating its largest source of toil until it is back under the cap [2].

**Responsibility tables.** Since version 1.1, every shared product has a table of who builds it, who runs it and who repairs it, and which other teams can break it [2]. Teams that can be broken by a change get read access to that change and its rollback. Two rows of the tables show the form [9].

<a id="tbl-responsibility"></a>**Table 6.** Two rows of the responsibility tables

| Shared product | Builds | Runs | Repairs | Can be broken by a change |
| :--- | :--- | :--- | :--- | :--- |
| Store network | Network team | Managed service provider; the pipeline through the controller from 2027 | Network on-call | Store and edge: read access to the change and its rollback |
| Shared clusters and add-ons | Kubernetes platform | Kubernetes platform | Kubernetes platform on-call | Solution teams and store and edge: upgrade notices and test clusters first |

Each team also publishes its service levels. For example, cloud foundation vends a non-production account in under an hour and a production account in a day [7]. The network team makes a standard firewall rule change within one working day, and the Kubernetes platform upgrades the shared clusters three times a year [9].

[Figure 2](#fig-store-change) shows the path of a network change that reaches the stores once the pipeline drove the store routers' controller in 2027; in 2026 the same review led to a ticket for the managed service provider, with rollback instructions.

<a id="fig-store-change"></a>

![Swimlane with three lanes. The network team opens a pull request for a store network change. The pipeline checks whether the change touches store subnets or the paths to the registry and the hubs. If it does, the store and edge team reviews it. The pipeline applies the change in a pilot store first, then in waves. If store clusters lose the registry, the store and edge on-call can see the change and run its rollback.](draft_files/diagram-2.svg)

Figure 2. Swimlane diagram: A network change that reaches the stores, from 2027

**Suppliers.** A managed service provider still operates the store routers and their controller; from 2027 the retailer drives store network changes from its own repository through the controller's interface [11]. The migration partner of the exit works in the retailer's repositories under the same review rules.

<a id="sec-changes"></a>

# Changes and Transition

<a id="tbl-operating-model-changes"></a>**Table 7.** From the current to the target operating model

| Area | Element | Current | Target | Owner |
| :--- | :--- | :--- | :--- | :--- |
| Processes | **Standard requests** | Tickets for accounts, networks, firewall rules, certificates and servers; a new account takes two to three weeks and four tickets | Self-service from a pull request for accounts, network spokes and certificates; tickets only for exceptions | Cloud foundation team lead |
| Processes | **Changes to production** | Consoles, shell scripts and declarative code side by side; nobody can say which method made a resource | Code, review and a pipeline for every change; from May 2027 the pipeline is the only writer to production accounts, with break-glass roles for incidents | Head of infrastructure |
| Processes | **Toil** | About 55 % of engineering time on manual work; not measured by team | Measured every quarter by team; capped at half of each engineer's time; the largest sources automated first | Head of infrastructure |
| Processes | **On-call and repair** | Each group pages its own people; nobody owns a fault that crosses groups | On-call per product, with a responsibility table for build, run and repair of every shared product and read access to the changes that can break it | Head of infrastructure |
| Organisation | **Teams** | Three groups by technology: servers, network and cloud | Five product teams, cloud foundation, Kubernetes platform, network, store and edge, observability and tooling, plus server operations until the data centre closes | Head of infrastructure |
| Organisation | **Product ownership** | No owner, backlog or service level for shared components | Each product has an owner, a backlog, its users and service levels | Product team leads |
| Locations | **Estates** | Data centre, colocation site, two cloud regions and 220 store back offices, each looked after by whoever built it | The same products and methods in every estate; server operations shrinks hall by hall with the data centre exit | Head of infrastructure |
| Information | **Inventory and lifecycle** | Resources without owner tags; no record of how a resource was made | Every resource has an owner, a lifecycle state and a link to the code that defines it | Cloud foundation team lead |
| Information | **Address allocation** | A spreadsheet kept by the network team | An address management system that pipelines call to reserve ranges | Network team lead |
| Suppliers | **Store network operation** | A managed service provider operates the store routers by ticket | The provider keeps the routers and the controller; the retailer drives store network changes from its own repository | Network team lead |
| Suppliers | **Migration engineering partner** | Engaged for the exit waves | Works in the retailer's repositories and pipelines, under the same review rules as the retailer's engineers | Head of infrastructure |
| Management system | **Measures** | Ticket counts | Lead time for a new account, share of resources from code, change failure rate and toil, reviewed every quarter | Head of infrastructure |
| Management system | **Workstations and tools** | Each engineer installs tools by hand, with long-lived cloud keys on laptops | Pinned tools in development containers shared with the pipelines; short-lived credentials through single sign-on | Observability and tooling team lead |

The changes ran in three steps [9]:

1. **January to March 2026: teams and measures.** Teams formed with their owners; two weeks of toil measurement; one default infrastructure tool; the landing zone, module library and shared network repositories created [12] [13].
2. **March 2026 to April 2027: code and self-service.** Account vending from a pull request, live in April 2026; the import of the 31 existing accounts in four batches; certificate renewal automated [7] [14].
3. **From May 2027: pipeline only.** From April 2026 console write access was removed for each account on the day its code was merged. The last organization-wide console write roles, not tied to one account, were removed on 30 April 2027. The pipeline is the only writer to production [6]. Development containers reached every repository during 2027 [10].

**The July 2026 outage.** On 16 July 2026 a store network change broke the store edge clusters' access to the registry. The network team had requested it, and the managed service provider applied it. The outage lasted 2 hours 10 minutes in the 12 pilot stores, which sold through offline tills [2]. The store and edge team was paged within minutes, but could not see the change or run its rollback; the network on-call found it. Version 1.1 added the responsibility tables, read access to changes for the teams they can break, and the edge review of store network changes.

<a id="sec-governance"></a>

# Governance

The head of infrastructure owns the model and reviews it every year with the team leads. Four measures are reported every quarter to the chief information officer, with toil by team [5]:

<a id="tbl-measures"></a>**Table 8.** Measures of the model

| Measure | Start (January 2026) | Targets in 1.0 (year 1 / year 3) | Year 3 (2028) |
| :--- | :--- | :--- | :--- |
| Lead time for a new account | Two to three weeks | Under one day | Under an hour for non-production; one day for production, after security review, which is kept deliberately: target met for non-production only [7] |
| Cloud resources from code | About 60 % not made by hand, much of it scripts or code without remote state, which the measure does not count | About 90 % by end of 2027 | About 97 %; the rest documented exceptions [3] |
| Infrastructure change failure rate | About 14 % | Under 7 % / about 5 % | About 5 % [5] |
| Toil | About 55 % | Below the cap of half / about 30 % | About 30 % [2] |

The 2028 review kept the model. Server operations shrank as the data centre's halls closed, the last in June 2028: four of its six engineers moved to other teams, and two remain for the colocation servers until they are retired [1] [9]. A new engineer's setup fell from about eight days to one day with the development containers [10].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 23.4: Retiring Infrastructure Safely*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch23-evolving-infrastructure-code.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 1.6: Worked Example — The Infrastructure Team of the Retailer*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch01-infrastructure-engineering-foundations.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 1.2: The Lifecycle of Infrastructure*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch01-infrastructure-engineering-foundations.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 1.1: The Craft of Infrastructure Engineering*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch01-infrastructure-engineering-foundations.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 1.5: Teams and Responsibilities*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch01-infrastructure-engineering-foundations.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 1.4: Working as Code*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch01-infrastructure-engineering-foundations.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 6.6: Worked Example — Vending a New Account from a Pull Request*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch06-modules-environments-and-repositories.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 5.1: Declarative and Imperative*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch05-infrastructure-as-code-foundations.qmd
9. DocForge infrastructure engineering examples (2026). *Forty-eight engineers as product teams, 7,400 resources brought into code, and two accounts vended into one range: illustrative assumptions (cases/infrastructure-as-code/assumptions.yaml)*.
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 1.3: Toolbox and Workstation*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch01-infrastructure-engineering-foundations.qmd
11. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 16.2: Automating Network Devices*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch16-networks-as-code.qmd
12. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 5.3: Tools and Languages*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch05-infrastructure-as-code-foundations.qmd
13. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 6.1: Repository Layouts*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch06-modules-environments-and-repositories.qmd
14. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 5.6: Worked Example — From Click Operations to Code*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch05-infrastructure-as-code-foundations.qmd
