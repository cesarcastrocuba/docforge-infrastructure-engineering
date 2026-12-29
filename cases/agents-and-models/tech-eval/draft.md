---
title: "Technology Evaluation: Where the Translation Model Is Served"
subtitle: "Four months of a self-hosted open-weight model for product texts, and where it belongs"
doc_type: tech-eval
question: "After four months in service, should translation of product texts for nine countries stay on the self-hosted open-weight model, go back to the catalogue model, or extend self-hosting to the online customer-facing models as well?"
options:
  - "Catalogue model only"
  - "Self-hosted for batch with catalogue fallback"
  - "Self-hosted for batch and online"
scale: "1-5"
recommendation: "Self-hosted for batch with catalogue fallback"
language: en
date: "2028-05-16"
diagram_style: classic
data:
  scores: "data/scores.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "AI platform team lead"
  reviewers:
    - "E-commerce content lead"
    - "Finance partner"
    - "Kubernetes platform team lead"
    - "AI governance lead"
  approvers:
    - "Head of data and AI"
---

# Context and Question {#sec-context_and_question}

Quillmere Retail Group translates product texts into the languages of its nine countries: names, descriptions, care instructions and the texts of promotions. In 2027 it used a catalogue model through the model gateway. By early 2028 the volume had reached about 1.8 million texts a month, and the bill rose with it [@am-handbook-21-6].

The AI platform team proposed an open-weight model, served on the AI cluster, for this work, which is mostly batch: new and changed products arrive in nightly and Monday loads [@am-handbook-21-6] [@am-assumptions]. Legal approved the model's licence, and the model was registered with checksums and evaluation results in the internal model registry [@am-handbook-21-6] [@am-handbook-21-4]. The service went live on 4 January 2028 with the catalogue model as fallback [@am-assumptions].

The decision of January was a trial. This evaluation is the review promised then: with four months of measured results, should the service stay, go back to the catalogue, or grow to the online models that answer customers?

<!-- standards -->

# Evaluated Options {#sec-options}

| Option | What it is | Why it is on the list |
| :--- | :--- | :--- |
| Catalogue model only | Translation back on the catalogue model through the gateway | The baseline; no serving to run [@am-handbook-21-6] |
| Self-hosted for batch with catalogue fallback | The current service: four accelerator nodes in the primary region behind the gateway, catalogue model as fallback | Four months of results [@am-handbook-21-6] |
| Self-hosted for batch and online | The same engine also serves the online customer-facing models | Asked by finance after the first results [@am-assumptions] |

