# Technology Evaluation: Where the Translation Model Is Served

*Four months of a self-hosted open-weight model for product texts, and where it belongs*

2028-05-16
<a id="sec-context_and_question"></a>

# Context and Question

Quillmere Retail Group translates product texts into the languages of its nine countries: names, descriptions, care instructions and the texts of promotions. In 2027 it used a catalogue model through the model gateway. By early 2028 the volume had reached about 1.8 million texts a month, and the bill rose with it [1].

The AI platform team proposed an open-weight model, served on the AI cluster, for this work, which is mostly batch: new and changed products arrive in nightly and Monday loads [1] [2]. Legal approved the model's licence, and the model was registered with checksums and evaluation results in the internal model registry [1] [3]. The service went live on 4 January 2028 with the catalogue model as fallback [2].

The decision of January was a trial. This evaluation is the review promised then: with four months of measured results, should the service stay, go back to the catalogue, or grow to the online models that answer customers?

This document follows Multi-criteria decision analysis (MCDA) and [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-options"></a>

# Evaluated Options

<a id="tbl-options"></a>**Table 1.** Options

| Option | What it is | Why it is on the list |
| :--- | :--- | :--- |
| Catalogue model only | Translation back on the catalogue model through the gateway | The baseline; no serving to run [1] |
| Self-hosted for batch with catalogue fallback | The current service: four accelerator nodes in the primary region behind the gateway, catalogue model as fallback | Four months of results [1] |
| Self-hosted for batch and online | The same engine also serves the online customer-facing models | Asked by finance after the first results [2] |

<a id="sec-criteria_and_weights"></a>

# Criteria and Weights

Cost and quality weigh most, because the case for self-hosting is cost at an acceptable quality. Operations and control together weigh more than cost and quality combined, 55 against 45, because a cheaper model that fails on a Monday morning costs more than it saves, as the first week showed [1]. The weights were agreed with the finance partner and the e-commerce content lead before the results were scored [2].

**Quality threshold.** The e-commerce content lead set a threshold before the trial: at least 4.0 of 5 on the sampled review, with no country below 3.8 [2]. An option below it cannot be recommended, whatever its cost. In April 2028 the self-hosted model's lowest country scored 3.9 [2].

<a id="sec-results"></a>

# The First Four Months

<a id="tbl-results"></a>**Table 2.** Measured results [1]

| Measure | Catalogue model | Self-hosted (fourth month of service) |
| :--- | :--- | :--- |
| Cost per 1,000 texts | 100 (index) | About 45 |
| Translation quality score (sampled review) | 4.3 of 5 | 4.2 of 5 |
| Time for a new replica to serve | Not applicable | 25 min, then 3 min after caching |
| Requests sent to fallback | Not applicable | About 2 % |

**The first week.** Replicas downloaded the weights from the public model hub at every start, which took 25 minutes. On the first Monday a batch scaled the service up; the new replicas were still downloading, and the gateway sent most of the traffic to the fallback. That day cost more than the catalogue model alone would have [1]. The weights moved to regional object storage with node caches, and a new replica now serves in three minutes [1] [3].

**A long description.** A product description far longer than the rest exhausted the accelerator memory and crashed a replica. The maximum input length was set from tests, and longer texts go to the fallback [1].

<a id="fig-scale"></a>

![The model gateway sends a batch to the serving engine, which scales up. In the first week new replicas fetch weights from the public hub for 25 minutes and the gateway sends most traffic to the catalogue fallback. Since the change, replicas read weights from the node cache filled from regional storage and serve within three minutes.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: A Monday batch before and after the node cache

The service scales on queue length, not on CPU, and runs large batches at night on spot capacity with checkpoints [1] [4].

<a id="sec-scoring_matrix"></a>

# Scoring Matrix

The matrix is generated from `data/scores.csv`. Scores are on a scale of 1 to 5 and rest on the measured results above; where an option has not run, the score is the team's estimate and is marked so in the notes below [2].

| Criterion | Group | Weight | Catalogue model only | Self-hosted for batch with catalogue fallback | Self-hosted for batch and online |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Cost per 1000 texts at 1.8 million a month | Cost | 25% | 2 | 5 | 4 |
| Translation quality on the sampled review | Quality | 20% | 5 | 4 | 4 |
| Availability with a fallback path | Operations | 15% | 4 | 5 | 3 |
| Time to add serving capacity | Operations | 10% | 5 | 4 | 2 |
| Team effort to run | Operations | 10% | 5 | 3 | 2 |
| Control of model version and data location | Control | 10% | 3 | 5 | 5 |
| Ease of exit or change of model | Control | 10% | 4 | 4 | 3 |
| **Weighted Total** |  |  | 3.80 | **4.40** | 3.45 |
| **Rank** |  |  | 2 | **1** | 3 |

- **Catalogue model only** keeps the best quality and no serving to run, at more than twice the cost.
- **Self-hosted for batch with fallback** is measured: about 45 % of the cost, quality 4.2, and a fallback that carries about 2 % of requests [1].
- **Self-hosted for batch and online** is estimated: online models answer customers in seconds at any hour, which needs replicas running in both regions, more accelerator capacity reserved for peaks and a team on call for a model the retailer serves itself [4] [2].

<a id="sec-sensitivity_analysis"></a>

# Sensitivity Analysis

- **Quality at 30 %.** The catalogue model closes the gap but stays behind; a difference of 0.1 on the sampled review does not outweigh a cost cut of more than half.
- **Cost at 15 %.** The current service still leads, on availability and control.
- **Volume halved.** Fixed serving costs weigh more per text; the cost index rises to about 60 by the team's estimate, still below the catalogue model [2].

The recommendation depends on the volume staying high and on the fallback staying cheap to keep. Both are reviewed at each quarterly capacity review [4].

<a id="sec-recommendation"></a>

# Recommendation

Keep translation of product texts on the self-hosted open-weight model, with the catalogue model as fallback through the gateway [1]. Online customer-facing models stay on the catalogue service [1]. The conditions:

- weights are served only from regional storage through node caches, never from a public hub [3];
- every new model version is registered with its licence review, checksums and the sampled review before it serves [3];
- the maximum input length is retested with every model version [1];
- the quality threshold is checked each month per country, and the service goes back to the catalogue model if it is missed twice in a row [2].

<a id="sec-risks"></a>

# Risks and Mitigations

<a id="tbl-risks"></a>**Table 4.** Risks

| Risk | Mitigation |
| :--- | :--- |
| Spot accelerators taken during a night batch | Checkpoints; the batch resumes, or runs on demand before the morning load [4] |
| Accelerator quota not available when volume grows | Quotas requested six weeks before December; capacity reviewed quarterly [4] |
| A newer catalogue model that is cheaper or better | Compared at each quarterly review; the gateway switches without changes to callers [1] |
| Licence terms that change with a new version | Legal review per version in the registry [3] |
| Commitment to accelerators outliving the model | No committed accelerator capacity until demand is stable [4] |

<a id="sec-cost"></a>

# Cost of the Evaluation

The evaluation used the service's own metrics, the gateway's cost records and the content team's monthly sampled review. It took about eight days of the AI platform team's time and two days of the e-commerce content lead's [2]. The next review is at the capacity review of October 2028, before the peak season.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 21.6: Worked Example — Serving an Open-Weight Model in the Retailer's Cloud*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch21-infrastructure-for-self-hosted-models-and-agents.qmd
2. DocForge infrastructure engineering examples (2026). *A sandbox that could read its host's credentials, an agent that removed a deletion protection, and a model that cost less after its first week: illustrative assumptions (cases/agents-and-models/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 21.4: Model Storage and Distribution*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch21-infrastructure-for-self-hosted-models-and-agents.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 21.5: Capacity Planning for Accelerators*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch21-infrastructure-for-self-hosted-models-and-agents.qmd
