# Agent Handoff Laboratory

**A research design for discovering what agents actually need to say to each other.**

An agent boundary can carry instructions, observations, state, evidence, commitments, or knowledge. The receiver may need a complete account, a small sufficient summary, a precise delta, a verified handle — or nothing at all. Invented syntax is one candidate among many, and the interesting question is not whether a compact language is possible but whether it demonstrably beats an *equally optimised* conventional handoff on real work.

This repository holds the design for a laboratory that answers that question with evidence rather than enthusiasm.

## What is here

| File | What it is |
|---|---|
| **[RESEARCH-DESIGN.md](RESEARCH-DESIGN.md)** | The research design, v6.0, 10 December 2026. Seventeen sections: questions, the intervention ladder, module plan, fairness and isolation, measurements, edge cases, evolution, acquisition, security, build gates, reproducibility, limits. |

## The claim, and what is deliberately not claimed

> The laboratory is the deliverable; a superior invented language is a possible experimental result, not an acceptance condition.

Four things are being optimised — task success, semantic fidelity, robustness, learnability — together with **full** cost, including teaching and repair. Not message brevity, which is measurable and mostly irrelevant.

**Two tracks, so the question is not forced into a false choice:**

- **Track A** finds the cheapest reliable operational interface for measured workloads.
- **Track B** conducts bounded language and concept-invention research, even where the immediate cost saving is modest.

Evidence can stop either track independently. A negative result is a valid result, and the design says so in the places where it would be tempting not to.

## The ladder

Alternatives are compared as levels, not as a sequence that must be climbed:

| Level | Method | Question it settles |
|---|---|---|
| R0 | no message / trace audit | is communication necessary at all? |
| R1 | competent, optimised English | does better wording already solve it? |
| R2 | typed JSON, constrained output | is structure sufficient? |
| R3 | asymmetric codec: compact send, deterministic expand | can only the sender learn a shorthand? |
| R4 | delta, immutable handle, blackboard, query-first | should less state move, or move differently? |
| R5 | context-reset / self-handoff format | what survives a session reset? |
| R6 | independently invented languages | does representation add value? |
| R7 | concept invention, LoRA, latent | separate research tracks |

## Shape of the implementation

Five logical modules, one process, no services: **task builder**, **executor**, **registry**, **evaluator**, and **evolver/reporter**. SQLite for trials and checkpoints, immutable files for artifacts, deterministic oracles where a deterministic answer exists.

Build gates: **G0** audit and backbone, **G1** a real vertical slice with a secret nonce and a corrupt-message control, **G2** strong ordinary methods, **G3** invention and actual evolution, **G4** robustness and verdict.

## What the design refuses

- a universal language, a new formal semantics for natural language, or a required knowledge representation
- equivalence inferred from a lack of statistical significance
- any repair loop without a bound, and any fabricated success
- identity, evidence or authorization established by a field inside a message
- LoRA before a language is stable and the gain is independently established
- optimising invented candidates less carefully than the English and JSON baselines they must beat

It also states, plainly, that **SGF and Synapse stay independent**: neither is a prerequisite nor an evaluation authority here.

## Status

A **proposed research design**. No implementation is in this repository yet. Section 14 defines what engineering success and research success would each mean, and section 16 records the decision rules that let the programme conclude "no change is warranted".

## Licence

The design document is published under CC BY 4.0; any code that follows is MIT. See [LICENSE](LICENSE).

---

*James Lee Stäkelum*
