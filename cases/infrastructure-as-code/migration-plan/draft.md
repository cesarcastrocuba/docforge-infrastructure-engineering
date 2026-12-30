---
title: "Migration Plan: Bringing 31 Cloud Accounts into Code"
subtitle: "Import for long-lived resources, rebuild for simple ones, and a plan with no changes as the acceptance test"
doc_type: "migration-plan"
program: "Cloud estate into code, 2026 to 2027"
version: "1.2.0"
status: "Approved"
owner: "Cloud foundation team lead"
start: "2026-03-02"
end: "2027-04-30"
language: "en"
date: "2027-05-14"
diagram_style: outline
data:
  workloads: "data/workloads.csv"
document_control:
  version: "1.2.0"
  status: "Approved"
  owner: "Cloud foundation team lead"
  reviewers:
    - "Network team lead"
    - "Solution team leads of the production accounts"
    - "Head of cloud platform"
    - "Security architecture"
  approvers:
    - "Head of infrastructure"
  history:
    - version: "1.0.0"
      date: "2026-02-20"
      author: "Cloud foundation team lead"
      changes: "Four batches by account type; import for long-lived resources, rebuild for simple ones; console write removed for each account when its code is merged"
    - version: "1.1.0"
      date: "2026-04-17"
      author: "Cloud foundation team lead"
      changes: "After the DNS times to live of 24 March: imported resources keep every property until a plan shows no changes, then are simplified with a plan between steps"
    - version: "1.2.0"
      date: "2027-05-14"
      author: "Cloud foundation team lead"
      changes: "Closing version: all 31 accounts in code or retired, console write removed everywhere, results and lessons"
---

# Context and Scope {#sec-context_and_scope}

In January 2026 about 40 % of Quillmere Retail Group's cloud resources had been created in consoles [@iac-handbook-5-6]. Almost all of them were networks, databases and firewall rules in the 31 accounts built by hand. The retailer had 42 accounts in that cloud at the end of the first exit wave [@iac-assumptions]. Some had no owner tag, and nobody could say whether a resource had been made in a console, by a script or by code, because the cloud team had used all three side by side [@iac-handbook-5-1].

The exit waves cannot build on that. A firewall rule changed in a console is invisible to review, a database without code cannot be rebuilt in another region, and a nightly plan cannot report drift on a resource it does not know [@iac-handbook-5-2]. This plan brings every resource of the 31 accounts into code, or retires it, while production keeps running.

**In scope:** every resource in the 31 hand-built accounts, grouped in four batches. **Out of scope:** the 11 accounts of the first exit wave, built from the landing zone's early code [@iac-assumptions]; accounts vended after March 2026, which are born from code [@iac-handbook-6-6]; the data centre and store servers; the landing zone's organization policies, written as code from the start [@iac-handbook-6-5].

<!-- standards -->

# Baseline {#sec-baseline}

| Item | January 2026 |
| :--- | :--- |
| Accounts | 31: 3 shared, 12 production, 14 non-production, 2 sandbox and legacy [@iac-handbook-5-6] |
| Resources | About 7,400 [@iac-handbook-5-6] |
| Made by hand | About 40 % of the retailer's cloud resources, almost all in these accounts; the rest of these accounts came from scripts or early code without shared state [@iac-handbook-1-2] [@iac-assumptions] |
| Methods | Consoles, shell scripts, declarative code for a few accounts; provider-native templates in two older accounts [@iac-handbook-5-1] [@iac-handbook-5-3] |
| Tool | One multi-provider declarative tool chosen as the default in January 2026 [@iac-handbook-5-3] |
| State | None for the hand-made resources; local state files for some scripted ones [@iac-assumptions] |
| Secrets in repositories | 46 credentials found by the first secret scan [@iac-handbook-6-4] |

