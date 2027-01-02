# Reference Architecture: Sandboxes for Agents That Run Code

*One microVM per task, a network that denies by default, and the metadata path found in month 20*

2028-01-25
<a id="sec-purpose_and_scope"></a>

# Purpose and Scope

Coding agents at Quillmere Retail Group open pull requests from 2027. To do that well they must build the code they change and run its tests, against internal repositories, internal package mirrors and a test database service [1] [2]. Code that an agent writes is untrusted until a person has reviewed it, and code that runs on a shared build server can reach everything that server can [1]. This reference architecture is the one place where agents run code: every agent that needs to build, test or run a script uses it.

It covers the sandbox service, its hosts, its network, the identities it hands out and what leaves a sandbox. The developer platform that assigns tasks to agents and the agents themselves are out of scope; so are the analysis agent's sandboxed runtime and the store operations agent's sessions on the AI cluster, which follow the same rules with their own components [3].

This document follows [TOGAF Standard, 10th Edition, building blocks and the Enterprise Continuum](https://www.opengroup.org/togaf) and [C4 model](https://c4model.com). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-problem_and_context"></a>

# Problem and Context

The developer platform's first agents ran tests in ordinary containers on the build cluster. A container shares the host's kernel, so a flaw in the kernel or the runtime reaches the host, and the build cluster's network reaches far more than a test needs [3] [4].

Managed sandbox services were evaluated first, because they are quick to adopt. They could not reach the internal mirrors without exposing them, and code and test data had to stay in the EU regions [2]. The build-or-buy choice therefore went to microVMs on the retailer's own hosts, at the cost of running them [1].

<a id="tbl-options"></a>**Table 1.** Where agent sandboxes run

| Option | Fit for the retailer's agents | Verdict |
| :--- | :--- | :--- |
| Managed sandbox service | Fast start and an API; no private path to internal mirrors; regions outside the EU for some offers | Rejected for internal code [1] [2] |
| MicroVMs on own bare-metal hosts | Full control of network, identity and data location; needs skills and hosts | Chosen [2] |
| Sandboxed runtime on existing clusters | Reuses the platform; isolation weaker than a microVM | Kept for the analysis agent's narrower work [3] |

<a id="sec-principles_applied"></a>

# Principles Applied

- **One task, one machine.** A sandbox serves one task, gets its own kernel boundary and is destroyed at the end; nothing carries state from one task to the next [1].
- **Nothing it was not given.** Network, files and credentials are added one by one for the task; everything else is denied [1].
- **Credentials worth little.** A token in a sandbox opens one repository for the length of one task [1].
- **Propose, never apply.** Agents propose changes as pull requests; people merge them, and pipelines apply [2] [5].

<a id="sec-architecture_overview"></a>

# Architecture Overview

[Figure 1](#fig-overview) shows one task in the sandbox service.

<a id="fig-overview"></a>

![A coding agent sends a task to the sandbox orchestrator in the sandbox account. The orchestrator starts a microVM from a snapshot on a bare-metal host. The microVM reaches the code host, the package mirrors and the test database service only through the egress proxy. Results and logs go to the results bucket under the task's own prefix. The token broker gives the microVM a token for one repository. Traffic from the guest to the host's metadata address is dropped at the host.](draft_files/diagram-1.svg)

Figure 1. Container diagram: One agent task in the sandbox service

A task arrives with a repository and a command. The orchestrator starts a microVM from a snapshot of a minimal image with the language's tools, copies the repository in and injects a token for that repository [2]. The microVM boots in about 1.5 seconds, because the snapshot already holds a booted guest [2]. When the task ends, or at 45 minutes, results and logs are written to the results bucket, the token is revoked and the microVM and its disk are destroyed [2].

<a id="sec-controls"></a>

## The controls

<a id="tbl-controls"></a>**Table 2.** Controls of every sandbox

| Control | Setting |
| :--- | :--- |
| Isolation | One microVM per task, destroyed at the end [2] |
| Start time | About 1.5 seconds from a snapshot [2] |
| Lifetime | 45 minutes maximum [2] |
| Network | Default deny; proxy allow list of three internal services [2] |
| Link-local addresses | Dropped at the host for all guest traffic (from version 1.1) [2] |
| Identity | Token scoped to one repository, valid for the task only [2] |
| Host role | Writes its own task prefix only (from version 1.1) [2] |
| Capacity | Up to 150 concurrent sandboxes on six hosts [2] |
| Data location | Hosts, results and logs in the primary EU region [2] |

<a id="sec-metadata"></a>

## The metadata path

Every cloud host can ask a link-local address for its own temporary credentials. A guest whose traffic the host forwards can ask too, and receive the host's credentials instead of its own [1]. Version 1.0 denied the internet and allowed three services through the proxy, but it did not drop link-local traffic at the host.

<a id="fig-metadata"></a>

![A test script in the microVM sends a request to the link-local metadata address. In version 1.0 the host forwards it, and the metadata service returns the host's temporary credentials, which can list every task's results in the results bucket. In version 1.1 the host drops the request.](draft_files/diagram-2.svg)

Figure 2. Sequence diagram: The path the August 2027 test found

In August 2027, month 20 of the retailer's calendar, a security test ran exactly that script [2] [4]. The host role could list objects in the results bucket of all tasks, so one compromised task could have read the results of every other [2]. Version 1.1 changed three things: a host-level rule drops all guest traffic to link-local addresses, the host role writes only its own task prefix, and the test became part of the image tests for every release (SBB-05) [2].

<a id="sec-infra-agents"></a>

## Infrastructure agents

From January 2028 the cloud foundation team's agent takes infrastructure tasks: version upgrades, policy finding fixes and drift written back to code [6] [4]. It uses the same sandbox with its own profile (SBB-09): the allow list adds the three read-only tool servers the retailer approved, for module and plan lookup, cloud inventory and cluster state, and the pipeline's plan endpoint, which runs plans with its read-only plan role [7] [6]. Its token opens one module repository. No profile gives an agent apply rights or a route to a production account [5].

<a id="sec-architecture_building_blocks"></a>

# Architecture Building Blocks

<a id="tbl-reference-abbs"></a>**Table 3.** Architecture building blocks (ABBs) by domain

| ID | Domain | Name | Description | Owner |
| :--- | :--- | :--- | :--- | :--- |
| REF-01 | Technology | Task isolation | Each agent task runs in its own microVM with its own kernel; destroyed at the end and never reused | Kubernetes platform team lead |
| REF-02 | Technology | Controlled inputs | A sandbox receives a copy of one repository and tools from an approved minimal image; nothing else is mounted | Kubernetes platform team lead |
| REF-03 | Technology | Default-deny network | No traffic leaves a sandbox except through an egress proxy with an allow list; no route to link-local addresses or internal networks | Network team lead |
| REF-04 | Technology | Task-scoped identity | A short-lived token scoped to one repository and one task; injected at start and revoked at the end; no host credentials visible to the guest | Security architecture |
| REF-05 | Technology | Results and evidence out | Results and logs leave the sandbox before destruction; every connection is logged | Kubernetes platform team lead |
| REF-06 | Technology | Separated hosts | Sandbox hosts run only the sandbox service in their own account; host roles hold the minimum | Cloud foundation team |
| REF-07 | Technology | Lifetime and capacity limits | Hard time limit per task; limits on concurrent sandboxes per agent and per host | Kubernetes platform team lead |

<a id="sec-solution_building_blocks"></a>

# Solution Building Blocks

<a id="tbl-reference-sbbs"></a>**Table 4.** Solution building blocks (SBBs)

| ID | Name | Realises | Standard | Lifecycle | Owner |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SBB-01 | Sandbox orchestrator | REF-01, REF-07 | — | Current | Kubernetes platform team lead |
| SBB-02 | MicroVM monitor on bare-metal hosts | REF-01, REF-06 | — | Current | Kubernetes platform team lead |
| SBB-03 | Minimal sandbox images | REF-02 | — | Current | Kubernetes platform team lead |
| SBB-04 | Egress proxy | REF-03 | — | Current | Network team lead |
| SBB-05 | Host rule for link-local traffic | REF-03 | — | Current | Kubernetes platform team lead |
| SBB-06 | Task token broker | REF-04 | — | Current | Security architecture |
| SBB-07 | Results bucket with per-task prefixes | REF-05 | — | Current | Kubernetes platform team lead |
| SBB-08 | Sandbox account | REF-06 | — | Current | Cloud foundation team |
| SBB-09 | Infrastructure agent profile | REF-03, REF-04 | — | Current | Cloud foundation team lead |

<a id="sec-abb_coverage"></a>

## ABB Coverage

<a id="tbl-reference-coverage"></a>**Table 5.** ABB coverage by solution building blocks

| ABB ID | ABB Name | Domain | Realising SBBs | Coverage |
| :--- | :--- | :--- | :--- | :--- |
| REF-01 | Task isolation | Technology | SBB-01, SBB-02 | Current |
| REF-02 | Controlled inputs | Technology | SBB-03 | Current |
| REF-03 | Default-deny network | Technology | SBB-04, SBB-05, SBB-09 | Current |
| REF-04 | Task-scoped identity | Technology | SBB-06, SBB-09 | Current |
| REF-05 | Results and evidence out | Technology | SBB-07 | Current |
| REF-06 | Separated hosts | Technology | SBB-02, SBB-08 | Current |
| REF-07 | Lifetime and capacity limits | Technology | SBB-01 | Current |

<a id="sec-key_decisions"></a>

# Key Decisions

<a id="tbl-decisions"></a>**Table 6.** Key decisions

| Decision | Choice | Reason |
| :--- | :--- | :--- |
| Where sandboxes run | MicroVMs on own bare-metal hosts | Internal mirrors stay private; data stays in the EU [2] |
| Isolation unit | One microVM per task | Own kernel boundary at near-container speed [3] |
| Reuse | Never; destroyed after each task | Reused sandboxes carry state and sometimes secrets [1] |
| Hosts | Only the sandbox service, in their own account | A host problem stays in one account [2] |
| Network | Default deny, egress proxy, no link-local | The metadata endpoint is the classic escape [1] |
| Evidence | Every connection logged; results and logs out before destruction | What a task did can be shown after it is gone [2] |
| Changes | Pull requests only; humans merge | Agents propose; people decide [2] |

<a id="sec-quality_attributes"></a>

# Quality Attributes

<a id="tbl-quality"></a>**Table 7.** Quality attributes

| Attribute | Target | Result |
| :--- | :--- | :--- |
| Isolation | No sandbox reaches anything outside its allow list | One path found in the August 2027 test, closed in version 1.1; isolation tests pass in every image release since [2] |
| Start time | Median under 2 seconds | Below 2 seconds through 2027 [2] |
| Throughput | Enough for every agent task on a working day | About 4,000 sandboxes a working day by January 2028 [2] [4] |
| Concurrency | No task waits more than a minute for a sandbox | Up to 150 concurrent on six hosts [2] [4] |
| Data location | EU only | Primary region only [2] |

About 4,000 tasks a working day, at an average of about 15 minutes each, keep about 100 sandboxes busy over a ten-hour day, inside the 150 that six hosts carry; the capacity is reviewed before more agents are admitted [4].

<a id="sec-variations_and_options"></a>

# Variations and Options

- **Tasks that need a named internal service.** The service is added to that agent's allow list for its tasks only, with the security architect's approval; the profile is versioned with the orchestrator's configuration [1] [4].
- **Agents with lighter needs.** An agent that runs generated analysis code on one data product may use the sandboxed runtime on the AI cluster, with no internet and a read-only token, as the analysis agent does [3].
- **Sessions instead of tasks.** The store operations agent runs scripts in a microVM per session; the same controls apply, with a token per session [3].

<a id="sec-constraints"></a>

# Constraints

- Code, test data, results and logs stay in the EU regions [2].
- No sandbox holds production credentials, and no agent holds apply rights [5].
- Hosts are patched as quickly as any internet-facing system [2].

<a id="sec-conformance"></a>

# Conformance

An agent conforms when it runs code only through the sandbox service, uses a profile approved by the security architect and receives its credentials only from the token broker. A new image release conforms when its isolation tests pass, including the request to the link-local metadata address, which must fail [2].

<a id="sec-governance"></a>

# Governance

The Kubernetes platform team lead owns this architecture; the security architect approves agent profiles and runs the security tests twice a year; the design authority approves exceptions. The architecture is reviewed each January, with the year's capacity and the agents admitted.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 4.4: Sandboxes for Agents Built In-House*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch04-virtualization-in-practice.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 4.6: Worked Example — A MicroVM Sandbox for Coding Agents*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch04-virtualization-in-practice.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 4.3: MicroVMs*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch04-virtualization-in-practice.qmd
4. DocForge infrastructure engineering examples (2026). *A sandbox that could read its host's credentials, an agent that removed a deletion protection, and a model that cost less after its first week: illustrative assumptions (cases/agents-and-models/assumptions.yaml)*.
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 20.4: Guardrails for Agents with Infrastructure Access*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch20-ai-assisted-infrastructure-engineering.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 20.6: Worked Example — An Agent in the Infrastructure Pipeline*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch20-ai-assisted-infrastructure-engineering.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 20.3: Tool Servers for Clouds and Clusters*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch20-ai-assisted-infrastructure-engineering.qmd
