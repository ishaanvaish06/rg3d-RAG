# RG3-D
### Lifecycle Cost and Freshness-Aware Evaluation of RAG Architectures over Evolving Document Collections

**RG3-D** is a research project investigating the trade-offs between Vector RAG, Full GraphRAG, Incremental Lightweight GraphRAG, and Long-Context LLMs when working with document collections that continuously evolve.

The project focuses on evaluating not just retrieval accuracy, but also information freshness, computational requirements, and the overall cost of maintaining each architecture throughout its lifecycle.

---

## Research Problem

Traditional RAG evaluations often emphasize retrieval quality and answer accuracy. However, real-world document collections are dynamic: documents are added, modified, and deleted over time.

These changes introduce additional challenges:

- Maintaining up-to-date knowledge representations.
- Avoiding stale or outdated evidence.
- Minimizing indexing and update costs.
- Preserving relationships supported by multiple documents.
- Balancing query performance against maintenance overhead.

RG3-D investigates these challenges through a controlled comparative evaluation.

## Architectures Under Investigation

The research compares four approaches:

| Architecture | Description |
|---|---|
| **Vector RAG** | Retrieves relevant document chunks using vector similarity. |
| **Full GraphRAG** | Uses a knowledge graph constructed from the document collection, with full rebuilding when required. |
| **Incremental Lightweight GraphRAG** | Explores provenance-aware updates to modify only affected graph components when documents change. |
| **Long-Context LLM** | Processes document context directly within the model's context window. |

## Proposed Contribution

The primary proposed contribution is a **provenance-aware incremental graph-maintenance approach**.

The approach aims to track which source documents and versions support graph entities and relationships.

When documents are added, modified, or deleted, the system will identify affected graph components and update them selectively rather than rebuilding the entire graph.

It will also account for relationships supported by multiple documents, ensuring that removing one source does not incorrectly remove a relationship that remains supported by other sources.

## Research Objectives

1. Compare four RAG architectures under consistent experimental conditions.
2. Evaluate architecture performance over evolving document collections.
3. Investigate incremental knowledge-graph maintenance using document provenance.
4. Measure indexing, update, and query costs across the document lifecycle.
5. Evaluate answer accuracy, faithfulness, and evidence freshness.
6. Develop architecture-selection guidelines based on corpus size, query volume, and document update frequency.

## Document Lifecycle Evaluation

The experiments will consider four stages:

| Stage | Operation |
|---|---|
| T0 | Initial document collection |
| T1 | Addition of new documents |
| T2 | Modification of existing documents |
| T3 | Deletion of existing documents |

This enables the evaluation of how each architecture responds to changes over time.

## Datasets

The research will use:

- **HotpotQA** – For multi-hop question answering and reasoning evaluation.
- **MultiHop-RAG** – For evaluating retrieval and multi-hop reasoning.
- **Controlled Versioned Document Collection** – For testing document additions, modifications, deletions, and evidence freshness.

The controlled collection is particularly important because standard QA benchmarks do not inherently provide complete document-version histories.

## Experimental Setup

**Primary language model:** Qwen2.5-7B

**Secondary scale evaluation:** Qwen2.5-14B

The experiments will aim to maintain consistent model configurations, retrieval settings, and evaluation conditions across the architectures.

## Evaluation Metrics

The evaluation will cover the following dimensions:

| Category | Metrics |
|---|---|
| Answer Quality | Accuracy, faithfulness |
| Evidence Freshness | Stale-evidence rate, freshness |
| Performance | Query latency, indexing latency |
| Lifecycle Cost | Initial indexing cost, update cost, query cost |
| Resource Utilization | GPU memory, storage, computational requirements |

Token usage, computational cost, latency, and monetary cost will be tracked separately wherever applicable.

## Expected Outcomes

- A systematic comparison of four retrieval and reasoning architectures.
- An evaluation of their behavior under evolving document collections.
- An assessment of the effectiveness of provenance-aware incremental graph maintenance.
- A lifecycle cost and freshness analysis.
- Practical guidelines for choosing an architecture based on workload characteristics.

## Research Scope

The primary focus is on lifecycle evaluation, document freshness, and incremental graph maintenance.

The project does not aim to develop a new foundation model or a general-purpose knowledge graph platform.

## Project Status

**Research and implementation in progress.**

The proposed architecture, experimental methodology, and evaluation framework are being developed and validated.

---

## Repository

**Repository:** `rg3d`

This repository will contain the implementation, experimental configurations, evaluation scripts, datasets or dataset preparation utilities, and research documentation associated with RG3-D.

## Citation

A formal citation will be added when the research manuscript or publication becomes available.

---

*RG3-D — Evaluating Retrieval-Augmented Generation beyond static document collections.*
