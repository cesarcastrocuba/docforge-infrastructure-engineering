---
title: "Reference Architecture: Sandboxes for Agents That Run Code"
doc_type: reference-arch
subtitle: "One microVM per task, a network that denies by default, and the metadata path found in month 20"
name: "Agent sandbox service"
domain: "technology"
version: "1.2.0"
status: approved
owner: "Kubernetes platform team lead"
review_date: "2029-01-31"
language: en
date: "2028-01-25"
diagram_style: classic
data:
  building_blocks: "data/building_blocks.csv"
document_control:
  version: "1.2.0"
  status: "Approved"
  owner: "Kubernetes platform team lead"
  reviewers:
    - "Security architecture"
    - "Developer platform lead"
    - "Network team lead"
    - "Cloud foundation team lead"
  approvers:
    - "Design authority"
  history:
    - version: "1.0.0"
      date: "2027-02-23"
      author: "Kubernetes platform team lead"
      changes: "MicroVM per task on bare-metal hosts, egress proxy with three internal services, task tokens, results out before destruction"
    - version: "1.1.0"
      date: "2027-09-14"
      author: "Kubernetes platform team lead"
      changes: "Link-local traffic dropped at the host; host role limited to its own task prefix; isolation tests in every image release, after the August security test"
    - version: "1.2.0"
      date: "2028-01-25"
      author: "Kubernetes platform team lead"
      changes: "Profile for infrastructure agents with read-only tool servers; capacity figures of the first year"
---

# Purpose and Scope {#sec-purpose_and_scope}

Coding agents at Quillmere Retail Group open pull requests from 2027. To do that well they must build the code they change and run its tests, against internal repositories, internal package mirrors and a test database service [@am-handbook-4-4] [@am-handbook-4-6]. Code that an agent writes is untrusted until a person has reviewed it, and code that runs on a shared build server can reach everything that server can [@am-handbook-4-4]. This reference architecture is the one place where agents run code: every agent that needs to build, test or run a script uses it.

It covers the sandbox service, its hosts, its network, the identities it hands out and what leaves a sandbox. The developer platform that assigns tasks to agents and the agents themselves are out of scope; so are the analysis agent's sandboxed runtime and the store operations agent's sessions on the AI cluster, which follow the same rules with their own components [@am-handbook-4-3].

<!-- standards -->

# Problem and Context {#sec-problem_and_context}

The developer platform's first agents ran tests in ordinary containers on the build cluster. A container shares the host's kernel, so a flaw in the kernel or the runtime reaches the host, and the build cluster's network reaches far more than a test needs [@am-handbook-4-3] [@am-assumptions].

Managed sandbox services were evaluated first, because they are quick to adopt. They could not reach the internal mirrors without exposing them, and code and test data had to stay in the EU regions [@am-handbook-4-6]. The build-or-buy choice therefore went to microVMs on the retailer's own hosts, at the cost of running them [@am-handbook-4-4].

| Option | Fit for the retailer's agents | Verdict |
| :--- | :--- | :--- |
| Managed sandbox service | Fast start and an API; no private path to internal mirrors; regions outside the EU for some offers | Rejected for internal code [@am-handbook-4-4] [@am-handbook-4-6] |
| MicroVMs on own bare-metal hosts | Full control of network, identity and data location; needs skills and hosts | Chosen [@am-handbook-4-6] |
| Sandboxed runtime on existing clusters | Reuses the platform; isolation weaker than a microVM | Kept for the analysis agent's narrower work [@am-handbook-4-3] |

