---
title: Forty-eight engineers as product teams, 7,400 resources brought into code, and two accounts vended into one range
summary: In year 1 the retailer turns three ticket-driven infrastructure groups into five product teams and server operations, imports or rebuilds every hand-made resource of its 31 cloud accounts as code, and learns in its first month of account vending that two pipeline runs can read the same free address range.
source:
  title: Infrastructure Engineering Handbook
  url: https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch05-infrastructure-as-code-foundations.qmd
  section: "1.5, 1.6, 5.2, 5.6, 6.5, 6.6"
---
# Forty-eight engineers as product teams, 7,400 resources brought into code, and two accounts vended into one range

This is the brief the head of infrastructure and the cloud foundation team work from. Facts marked
*(handbook 5.6)* or similar come from the section of the *Infrastructure Engineering Handbook* named in
brackets; figures marked *(assumed)* are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group is a mid-size omnichannel retailer in nine European countries. At the end of
2025 it has decided to leave its primary data centre within 30 months, move most workloads to a primary
cloud provider in two EU regions, and run 220 store back offices on a small edge platform (enterprise
cloud strategy cases). In year 0 its infrastructure ran about 1,900 instances across the data centre, a
colocation site, the cloud and the stores *(handbook 1.6)*.

## 2. Business context and drivers

- **A migration that needs accounts quickly.** The exit waves need new cloud accounts every month, and
  a new account takes two to three weeks and four tickets *(handbook 6.6)*.
- **Hand-made cloud resources.** About 40 % of the retailer's cloud resources were created in consoles,
  almost all in the 31 accounts built before the landing zone; the rest of those accounts came from
  scripts or early declarative code without shared state. Some have no owner tag, and production cannot
  stop for rebuilds *(handbook 5.6)*.
- **Toil.** Engineers spend about 55 % of their time on manual tasks: account requests, certificate
  renewals and server patching *(handbook 1.1)*.
- **Changes that fail.** About 14 % of infrastructure changes fail or need a second attempt *(handbook
  1.5)*.

## 3. Current state

| Area | End of 2025 |
| --- | --- |
| Organization | Three groups, servers, network and cloud, taking work by ticket *(handbook 1.6)* |
| Methods | Consoles, shell scripts and declarative code for a few accounts, side by side *(handbook 5.1)* |
| Cloud resources | About 7,400 in the 31 hand-built accounts, which hold almost all of the 40 % made by hand *(handbook 5.6; total from the batch table)* |
| Accounts | Two to three weeks and four tickets each; about 15 more expected a year *(handbook 6.6)* |
| Addresses | Allocated by the network team in a spreadsheet *(handbook 6.6)* |

## 4. The problem

*How should about 48 infrastructure engineers be organized, and how should 31 hand-built accounts be
brought into code without stopping production, so that a new account takes hours instead of weeks and
every change goes through review and a pipeline?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Owned infrastructure products | Shared components with an owner, a backlog and service levels | All, from year 1 *(handbook 1.6)* |
| Less toil | Share of engineering time on manual work | Capped at half; about 30 % by year 3 *(handbook 1.6)* |
| Resources from code | Share of cloud resources defined in code | About 90 % by the end of year 2 *(handbook 5.6)* |
| Fast, identical accounts | Lead time for a new account | Under one day *(handbook 1.5)* |
| Safer changes | Infrastructure change failure rate | About 5 % by year 3 *(handbook 1.5)* |

## 6. Scope

