# DocForge infrastructure engineering examples

Worked infrastructure engineering cases from the *Infrastructure Engineering Handbook*,
each with the documents an infrastructure engineer writes for it, built with
[DocForge](https://github.com/cesarcastrocuba/docforge) and its architecture pack.

Every case happens in the handbook's reference retailer, Quillmere Retail Group, the same
fictitious company as the
[enterprise architecture](https://github.com/cesarcastrocuba/docforge-enterprise-architecture),
[security architecture](https://github.com/cesarcastrocuba/docforge-security-architecture),
[data architecture](https://github.com/cesarcastrocuba/docforge-data-architecture),
[enterprise cloud strategy](https://github.com/cesarcastrocuba/docforge-enterprise-cloud-strategy) and
[cloud and network architecture](https://github.com/cesarcastrocuba/docforge-cloud-network-architecture)
examples, so the documents of one case are the context of the next.

The library has a case site for each of its handbooks.
Architecture: [enterprise architecture](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/), [solutions architecture](https://cesarcastrocuba.github.io/docforge-solutions-architecture/) and [software architecture](https://cesarcastrocuba.github.io/docforge-software-architecture/).
Security: [security architecture](https://cesarcastrocuba.github.io/docforge-security-architecture/), [secure software delivery](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/) and [detection and response](https://cesarcastrocuba.github.io/docforge-detection-response/).
AI: [AI governance](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/), [AI systems architecture](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/) and [AI software engineering](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/).
Data: [data governance](https://cesarcastrocuba.github.io/docforge-data-governance/), [data architecture](https://cesarcastrocuba.github.io/docforge-data-architecture/) and [data engineering](https://cesarcastrocuba.github.io/docforge-data-engineering/).
Cloud and infrastructure: [enterprise cloud strategy](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/), [cloud and network architecture](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/) and infrastructure engineering (this site).
The [library](https://cesarcastrocuba.github.io/handbooks-hub/) lists the handbooks and their cases.

## Cases

| Case | The question | Documents |
| --- | --- | --- |
| [Forty-eight engineers as product teams, 7,400 resources brought into code, and two accounts vended into one range](cases/infrastructure-as-code/case.md) | How should about 48 infrastructure engineers be organized, and how should 31 hand-built accounts be brought into code without stopping production, so that a new account takes hours instead of weeks and every change goes through review and a pipeline? | Operating model, migration plan, postmortem |
| [Ten images instead of fifty-eight, SSH keys replaced by sessions, and servers that booted without a name](cases/images-and-access/case.md) | How should engineers reach about 1,500 servers in four estates without shared accounts or long-lived keys, and how should every server and container start from a small set of owned images that are rebuilt and redeployed on a schedule? | Decision record, technology standards, postmortem |
| [A GitOps agent in every cluster, a test environment rebuilt in two hours, and a cluster restored into the other region](cases/rebuild-and-restore/case.md) | How should the platform team keep six regional clusters and 220 store clusters equal to their repositories, and show, before an incident does, that an environment can be rebuilt from code and a cluster restored into the other region within its objective? | Decision record, gap analysis, continuity plan |
| [A slow API server, an autoscaler that froze on sale day, and 228 clusters upgraded in ten weeks](cases/cluster-operations/case.md) | Are the shared clusters ready for the 2027 peak, what failed on sale day despite the preparation, and how should 2028 be planned so that each Kubernetes version reaches every regional and store cluster within a quarter? | Readiness review, postmortem, roadmap |
| [Packets too large for the 5G backup, four clusters on an eBPF plugin, and a camera that took the payments at noon](cases/store-and-cluster-networks/case.md) | How are store connections built so that every path, including the backup, carries full-size traffic; how do four shared clusters change their network plugin without an outage; and how does the network team find a fault that happens fifteen minutes a day in one store? | Low-level design, migration plan, postmortem |
| [A sandbox that could read its host's credentials, an agent that removed a deletion protection, and a model that cost less after its first week](cases/agents-and-models/case.md) | Where do agents run the code they write without reaching anything they were not given; how does an agent share the infrastructure backlog without the power to destroy; and which translation work belongs on a model the retailer serves itself? | Reference architecture, postmortem, technology evaluation |

## Building

```bash
make check    # build every document of every case
make site     # build and check the whole site
```

Each case folder holds `case.md`, the brief, `assumptions.yaml`, the figures the handbook does not
give, and one folder per document named by its DocForge type. Sources cited with `[@id]` are in
[`resources/sources.yaml`](resources/sources.yaml).

## Licence

The cases and documents are licensed under CC BY-SA 4.0 ([`LICENSE`](LICENSE)); the build code under
MIT ([`LICENSE-CODE`](LICENSE-CODE)). See [`NOTICE.md`](NOTICE.md).
