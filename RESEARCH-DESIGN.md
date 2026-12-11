# Discovering Better Languages and Interfaces for Autonomous Agents

**Research White Paper v6.0 | 10 December 2026 | Proposed normative research design**

## Executive thesis

Build a small, reproducible laboratory that discovers what information agents need to exchange, compares conventional and invented methods for exchanging it, and investigates whether agents can discover reusable abstractions that improve future work. The laboratory is the deliverable; a superior invented language is a possible experimental result, not an acceptance condition. Optimize task success, semantic fidelity, robustness, learnability, and full cost rather than apparent message brevity.

**Two independent tracks prevent a false choice:** Track A finds the cheapest reliable operational interface for measured workloads; Track B conducts bounded language and concept-invention research even when immediate commercial cost savings are modest. Evidence can stop either track independently. The project does not depend on SGF/Synapse, an ontology, a new agent runtime, or LoRA.

## 1. Problem and boundaries

An agent boundary may transfer instructions, observations, state, evidence, commitments, or knowledge. The receiver may need a complete account, a small sufficient summary, a precise delta, a verified artifact handle, or only an answer to a question. It may need nothing. Invented syntax is one candidate solution among others.

Distinguish rigorously:

1. The sender's available information.
2. The sender's intended meaning and selected content.
3. The encoded and delivered message.
4. The receiver's reconstructed understanding.
5. The receiver's belief or decision.
6. Any action authorized by an independent operational controller.

No representation can create evidence or authorization by merely asserting it. The lab's generated messages stay in the research plane. The operational plane authenticates identities, enforces tool permissions, validates evidence, and controls external effects.

The laboratory is not required to create a universal language, establish a new formal semantics for all natural language, or integrate any particular knowledge representation. It should allow multiple representations and honestly report negative or inconclusive findings.

## 2. Research questions

**A0, opportunity:** What part of cost, critical-path latency, and error in actual workflows arises from communication? Estimate a theoretical ceiling and its uncertainty, not an assumed saving.

**A1, sufficiency:** Which facts must cross this boundary for a receiver to decide correctly? Does that change when the downstream question is hidden until after encoding?

**A2, interface:** Do concise English, typed JSON, constrained output, delta state, shared handles, query-first protocols, or asymmetric codecs outperform a conventional handoff?

**B1, invention:** Can invented languages exceed **equally optimized** English and JSON under matched tasks and acquisition budgets?

**B2, generality:** Do advantages survive unfamiliar receivers, different models, longer sessions, multi-hop chains, domain changes, and real interruptions?

**B3, concepts:** Can agents invent useful, transferable abstractions beyond a newly named macro carrying the same definition?

**B4, acquisition:** How costly is it to teach an agent the new language? Is full prompting, dependency-closed retrieval, or eventually LoRA justified?

Every claim of improvement names a workload, model, task distribution, observed effect, uncertainty interval, and comparator. A null or negative finding is valid.

## 3. The intervention ladder, without premature closure

Compare the following applicable alternatives:

| Level | Method | Question |
|---|---|---|
| R0 | No message; trace/headroom audit | Is communication necessary and material? |
| R1 | Competent / optimized English | Can better wording already solve it? |
| R2 | Typed JSON, constrained output, explicit honesty fields | Is structure sufficient? |
| R3 | Asymmetric codec: compact sender form, deterministic expansion | Can only the sender learn a compact format? |
| R4 | Delta, immutable handle, shared blackboard, query-first | Should less state be transferred, or transferred differently? |
| R5 | Context-reset/self-handoff format | What survives a session reset? |
| R6 | Independently invented and evolved languages | Does representational invention add value? |
| R7 | Concept invention, LoRA, latent representations | Separate subsequent research tracks |

These are comparison levels, **not a mandatory sequential dependency for the research track**. Track A may stop cost-focused testing at an earlier level when a predeclared practical threshold and sufficiently informative evidence justify it. Track B receives a separately capped budget to investigate invention even if conventional methods are economically adequate. Inconclusive evidence does not establish equivalence. Never escalate complexity just to satisfy the ladder; never suppress a scientific experiment merely because a commercial ROI estimate is low.

**Asymmetric codec accounting:** deterministic expansion requires no LLM decoding call but consumes computation and may increase receiver input tokens; count both. A deterministic English audit view is a diagnostic artifact, not proof of what the receiving model understood.

## 4. Minimal implementation

One process, existing LLM adapters, SQLite, immutable artifact files, ordinary command-line operations, and deterministic Python oracles are sufficient initially. Use five logical modules, not five deployed services:

