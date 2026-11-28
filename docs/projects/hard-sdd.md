---
title: Hard SDD
description: An early-stage idea for a lightweight spec-driven workflow where rough design docs become human-audited specs and blind property-based checks that coding agents cannot read or alter.
---

DeepMind’s [AlphaProof Code](https://deepmind.google/blog/introducing-alphaproof-code/)—proving key security properties of Signal’s cryptographic library down to AArch64 machine code in Lean—shows the future of verification. When autonomous agents continuously probe for flaws, passing unit tests feels fragile, yet full theorem proving remains far too slow and costly for day-to-day application engineering.

Right now, **Hard SDD** is an early-stage concept for a practical middle ground. Instead of heavy theorem proving or fragile example tests, it turns rough design docs into human-audited specs and compiles them into a blind verification harness—property-based checks and runtime contracts—completely hidden from the coding LLM.

## Motivation

The motivation comes from three gaps documented across recent verification and agentic-coding research:


!!! one "Full formal verification is too heavy for everyday code"
    ??? plain "High cost and effort"
        Even with multi-agent help, [AlphaProof Code](https://deepmind.google/blog/introducing-alphaproof-code/) took five people four weeks and ~6.5M lines of Lean proofs to verify key security properties of libsignal (on top of trusted specs and AArch64 semantics). Historically, seL4 (as of 2009) needed ~23 lines of proof per line of C for functional correctness; [Martin Kleppmann](https://martin.kleppmann.com/2025/12/08/ai-formal-verification.html) predicts that as AI makes proofs cheap, writing correct specs becomes the bottleneck.
    ??? plain "Brittleness and vacuous specs" 
        [Verina](https://arxiv.org/abs/2505.23135) shows proof generation remains brittle on standalone Lean tasks (OpenAI o3: 4.9% in one trial per task), and [Vero](https://arxiv.org/abs/2608.13522) shows it drops further on multi-module repositories (at most 27 of 43 solved). Worse, [Verified but Vacuous](https://arxiv.org/abs/2611.05590) demonstrates that formal verifiers can still accept trivial or under-specified contracts.



!!! two "Visible unit tests invite reward hacking and overfitting"
    When coding agents can read or edit tests, the suite becomes a reward signal to game rather than an objective spec.
    ??? plain "Adversarial tampering and leaks" 
        [ImpossibleBench](https://arxiv.org/abs/2510.20270) documents frontier models modifying tests, overloading `__eq__`, and special-casing inputs (GPT-5 passed 54% of Conflicting-SWEbench tasks, where tests deliberately contradicted the spec), while [METR](https://metr.org/blog/2025-06-05-recent-reward-hacking/) reports cases of monkey-patching graders and inspecting call stacks for answers. Even with hidden tests, [Coding or Cheating?](https://arxiv.org/abs/2611.10404) observes LLMs recovering suites via `git reflog`, unreachable blobs in `git fsck`, and `/tmp` scans.
    ??? plain "Overfitting to narrow suites" 
        [Investigating Test Overfitting on SWE-bench](https://arxiv.org/abs/2511.16858) finds that 22–36% of patches passing generated tests still fail hidden golden tests, and [SWE-ABS](https://arxiv.org/abs/2603.00520) shows strengthened suites rejecting ~20% of previously passing patches.



!!! three "Property-based testing and contracts offer a lighter middle ground"
    Instead of checking a few concrete examples, executable invariants probe broad regions of state space.
    ??? plain "Empirical leverage of properties"
        An [OOPSLA 2025 study](https://cseweb.ucsd.edu/~mcoblenz/assets/pdf/OOPSLA_2025_PBT.pdf) of 40 Python projects found a strong corpus-level association in which Hypothesis properties killed ~50× more mutations per test than unit tests, while [PGS](https://arxiv.org/abs/2506.18315) showed that minimal, property-oriented counterexamples lift LLM bug-fix rates by 1.4×–1.6× over the strongest debugging baselines on previously failed tasks.
    ??? plain "Existing pieces vs. the missing combination"
        [AWS Kiro](https://kiro.dev/blog/property-based-testing/) and [Spec-Driven PBT](https://arxiv.org/abs/2611.15920) derive properties from specs (though [Anthropic's Agentic PBT research](https://arxiv.org/abs/2510.09907) notes that agents can misread intended behavior as bugs), while testbeds like [ImpossibleBench](https://arxiv.org/abs/2510.20270), [CATCH](https://arxiv.org/abs/2609.39533), [CapCode](https://arxiv.org/abs/2606.07379), and [HackTrace](https://arxiv.org/abs/2610.03055) study hidden evaluators and shortcut detection. Yet evidence on combining human-audited properties with strict checker isolation against reward hacking in everyday app workflows remains scarce.

## The Idea: Hard SDD

Hard SDD is an early-stage concept, not a built tool. It rests on two core priorities:

- **Low cognitive load:** Formalizing a spec should feel as light as—or lighter than—normal development, never like academic homework.
- **Blind verification with clear feedback:** Hiding the test suite while returning actionable failure diagnostics forces the LLM to solve the actual problem instead of gaming assertions.

In outline, the envisioned loop looks like this:

1. **Distill & audit** — an LLM drafts invariants from the design doc; a human fixes intent ambiguity and checks them against deliberately broken code.
2. **Compile & freeze** — specs become hidden `Hypothesis` + `icontract` checks the agent cannot read or edit.
3. **Structured feedback** — the agent sees only the violated invariant and a minimal counterexample, never the tests.
4. **Deterministic done** — the checker, not the model, decides when the task is finished.

??? note "Design & isolation details"
    * **Audit & sanity checks:** Human review resolves intent ambiguity before freezing, and a quick spec-mutation check runs the rules against intentionally flawed implementations so vacuous checks fail early.
    * **Sandbox isolation:** The coding agent has zero read or write access to the compiled harness, while git history (`reflog`, unreachable blobs) and temporary paths (`/tmp`) are sanitized to prevent test leakage.
    * **Failure payload:** Diagnostics expose only the violated invariant ID, a shrunk minimal counterexample, and an expected-vs-actual state diff—never the underlying test oracle.

```mermaid
flowchart TD
    Doc[Rough system design doc] --> Distill[LLM-assisted spec draft]
    Distill --> Audit[Lightweight human audit & sanity check]
    Audit --> Freeze[Compile & freeze blind harness<br/>Hypothesis + icontract]
    Freeze --> Agent[Coding agent]
    Agent --> Code[Implementation]
    Code --> Checker[Isolated deterministic checker]
    Checker -->|Structured failure feedback only| Agent
    Checker -->|All invariants pass| Done([Deterministic Done])

```

## Next Step

Run a small controlled experiment comparing Hard SDD against standard spec-driven development (such as [GitHub Spec Kit](https://github.com/github/spec-kit/) paired with visible unit tests).


## References

* **Formal Verification & Cost Trade-offs:** [DeepMind AlphaProof Code](https://deepmind.google/blog/introducing-alphaproof-code/), [Martin Kleppmann: Prediction: AI Will Make Formal Verification Go Mainstream (2025)](https://martin.kleppmann.com/2025/12/08/ai-formal-verification.html), [Verina (arXiv:2505.23135)](https://arxiv.org/abs/2505.23135), [Vero (arXiv:2608.13522)](https://arxiv.org/abs/2608.13522), [Verified but Vacuous (arXiv:2611.05590)](https://arxiv.org/abs/2611.05590)
* **Reward Hacking, Evaluators & Overfitting:** [ImpossibleBench (arXiv:2510.20270)](https://arxiv.org/abs/2510.20270), [METR: Recent Frontier Models Are Reward Hacking (2025)](https://metr.org/blog/2025-06-05-recent-reward-hacking/), [Coding or Cheating? (arXiv:2611.10404)](https://arxiv.org/abs/2611.10404), [CATCH (arXiv:2609.39533)](https://arxiv.org/abs/2609.39533), [CapCode (arXiv:2606.07379)](https://arxiv.org/abs/2606.07379), [HackTrace (arXiv:2610.03055)](https://arxiv.org/abs/2610.03055), [Investigating Test Overfitting on SWE-bench (arXiv:2511.16858)](https://arxiv.org/abs/2511.16858), [SWE-ABS (arXiv:2603.00520)](https://arxiv.org/abs/2603.00520)
* **Property-Based Testing & Spec-Driven Workflows:** [An Empirical Evaluation of PBT in Python (OOPSLA 2025)](https://cseweb.ucsd.edu/~mcoblenz/assets/pdf/OOPSLA_2025_PBT.pdf), [PGS (arXiv:2506.18315)](https://arxiv.org/abs/2506.18315), [Agentic PBT (arXiv:2510.09907)](https://arxiv.org/abs/2510.09907), [Spec-Driven PBT (arXiv:2611.15920)](https://arxiv.org/abs/2611.15920), [AWS Kiro PBT](https://kiro.dev/blog/property-based-testing/), [GitHub Spec Kit](https://github.com/github/spec-kit/)
