---
id: llm-limits
type: claim
title: What language models can and cannot do in problem formulation
summary: The paper says that LLMs use induction well and deductive inference with growing skill. They struggle with abduction. They can help with DPs and derived FRs, but they often miss essential FRs.
sources: homay-2026 p1 p10 p12
skills: axiomatic-formulate
---

The paper closes with a short assessment of large language models (LLMs). It states a claim from 2026-05. A reader can dispute the claim.

**The claim.**

- Formulating [essential FRs](essential-fr.md) is an abductive and inductive process ([inference modes](inference-modes.md)). It also needs abstract thinking at the [right level](abstraction-level.md).
- LLMs "perform well in induction and are increasingly capable of deductive reasoning", and "they still struggle with abduction" (page 12).
- So a chatbot "can assist designers in identifying design parameters and even formulating derived FRs", yet such tools "often fall short when it comes to deriving the essential FRs" (page 12).

| Task | The paper's view |
|------|------------------|
| Propose [design parameters](design-parameter.md) | LLMs can assist. |
| Formulate [derived FRs](derived-fr.md) | LLMs can assist. |
| Derive essential FRs | LLMs often fall short. |

**The failure that the paper expects.** A model can copy poor formulation. The words "receive a call over electromagnetic waves" give one example. In that FR, a design selection sits inside the function ([how in the what](how-in-what.md)). The paper gives a strong reason. It calls abductive reasoning and abstract thinking "complex judgments that are fundamentally beyond the capabilities of current LLMs" (page 10).

**The evidence.** The paper cites the Abstraction and Reasoning Corpus. Even the most advanced LLMs fall short of human performance on that corpus. The paper cites three works for the weakness in abduction. It reports no experiment where a model formulates essential FRs. The cited studies and the paper's account of formulation support the claim.

**The two wordings.** Section 5 says "fundamentally beyond the capabilities". Section 6 is more careful: it "remains unlikely" that state-of-the-art LLMs identify the essential FRs correctly, and they "often fall short".

This repository uses a rule for agents in response to the claim: [person approval at the essential FRs](human-gate.md).

## Links

- requires: [inference modes](inference-modes.md), [abstraction level](abstraction-level.md)
- leads-to: [human gate](human-gate.md)