- **Task builder:** seeded neutral world states, authorized sender observations, sealed answers, receiver decisions, and task-family splits.
- **Executor:** real sender/receiver model calls, candidate format loading, request/reply transport, timing, usage, retries, and clarification.
- **Registry:** immutable candidate packages (grammar or interpreter, semantics, examples, compatibility, version/digest).
- **Evaluator:** reconstruction probes, decision scoring, independent conformance checks, error attribution, and protected holdout comparisons.
- **Evolver/reporter:** candidate proposals, bounded mutation, baseline optimization, lineage, selection, documentation, and evidence-scoped verdicts.

Do not rebuild existing harness orchestration or permission systems. Secrets and protected answers must not appear in language-package artifacts or candidate prompts. SQLite persists trials, manifests, results, checkpoints, and version identities. Add tables as actual queries require; do not start with a comprehensive schema.

## 5. Candidate languages and documentation

A candidate may be predicate-based, graph-based, stack-oriented, positional, an evolved natural-language dialect, or a protocol unlike any hand-crafted baseline. At least one inventor must receive only functional requirements—not the MCL grammar or other candidate designs. All candidates use an allowed bounded interface in the experimental harness, without being forced to share MCL's internal tree.

Each evaluated candidate supplies a minimal **executable language package**:

- `manifest.json`: identity, parent, digest, version, compatibility, dependencies, authoring provenance, parser coverage.
- `spec.md` plus grammar/schema or a precise operational decoder: syntax, vocabulary, semantics, errors and repair.
- `conformance.jsonl`: valid and invalid inputs with expected interpretations or errors.
- `examples.md`: complete messages and annotated expected behavior.
- `acquisition.md`: teachable prompt modules, expected overhead, dependency closure.
- `results.json` and `limitations.md`: traceable measurements and untested cases.
- Executable parser, interpreter, or conformance command for the tested subset.

Generate human-readable manuals from accepted specifications and runnable cases. A grammar document without a working decoder/conformance route is not a promotable language package. Record exact bytes/hashes for experimental messages, including frame boundaries and versions. Never require a universal English translation for arbitrary open-ended content; provide a deterministic diagnostic rendering where supported, with an explicit coverage declaration.

## 6. Experimental fairness and isolation

Generate task states independently of all candidate languages. The sender receives private facts; the receiver must not obtain these from its system prompt, shared memory, files, tools, or previous trials. Use nonce values and a no-message control to detect accidental leakage or guessing. For some tasks reveal the decision question before encoding; for others conceal it until afterward. Compare all applicable methods using matched tasks, accessible information, model settings, resource ceilings, and clarification rules.

Maintain frozen competent English/JSON controls and evolved English/JSON arms. **Evolved controls receive equal proposal count, development feedback, and model budget** as invented candidates. Evolve candidates on development data; reserve new task-template and concept families for protected audit. Inventors cannot access holdout answers, evaluator internals, or private filenames that leak the answer. Pre-register final comparisons, freeze scorer and dataset hashes, and retire contaminated holdouts. A material scorer change demands a new evaluator version and fair reruns.

Start with a pilot, record denominators, paired effect estimates, and uncertainty intervals. Lack of statistical significance does not demonstrate equivalence. With too little data, report `inconclusive`. Account for selection bias across many evolved candidates; use a truly fresh final evaluation instead of repeatedly selecting winners on the same holdout.

## 7. Measurements and diagnostic classification

**Primary for each campaign:** receiver task success subject to predeclared fidelity/safety constraints; cost per successfully completed task among eligible arms. Report latency separately; do not hide tradeoffs in an uncalibrated aggregate score.

Measure sender and receiver input/output tokens, available reasoning usage without double-counting provider usage, prompt-cache behavior, teaching/registry installation, grammar import, code expansion/validation, data-store I/O, retries, repairs, failed runs, and critical-path elapsed time. When hidden reasoning-token figures are unavailable, mark them unknown rather than estimate as observed. Distinguish production-like communication cost from research overhead; present amortization at 1/10/100/1000 messages as modeled scenarios unless actually run. For local models, report compute utilization, throughput and time, not fictional API prices.

A result can have multiple causal failure labels:

1. **Unavailable information** (source did not possess it or no permitted channel existed).
2. **Selection** (sender possessed it but omitted what was needed).
3. **Representation** (format cannot express distinction).
4. **Encoding** (sender wrote an incorrect expression).
5. **Transport** (drop, reorder, duplication, truncation, incompatible version or inaccessible reference).
6. **Decoding** (receiver reconstructs wrong content).
7. **Utilization** (receiver understands but acts incorrectly).
8. **Evaluation uncertainty** (oracle is wrong, ambiguous, compromised or incomplete).

Assess semantic reconstruction independently from decisions; guesses do not count as demonstrated communication fidelity. Where meanings are open-ended, use targeted behavioral probes and explicitly record evaluation uncertainty.

## 8. Use cases and task families

**First practical campaign:** (U1) architect/orchestrator to worker delegation; (U2) worker status/evidence reports; (U3) self-communication over context resets and session handoffs. Include at least one non-software task family so a domain-specific dialect cannot masquerade as universal.

