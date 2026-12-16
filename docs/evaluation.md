# Evaluation and evidence

[Back to overview](../README.md) · [Architecture](architecture.md) · [Aggregate data](evaluation-summary.csv)

The selected results come from private local studies dated **13 December 2026**. The reports, implementation snapshots, aggregate tables, and selected case/request ledgers were inspected. Published numbers below were checked against their aggregate CSVs. These experiments were not rerun against a paid model service for this showcase.

## What is being measured

**Resolution** requires an answer with correct scope and material qualifications, a justified clarification, or an appropriate refusal. A safe refusal on a question answerable from the supplied corpus can still fail. **Evidence coverage** is a retrieval proxy based on required source sets or quotes; it is not semantic entailment or answer correctness. **Target hits** in the scaling test count retrieval of a nominated synthetic passage.

Answer judgments use unblinded automated rubric review. Reviewers had access to expected answers and treatments, and new scenarios were designed to exercise the changed features. Supplemental model judging was incomplete and sometimes disagreed with the rubric. No independent human adjudication, representative traffic weighting, or repeated-generation uncertainty estimate is available. Percentages are descriptive sample results.

## Retrieval, token use, and latency

![Three separate targeted measurements: retrieval completeness, input tokens, and client setup latency](../assets/diagrams/engineering-results.svg)

### Duplicate-heavy retrieval

With 5,000 logical entries containing repeated FAQ passages, deduplication reduced storage to **27 vectors** while retaining all document references. Complete nominated evidence sets were retrieved for **8/8 unique queries**, versus **1/8** without deduplication in this reliability-study replay. This measures whether all required source IDs survived selection, not whether a generated answer was correct.

The test used cached Gemini document and query vectors, eight unique probes repeated eight times for timing, and local Chroma search. Serial median search/ranking/context time fell from **7.804 to 1.733 ms**. These helper measurements exclude network embedding, generation, SQL authorization, index publication, and the cost of returning large reference lists. An earlier separate replay scored 0/8 at the largest size; the headline uses the later, directly checked 1/8 control rather than mixing runs.

A separate frozen stress replay exposed a context-selection bottleneck: all **56/56** nominated source sets were present in the 12-candidate pool, but **53/56** remained after selecting five passages at 1,800/250 character chunking. This helped distinguish candidate retrieval from final evidence selection. Source IDs are a conservative coverage proxy and can miss equivalent evidence.

### Input-token efficiency

On the targeted 29-case same-model panel, the later candidate used **28,545 input tokens versus 35,973** for the preceding upgrade: **20.6% fewer**. Provisional resolutions were 27/29 versus 26/29. Both arms used Gemini 3.1 Flash Lite with the controlled study settings. Four candidate responses took deterministic paths and used no generation; the reduction therefore combines changes to response routing and context representation. It is not an isolated prompt-formatting effect or a full-workload saving.

### Latency and client reuse

| Same upgraded prompt, serial requests | Reuse off | Reuse on |
|---|---:|---:|
| Median client construction | 104.106 ms | 0.091 ms |
| Median complete component call | 1,266.785 ms | 935.263 ms |

Each arm contains the same eight questions, one call per question, using Gemini 3.1 Flash Lite. The timed path includes client construction, store connection, fresh query embedding, search, ranking, context formatting, and synchronous generation. It excludes FastAPI, authentication, SQL logging/revision checks, uploads, and browser transport. Reused workers start cold; most later calls avoid construction. Setup overhead is directly measured. The total difference also reflects provider latency and output variation, so it should not be presented as a production speedup.

Concurrency did not improve uniformly: in the first-upgrade comparison, the four-worker median increased from **1,181.515 to 1,605.202 ms**. Two waves of four and outlier-sensitive tails are insufficient to establish service capacity. The smaller serial figures should not conceal this regression.

**Evidence:** reliability `duplicates.csv` and its raw per-request ledger; reliability `summary.csv`, panel `priority`; upgrade `latency.csv` and eight raw timing records per serial arm; production-evaluation `retrieval_summary.csv`. Exact exported rows, units, sample sizes, and experiment boundaries are retained in [performance-summary.csv](performance-summary.csv).

## First application upgrade: paired regressions

![Paired local evaluation results with explicit denominators](../assets/diagrams/evaluation-results.svg)

| Population | Earlier implementation | First local upgrade | Wins / losses / ties |
|---|---:|---:|---:|
| Archived external-source questions | 233/240 (97.1%) | 232/240 (96.7%) | 2 / 3 / 235 |
| Controlled stress questions | 58/64 (90.6%) | 59/64 (92.2%) | 3 / 2 / 59 |
| New functional questions | 15/24 (62.5%) | 23/24 (95.8%) | 8 / 0 / 16 |