: Options {#tbl-options}

# Criteria and Weights {#sec-criteria_and_weights}

Cost and quality weigh most, because the case for self-hosting is cost at an acceptable quality. Operations and control together weigh more than cost and quality combined, 55 against 45, because a cheaper model that fails on a Monday morning costs more than it saves, as the first week showed [@am-handbook-21-6]. The weights were agreed with the finance partner and the e-commerce content lead before the results were scored [@am-assumptions].

**Quality threshold.** The e-commerce content lead set a threshold before the trial: at least 4.0 of 5 on the sampled review, with no country below 3.8 [@am-assumptions]. An option below it cannot be recommended, whatever its cost. In April 2028 the self-hosted model's lowest country scored 3.9 [@am-assumptions].

# The First Four Months {#sec-results}

| Measure | Catalogue model | Self-hosted (fourth month of service) |
| :--- | :--- | :--- |
| Cost per 1,000 texts | 100 (index) | About 45 |
| Translation quality score (sampled review) | 4.3 of 5 | 4.2 of 5 |
| Time for a new replica to serve | Not applicable | 25 min, then 3 min after caching |
| Requests sent to fallback | Not applicable | About 2 % |

: Measured results [@am-handbook-21-6] {#tbl-results}

**The first week.** Replicas downloaded the weights from the public model hub at every start, which took 25 minutes. On the first Monday a batch scaled the service up; the new replicas were still downloading, and the gateway sent most of the traffic to the fallback. That day cost more than the catalogue model alone would have [@am-handbook-21-6]. The weights moved to regional object storage with node caches, and a new replica now serves in three minutes [@am-handbook-21-6] [@am-handbook-21-4].

**A long description.** A product description far longer than the rest exhausted the accelerator memory and crashed a replica. The maximum input length was set from tests, and longer texts go to the fallback [@am-handbook-21-6].

```diagram
type: sequence
id: fig-scale
title: "A Monday batch before and after the node cache"
alt: "The model gateway sends a batch to the serving engine, which scales up. In the first week new replicas fetch weights from the public hub for 25 minutes and the gateway sends most traffic to the catalogue fallback. Since the change, replicas read weights from the node cache filled from regional storage and serve within three minutes."
participants:
  - id: gw
    kind: container
    label: Model gateway
  - id: eng
    kind: container
    label: Serving engine
  - id: store
    kind: database
    label: Weights
  - id: fb
    kind: system
    label: Catalogue fallback
messages:
  - from: gw
    to: eng
    label: Monday batch; scale up
  - from: eng
    to: store
    label: "Week 1: public hub, 25 min"
  - from: gw
    to: fb
    label: Most traffic while replicas start
  - from: eng
    to: store
    label: "Now: node cache, 3 min"
```

The service scales on queue length, not on CPU, and runs large batches at night on spot capacity with checkpoints [@am-handbook-21-6] [@am-handbook-21-5].

# Scoring Matrix {#sec-scoring_matrix}

The matrix is generated from `data/scores.csv`. Scores are on a scale of 1 to 5 and rest on the measured results above; where an option has not run, the score is the team's estimate and is marked so in the notes below [@am-assumptions].

<!-- tech-eval-matrix -->

- **Catalogue model only** keeps the best quality and no serving to run, at more than twice the cost.
- **Self-hosted for batch with fallback** is measured: about 45 % of the cost, quality 4.2, and a fallback that carries about 2 % of requests [@am-handbook-21-6].
- **Self-hosted for batch and online** is estimated: online models answer customers in seconds at any hour, which needs replicas running in both regions, more accelerator capacity reserved for peaks and a team on call for a model the retailer serves itself [@am-handbook-21-5] [@am-assumptions].

# Sensitivity Analysis {#sec-sensitivity_analysis}

- **Quality at 30 %.** The catalogue model closes the gap but stays behind; a difference of 0.1 on the sampled review does not outweigh a cost cut of more than half.
- **Cost at 15 %.** The current service still leads, on availability and control.
- **Volume halved.** Fixed serving costs weigh more per text; the cost index rises to about 60 by the team's estimate, still below the catalogue model [@am-assumptions].

The recommendation depends on the volume staying high and on the fallback staying cheap to keep. Both are reviewed at each quarterly capacity review [@am-handbook-21-5].

# Recommendation {#sec-recommendation}

Keep translation of product texts on the self-hosted open-weight model, with the catalogue model as fallback through the gateway [@am-handbook-21-6]. Online customer-facing models stay on the catalogue service [@am-handbook-21-6]. The conditions:

- weights are served only from regional storage through node caches, never from a public hub [@am-handbook-21-4];
- every new model version is registered with its licence review, checksums and the sampled review before it serves [@am-handbook-21-4];
- the maximum input length is retested with every model version [@am-handbook-21-6];
- the quality threshold is checked each month per country, and the service goes back to the catalogue model if it is missed twice in a row [@am-assumptions].

# Risks and Mitigations {#sec-risks}

| Risk | Mitigation |
| :--- | :--- |
| Spot accelerators taken during a night batch | Checkpoints; the batch resumes, or runs on demand before the morning load [@am-handbook-21-5] |
| Accelerator quota not available when volume grows | Quotas requested six weeks before December; capacity reviewed quarterly [@am-handbook-21-5] |
| A newer catalogue model that is cheaper or better | Compared at each quarterly review; the gateway switches without changes to callers [@am-handbook-21-6] |
| Licence terms that change with a new version | Legal review per version in the registry [@am-handbook-21-4] |
| Commitment to accelerators outliving the model | No committed accelerator capacity until demand is stable [@am-handbook-21-5] |

: Risks {#tbl-risks}

# Cost of the Evaluation {#sec-cost}

The evaluation used the service's own metrics, the gateway's cost records and the content team's monthly sampled review. It took about eight days of the AI platform team's time and two days of the e-commerce content lead's [@am-assumptions]. The next review is at the capacity review of October 2028, before the peak season.
