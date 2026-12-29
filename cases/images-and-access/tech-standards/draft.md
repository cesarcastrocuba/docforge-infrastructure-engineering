---
title: "Technology Standards: Base Images for Servers and Containers"
doc_type: "tech-standards"
subtitle: "Six container bases, four server images, one pipeline, and patching by rebuilding"
scope: "Every container base image and every server image used by Quillmere Retail Group in its cloud accounts, colocation site and stores"
version: "1.3.0"
status: "Approved"
owner: "Observability and tooling team lead"
review_date: "2029-01-31"
language: "en"
date: "2028-01-18"
diagram_style: outline
data:
  standards: "data/standards.yaml"
document_control:
  version: "1.3.0"
  status: "Approved"
  owner: "Observability and tooling team lead"
  reviewers:
    - "Kubernetes platform team lead"
    - "Store and edge team lead"
    - "Server operations lead"
    - "Delivery team leads"
  approvers:
    - "Security architecture"
  history:
    - version: "1.0.0"
      date: "2026-06-30"
      author: "Observability and tooling team lead"
      changes: "Six container bases and four server images as the target; weekly and monthly rebuilds; the 14-day redeploy limit"
    - version: "1.1.0"
      date: "2026-10-06"
      author: "Observability and tooling team lead"
      changes: "After the report failure of 15 September: start-up test before an automatic merge (IMG-15); entry scripts replaced by direct commands"
    - version: "1.2.0"
      date: "2027-03-31"
      author: "Observability and tooling team lead"
      changes: "After the colocation servers of 10 March: boot test through the real provisioning path (IMG-16); signed images enforced from March (IMG-14)"
    - version: "1.3.0"
      date: "2028-01-18"
      author: "Observability and tooling team lead"
      changes: "Results of 2027: ten images, one pipeline; CIS Benchmarks (IMG-17); IMG-19 and IMG-20 obsolete"
---

# Purpose and Scope {#sec-purpose_scope}

In 2026 Quillmere Retail Group's registries held images built on 41 different container base images; about a third came from public registries and had no owner. Scans reported more than 18,000 findings across running images [@ima-handbook-3-6]. Server images numbered 17, several built by hand, in three different ways: a machine image builder in the cloud, hand-cloned templates in colocation and a supplier tool for the stores [@ima-handbook-7-2] [@ima-handbook-7-6]. Two engineers in the observability and tooling team had time for images [@ima-handbook-3-6].

These standards say which images exist, who owns them, how often they are rebuilt and how a new version reaches running workloads. They apply to every base image and server image. Application images built by delivery teams start from one of the bases here and follow the redeploy limit [@ima-handbook-3-5].

<!-- standards -->

# Standards Lifecycle {#sec-lifecycle}

A new base is proposed by a team that needs it, built in the pipeline with an owner and tests, and approved by security architecture. A base used by fewer than three services after six months is a candidate for removal [@ima-assumptions]. An entry replaced by another stays in the catalogue as obsolete, with the reason.

<!-- standards-summary -->

# Standards Catalogue {#sec-catalog}

<!-- standards-catalog -->

## Container bases and server images {#sec-images}

| Image | Used by | Variant |
| :--- | :--- | :--- |
| Minimal operating system (IMG-01) | Static binaries and Go services | Distroless |
| Java runtime (IMG-02) | Order and integration services | Distroless and debug |
| Python runtime (IMG-03) | Data and AI jobs | Slim |
| Node.js runtime (IMG-04) | Web front ends | Distroless |
| .NET runtime (IMG-05) | Store back-office services | Slim |
| GPU framework (IMG-06) | AI serving and batch | Framework image |

