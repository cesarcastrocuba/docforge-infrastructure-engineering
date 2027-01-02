# Migration Plan: Bringing 31 Cloud Accounts into Code

*Import for long-lived resources, rebuild for simple ones, and a plan with no changes as the acceptance test*

2027-05-14
<a id="sec-context_and_scope"></a>

# Context and Scope

In January 2026 about 40 % of Quillmere Retail Group's cloud resources had been created in consoles [1]. Almost all of them were networks, databases and firewall rules in the 31 accounts built by hand. The retailer had 42 accounts in that cloud at the end of the first exit wave [2]. Some had no owner tag, and nobody could say whether a resource had been made in a console, by a script or by code, because the cloud team had used all three side by side [3].

The exit waves cannot build on that. A firewall rule changed in a console is invisible to review, a database without code cannot be rebuilt in another region, and a nightly plan cannot report drift on a resource it does not know [4]. This plan brings every resource of the 31 accounts into code, or retires it, while production keeps running.

**In scope:** every resource in the 31 hand-built accounts, grouped in four batches. **Out of scope:** the 11 accounts of the first exit wave, built from the landing zone's early code [2]; accounts vended after March 2026, which are born from code [5]; the data centre and store servers; the landing zone's organization policies, written as code from the start [6].

This document follows [AWS 7 Rs migration strategies](https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html) and [TOGAF Standard, 10th Edition, ADM phase F](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline"></a>

# Baseline

<a id="tbl-baseline"></a>**Table 1.** Baseline

| Item | January 2026 |
| :--- | :--- |
| Accounts | 31: 3 shared, 12 production, 14 non-production, 2 sandbox and legacy [1] |
| Resources | About 7,400 [1] |
| Made by hand | About 40 % of the retailer's cloud resources, almost all in these accounts; the rest of these accounts came from scripts or early code without shared state [7] [2] |
| Methods | Consoles, shell scripts, declarative code for a few accounts; provider-native templates in two older accounts [3] [8] |
| Tool | One multi-provider declarative tool chosen as the default in January 2026 [8] |
| State | None for the hand-made resources; local state files for some scripted ones [2] |
| Secrets in repositories | 46 credentials found by the first secret scan [9] |

<a id="sec-target"></a>

# Target

- Every long-lived resource of the 31 accounts is defined in declarative code in the repository its owner works in: the shared network repository, the landing zone repository or one repository per solution [10].
- State lives in a remote, locked, encrypted backend that few people can read [4].
- A nightly plan of every stack reports drift to its owner [1].
- Console write access is removed account by account; emergency console changes are followed by a pull request within two working days [1].
- No secret value sits in code, variable defaults or state outputs; credentials are references to the secrets manager [9].

<a id="sec-strategy_by_workload"></a>

# Strategy by Workload

The units of this plan are groups of resources in an account, not applications. This plan uses three methods of its own. In the inventory's 7 Rs column, import appears as retain, because the resource stays where it is, unchanged; rebuild appears as replatform. The strategy summary counts inventory rows, not resources [2]:

- **Import** (shown as retain): code is generated from the live resource, cleaned, and applied until the plan shows no changes. Networks, DNS and data stores are imported, because recreating them would interrupt production [1].
- **Rebuild** (shown as replatform): the resource is rebuilt from a library module and the old one removed. Compute and non-production resources are rebuilt, because a module brings tags, logging and guardrails that a generated copy lacks [1].
- **Retire**: the resource is deleted, or documented and left to die with its service.

<a id="tbl-migration-inventory"></a>**Table 2.** Workload inventory

| ID | Workload | Strategy | Wave | Complexity | Owner | Target | Depends on |
| :--- | :--- | :--- | ---: | :--- | :--- | :--- | :--- |
| B1-01 | Transit hubs of both EU regions (routes and attachments) | Retain | 1 | High | Network team lead | About 500 resources imported into the shared network repository; plan with no changes | — |
| B1-02 | DNS zones and resolvers | Retain | 1 | Medium | Network team lead | About 380 resources imported; every record keeps its time to live | — |
| B1-03 | Shared services account (directory connector and tooling) | Retain | 1 | Medium | Cloud foundation team lead | About 220 resources imported into the landing zone repository | B1-01 |
| B2-01 | Data stores of 12 production accounts (databases and buckets and queues) | Retain | 2 | High | Solution team leads | About 1,300 resources imported; deletion protection kept on every data store | B1-01 |
| B2-02 | Networks and firewall rules of 12 production accounts | Retain | 2 | High | Network team lead | About 900 resources imported into each solution repository | B1-01 |
| B2-03 | Compute of 12 production accounts (instance groups and functions) | Replatform | 2 | Medium | Solution team leads | About 900 resources rebuilt from library modules by rolling replacement | B2-02 |
| B2-04 | Old online order service on virtual machines | Retire | 2 | Low | Head of digital commerce | About 300 resources documented and left as they are until the service is switched off in November 2026 | — |
| B2-05 | Two older accounts on provider-native templates | Retain | 2 | Medium | Cloud foundation team lead | Templates kept and reviewed until the accounts are rebuilt in 2027 | — |
| B3-01 | Non-production networks and data of 14 accounts | Replatform | 3 | Medium | Solution team leads | About 1,000 resources rebuilt from modules; test data reloaded from masked copies | B2-02 |
| B3-02 | Non-production compute of 14 accounts | Replatform | 3 | Low | Solution team leads | About 1,600 resources rebuilt from modules | B3-01 |
| B4-01 | Engineer sandbox and a 2017 trial account | Retire | 4 | Low | Cloud foundation team lead | About 300 resources deleted or documented; sandbox replaced by vended sandboxes with nightly clean-up | — |

<a id="tbl-migration-strategies"></a>**Table 3.** Workloads per migration strategy

| Strategy | Workloads | Share |
| :--- | ---: | ---: |
| Retire | 2 | 18.2% |
| Retain | 6 | 54.5% |
| Rehost | 0 | 0.0% |
| Relocate | 0 | 0.0% |
| Repurchase | 0 | 0.0% |
| Replatform | 3 | 27.3% |
| Refactor | 0 | 0.0% |
| **Total** | **11** | **100.0%** |

The two older accounts on provider-native templates (B2-05) are counted in the production rows above. Their templates stay in use until the accounts are rebuilt with the default tool in 2027, so that two tools never manage the same resource [8].

<a id="sec-waves_and_schedule"></a>

# Waves and Schedule

<a id="tbl-batches"></a>**Table 4.** Batches [1] [2]

| Batch | Accounts | Resources | Method | Planned | Actual |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 Shared network and DNS | 3 | About 1,100 | Import, then clean | 2 March to 10 April 2026, 6 weeks | Finished 17 April, one week late [2] |
| 2 Production solutions | 12 | About 3,400 | Import data stores, rebuild compute | 4 May to 7 August 2026, 14 weeks | Finished 7 August |
| 3 Non-production | 14 | About 2,600 | Rebuild from modules | 7 September to 30 October 2026, 8 weeks | Finished 30 October |
| 4 Sandbox and legacy | 2 | About 300 | Delete or document | 11 to 22 January 2027, 2 weeks | Finished 22 January |

<a id="tbl-migration-waves"></a>**Table 5.** Migration waves

| Wave | Workloads | Count |
| ---: | :--- | ---: |
| 1 | B1-01 — Transit hubs of both EU regions (routes and attachments); B1-02 — DNS zones and resolvers; B1-03 — Shared services account (directory connector and tooling) | 3 |
| 2 | B2-01 — Data stores of 12 production accounts (databases and buckets and queues); B2-02 — Networks and firewall rules of 12 production accounts; B2-03 — Compute of 12 production accounts (instance groups and functions); B2-04 — Old online order service on virtual machines; B2-05 — Two older accounts on provider-native templates | 5 |
| 3 | B3-01 — Non-production networks and data of 14 accounts; B3-02 — Non-production compute of 14 accounts | 2 |
| 4 | B4-01 — Engineer sandbox and a 2017 trial account | 1 |

The order follows dependency. Every solution account routes through the transit hubs and resolves names through the shared DNS, so the shared network comes first, and a solution's import can reference the hubs as code instead of hard-coded identifiers [10]. Production comes second, while the cloud foundation team is fully staffed and before the December change freeze. Non-production follows, rebuilt rather than imported, using the modules that the production batch proved. The peak season is left free, and the last batch, with nothing in production, runs in January [2].

Each account was handled in a batch with its owning team, never by the cloud foundation team alone [1]. The owning team knows which resources matter, which have been forgotten and which hand-set values are deliberate. [Figure 1](#fig-loop) shows the loop that every account went through.

<a id="fig-loop"></a>

![The cloud foundation engineer opens a pull request with code generated from the account's existing resources. The pipeline runs a plan. The engineer keeps every property until the plan shows no changes; then simplifies the code one step at a time, with a plan between steps. The owning team reviews and merges. The pipeline applies, which changes nothing, and console write access to the account is removed. From then on a nightly plan reports drift to the owner.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: Bringing one account into code

The acceptance test of an import is a plan that shows no changes [1]. A plan that changes anything means the code describes a different resource from the one in production, and applying it would make production match the code instead of the other way round.

<a id="sec-dependencies"></a>

# Dependencies

<a id="tbl-dependencies"></a>**Table 6.** Dependencies

| Dependency | Needed by | Provided |
| :--- | :--- | :--- |
| Remote state backend, locked and encrypted, in the shared services account | Batch 1 | February 2026 [4] |
| Repository layout: module library, landing zone, shared network, one repository per solution | Batch 1 | February 2026 [10] |
| Library modules for instance groups, functions, networks and data stores | Batches 2 and 3 | Built during batch 1 [2] |
| Secret scan of all infrastructure repositories, and every credential found rotated | Batch 2 | 46 credentials rotated within a week in March 2026; 31 replaced by secrets manager references [9] |
| Pipelines with federated job tokens: read-only plan role, apply role on protected branches only | Batch 1 | February 2026 [11] |
| Break-glass roles for consoles after write access is removed | Batch 1 | March 2026 [12] |

[Figure 2](#fig-layout) shows where the imported code went. The shared network repository holds the hubs and DNS that every account uses; each solution repository references them through outputs of the shared stacks, not copied identifiers [10].

<a id="fig-layout"></a>

![Three kinds of repository feed one pipeline. The module library provides modules to the landing zone repository, the shared network repository and each solution repository. The shared network repository manages the transit hubs and DNS in the shared accounts. The landing zone repository manages the shared services account and the organization's policies. Each solution repository manages its own production and non-production accounts. All state is kept in one remote backend.](draft_files/diagram-2.svg)

Figure 2. Deployment diagram: Where the code of the 31 accounts lives

<a id="sec-data_migration"></a>

# Data Migration

No data moved. Data stores were imported in place, so their contents never left them [1]. Every imported production database, bucket and queue kept deletion protection, and the import checklist had reviewers confirm it in each plan [13] [2]. Non-production data stores rebuilt in batch 3 were reloaded from masked copies of production, never from production itself [2].

<a id="sec-cutover"></a>

# Cutover

For an imported account, cutover is the moment its code becomes the source of truth: the merge of the pull request whose plan shows no changes, followed the same day by the removal of console write access for that account [1]. Engineers kept read access to consoles.

For rebuilt compute, cutover is a rolling replacement. The module creates the new instance group or function beside the old one; traffic moves when health checks pass; the old resource is deleted in a later pull request, at least one working day after [2]. Production compute was replaced on working days between 10:00 and 15:00, never on a Friday.

<a id="sec-rollback"></a>

# Rollback

An import has nothing to roll back: the resources are unchanged. If the code proved wrong after the merge, the state entries could be removed and the resources returned to manual management, which was never needed [2]. A rebuilt instance group rolled back by sending traffic back to the old group, which stayed until the next pull request deleted it.

What can go wrong is an apply that changes production while the code is still being cleaned. That happened once, in the first batch, and [Figure 3](#fig-ttl) shows it.

<a id="fig-ttl"></a>

![An engineer cleans generated DNS code by removing properties believed to equal the provider's documented defaults, including the time to live. The plan shows 220 records changing, but the change reads as a small edit in a long plan, and the pull request is merged. The pipeline applies, and the records' time to live moves from 300 seconds, set by hand years earlier, to the provider default of one hour. Two days later a planned failover test of the supplier portal waits for cached answers to expire.](draft_files/diagram-3.svg)

Figure 3. Sequence diagram: How a cleaned default reached 220 DNS records

<a id="sec-validation_and_acceptance"></a>

# Validation and Acceptance

An account was accepted when four checks passed [1] [2]:

1. The plan of every stack in the account shows no changes.
2. The provider's resource inventory lists no resource that is not in state, apart from resources the provider creates itself, which are listed by type in the account's repository.
3. Every resource carries its owner and lifecycle tags.
4. Console write access is removed and the break-glass role has been tested once.

Check 2 found what the owning teams had forgotten: in batch 2, about 180 resources in the inventory had no owner and no code, most of them snapshots, test buckets and network interfaces left by deleted instances. Each was imported, deleted or listed as an exception with an owner [2].

<a id="tbl-results"></a>**Table 7.** Acceptance and results

| Measure | Target | Result, April 2027 |
| :--- | :--- | :--- |
| Accounts in code or retired | 31 | 31 [2] |
| Console write access | Removed everywhere | Removed everywhere; break-glass used for 11 emergency fixes, several not written back within two working days (see drift) [2] |
| Cloud resources from code | About 90 % by end of 2027 | About 85 %; the rest the two template accounts (B2-05), resources made in consoles in vended non-production and sandbox accounts, emergency fixes not yet written back and documented exceptions [2] |
| Drift found by nightly plans | Measured | About 6 % of stacks a week [4] |

"From code" counts the resources of all the retailer's accounts that sit in the remote state of a stack in the default tool, applied by a pipeline. Scripts, local state and provider-native templates do not count, so the year 0 share on this definition was well below the 60 % of the operating model, which counted scripts [2].

<a id="sec-decommissioning"></a>

# Decommissioning

The sandbox account and an analytics trial account from 2017 were closed in January 2027 after their owners documented the few resources worth keeping [2]. Engineers already had vended sandbox accounts from 2026, each with a monthly budget of EUR 300 and nightly deletion of resources without an expiry tag [14]. The local state files of the old scripts were archived and the scripts deleted.

<a id="sec-v11"></a>

## A default that was not the default

On 24 March 2026, in the first batch, an engineer cleaned the generated DNS code, removing properties thought to match the provider's defaults [1]. One of them was each record's time to live, and it did not match. The provider's default is one hour; the records had been set to 300 seconds by hand years earlier. The plan listed the change on 220 records, the reviewer read it as tidying, and the apply raised every one of them to an hour [1].

Nothing broke at once. Two days later a planned failover test of the supplier portal moved its record to the standby and waited: resolvers kept the old answer for up to an hour, and the test overran its window [1] [2]. Version 1.1 changed the method; the rule applied from 25 March, and version 1.1 recorded it at the end of batch 1. Imported resources keep every property, defaults included, until the plan shows no changes; simplification comes afterwards, one property at a time, with a plan between steps [1]. The infrastructure code guide gained its first rule: a reviewer must understand the plan without running the code [15].

<a id="sec-v12"></a>

## What the programme left behind

The last batch ended on 22 January 2027, and each account lost console write access on the day its code was merged. The acceptance checks of batches 3 and 4 and the removal of the organization-wide console write roles, not tied to one account, closed the programme on 30 April 2027 [2]. The old online order service was switched off on 3 November 2026, before the freeze, and its resources deleted (cloud and network architecture cases). The two template accounts are scheduled for rebuild with the default tool in the third quarter of 2027 [2]. It also left habits. Nightly plans report drift to owners; in 2027 they found drift in about 6 % of stacks each week, most of it emergency console fixes never written back [4]. Code health reviews from 2027 and the pull request rule for emergency changes aim to bring that to about 2 % [16].

<a id="sec-risks"></a>

# Risks

<a id="tbl-risks"></a>**Table 8.** Risks

| Risk | Effect | Response |
| :--- | :--- | :--- |
| An apply changes production during cleaning | Outage or slower recovery | Keep every property until no changes; plan between simplifications (from 1.1) |
| A data store is replaced instead of imported | Data loss | Deletion protection on every production data store, confirmed by the reviewer in each import plan [13] [2] |
| Two tools manage one resource | Each undoes the other | Template accounts left on their templates until rebuilt [8] |
| Secrets appear in generated code or state | Credential exposure | Secret scan before every merge; state readable by few [9] |
| Console changes after cutover | Drift | Write access removed; nightly plans; pull request within two working days |
| Batch slips into the peak season | Changes during the freeze | Nothing planned between mid-November and early January [2] |

<a id="sec-communication"></a>

# Communication

Each batch opened with a one-hour session for the owning teams of its accounts, two weeks before it started: what would be imported or rebuilt, when console write would end and how break-glass worked [2]. The cloud foundation team posted a weekly status of each account, and the head of infrastructure reported the share of resources from code every quarter with the operating model's measures [17].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 5.6: Worked Example — From Click Operations to Code*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch05-infrastructure-as-code-foundations.qmd
2. DocForge infrastructure engineering examples (2026). *Forty-eight engineers as product teams, 7,400 resources brought into code, and two accounts vended into one range: illustrative assumptions (cases/infrastructure-as-code/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 5.1: Declarative and Imperative*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch05-infrastructure-as-code-foundations.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 5.2: State and Drift*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch05-infrastructure-as-code-foundations.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 6.6: Worked Example — Vending a New Account from a Pull Request*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch06-modules-environments-and-repositories.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 6.5: The Landing Zone as Code*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch06-modules-environments-and-repositories.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 1.2: The Lifecycle of Infrastructure*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch01-infrastructure-engineering-foundations.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 5.3: Tools and Languages*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch05-infrastructure-as-code-foundations.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 6.4: Secrets in Infrastructure Code*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch06-modules-environments-and-repositories.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 6.1: Repository Layouts*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch06-modules-environments-and-repositories.qmd
11. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 22.3: Federated Identity in Pipelines*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch22-identity-secrets-and-hardening-in-practice.qmd
12. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 1.4: Working as Code*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch01-infrastructure-engineering-foundations.qmd
13. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 8.3: Plan and Unit Tests*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch08-testing-infrastructure-code.qmd
14. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 4.5: A Home Lab and Test Bench*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch04-virtualization-in-practice.qmd
15. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 5.5: Principles of Good Infrastructure Code*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch05-infrastructure-as-code-foundations.qmd
16. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 23.5: Keeping the Codebase Healthy*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch23-evolving-infrastructure-code.qmd
17. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 1.5: Teams and Responsibilities*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch01-infrastructure-engineering-foundations.qmd