**Follow-ons:** multi-hop research, heterogeneous model swarms, tool-result digestion, low-bandwidth workers, durable-state synchronization, audit-critical reports, cross-agent memory transfer, and concept tutoring. Some use cases favor human-readable conventions, others favor compact machine representations.

Benchmark families:

- **Private facts and unknown future questions.** Receiver must recover task-relevant information from a constrained message; late questions expose omitted facts.
- **Delegation with dependencies and approvals.** Deterministic graph oracle scores next actions, required clarifications and prohibitions.
- **Multi-turn state synchronization.** Track revision IDs, causality, idempotence and correct handling of reorder, duplication, delays, base-version mismatch and restart.
- **Nested meaning and uncertainty.** Distinguish quoted reports, hypotheses, unknown, false, temporal validity, negation scope, and causal claims from sequence.
- **Context reset.** Compare plain summaries, typed notes, compact dialects, and no-note control on future resumption success.
- **Concept transfer (separate track).** Find reusable patterns and test in renamed, recombined and adversarially similar domains against equal-information English, JSON and macros.

## 9. Mandatory edge-case probes

Test as inexpensive deterministic fixtures whenever possible, selecting representative live model trials:

- `unknown` vs `false` vs `unverified`, nested reported speech, conflicting evidence, and a receiver that should abstain or request clarification.
- A claimed verification without checked evidence; forgery of verifier identity, untrusted message claiming approval, and unauthorized tool/action requests.
- Exact numbers, currencies, units, time zones, hashes, file paths, quotations, Unicode, escaped delimiters, and binary/non-text content passed by handle.
- Mixed namespaces; same label for distinct entities; stale alias and concept versions; circular or conflicting imports.
- Dropped, duplicated, reordered, replayed, delayed, partially written, or truncated frames; crash during commit; retransmission after timeout; missing base revision.
- Shared artifact moved, mutated, deleted, stale, inaccessible, or permission-revoked; content-hash mismatch.
- Prompt injection in messages, documentation, registry descriptions, and tool results; data never inherits instruction authority.
- A receiver model change, tokenizer mismatch, missing definition, context truncation, and fallback English mixed with invented syntax.
- A correct parse but wrong decision; apparently successful guessing; loss across 4-hop chains; semantic drift across long sessions.
- Hidden evaluation access, oracle corruption, scorer errors, winner's curse, and apparent gains caused by omission of teaching/repair costs.
- A task where pointer, delta, or no-message method wins; a task where it fails because the receiver lacks access or needs unknown future information.

For each case specify the expected response: accept, reject with typed error, ask, abstain, retry within bounds, or escalate. No unbounded repair loop; no fabricated success. A passed suite certifies only the tested scope.

## 10. Evolution and candidate selection

Run a modest population, retaining structurally diverse approaches. For each generation: inspect development failures -> propose one bounded mutation with predicted improvement and risks -> validate package and conformance -> run paired development trials -> apply fidelity and safety gates -> preserve non-dominated candidates -> archive losses and counterexamples. Keep some budget for independent fresh invention. Optimize evolved English and typed JSON with equivalent feedback and work.

Candidate outcomes: `invalid`, `inferior_in_scope`, `inconclusive`, `promising_in_scope`, `validated_in_scope`. Every status carries workload, sender/receiver model identities, task split, effect, interval, sample count, limitations and version digest. No blanket universal label.

Promote only if the candidate passes independent parsing/interpretation checks, hard trust-boundary tests, a predeclared correctness non-inferiority margin and measured gains on a named primary objective, using untouched evaluation. A language may be maintained as experimental without promotion. A simple deterministic selector can choose among validated methods by applicability; a learned router is deferred until it beats that selector after its own overhead.

## 11. Concept discovery is separately evaluated

A new token for a recurring pattern is a macro, not proof of a new concept. Concept proposals record typed definition, scope, prerequisites, positive/negative/boundary cases, counterexamples, origin episodes, and a transfer prediction fixed before testing. Compare invented notation with no concept, full English definition, typed JSON, and deterministic macro containing equivalent information. Assess previously unseen structures, false analogies and unfamiliar receivers. Classify outcomes `name_only`, `compression`, `useful_organization`, `improved_transfer_in_scope`, `new_inference_supported_in_scope`, or `inconclusive`. Even an improved inference result does not establish that a model learned an entirely novel cognitive primitive.

The concept track may proceed under its own limited budget even when the operational headroom audit suggests little cost opportunity. Its results cannot be relabeled communication cost savings.

## 12. Language acquisition and LoRA

Begin with full prompting and dependency-closed registry loading. Measure model-specific tokenization and acquisition curves, including unfamiliar receivers and examples never shown during invention. Cache stable prompts where supported but count full context use. A candidate that saves message tokens while requiring a huge recurring definition may be inferior.