: Where agent sandboxes run {#tbl-options}

# Principles Applied {#sec-principles_applied}

- **One task, one machine.** A sandbox serves one task, gets its own kernel boundary and is destroyed at the end; nothing carries state from one task to the next [@am-handbook-4-4].
- **Nothing it was not given.** Network, files and credentials are added one by one for the task; everything else is denied [@am-handbook-4-4].
- **Credentials worth little.** A token in a sandbox opens one repository for the length of one task [@am-handbook-4-4].
- **Propose, never apply.** Agents propose changes as pull requests; people merge them, and pipelines apply [@am-handbook-4-6] [@am-handbook-20-4].

# Architecture Overview {#sec-architecture_overview}

@fig-overview shows one task in the sandbox service.

```diagram
type: c4-container
id: fig-overview
title: "One agent task in the sandbox service"
orientation: landscape
alt: "A coding agent sends a task to the sandbox orchestrator in the sandbox account. The orchestrator starts a microVM from a snapshot on a bare-metal host. The microVM reaches the code host, the package mirrors and the test database service only through the egress proxy. Results and logs go to the results bucket under the task's own prefix. The token broker gives the microVM a token for one repository. Traffic from the guest to the host's metadata address is dropped at the host."
relation_labels: technology
elements:
  - {id: agent, kind: system, external: true, label: "Coding agent", description: "Developer platform", at: [0, 0]}
  - {id: orch, kind: container, label: "Sandbox orchestrator", technology: "Sandbox account", description: "Snapshots, limits", at: [1, 0]}
  - {id: tok, kind: container, label: "Token broker", technology: "Security platform", description: "One repository, one task", at: [0, 1]}
  - {id: vm, kind: container, label: "MicroVM per task", technology: "Bare-metal host", description: "Repository copy, tools", at: [1, 1]}
  - {id: res, kind: database, label: "Results bucket", technology: "Object storage", description: "Prefix per task", at: [1, 3]}
  - {id: proxy, kind: container, label: "Egress proxy", technology: "Sandbox account", description: "Allow list of three", at: [1, 2]}
  - {id: int, kind: system, external: true, label: "Internal services", description: "Code host, mirrors, test DB", at: [0, 2]}
boundaries:
  - {id: acct, label: "Sandbox account, primary region", contains: [orch, vm, res, proxy]}
relations:
  - {from: agent, to: orch, label: "Task", technology: "API"}
  - {from: orch, to: vm, label: "Starts", technology: "Snapshot"}
  - {from: tok, to: vm, label: "Token", technology: "Per task"}
  - {from: vm, to: res, label: "Results", technology: "HTTPS"}
  - {from: vm, to: proxy, label: "Egress", technology: "HTTPS"}
  - {from: proxy, to: int, label: "Allowed", technology: "HTTPS"}
```

A task arrives with a repository and a command. The orchestrator starts a microVM from a snapshot of a minimal image with the language's tools, copies the repository in and injects a token for that repository [@am-handbook-4-6]. The microVM boots in about 1.5 seconds, because the snapshot already holds a booted guest [@am-handbook-4-6]. When the task ends, or at 45 minutes, results and logs are written to the results bucket, the token is revoked and the microVM and its disk are destroyed [@am-handbook-4-6].

## The controls {#sec-controls}

| Control | Setting |
| :--- | :--- |
| Isolation | One microVM per task, destroyed at the end [@am-handbook-4-6] |
| Start time | About 1.5 seconds from a snapshot [@am-handbook-4-6] |
| Lifetime | 45 minutes maximum [@am-handbook-4-6] |
| Network | Default deny; proxy allow list of three internal services [@am-handbook-4-6] |
| Link-local addresses | Dropped at the host for all guest traffic (from version 1.1) [@am-handbook-4-6] |
| Identity | Token scoped to one repository, valid for the task only [@am-handbook-4-6] |
| Host role | Writes its own task prefix only (from version 1.1) [@am-handbook-4-6] |
| Capacity | Up to 150 concurrent sandboxes on six hosts [@am-handbook-4-6] |
| Data location | Hosts, results and logs in the primary EU region [@am-handbook-4-6] |

: Controls of every sandbox {#tbl-controls}

## The metadata path {#sec-metadata}

Every cloud host can ask a link-local address for its own temporary credentials. A guest whose traffic the host forwards can ask too, and receive the host's credentials instead of its own [@am-handbook-4-4]. Version 1.0 denied the internet and allowed three services through the proxy, but it did not drop link-local traffic at the host.

```diagram
type: sequence
id: fig-metadata
title: "The path the August 2027 test found"
alt: "A test script in the microVM sends a request to the link-local metadata address. In version 1.0 the host forwards it, and the metadata service returns the host's temporary credentials, which can list every task's results in the results bucket. In version 1.1 the host drops the request."
participants:
  - id: vm
    kind: container
    label: Script in microVM
  - id: host
    kind: container
    label: Bare-metal host
  - id: meta
    kind: container
    label: Metadata service
  - id: bucket
    kind: database
    label: Results bucket
messages:
  - from: vm
    to: host
    label: Request to link-local address
  - from: host
    to: meta
    label: Forwarded (version 1.0)
  - from: meta
    to: vm
    label: Host's temporary credentials
    kind: reply
  - from: vm
    to: bucket
    label: List every task's results
```

In August 2027, month 20 of the retailer's calendar, a security test ran exactly that script [@am-handbook-4-6] [@am-assumptions]. The host role could list objects in the results bucket of all tasks, so one compromised task could have read the results of every other [@am-handbook-4-6]. Version 1.1 changed three things: a host-level rule drops all guest traffic to link-local addresses, the host role writes only its own task prefix, and the test became part of the image tests for every release (SBB-05) [@am-handbook-4-6].

## Infrastructure agents {#sec-infra-agents}

From January 2028 the cloud foundation team's agent takes infrastructure tasks: version upgrades, policy finding fixes and drift written back to code [@am-handbook-20-6] [@am-assumptions]. It uses the same sandbox with its own profile (SBB-09): the allow list adds the three read-only tool servers the retailer approved, for module and plan lookup, cloud inventory and cluster state, and the pipeline's plan endpoint, which runs plans with its read-only plan role [@am-handbook-20-3] [@am-handbook-20-6]. Its token opens one module repository. No profile gives an agent apply rights or a route to a production account [@am-handbook-20-4].

# Architecture Building Blocks {#sec-architecture_building_blocks}

<!-- reference-abbs -->

# Solution Building Blocks {#sec-solution_building_blocks}

<!-- reference-sbbs -->

## ABB Coverage {#sec-abb_coverage}

<!-- reference-coverage -->

# Key Decisions {#sec-key_decisions}

| Decision | Choice | Reason |
| :--- | :--- | :--- |
| Where sandboxes run | MicroVMs on own bare-metal hosts | Internal mirrors stay private; data stays in the EU [@am-handbook-4-6] |
| Isolation unit | One microVM per task | Own kernel boundary at near-container speed [@am-handbook-4-3] |
| Reuse | Never; destroyed after each task | Reused sandboxes carry state and sometimes secrets [@am-handbook-4-4] |
| Hosts | Only the sandbox service, in their own account | A host problem stays in one account [@am-handbook-4-6] |
| Network | Default deny, egress proxy, no link-local | The metadata endpoint is the classic escape [@am-handbook-4-4] |
| Evidence | Every connection logged; results and logs out before destruction | What a task did can be shown after it is gone [@am-handbook-4-6] |
| Changes | Pull requests only; humans merge | Agents propose; people decide [@am-handbook-4-6] |

: Key decisions {#tbl-decisions}

# Quality Attributes {#sec-quality_attributes}

| Attribute | Target | Result |
| :--- | :--- | :--- |
| Isolation | No sandbox reaches anything outside its allow list | One path found in the August 2027 test, closed in version 1.1; isolation tests pass in every image release since [@am-handbook-4-6] |
| Start time | Median under 2 seconds | Below 2 seconds through 2027 [@am-handbook-4-6] |
| Throughput | Enough for every agent task on a working day | About 4,000 sandboxes a working day by January 2028 [@am-handbook-4-6] [@am-assumptions] |
| Concurrency | No task waits more than a minute for a sandbox | Up to 150 concurrent on six hosts [@am-handbook-4-6] [@am-assumptions] |
| Data location | EU only | Primary region only [@am-handbook-4-6] |

: Quality attributes {#tbl-quality}

About 4,000 tasks a working day, at an average of about 15 minutes each, keep about 100 sandboxes busy over a ten-hour day, inside the 150 that six hosts carry; the capacity is reviewed before more agents are admitted [@am-assumptions].

# Variations and Options {#sec-variations_and_options}

- **Tasks that need a named internal service.** The service is added to that agent's allow list for its tasks only, with the security architect's approval; the profile is versioned with the orchestrator's configuration [@am-handbook-4-4] [@am-assumptions].
- **Agents with lighter needs.** An agent that runs generated analysis code on one data product may use the sandboxed runtime on the AI cluster, with no internet and a read-only token, as the analysis agent does [@am-handbook-4-3].
- **Sessions instead of tasks.** The store operations agent runs scripts in a microVM per session; the same controls apply, with a token per session [@am-handbook-4-3].

# Constraints {#sec-constraints}

- Code, test data, results and logs stay in the EU regions [@am-handbook-4-6].
- No sandbox holds production credentials, and no agent holds apply rights [@am-handbook-20-4].
- Hosts are patched as quickly as any internet-facing system [@am-handbook-4-6].

# Conformance {#sec-conformance}

An agent conforms when it runs code only through the sandbox service, uses a profile approved by the security architect and receives its credentials only from the token broker. A new image release conforms when its isolation tests pass, including the request to the link-local metadata address, which must fail [@am-handbook-4-6].

# Governance {#sec-governance}

The Kubernetes platform team lead owns this architecture; the security architect approves agent profiles and runs the security tests twice a year; the design authority approves exceptions. The architecture is reviewed each January, with the year's capacity and the agents admitted.
