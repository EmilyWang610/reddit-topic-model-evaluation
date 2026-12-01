# Reddit Topic Model Evaluation

I built a BERTopic pipeline in Professor Dongmei Li’s lab at the University of Rochester to study how people discussed cannabis across roughly 149,000 Reddit post titles. In a follow-up analysis, I evaluated how sensitive the model was to random initialization, investigated why it produced an unusually broad topic, and tested whether splitting that topic yielded more consistent subtopics.

## Benchmark across 50 random seeds

I compared BERTopic, NMF, LDA, TF-IDF K-means, and embedding K-means on the same 10,000 titles with a target of six topics. All methods used the same cleaned text, and the benchmark kept BERTopic’s outlier labels to make coverage visible.

| Method | Mean keyword coherence (cᵥ) | Best keyword coherence (cᵥ) | Mean share unassigned |
| --- | ---: | ---: | ---: |
| BERTopic | 0.386 | 0.504 | 40.56% |
| NMF | 0.402 | 0.402 | 0.00% |

BERTopic had higher keyword diversity than the baselines, but its coherence varied substantially across runs. Even the average score left a practical question unanswered: did the topics separate discussions that needed to be analyzed independently?

## Tracing and refining an oversized topic

In a representative sample run (seed 47), the largest topic contained **5,229 titles**. I traced it back to **108 initial HDBSCAN clusters** that BERTopic had merged during topic reduction. The merged topic covered distinct discussions, including legalization and access to medical cannabis.

I then applied local K-means to the title embeddings within the largest assigned topic of each run. I tested **4, 8, and 12 subtopics across 50 seeds**, for 150 local fits. The other topics and unassigned titles kept their original labels.

| Split of largest topic | Mean keyword coherence (cᵥ) | Mean subtopic agreement (ARI) |
| --- | ---: | ---: |
| 4 subtopics | 0.374 | 0.825 |
| 8 subtopics | 0.396 | 0.789 |
| 12 subtopics | 0.403 | 0.676 |

Coherence measures how often a topic’s keywords occur together. Adjusted Rand index (ARI) measures how consistently the titles are grouped. The ARI column averages pairwise comparisons on titles that landed in the largest topic in both runs. Moving from 8 to 12 subtopics increased coherence while reducing assignment agreement. The 4-way split had the highest agreement and the lowest coherence of these three settings.

## What I took forward

I kept the broad topic as a navigation layer and organized its candidate subtopics with sampled titles for review. A preliminary AI-assisted review surfaced separate discussion patterns and found some subtopics that remained mixed. Independent human review of the candidate themes is pending.

The full-corpus pipeline and the follow-up benchmark used different outlier handling. The original notebook reassigned outliers. The fixed-sample benchmark and local splits preserved them, so **59.44%** of sample titles remained assigned on average across the split settings. The results describe sensitivity on that fixed sample.