The first two rows sum to **291/304 for both versions**, with five wins and five losses. They informed the changes and are regression workloads. The functional set was held out from answer-based tuning but authored to target dialogue, untrusted inputs, catalog questions, and PDF processing; all eight gains occurred in those targeted features. Combining the populations into a product accuracy figure would obscure their different selection processes.

The public-source set consists mostly of frozen text snapshots and one actual PDF. It does not broadly test PDF ingestion. The stress set has eight deliberately balanced families, including conflicting policies, missing information, multi-document questions, multilingual examples, prompt injection, and tables. Shared sources and templates make questions correlated.

Generation used temperature zero, a 512-output-token cap, and zero thinking budget in the controlled harness. The configured `gemini-2.5-flash` alias returned `gemini-3.5-flash-lite` in archived primary responses. Seven external-source pairs used `gemini-3.1-flash-lite` on **both** sides after quota exhaustion. Matching requests reused archived responses. These are component replays, not live authenticated production transactions.

The prior workload’s estimated generation cost increased **8.8%**, from approximately $0.19038 to $0.20708 under the study’s historical rate assumptions. This excludes embeddings, judging, retries, timing repetitions, and local compute; it is not a verified invoice. Equal resolution counts did not imply equal cost or identical errors.

**Private evidence identifiers:** application-upgrade study, `summary.csv` rows `external`, `stress`, and `fresh`, arms `base` and `full`; matching rows in `paired.csv`. Public aggregate counts are retained in [evaluation-summary.csv](evaluation-summary.csv). Private requests, answers, source snapshots, and review annotations are omitted.

## Later reliability candidate: incomplete coverage

The current local candidate adds verified index revisions, further extraction work, and request-lifecycle changes. Its results must be kept separate from the completed paired upgrade study.

| Coverage | Result | Interpretation |
|---|---|---|
| Historic workload completed | 212/304 questions | 148/240 external plus all 64 stress cases. |
| Same 212 case IDs | Candidate 200/212; preceding upgrade 202/212 | Models differ on most pairs; no causal regression estimate or parity claim. |
| Functional regression checks | Candidate 24/24 | Small feature-oriented set, already used in development. |
| Targeted same-model panel | Candidate 27/29; preceding upgrade 26/29 | Selected policy, attack, and public cases; includes deterministic responses. |

Quota limits left **92 external answers unfinished**. Latest full-workload resolution and generation cost remain unknown. In the targeted 29-case panel, input usage fell from 35,973 to 28,545 tokens (20.6%) versus the upgrade, including four candidate paths that bypassed generation. It does not establish workload-wide savings or attribute the reduction to one component.

**Private evidence identifiers:** reliability study, `summary.csv` (`priority`, `external`, `stress`, `functional` panels) and `normalized.csv`. The two partial totals were checked on the same completed case IDs. The partial series is deliberately not plotted as a completed comparison.

## Retrieval capacity under controlled conditions

The reliability study also tested the verified publication path with SQLite, persistent Chroma, source-file checks, and deterministic **256-dimensional synthetic vectors**. There was one relevant passage per query, with 64 seeded identifier probes per size.

| Distinct passages | Synthetic documents | Target hits in top five |
|---:|---:|---:|
| 100 | 2 | 64/64 |
| 1,000 | 20 | 64/64 |
| 5,000 | 100 | 64/64 |
| 10,000 | 200 | 64/64 |
| 50,000 | 1,000 | 63/64 |

This tests the storage and protected retrieval path on a favorable identifier workload. It does not establish Gemini embedding quality, general document recall, answer accuracy, or production capacity. A separate cached-provider check reached 995 distinct entries, a much smaller scale. The source is the reliability study’s `verified.csv`, arm `verified2`.

## Verification and open limits

During initial showcase preparation, **49 existing backend tests passed** against the inspected checkout, using disposable SQLite/Chroma storage and local model doubles. They cover indexing, reference preservation, authorization changes, interrupted publication, corruption checks, extraction, conversation handling, and client isolation. Passing these tests does not validate live provider quality, remote storage, PostgreSQL isolation, or host power-loss recovery.

The archive reports frontend builds and additional isolated API/crash checks. Those historical checks were reviewed but not independently repeated here. No application build or test wrote generated files into the original checkout during showcase preparation.

Unresolved limits include incomplete matched answer coverage, disputed policy and table judgments, OCR errors on difficult scans, attribution mistakes, and higher local medians at some concurrency levels. The 0.18 relevance gate admitted all eight insufficient-context stress questions in one archived replay. Similarity is therefore treated as a heuristic, with abstention and source inspection still requiring evaluation.

Exploratory context-selection research remains separate from this application candidate. Its unpublished mechanisms, implementation, and detailed experimental results are excluded pending owner review. No novelty, statistical significance, non-inferiority, injection immunity, or production service-level claim is made.
