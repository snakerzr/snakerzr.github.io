---
description: AI Engineer (Agentic Systems / RAG / Evaluation)
---

# Alexander Evdokimov

**AI Engineer (Agentic Systems / RAG / Evaluation)**  
Remote · UTC+3 (Europe/EMEA)  
[LinkedIn](https://linkedin.com/in/alexander-evdokimov-ai) · [Telegram](https://t.me/snakerzr) · [GitHub](https://github.com/snakerzr) · [CV (PDF)](assets/Alexander_Evdokimov_AI_Engineer_CV.pdf)

AI Engineer with 3+ years of experience in applied ML/AI, including production LLM systems. Since May 2025, I've been running my own applied AI R&D: defining problems, setting success metrics, and taking projects from concept through design to implementation (Weaver and VTM Loremaster, with Hard SDD currently at design stage). Now looking for a team where I can bring the same end-to-end ownership to a real product. Favor minimal, readable code with clear API contracts over volume.

## Projects

- [Weaver](projects/weaver.md) — A research prototype that uses semantic entropy to quantify message ambiguity and proposes minimal, style-preserving edits.
- [VTM Loremaster](projects/vtm-loremaster.md) — An architectural case study and LangGraph prototype benchmarking blackboard multi-agent navigation against multi-stage Hybrid RAG on cross-domain QA.
- [Hard SDD](projects/hard-sdd.md) (in progress) — Turns messy design docs into human-audited specs and hidden property-based checks agents can't read or edit. Structured failure reports steer fixes without test-gaming; a deterministic checker—not the model—decides "done."
- [Clear Head Bot](projects/clear-head-bot.md) — An FSM-based LLM CBT self-help bot with a fail-closed pre-generation moderation filter.
- [Channel Sense](projects/channel-sense.md) — Processed 67k+ snapshots in a 38-day pilot utilizing automated LLM labeling and MTProto.

## Production experience

**Independent Applied AI R&D** (May 2025 – Present): Designed and built several systems and research concepts end to end — problem framing, metric definition, implementation, evaluation, and write-ups.

**Evotor** (AI Engineer, Mar 2024 – Apr 2025): Owned personalization and quality evaluation for a production RAG support assistant handling thousands of daily requests (vLLM, ChromaDB). Shipped a user-context API to ground answers (profile, tariff, and hardware). Went beyond existing human-handoff tracking by introducing the team's first systematic evaluation pipeline (golden dataset + Langfuse), decoupling retrieval and generation metrics to prevent regressions.

**CloudFactory** (Data Scientist, Oct 2023 – Mar 2024): Ran a solo feasibility study on a unified LLM pipeline to extract, normalize, and consolidate data from arbitrary portfolio reports (PDFs, Excel, scans) for automated analysis. Concluded that late-2023 models lacked production-grade reliability without brittle per-template hacks, informing the decision against building it. Also researched evolutionary portfolio optimization methods.

## Stack

- **AI Architecture & Logic:** Agentic AI (LangGraph), RAG, Prompt Engineering, FSM, NLP
- **Evaluation & Reliability:** Langfuse, LLM-as-a-judge
- **LLMs & Vector DBs:** OpenAI, Gemini, Llama, Mistral, Qwen, OpenRouter, Structured Outputs, Function Calling, ChromaDB, FAISS
- **Backend Engineering:** Python, FastAPI, PostgreSQL, Docker, Git
