# Technology Standards: Base Images for Servers and Containers

*Six container bases, four server images, one pipeline, and patching by rebuilding*

2028-01-18
<a id="sec-purpose_scope"></a>

# Purpose and Scope

In 2026 Quillmere Retail Group's registries held images built on 41 different container base images; about a third came from public registries and had no owner. Scans reported more than 18,000 findings across running images [1]. Server images numbered 17, several built by hand, in three different ways: a machine image builder in the cloud, hand-cloned templates in colocation and a supplier tool for the stores [2] [3]. Two engineers in the observability and tooling team had time for images [1].

These standards say which images exist, who owns them, how often they are rebuilt and how a new version reaches running workloads. They apply to every base image and server image. Application images built by delivery teams start from one of the bases here and follow the redeploy limit [4].

This document follows The TOGAF Standard, 10th Edition: Architecture Repository, Standards Information Base (The Open Group, 2022) and [TOGAF 9.1, chapter 41.4 Standards Information Base (The Open Group, 2011)](https://pubs.opengroup.org/architecture/togaf91-doc/m/chap41.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-lifecycle"></a>

# Standards Lifecycle

A new base is proposed by a team that needs it, built in the pipeline with an owner and tests, and approved by security architecture. A base used by fewer than three services after six months is a candidate for removal [5]. An entry replaced by another stays in the catalogue as obsolete, with the reason.

<a id="tbl-standards-summary"></a>**Table 1.** Standards by domain and lifecycle stage

| Domain | Active | Deprecated | Obsolete |
| :--- | ---: | ---: | ---: |
| Technology | 17 | 1 | 2 |

<a id="sec-catalog"></a>

# Standards Catalogue

<a id="tbl-standards-technology"></a>**Table 2.** Technology standards

| Category | Standard | Class | Status | Next review |
| :--- | :--- | :--- | :--- | :--- |
| Container base images | **.NET runtime base (slim)** | Organizational | Standard (active) | 2029-01-31 |
| Container base images | **GPU framework base with serving and batch images** | Organizational | Standard (active) | 2029-01-31 |
| Container base images | **Java runtime base (distroless and debug variants)** | Organizational | Standard (active) | 2029-01-31 |
| Container base images | **Minimal operating system base (distroless)** | Organizational | Standard (active) | 2029-01-31 |
| Container base images | **Node.js runtime base (distroless)** | Organizational | Standard (active) | 2029-01-31 |
| Container base images | **Python runtime base (slim)** | Organizational | Standard (active) | 2029-01-31 |
| Container base images | **Base images pulled from public registries by each team** | Organizational | Retired (obsolete) | 2027-12-31 |
| Rebuild and rollout | **Clusters admit only images signed by the enterprise pipelines from the internal registry** | Organizational | Standard (active) | 2029-01-31 |
| Rebuild and rollout | **Container bases rebuilt weekly with automated update requests to every user** | Organizational | Standard (active) | 2029-01-31 |
| Rebuild and rollout | **Production workloads redeployed within 14 days of a new base image** | Organizational | Standard (active) | 2029-01-31 |
| Rebuild and rollout | **Server images rebuilt weekly with an emergency path within 48 hours** | Organizational | Standard (active) | 2029-01-31 |
| Rebuild and rollout | **Data centre servers patched in place until the exit** | Organizational | Phasing out (deprecated) | 2028-06-30 |
| Server images | **Linux golden image for the first distribution** | Organizational | Standard (active) | 2029-01-31 |
| Server images | **Linux golden image for the second distribution** | Organizational | Standard (active) | 2029-01-31 |
| Server images | **Store edge image on an image-based operating system** | Organizational | Standard (active) | 2029-01-31 |
| Server images | **Windows Server golden image** | Organizational | Standard (active) | 2029-01-31 |
| Server images | **Colocation templates cloned by hand** | Organizational | Retired (obsolete) | 2027-12-31 |
| Tests | **Base images follow CIS Benchmarks with recorded exceptions** | Industry | Standard (active) | 2029-01-31 |
| Tests | **Boot test on each platform through its real provisioning path** | Organizational | Standard (active) | 2029-01-31 |
| Tests | **Start-up test required before an update request merges automatically** | Organizational | Standard (active) | 2029-01-31 |

<a id="sec-images"></a>

## Container bases and server images

<a id="tbl-bases"></a>**Table 3.** The six container bases [1]

| Image | Used by | Variant |
| :--- | :--- | :--- |
| Minimal operating system (IMG-01) | Static binaries and Go services | Distroless |
| Java runtime (IMG-02) | Order and integration services | Distroless and debug |
| Python runtime (IMG-03) | Data and AI jobs | Slim |
| Node.js runtime (IMG-04) | Web front ends | Distroless |
| .NET runtime (IMG-05) | Store back-office services | Slim |
| GPU framework (IMG-06) | AI serving and batch | Framework image |

The minimal operating system layer comes from a hardened catalogue, mirrored into the internal registry so that builds never pull from the internet [1]. The AI platform uses two images on the GPU framework base, one for serving and one for batch; model files come from the model registry at start and are cached on nodes, never baked into images [6].

The four server images are two Linux distributions, one Windows Server version and one store edge image [2]. In 2026 the data centre ran four Linux distributions; the two not chosen leave with the servers that use them [7].

<a id="sec-pipeline"></a>

## One pipeline

In 2027 the Linux golden images and the store edge image moved to bootable container definitions in one repository [8]. The pipeline that builds the container bases now builds them too, signs both and converts host images into each platform's format: cloud images for two regions, the colocation hypervisor's format and the store image repository [9] [3]. The Windows Server image stays on the machine image builder, run by the same pipeline [3]. [Figure 1](#fig-channels) shows the path of a new version.

<a id="fig-channels"></a>

![The pipeline rebuilds the image from a snapshot of the package repositories, signs it and publishes it to the test channel. Boot tests run on a cloud instance, a colocation virtual machine and a store test node through each platform's real provisioning path. The image moves to the candidate channel and, after a week without problems, to production. The pipeline opens update requests in every repository that uses the base; requests with a passing start-up test merge automatically, and teams redeploy within 14 days.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: From a rebuild to running workloads

<a id="sec-rebuilds"></a>

## Rebuilds and redeploys

Container bases and server images are rebuilt weekly, with an emergency path within 48 hours [10]. Each rebuild opens automated update requests in every repository that uses the base [1]. Running image age is a team measure: production workloads redeploy within 14 days of a new base [4]. Cloud servers outside Kubernetes run in immutable groups, so a new server image reaches them by rolling replacement [11]. Data centre servers are patched in place until the exit (IMG-18) [1].

From March 2027 the clusters admit only images signed by the enterprise pipelines, after two months in audit mode that listed every unsigned image still running [1] [12]. Bills of materials let the security team list the images affected by a critical library flaw within an hour [12].

<a id="sec-results"></a>

## Results of 2027

<a id="tbl-results"></a>**Table 4.** Results of 2027

| Result | 2026 | End of 2027 |
| :--- | :--- | :--- |
| Container base images | 41 | 6 [1] |
| Server images | 17 | 4 [3] |
| Findings in running images | More than 18,000 | About 85 % fewer [1] |
| Median age of running images in production | Not measured | Six days [1] |
| Configuration after a new server starts | About 40 minutes | About 4 minutes [3] |
| Engineers maintaining images | Two | Two [3] |

<a id="sec-transitions"></a>

# Phase-Out and Replacement

<a id="tbl-standards-transitions"></a>**Table 5.** Standards being phased out or retired

| Standard | Status | Replaced by | Rationale |
| :--- | :--- | :--- | :--- |
| **Data centre servers patched in place until the exit** | Phasing out (deprecated) | Server images rebuilt weekly with an emergency path within 48 hours | Not worth rebuilding servers with under three years to live; ends as the last hall closes |
| **Base images pulled from public registries by each team** | Retired (obsolete) | Minimal operating system base (distroless) | About a third of 41 bases in 2026 had no owner |
| **Colocation templates cloned by hand** | Retired (obsolete) | Linux golden image for the first distribution | Replaced by the pipeline's hypervisor format |

Public bases pulled by each team (IMG-19) and hand-cloned colocation templates (IMG-20) are obsolete. Patching in place (IMG-18) ends with the last data centre hall in June 2028 [13] [5].

<a id="sec-exemptions"></a>

# Exemptions

An image outside the catalogue needs security architecture's approval, an owner and a review date.

<a id="sec-lessons"></a>

## Lessons behind the tests

Two failures shaped the tests every image must pass.

**A shell that was gone.** On 15 September 2026 a weekly rebuild removed the shell from the Python slim image's runtime stage. A reporting job that started through a shell script had no start-up test; its update request merged automatically, and the nightly sales report to store managers failed for one night [1] [5]. Start-up tests became mandatory for automatic merges (IMG-15), and entry scripts were replaced by direct commands [1].

**A boot that skipped provisioning.** On 10 March 2027 the first colocation servers from the new pipeline started without host names or network settings, because boot tests there used a pre-configured test network [3]. Boot tests now use each platform's real provisioning path (IMG-16). The postmortem of this case records it.

<a id="sec-governance"></a>

# Governance and Review

The observability and tooling team owns the catalogue and the pipeline; security architecture approves new entries and exceptions to CIS Benchmarks (IMG-17) [14]. The catalogue is reviewed every January, with the year's findings, image ages and failures.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 3.6: Worked Example — Rebuilding the Container Base Images Weekly*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch03-base-images-for-servers-and-containers.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 7.2: Golden Images*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch07-configuration-management-and-image-pipelines.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 7.6: Worked Example — One Pipeline for Server and Container Images*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch07-configuration-management-and-image-pipelines.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 3.5: Patching by Rebuilding*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch03-base-images-for-servers-and-containers.qmd
5. DocForge infrastructure engineering examples (2026). *Ten images instead of fifty-eight, SSH keys replaced by sessions, and servers that booted without a name: illustrative assumptions (cases/images-and-access/assumptions.yaml)*.
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 3.3: Images for AI Workloads and Local Models*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch03-base-images-for-servers-and-containers.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 2.1: Linux for Infrastructure Engineers*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch02-linux-and-cloud-administration.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 7.4: Operating System Images as Code*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch07-configuration-management-and-image-pipelines.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 7.3: Image Pipelines*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch07-configuration-management-and-image-pipelines.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 22.5: Patching Windows and Immutable Rollouts*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch22-identity-secrets-and-hardening-in-practice.qmd
11. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 7.5: Immutable Servers*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch07-configuration-management-and-image-pipelines.qmd
12. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 3.4: Building and Signing Images*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch03-base-images-for-servers-and-containers.qmd
13. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 23.4: Retiring Infrastructure Safely*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch23-evolving-infrastructure-code.qmd
14. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 22.4: Hardening Hosts and Clusters*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch22-identity-secrets-and-hardening-in-practice.qmd
