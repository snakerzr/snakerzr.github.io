---
title: VTM Loremaster — Domain-Routed Agents vs. Hybrid RAG
description: Benchmarking a LangGraph blackboard multi-agent system against a multi-stage Hybrid RAG pipeline on composition-heavy domain corpora.
---

An architectural case study comparing **domain-routed multi-agent navigation** (LangGraph + shared blackboard) against a **multi-stage Hybrid RAG pipeline** on rules-heavy QA.

## Practical Motivation

Enterprise assistants for **compliance manuals, policy packs, and engineering runbooks** fail in a predictable way: **high compositional density**. A base rule lives in one document, while its exceptions and overrides live in separate sections under different terminology.

* **Chunking loses links:** Standard retrieval optimizes for local similarity, often catching the primary rule while missing cross-domain exceptions.
* **Full-context stuffing degrades:** Passing an entire ~700k-token corpus into one prompt increases per-query cost and latency and suffers from *Lost in the Middle* recall drops.

This project uses the *Vampire: The Masquerade* V5 ruleset (170 markdown files, ~22k internal links, ~700k tokens) as a **controlled testbed** to measure when multi-agent navigation beats strong retrieval—and at what latency and cost penalty.

## System Architecture

Documents remain structured Markdown grouped into 7 domains (`mechanics`, `disciplines`, `lore`, `clans`, `factions`, `skills`, `attributes`).

```mermaid
flowchart TD
    Q[User question] --> Router
    Router -->|parallel fan-out| Experts[Domain Experts]
    Router -->|empty selection or 8 hops| Synthesizer
    Experts -->|read full .md files, extract atomic facts| Blackboard[(Shared Blackboard)]
    Blackboard --> Router
    Synthesizer --> A[Final answer]

```

* **Router:** Reads the query and accumulated blackboard facts, dispatching domain experts in parallel or terminating (`[]` or max 8 iterations).
* **Domain Experts:** Each sees only a curated **domain manifest** (filenames + one-line descriptions) and calls a schema-constrained `read_document(doc_id)` tool to load full `.md` files without severing tables or edge cases.
* **Fact Compression:** Each expert distills raw documents into deduplicated atomic facts (`ExtractedFacts`) on the blackboard. Raw text never reaches the `Router` or `Synthesizer`.
* **Multi-Stage Hybrid RAG Baseline:** Structure-aware Markdown chunking (`h1`–`h3`, 2,000 chars, 250 overlap) → `multilingual-e5-small` (`query:`/`passage:` prefixes) + `BM25Okapi` → Reciprocal Rank Fusion (`k=60`) → `ms-marco-MiniLM-L-6-v2` reranking to top-6 chunks.

## Benchmark Results

Run on **12 August 2026** across 40 English questions (101 checklist facts). Both systems used `google/gemini-3.1-flash-lite-preview` (`T=0.0`) for generation and LLM-as-a-judge fact recall.

### Expected-Fact Recall

| Question Band | Facts | Hybrid RAG | Domain-Routed Agent |
| --- | --- | --- | --- |
| **Overall (Micro Recall)** | 101 | 54.5% (55/101) | **70.3% (71/101)** |
| Level 1 — Fact retrieval | 22 | **77.3% (17/22)** | 72.7% (16/22) |
| Level 2 — Synthesis | 29 | 44.8% (13/29) | **65.5% (19/29)** |
| Level 3 — Cross-domain | 30 | 43.3% (13/30) | **73.3% (22/30)** |
| Hallucination traps | 15 | 46.7% (7/15) | **60.0% (9/15)** |
| Out-of-domain refusal | 5 | **100% (5/5)** | **100% (5/5)** |

*Macro per-question mean: **73.1%** (Agent) vs. **60.2%** (Hybrid RAG). Paired wins: Agent **12**, Hybrid RAG **4**, ties **24**.*

### Latency & Cost (Judge Calls Excluded)

| System | p50 Latency | p95 Latency | Mean Cost / Answer | p50 Cost / Answer |
| --- | --- | --- | --- | --- |
| **Hybrid RAG** (n=39)* | **2.38 s** | **3.23 s** | **$0.00061** | **$0.00059** |
| **Domain-Routed Agent** (n=40) | 5.15 s | 17.28 s | $0.00619 | $0.00432 |

**Latency/cost exported from a separate Langfuse run ID (`n=39` due to one HTTP 422 trace export failure).*

## Decision Rule & Takeaways

| Default to Hybrid RAG when… | Test Domain-Routed Agents when… |
| --- | --- |
| Queries are mostly direct lookups (Level 1) | Queries reconcile rules & exceptions across domains (Levels 2–3) |
| Tight latency (<3.5s p95) or unit cost budgets apply | ~2× median latency and ~10× mean generation cost are acceptable for completeness |
| Corpus is huge or updates continuously | Corpus is bounded (~0.5M–2M tokens), static, and cleanly partitioned |

* **Structural trade-offs & next steps:** On direct lookups, Hybrid RAG was faster and slightly more accurate, at ~10× lower mean cost (~7.3× lower median cost). Likely causes of agent misses are **lossy fact compression** (dropping specific numeric thresholds when summarizing large files) and **unguarded OOD routing** (triggering multi-file reads before refusing off-topic questions—a lightweight pre-router intent gate is the next optimization to test).
* **Scope & caveats:** Single-run case study (`T=0.0`) on one corpus and model—not a general claim that agents beat RAG. The checklist was not independently human-validated, and the judge metric measures expected-fact recall rather than factual precision.

## Stack

* **Stack:** Python 3.13+, `uv`, LangGraph, LangChain, aiogram 3, OpenRouter (Gemini), Chroma, `rank-bm25`, `sentence-transformers`, Langfuse.
* **Code:** [github.com/snakerzr/vtm_loremaster](https://github.com/snakerzr/vtm_loremaster)