: The six container bases [@ima-handbook-3-6] {#tbl-bases}

The minimal operating system layer comes from a hardened catalogue, mirrored into the internal registry so that builds never pull from the internet [@ima-handbook-3-6]. The AI platform uses two images on the GPU framework base, one for serving and one for batch; model files come from the model registry at start and are cached on nodes, never baked into images [@ima-handbook-3-3].

The four server images are two Linux distributions, one Windows Server version and one store edge image [@ima-handbook-7-2]. In 2026 the data centre ran four Linux distributions; the two not chosen leave with the servers that use them [@ima-handbook-2-1].

## One pipeline {#sec-pipeline}

In 2027 the Linux golden images and the store edge image moved to bootable container definitions in one repository [@ima-handbook-7-4]. The pipeline that builds the container bases now builds them too, signs both and converts host images into each platform's format: cloud images for two regions, the colocation hypervisor's format and the store image repository [@ima-handbook-7-3] [@ima-handbook-7-6]. The Windows Server image stays on the machine image builder, run by the same pipeline [@ima-handbook-7-6]. @fig-channels shows the path of a new version.

```diagram
type: sequence
id: fig-channels
title: "From a rebuild to running workloads"
alt: "The pipeline rebuilds the image from a snapshot of the package repositories, signs it and publishes it to the test channel. Boot tests run on a cloud instance, a colocation virtual machine and a store test node through each platform's real provisioning path. The image moves to the candidate channel and, after a week without problems, to production. The pipeline opens update requests in every repository that uses the base; requests with a passing start-up test merge automatically, and teams redeploy within 14 days."
participants:
  - id: pipe
    kind: container
    label: Image pipeline
  - id: boot
    kind: container
    label: Boot tests on three platforms
  - id: reg
    kind: database
    label: Internal registry
  - id: repos
    kind: container
    label: Repositories using the base
messages:
  - from: pipe
    to: reg
    label: Rebuild, sign, test channel
  - from: pipe
    to: boot
    label: Boot through real provisioning
  - from: boot
    to: pipe
    label: Host name, network, agents checked
    kind: reply
  - from: pipe
    to: reg
    label: Candidate, then production after a week
  - from: pipe
    to: repos
    label: Update requests; start-up test, then merge
  - from: repos
    to: reg
    label: Redeploy within 14 days
```

## Rebuilds and redeploys {#sec-rebuilds}

Container bases are rebuilt weekly and server images monthly, with an emergency path within 48 hours [@ima-handbook-22-5]. Each rebuild opens automated update requests in every repository that uses the base [@ima-handbook-3-6]. Running image age is a team measure: production workloads redeploy within 14 days of a new base [@ima-handbook-3-5]. Cloud servers outside Kubernetes run in immutable groups, so a new server image reaches them by rolling replacement [@ima-handbook-7-5]. Data centre servers are patched in place until the exit (IMG-18) [@ima-handbook-3-6].

From March 2027 the clusters admit only images signed by the enterprise pipelines, after two months in audit mode that listed every unsigned image still running [@ima-handbook-3-6] [@ima-handbook-3-4]. Bills of materials let the security team list the images affected by a critical library flaw within an hour [@ima-handbook-3-4].

## Results of 2027 {#sec-results}

| Result | 2026 | End of 2027 |
| :--- | :--- | :--- |
| Container base images | 41 | 6 [@ima-handbook-3-6] |
| Server images | 17 | 4 [@ima-handbook-7-6] |
| Findings in running images | More than 18,000 | About 85 % fewer [@ima-handbook-3-6] |
| Median age of running images in production | Not measured | Six days [@ima-handbook-3-6] |
| Configuration after a new server starts | About 40 minutes | About 4 minutes [@ima-handbook-7-6] |
| Engineers maintaining images | Two | Two [@ima-handbook-7-6] |

: Results of 2027 {#tbl-results}

# Phase-Out and Replacement {#sec-transitions}

<!-- standards-transitions -->

Public bases pulled by each team (IMG-19) and hand-cloned colocation templates (IMG-20) are obsolete. Patching in place (IMG-18) ends with the last data centre hall in June 2028 [@ima-handbook-23-4] [@ima-assumptions].

# Exemptions {#sec-exemptions}

An image outside the catalogue needs security architecture's approval, an owner and a review date.

## Lessons behind the tests {#sec-lessons}

Two failures shaped the tests every image must pass.

**A shell that was gone.** On 15 September 2026 a weekly rebuild removed the shell from the Python slim image's runtime stage. A reporting job that started through a shell script had no start-up test; its update request merged automatically, and the nightly sales report to store managers failed for one night [@ima-handbook-3-6] [@ima-assumptions]. Start-up tests became mandatory for automatic merges (IMG-15), and entry scripts were replaced by direct commands [@ima-handbook-3-6].

**A boot that skipped provisioning.** On 10 March 2027 the first colocation servers from the new pipeline started without host names or network settings, because boot tests there used a pre-configured test network [@ima-handbook-7-6]. Boot tests now use each platform's real provisioning path (IMG-16). The postmortem of this case records it.

# Governance and Review {#sec-governance}

The observability and tooling team owns the catalogue and the pipeline; security architecture approves new entries and exceptions to CIS Benchmarks (IMG-17) [@ima-handbook-22-4]. The catalogue is reviewed every January, with the year's findings, image ages and failures.