**In scope:** the infrastructure teams and their responsibilities; the import or rebuild of every
resource in the 31 hand-built accounts (the other 11 of the 42 came from the landing zone's early code); account vending from the landing zone repository.

**Out of scope:** the landing zone's design and its guardrail policies (the enterprise cloud strategy cases),
base images and administrative access (the images and access case of this site), the data centre
servers that retire with the exit.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Head of infrastructure | Teams that own their products and keep toil low | Owns the operating model (A) |
| Cloud foundation team lead | Accounts, guardrails and modules from code | Owns the import programme and vending (R) |
| Network team lead | Address plan, hubs and store networks | Owns address allocation (R) |
| Store and edge team lead | Store clusters that keep trading | Consulted on changes that reach stores (C) |
| Solution teams (for example the order platform team lead and the head of digital commerce) | Accounts on time, no outage during import | Approve the batch of their own accounts (A) |
| Head of cloud platform | The landing zone's design and guardrail policies, which the cloud foundation team builds and runs | Approves changes to the landing zone code (A) |
| Security architecture | No standing write access to production | Consulted (C) |

## 8. Requirements

1. An operating model for the infrastructure teams: products, owners, responsibilities and measures.
2. A plan to bring the 31 accounts into code, batch by batch, without stopping production.
3. Learn from the first failure of account vending.

## 9. Constraints

- One multi-provider declarative tool as the default; provider-native templates only in two older
  accounts until they are rebuilt *(handbook 5.3)*.
- Production accounts stay up during the import *(handbook 5.6)*.
- Server operations shrinks as the data centre closes, hall by hall, the last in month 30 *(handbook
  23.4)*.

## 10. Assumptions and open questions

The calendar, the names of the accounts in the incident, the batch dates and the counts beyond the
handbook's are illustrative; `assumptions.yaml` lists them. The story runs to December 2028, past this
site's release; later events belong to the illustrative calendar.

## 11. What is asked of the engineers

1. An **operating model** for the infrastructure teams.
2. A **migration plan** that brings the 31 accounts into code.
3. A **postmortem** of the first vending failure.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Operating model | Requirement 1 |
| Migration plan | Requirement 2 |
| Postmortem | Requirement 3 |

## Trade-offs accepted

- Import, slower and fiddly, for long-lived resources such as networks and data stores; rebuild from
  modules for simple ones *(handbook 5.6)*.
- Console write access removed for each account on the day its code is merged, with a break-glass
  path and a pull request within two working days after any emergency change *(handbook 5.6)*.
- A short period in which vending read addresses from a spreadsheet, before the address management
  system was connected *(handbook 6.6)*.

## What happened

- **A cleaned default.** In March 2026 the first import batch removed a property believed to match a
  provider default and raised 220 DNS times to live from 300 seconds to one hour, which slowed a planned failover test *(handbook 5.6; date assumed)*.
- **Two accounts in one range.** In April 2026 two vending runs read the same free range; one account
  could not attach to the hub. Vending moved to atomic reservations in the address management system
  *(handbook 6.6; date assumed)*.
- **A store outage from a network change.** In July 2026 a network change, requested by the network
  team and applied by the managed service provider, cut the store edge clusters off their registry for
  2 hours 10 minutes in the 12 pilot stores; the edge team could neither see nor roll back the change,
  and the teams wrote responsibility tables *(handbook 1.6; date assumed)*.
- **The outcome.** About 90 % of cloud resources came from code at the end of 2027 and about 97 % in
  2028. The retailer had 88 accounts in May 2027 and about 120 in 2028, all vended or brought into the
  same code; the exit waves raised the expected 15 new accounts a year to about 30 *(assumed)*. Toil
  fell to about 30 % and the change failure rate to about 5 % *(handbook 1.5, 1.6, 5.6, 6.6; enterprise cloud strategy cases)*.

## Provenance

The facts come from Sections 1.1 to 1.6, 4.5, 5.1 to 5.6, 6.1 to 6.6, 8.3, 16.2, 22.3, 23.4 and 23.5 of
the *Infrastructure Engineering Handbook*.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise cloud strategy cases*: [A landing zone that grows from 42 to 120 accounts, and a two-page answer on sovereignty](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/landing-zone-sovereignty/index.html)
- *Enterprise cloud strategy cases*: [Closing the primary data centre and leaving a virtualization contract](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/datacentre-exit/index.html)
- *Security architecture cases*: [Security guardrails for the first cloud migration wave](https://cesarcastrocuba.github.io/docforge-security-architecture/site/cloud-wave-guardrails/index.html)
- *Secure software delivery cases*: [The delivery platform as tier 0](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/site/platform-tier-zero/index.html)
