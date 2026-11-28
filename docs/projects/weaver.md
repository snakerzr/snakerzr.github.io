---
title: Weaver
description: An LLM pipeline that uses semantic entropy to quantify message ambiguity and proposes minimal, style-preserving edits.
---

A human-calibrated research prototype that measures the gap between sender intent and recipient interpretation. It generates minimal edits to align the message with its goal while strictly preserving the author's voice. The name refers to Warren Weaver, who framed meaning as a distinct problem in communication (Shannon & Weaver, 1949).

## Problem

Authors consistently overestimate the clarity of their text messages due to the "illusion of transparency" (Gilovich et al., 1998) and text egocentrism (Kruger et al., 2005). Because senders "hear" their own intended tone, unintended ambiguity goes unnoticed. Conventional writing assistants evaluate text in a vacuum, ignoring relationship context and leaving the sender blind to how their underlying meaning will be decoded.

## Approach

The research frames pragmatic misinterpretation as an uncertainty estimation problem. Rather than evaluating text in a vacuum, we can measure communication gaps by simulating how a message degrades across possible reader states, situational contexts, and relationship dynamics with the sender.

* **Entropy & Intent Evaluation:** By generating $N$ simulated interpretations of a draft and grouping them by practical takeaway, we quantify ambiguity using semantic entropy (Farquhar et al., 2024) and independently analyze the dominant meaning against the author's hidden intent.
* **Human Validation:** A preregistered study evaluates whether the system's calculated entropy reliably correlates with actual human reader variance.
* **Benchmarking:** To validate the architectural complexity, the system's signals are benchmarked against standard zero-shot LLM instructions and (exploratory) NLI-based baselines.

## Proposed Architecture

The core pipeline takes a message draft, the sender's hidden intent, and the relationship context as inputs:

1. **Simulation:** Generates $N$ independent recipient readings using probabilistic sampling and/or specific situational conditions (e.g., anxious, rushed), keeping the model strictly blinded to the sender's true intent.
2. **Entropy Calculation:** Extracts the practical takeaway from each reading and groups semantically equivalent interpretations to calculate a discrete semantic entropy score.
3. **Diagnosis & Correction:** Evaluates how well the dominant takeaway aligns with the sender's original intent. If there is a gap in meaning or high ambiguity, the system proposes minimal, style-preserving edits to bridge it.

```mermaid
flowchart LR
    subgraph Inputs
        D[Message Draft]
        C[Relationship Context]
        I[Hidden Intent]
    end

    D & C --> S["1. Simulation<br/>(N blind reader rollouts)"]
    S --> E["2. Entropy Calculation<br/>(Cluster & score ambiguity)"]
    E & I --> F["3. Diagnosis & Correction<br/>(Verify intent & suggest minimal edits)"]
```

## Status

**Active R&D / Wave 1 Data Collection.** The core simulation pipeline, evaluation harness, and experimental protocol are implemented and frozen at preregistration (OSF, November 22, 2026). Wave 1 human data collection is currently underway and closes on **November 30, 2026**, after which human response clustering, blind pipeline evaluation on the 42-message test set, and baseline benchmarking will be executed.

## Human Study & Validation

The system's signals are being validated against real readers in a preregistered study (OSF, embargoed until December 2026).

- **Messages:** 42 short chat messages elicited from 15 authors across everyday scenarios, each paired with the sender's intended meaning and tone. Seven per category: soft refusal, criticism, indirect request, and sarcasm (meant to be indirect), plus dry-neutral and direct messages as controls.
- **Readers & Ground Truth:** Each message is evaluated by 8–10 readers blinded to the sender's intent (minimum 4 under the stopping rule; coverage of 4–7 ratings per item is pre-specified as exploratory). Human responses are first grouped into semantic clusters blindly, after which the author's intent and the system's 10 simulated readings are mapped onto those clusters without source labels.
- **H1 (Ambiguity):** Messages with higher simulated semantic entropy receive more divergent human readings.
- **H2 (Intent):** A higher intent-match score predicts a larger share of readers who decode the intended meaning. Meaning and tone are scored separately.
- **Analysis:** One-sided Spearman correlation with permutation by author ($p < 0.05$, plus partial correlation controlling for message length) and preregistered sensitivity checks (excluding author-participants and `seen_prompt_before` pairs); AUROC for flagging misread messages ($y < 0.5$) is secondary.
- **Baselines:** The sender's own estimate of how many out of 10 readers will understand, a length-plus-sentiment model, and a single LLM pass without sampling, compared against the system via preregistered paired bootstrap.
- **Exploratory Analysis:** Pre-specified writer/judge comparisons (up to 7 configurations). Added after registration: within-category performance on the four indirect categories (excluding controls) and an NLI-based baseline on the same 42 messages.

## References

- Farquhar, S., Kossen, J., Kuhn, L., & Gal, Y. (2024). [Detecting hallucinations in large language models using semantic entropy](https://doi.org/10.1038/s41586-024-07421-0). *Nature*, 630(8017), 625–630.
- Gilovich, T., Savitsky, K., & Medvec, V. H. (1998). [The illusion of transparency: Biased assessments of others' ability to read one's emotional states](https://doi.org/10.1037/0022-3514.75.2.332). *Journal of Personality and Social Psychology*, 75(2), 332–346.
- Kruger, J., Epley, N., Parker, J., & Ng, Z.-W. (2005). [Egocentrism over e-mail: Can we communicate as well as we think?](https://doi.org/10.1037/0022-3514.89.6.925) *Journal of Personality and Social Psychology*, 89(6), 925–936.
- Shannon, C. E., & Weaver, W. (1949). [*The Mathematical Theory of Communication*](https://openlibrary.org/works/OL2296213W). University of Illinois Press.