Do **not** fine-tune in the initial campaign. Propose LoRA only when a language version is stable, the performance difference is independently established, and verified training data exist. Compare base+full prompt, base+registry, LoRA+version reminder, and LoRA+registry on held-out concepts invented after training and on general-task regression checks. Also consider a general formal-language-acquisition adapter, evaluated on unseen grammars. Tokenizer extension and latent communication remain separate experiments.

## 13. Security, privacy and operational separation

Sender authentication and access privileges come from the runtime; never trust fields in the candidate message as identity or evidence of approval. Evidence references require existence, digest/scope validity and independently established verification status. References must not bypass authorization. Exact messages and their available interpretations are durably recorded for audit; protect sensitive content with scoped access and redaction policies rather than dumping secrets into training corpora.

A readable audit view may still conceal covert channels; inspect raw bytes and metadata and include limited collusion/hidden-channel probes before operational promotion. If opaque communication cannot be independently decoded or checked in the tested scope, keep it in sandboxed research. Handle unsafe ambiguity by rejecting, requesting clarification or abstaining.

## 14. Build stages and acceptance

**G0 — Audit and backbone.** Inspect harness code, current traces, adapters and tests. Implement a seeded task fixture, immutable run manifest, SQLite logging, tokenizer/usage recording, and crash/replay tests. Produce a scoped headroom and limitations report. If only synthetic traces exist, label them synthetic.

**G1 — Real vertical slice.** A real model sender sees secret nonce facts; a separate model invocation receives only a message and public task. A deterministic oracle scores a decision and a reconstruction probe. Run competent English and no-message controls; corrupt one message and show the evaluator catches it. Persist full evidence. This gate precedes extensive architecture.

**G2 — Strong ordinary methods.** Run optimized English, typed JSON, and applicable deltas/handles/query-first/asymmetric codec and context-reset formats. Report full cost, errors and whether Track A has sufficient headroom. Preserve frozen and evolvable controls.

**G3 — Invention and actual evolution.** Under the capped Track B research authorization, generate three structurally different candidate languages, one blind to MCL; give unfamiliar receivers the required definitions; run paired experiments, change one candidate in response to a measured development failure, and rerun. Complete executable packages and compare against equally evolved ordinary methods.

**G4 — Robustness and verdict.** Run negative fixtures, verify sealed holdout isolation, replay a crash, build evidence reports and candidate manuals, and conduct a clean-environment smoke test. Report engineering status separately from scientific findings. Optional later G5: concept transfer and G6: LoRA acquisition.

**Time policy:** default 2-hour wall-clock exploratory campaign, configurable. Time is a stop budget, not an assurance of statistical power. Allocate protected time for baselines and audit; stop cleanly with valid partial results if budget expires. If an operational fault or invalid oracle blocks a gate, fail that gate rather than manufacturing a result. Always preserve completed artifacts.

## 15. Required reproducibility package

One-command instructions, model endpoint and version information, seeds, task-family/split IDs, oracle and scorer hashes, language-package hashes, prompt hashes, exact or appropriately protected message records, tokenizer accounting, model outputs, timings, retries, results, and known limitations. A results table reports denominators and uncertainty, not only percentages. Stable filenames, SQLite records and JSONL exports are adequate initially; avoid a service mesh, ontology registry, large custom database, or UI.

**Engineering success:** an end-to-end system can invent a documented candidate, teach it to a separately invoked receiver, test its meaning transfer, compare with a strong control, perform a versioned mutation, catch known failures, and replay the evidence.

**Research success:** only a scoped, replicated and independently audited performance gain against the best relevant comparators. A credible negative result is also useful research.

## 16. Limits and decision rules

Do not expect invented languages to help one-off messages, low-message-cost workloads, or tasks dominated by tool execution. Specialized syntax may be tokenizer-inefficient, model-specific, fragile after upgrades, or expensive to debug. Shared handles introduce access and consistency risks; compressed context notes may lose future-needed facts; agent populations can converge on private conventions with poor transfer. Some rich semantic distinctions cannot be deterministically validated from arbitrary natural-language expressions.

A practical Track A campaign can recommend no change, a typed schema, a deterministic expander, state handles, or an adapted memory format. Track B can conclude that invention failed, was promising only for one setting, or requires stronger evidence. These decisions may legitimately differ. Continue only when a distinct objective and bounded experiment justify it.

## 17. Final research statement

The most valuable output is not a language with unusual symbols. It is a system that can determine **whether agents should communicate at all, which information matters, how best to convey it, what the receiver actually understood, and whether a new representation demonstrably improves the outcome**. A successful system can invent useful languages, reject inferior ones, and document what the evidence does not support.

**SGF/Synapse stays independent.** Its implementation is neither a prerequisite nor an evaluation authority for this project.