: Baseline {#tbl-baseline}

# Target {#sec-target}

- Every long-lived resource of the 31 accounts is defined in declarative code in the repository its owner works in: the shared network repository, the landing zone repository or one repository per solution [@iac-handbook-6-1].
- State lives in a remote, locked, encrypted backend that few people can read [@iac-handbook-5-2].
- A nightly plan of every stack reports drift to its owner [@iac-handbook-5-6].
- Console write access is removed account by account; emergency console changes are followed by a pull request within two working days [@iac-handbook-5-6].
- No secret value sits in code, variable defaults or state outputs; credentials are references to the secrets manager [@iac-handbook-6-4].

# Strategy by Workload {#sec-strategy_by_workload}

The units of this plan are groups of resources in an account, not applications. This plan uses three methods of its own. In the inventory's 7 Rs column, import appears as retain, because the resource stays where it is, unchanged; rebuild appears as replatform. The strategy summary counts inventory rows, not resources [@iac-assumptions]:

- **Import** (shown as retain): code is generated from the live resource, cleaned, and applied until the plan shows no changes. Networks, DNS and data stores are imported, because recreating them would interrupt production [@iac-handbook-5-6].
- **Rebuild** (shown as replatform): the resource is rebuilt from a library module and the old one removed. Compute and non-production resources are rebuilt, because a module brings tags, logging and guardrails that a generated copy lacks [@iac-handbook-5-6].
- **Retire**: the resource is deleted, or documented and left to die with its service.

<!-- migration-inventory -->

<!-- migration-strategy-summary -->

The two older accounts on provider-native templates (B2-05) are counted in the production rows above. Their templates stay in use until the accounts are rebuilt with the default tool in 2027, so that two tools never manage the same resource [@iac-handbook-5-3].

# Waves and Schedule {#sec-waves_and_schedule}

| Batch | Accounts | Resources | Method | Planned | Actual |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 Shared network and DNS | 3 | About 1,100 | Import, then clean | 2 March to 10 April 2026, 6 weeks | Finished 17 April, one week late [@iac-assumptions] |
| 2 Production solutions | 12 | About 3,400 | Import data stores, rebuild compute | 4 May to 7 August 2026, 14 weeks | Finished 7 August |
| 3 Non-production | 14 | About 2,600 | Rebuild from modules | 7 September to 30 October 2026, 8 weeks | Finished 30 October |
| 4 Sandbox and legacy | 2 | About 300 | Delete or document | 11 to 22 January 2027, 2 weeks | Finished 22 January |

: Batches [@iac-handbook-5-6] [@iac-assumptions] {#tbl-batches}

<!-- migration-waves -->

The order follows dependency. Every solution account routes through the transit hubs and resolves names through the shared DNS, so the shared network comes first, and a solution's import can reference the hubs as code instead of hard-coded identifiers [@iac-handbook-6-1]. Production comes second, while the cloud foundation team is fully staffed and before the December change freeze. Non-production follows, rebuilt rather than imported, using the modules that the production batch proved. The peak season is left free, and the last batch, with nothing in production, runs in January [@iac-assumptions].

Each account was handled in a batch with its owning team, never by the cloud foundation team alone [@iac-handbook-5-6]. The owning team knows which resources matter, which have been forgotten and which hand-set values are deliberate. @fig-loop shows the loop that every account went through.

```diagram
type: sequence
id: fig-loop
title: "Bringing one account into code"
alt: "The cloud foundation engineer opens a pull request with code generated from the account's existing resources. The pipeline runs a plan. The engineer keeps every property until the plan shows no changes; then simplifies the code one step at a time, with a plan between steps. The owning team reviews and merges. The pipeline applies, which changes nothing, and console write access to the account is removed. From then on a nightly plan reports drift to the owner."
participants:
  - id: eng
    kind: person
    label: Cloud foundation engineer
  - id: pipe
    kind: container
    label: Pipeline
  - id: owner
    kind: person
    label: Owning team
  - id: acct
    kind: container
    label: Cloud account
messages:
  - from: eng
    to: pipe
    label: Pull request, every property kept
  - from: pipe
    to: acct
    label: Plan
  - from: pipe
    to: eng
    label: Changes shown, until none remain
    kind: reply
  - from: eng
    to: pipe
    label: One simplification, plan again
  - from: owner
    to: pipe
    label: Review and merge
  - from: pipe
    to: acct
    label: Apply with no changes; console write removed
  - from: pipe
    to: owner
    label: Nightly drift report
    kind: reply
```

The acceptance test of an import is a plan that shows no changes [@iac-handbook-5-6]. A plan that changes anything means the code describes a different resource from the one in production, and applying it would make production match the code instead of the other way round.

# Dependencies {#sec-dependencies}

| Dependency | Needed by | Provided |
| :--- | :--- | :--- |
| Remote state backend, locked and encrypted, in the shared services account | Batch 1 | February 2026 [@iac-handbook-5-2] |
| Repository layout: module library, landing zone, shared network, one repository per solution | Batch 1 | February 2026 [@iac-handbook-6-1] |
| Library modules for instance groups, functions, networks and data stores | Batches 2 and 3 | Built during batch 1 [@iac-assumptions] |
| Secret scan of all infrastructure repositories, and every credential found rotated | Batch 2 | 46 credentials rotated within a week in March 2026; 31 replaced by secrets manager references [@iac-handbook-6-4] |
| Pipelines with federated job tokens: read-only plan role, apply role on protected branches only | Batch 1 | February 2026 [@iac-handbook-22-3] |
| Break-glass roles for consoles after write access is removed | Batch 1 | March 2026 [@iac-handbook-1-4] |

: Dependencies {#tbl-dependencies}

@fig-layout shows where the imported code went. The shared network repository holds the hubs and DNS that every account uses; each solution repository references them through outputs of the shared stacks, not copied identifiers [@iac-handbook-6-1].

```diagram
type: deployment
id: fig-layout
title: "Where the code of the 31 accounts lives"
alt: "Three kinds of repository feed one pipeline. The module library provides modules to the landing zone repository, the shared network repository and each solution repository. The shared network repository manages the transit hubs and DNS in the shared accounts. The landing zone repository manages the shared services account and the organization's policies. Each solution repository manages its own production and non-production accounts. All state is kept in one remote backend."
relation_labels: technology
elements:
  - {id: lib, kind: container, label: "Module library", technology: "Repository", description: "Versioned modules", at: [0, 0]}
  - {id: net, kind: container, label: "Shared network", technology: "Repository", description: "Hubs and DNS", at: [0, 1]}
  - {id: lz, kind: container, label: "Landing zone", technology: "Repository", description: "Shared services, policies", at: [1, 1]}
  - {id: sol, kind: container, label: "Solution repositories", technology: "One per solution", description: "Production and non-production", at: [2, 1]}
  - {id: hub, kind: container, label: "Shared accounts", technology: "Cloud", description: "3 accounts", at: [0, 2]}
  - {id: apps, kind: container, label: "Solution accounts", technology: "Cloud", description: "26 accounts", at: [2, 2]}
  - {id: state, kind: database, label: "State backend", technology: "Locked, encrypted", description: "Read by few", at: [1, 3]}
relations:
  - {from: lib, to: net, label: "Modules", technology: "Pinned versions"}
  - {from: lib, to: lz, label: "Modules", technology: "Pinned versions"}
  - {from: lib, to: sol, label: "Modules", technology: "Pinned versions"}
  - {from: net, to: hub, label: "Applies", technology: "Pipeline"}
  - {from: lz, to: hub, label: "Applies", technology: "Pipeline"}
  - {from: sol, to: apps, label: "Applies", technology: "Pipeline"}
  - {from: hub, to: state, label: "State", technology: "Remote backend"}
  - {from: apps, to: state, label: "State", technology: "Remote backend"}
```

# Data Migration {#sec-data_migration}

No data moved. Data stores were imported in place, so their contents never left them [@iac-handbook-5-6]. Every imported production database, bucket and queue kept deletion protection, and the import checklist had reviewers confirm it in each plan [@iac-handbook-8-3] [@iac-assumptions]. Non-production data stores rebuilt in batch 3 were reloaded from masked copies of production, never from production itself [@iac-assumptions].

# Cutover {#sec-cutover}

For an imported account, cutover is the moment its code becomes the source of truth: the merge of the pull request whose plan shows no changes, followed the same day by the removal of console write access for that account [@iac-handbook-5-6]. Engineers kept read access to consoles.

For rebuilt compute, cutover is a rolling replacement. The module creates the new instance group or function beside the old one; traffic moves when health checks pass; the old resource is deleted in a later pull request, at least one working day after [@iac-assumptions]. Production compute was replaced on working days between 10:00 and 15:00, never on a Friday.

# Rollback {#sec-rollback}

An import has nothing to roll back: the resources are unchanged. If the code proved wrong after the merge, the state entries could be removed and the resources returned to manual management, which was never needed [@iac-assumptions]. A rebuilt instance group rolled back by sending traffic back to the old group, which stayed until the next pull request deleted it.

What can go wrong is an apply that changes production while the code is still being cleaned. That happened once, in the first batch, and @fig-ttl shows it.

```diagram
type: sequence
id: fig-ttl
title: "How a cleaned default reached 220 DNS records"
alt: "An engineer cleans generated DNS code by removing properties believed to equal the provider's documented defaults, including the time to live. The plan shows 220 records changing, but the change reads as a small edit in a long plan, and the pull request is merged. The pipeline applies, and the records' time to live moves from 300 seconds, set by hand years earlier, to the provider default of one hour. Two days later a planned failover test of the supplier portal waits for cached answers to expire."
participants:
  - id: eng
    kind: person
    label: Engineer
  - id: pipe
    kind: container
    label: Pipeline
  - id: dns
    kind: container
    label: DNS zones
  - id: test
    kind: person
    label: Failover test team
messages:
  - from: eng
    to: pipe
    label: Removes properties equal to defaults
  - from: pipe
    to: eng
    label: Plan shows 220 records changing
    kind: reply
  - from: pipe
    to: dns
    label: Apply; 300 s becomes 1 h
  - from: test
    to: dns
    label: Switch supplier portal to standby
  - from: dns
    to: test
    label: Old answers cached up to an hour
    kind: reply
```

# Validation and Acceptance {#sec-validation_and_acceptance}

An account was accepted when four checks passed [@iac-handbook-5-6] [@iac-assumptions]:

1. The plan of every stack in the account shows no changes.
2. The provider's resource inventory lists no resource that is not in state, apart from resources the provider creates itself, which are listed by type in the account's repository.
3. Every resource carries its owner and lifecycle tags.
4. Console write access is removed and the break-glass role has been tested once.

Check 2 found what the owning teams had forgotten: in batch 2, about 180 resources in the inventory had no owner and no code, most of them snapshots, test buckets and network interfaces left by deleted instances. Each was imported, deleted or listed as an exception with an owner [@iac-assumptions].

| Measure | Target | Result, April 2027 |
| :--- | :--- | :--- |
| Accounts in code or retired | 31 | 31 [@iac-assumptions] |
| Console write access | Removed everywhere | Removed everywhere; break-glass used for 11 emergency fixes, several not written back within two working days (see drift) [@iac-assumptions] |
| Cloud resources from code | About 90 % by end of 2027 | About 85 %; the rest the two template accounts (B2-05), resources made in consoles in vended non-production and sandbox accounts, emergency fixes not yet written back and documented exceptions [@iac-assumptions] |
| Drift found by nightly plans | Measured | About 6 % of stacks a week [@iac-handbook-5-2] |

: Acceptance and results {#tbl-results}

"From code" counts the resources of all the retailer's accounts that sit in the remote state of a stack in the default tool, applied by a pipeline. Scripts, local state and provider-native templates do not count, so the year 0 share on this definition was well below the 60 % of the operating model, which counted scripts [@iac-assumptions].

# Decommissioning {#sec-decommissioning}

The sandbox account and an analytics trial account from 2017 were closed in January 2027 after their owners documented the few resources worth keeping [@iac-assumptions]. Engineers already had vended sandbox accounts from 2026, each with a monthly budget of EUR 300 and nightly deletion of resources without an expiry tag [@iac-handbook-4-5]. The local state files of the old scripts were archived and the scripts deleted.

## A default that was not the default {#sec-v11}

On 24 March 2026, in the first batch, an engineer cleaned the generated DNS code, removing properties thought to match the provider's defaults [@iac-handbook-5-6]. One of them was each record's time to live, and it did not match. The provider's default is one hour; the records had been set to 300 seconds by hand years earlier. The plan listed the change on 220 records, the reviewer read it as tidying, and the apply raised every one of them to an hour [@iac-handbook-5-6].

Nothing broke at once. Two days later a planned failover test of the supplier portal moved its record to the standby and waited: resolvers kept the old answer for up to an hour, and the test overran its window [@iac-handbook-5-6] [@iac-assumptions]. Version 1.1 changed the method; the rule applied from 25 March, and version 1.1 recorded it at the end of batch 1. Imported resources keep every property, defaults included, until the plan shows no changes; simplification comes afterwards, one property at a time, with a plan between steps [@iac-handbook-5-6]. The infrastructure code guide gained its first rule: a reviewer must understand the plan without running the code [@iac-handbook-5-5].

## What the programme left behind {#sec-v12}

The last batch ended on 22 January 2027, and each account lost console write access on the day its code was merged. The acceptance checks of batches 3 and 4 and the removal of the organization-wide console write roles, not tied to one account, closed the programme on 30 April 2027 [@iac-assumptions]. The old online order service was switched off on 3 November 2026, before the freeze, and its resources deleted (cloud and network architecture cases). The two template accounts are scheduled for rebuild with the default tool in the third quarter of 2027 [@iac-assumptions]. It also left habits. Nightly plans report drift to owners; in 2027 they found drift in about 6 % of stacks each week, most of it emergency console fixes never written back [@iac-handbook-5-2]. Code health reviews from 2027 and the pull request rule for emergency changes aim to bring that to about 2 % [@iac-handbook-23-5].

# Risks {#sec-risks}

| Risk | Effect | Response |
| :--- | :--- | :--- |
| An apply changes production during cleaning | Outage or slower recovery | Keep every property until no changes; plan between simplifications (from 1.1) |
| A data store is replaced instead of imported | Data loss | Deletion protection on every production data store, confirmed by the reviewer in each import plan [@iac-handbook-8-3] [@iac-assumptions] |
| Two tools manage one resource | Each undoes the other | Template accounts left on their templates until rebuilt [@iac-handbook-5-3] |
| Secrets appear in generated code or state | Credential exposure | Secret scan before every merge; state readable by few [@iac-handbook-6-4] |
| Console changes after cutover | Drift | Write access removed; nightly plans; pull request within two working days |
| Batch slips into the peak season | Changes during the freeze | Nothing planned between mid-November and early January [@iac-assumptions] |

: Risks {#tbl-risks}

# Communication {#sec-communication}

Each batch opened with a one-hour session for the owning teams of its accounts, two weeks before it started: what would be imported or rebuilt, when console write would end and how break-glass worked [@iac-assumptions]. The cloud foundation team posted a weekly status of each account, and the head of infrastructure reported the share of resources from code every quarter with the operating model's measures [@iac-handbook-1-5].
