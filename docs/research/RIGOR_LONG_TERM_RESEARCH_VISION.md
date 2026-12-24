# RIGOR Long-Term Research Vision

**Status:** Long-term research vision.  
**Date:** 2026-12-16  
**Applies to:** This document only.

```text
research_vision_only = true
consensus_authority = false
governance_layer = false
protocol_upgrade_mechanism = false
equivalence_claimed = false
production_migration_authorized = false
cryptographic_scheme_selected = false
documentation_consensus_authority = false
```

This document records a long-term research direction. It does not constitute a consensus specification, cryptographic selection, implementation commitment, production migration authorization, or protocol upgrade mechanism.

RIGOR maintains a frozen monetary protocol. The objectives below describe questions the project intends to study. They are not descriptions of completed protocol properties, and they do not change the rules a full node enforces.

The protocol's fundamental principles must remain stable and verifiable. Cryptographic mechanisms remain subject to evidence-based research and to carefully defined protocol boundaries. This vision studies that distinction. It does not claim that the distinction has already been realized as a completed architecture.

---

## 1. How to read a research statement

This document keeps five labels separate.

| Label | Meaning in this document |
|---|---|
| Research objective | A question RIGOR intends to study over a long horizon. |
| Research activity | Work that may examine that question while production consensus stays unchanged. |
| Verified result | A result whose evidence and trust boundary are stated in a published record. |
| Production implementation | The software that enforces the frozen protocol. |
| Protocol authorization | A decision that changes transaction validity or other consensus behavior. |

An objective is not a verified result. Research activity is not production implementation. A theorem about a mathematical model is not, by itself, correspondence with production execution. A candidate cryptographic construction is not a protocol rule.

Published claim boundaries remain in force. In particular, [Formal verification status](../formal/VerificationStatus.md) records what the public formal record does and does not claim. This vision does not amend that page.

---

## 2. Formal verification

**Research objective.** RIGOR aims to strengthen the mathematical specification and the formal verification of its UTXO consensus architecture.

The long-term objective is increasingly comprehensive refinement between abstract consensus specifications and executable behavior. Refinement, in this sense, is a stated correspondence between a specification and the behavior it is claimed to describe, with the boundary of that claim written down.

**What this section does not establish.** Global refinement of the production system is not established. End-to-end equivalence between a formal model and production execution is not established. A passing test, a successful build, or a theorem inside a model does not close that gap. This document does not report a new proof and does not raise the public verification claim.

Further work under this objective remains research until a published record states the evidence, the trust boundary, and the behavior that was actually shown.

---

## 3. Verifiable consensus execution

**Research objective.** RIGOR investigates architectural approaches that make consensus execution deterministic, independently verifiable, and compatible with rigorous formal specifications.

Deterministic, here, means that conforming executions of the same consensus inputs produce the same validity result. Independently verifiable means that a participant can recompute that result from the public rules and the public data, without relying on a discretionary operator. Compatible with a formal specification means that any future execution architecture under study should be able to state, and eventually support, a precise relationship to that specification.

**Research independence.** This investigation does not select a programming language, a compiler, a runtime, a formal-verification framework, or a production execution architecture. Those choices require security evidence, formal analysis, implementation validation, and independent review. None of that review is performed by this document.

This section does not describe an internal implementation plan. It does not authorize a rewrite of the production node. It does not claim that RIGOR has already implemented a language-independent complete consensus kernel.

---

## 4. Hash-native ownership and authorization

**Research objective.** RIGOR investigates the long-term possibility of hash-native asset ownership and transaction authorization.

The direction under study has the following shape.

- **Commitment-based ownership.** An output's spend condition is a cryptographic commitment. Ownership is that condition in the UTXO set.
- **Hash-based authorization.** The evidence that spends an output is checked by a hash-based predicate. The research studies hash-based authorization architectures designed to reduce dependence on algebraic public-key assumptions in the ownership and authorization layer.
- **Transaction-context binding.** Authorization evidence is bound to the transaction context it is meant to authorize. Knowledge of a secret, considered alone, is not treated as sufficient authority to spend under an arbitrary transaction.
- **Conservative parameters.** Parameter choices, when a construction is eventually specified, are expected to prefer analyzed and conservative sizes over short-term performance.
- **Key lifecycle.** Generation, storage, limits on use, backup, and destruction belong to the security question of any future construction. Spending an output does not, by itself, answer that question.
- **Formal compatibility.** A future construction should be specifiable in a form that can be refined against the UTXO state transition. Specifiability is a research requirement. It is not a completed proof.
- **Scope of the assumption change.** The reduction in algebraic public-key assumptions is an objective for the ownership and authorization layer under study. It is not a statement about every other use of cryptography in the system, and it is not a claim that the production system has already made that reduction.

**What this section does not establish.** No signature scheme is selected. No production authorization rule is replaced. A hash-based architecture has not been proved secure for deployment. Published standards and experimental ideas may be compared in research. Comparison is not adoption.

This direction sits inside the [Cryptographic Continuity Policy](../security/RIGOR_CRYPTOGRAPHIC_CONTINUITY_POLICY.md). That policy already states that researching a candidate algorithm does not authorize deployment, and that no future algorithm is predetermined. This vision does not narrow that policy to a single construction, and it does not add an approval step.

---

## 5. A Constitutional Foundation for Cryptographic Evolution

**Research objective.** RIGOR studies why long-term cryptographic work must keep stable protocol principles separate from cryptographic mechanisms that may later be reassessed.

Cryptographic assumptions can change over a long horizon. A monetary UTXO protocol still depends on deterministic rules, independently checkable authorization, and public state-transition conditions. If those two facts are collapsed into one claim, a later algorithm discussion can be mistaken for permission to rewrite the protocol, or a frozen algorithm can be mistaken for a fundamental principle.

The [Foundational Principles](../philosophy/RIGOR_FOUNDATIONAL_PRINCIPLES.md) state the corresponding public constraint: cryptographic mechanisms may evolve, and fundamental protocol principles must remain verifiable. This section records the research questions that follow from that constraint. In this document, "constitutional foundation" is a technical architecture term. It does not create a legal constitution, a legislature, a court, or a governance system.

This section is research. It is not a completed architecture, not a selected cryptographic scheme, and not production authorization.

### 5.1 Cryptographic substrate independence

Research under this heading asks how abstract authorization semantics can be separated from a concrete cryptographic algorithm.

The long-term aim is not to make the protocol depend on one permanently unchangeable signature algorithm. The aim is to study a clear authorization-semantics boundary, so that a concrete cryptographic mechanism can be examined without confusing that mechanism with a fundamental protocol principle.

This is an architecture research direction. It does not mean that existing code has already fully decoupled cryptographic mechanisms from the protocol. Current production authorization remains the frozen rule set a full node already enforces.

### 5.2 Cryptographic transition without discretion

Research under this heading asks whether a deterministic cryptographic transition mechanism is possible without relying on the subjective judgment of an administrator, a committee, or a governance body.

The research must face a basic limit. If a legacy authorization mechanism has already failed, and a genuine holder cannot be distinguished from a forger, the protocol may be unable to prove, from its own rules alone, who the genuine holder is.

That limit must not be covered by a hidden administrative power or by subjective discretion. This research does not promise that every legacy asset can be recovered under an arbitrary cryptographic crisis. It does not establish an automatic upgrade path, an asset-recovery mechanism, a freeze, or a reassignment rule.

The [Cryptographic Continuity Policy](../security/RIGOR_CRYPTOGRAPHIC_CONTINUITY_POLICY.md) already records the same honesty commitments: RIGOR does not promise universal recovery, does not treat inactivity as abandonment, and does not treat a potentially forged legacy signature as proof of legitimate ownership.

### 5.3 Proof-preserving protocol evolution

Research under this heading asks how already established protocol invariants and formal results can be preserved if a future cryptographic mechanism changes.

The questions include:

- correctness of UTXO state transitions;
- asset conservation and monetary rules;
- transaction validity;
- the authorization-verification boundary;
- deterministic execution;
- the refinement relation between an abstract protocol specification and a concrete implementation;
- conformance of multiple implementation languages to a common mathematical specification;
- the eventual verification path from a mathematical specification to the binary that actually runs.

A change of cryptographic mechanism should not automatically redefine the protocol's monetary rules or its state-transition model. That statement is a research constraint. It is not a claim that every future cryptographic change can retain existing proofs at no cost. A later mechanism may require new specifications, new proofs, and a restated trust boundary.

Current formal verification has not reached end-to-end global refinement closure. This section does not change that status.

### 5.4 Stable principles, evolving mechanisms

RIGOR should not treat one cryptographic algorithm as a permanently unchangeable fundamental protocol principle.

RIGOR also should not treat cryptographic agility as a convenience mechanism for replacing algorithms at will.

Any future technical change remains constrained by protocol rules, determinism, authorization boundaries, and formal evidence. Research of a mechanism is not selection. Selection, if it is ever made in public, is not production migration. Production migration is not authorized by this vision.

---

## 6. Protocol stability

Research does not modify the frozen protocol.

A research direction does not authorize a consensus change, a cryptographic migration, a signature replacement, or a hard fork.

The frozen properties remain those recorded in the [Consensus Invariants](../protocol/RIGOR_CONSENSUS_INVARIANTS.md) and the [Mainnet Protocol Freeze Declaration](../protocol/MAINNET_PROTOCOL_FREEZE_DECLARATION.md). Production software continues to realize those properties. Where an implementation diverges from the frozen protocol, the implementation contains the defect.

Any proposal that changes transaction validity or other consensus behavior is a protocol-level change. Under [RIGOR Principles](../philosophy/RIGOR_PRINCIPLES.md), a change to monetary properties, asset rules, validation rules, or transaction validity specifies a different protocol. Under the [Protocol Boundary](../philosophy/RIGOR_PROTOCOL_BOUNDARY.md), such a change is not implementation maintenance. Under the [Security Patch Boundary](../security/RIGOR_SECURITY_PATCH_BOUNDARY.md), a change to signature rules is not a security patch.

This document does not create a procedure by which a research result becomes eligible for that change. It introduces no governance body, no voting mechanism, no version-bit monetary path, and no emergency override. It does not resolve how a fixed-rule network might, at some later time, adopt an explicit and non-discretionary rule change. That question stays outside this vision, as it stays outside the continuity policy's authority.

Stages of study that do not change which transactions are valid remain research. Completing a study does not activate a rule.

---

## 7. Conditions for a future technical decision

RIGOR does not commit in advance to any of the following:

- a programming language;
- a compiler;
- a migration of formal-verification framework;
- a cryptographic signature construction;
- a production execution architecture.

A later decision that selected any of those would require sufficient security evidence, formal analysis, implementation validation, and independent review, each matched to the claim being made. This document does not supply that evidence and does not schedule that decision.

The same standard applies to a proposal that would change consensus. Evidence that a research construction is interesting is not protocol authorization. The [Cryptographic Continuity Policy](../security/RIGOR_CRYPTOGRAPHIC_CONTINUITY_POLICY.md) distinguishes research and verification from any later protocol-level decision. This vision uses that distinction and does not add a second one.

---

## 8. Relationship to published documents

This vision does not override the documents below.

| Document | What remains authoritative |
|---|---|
| [RIGOR Foundational Principles](../philosophy/RIGOR_FOUNDATIONAL_PRINCIPLES.md) | Stable protocol principles, the five foundational commitments, and the boundary between those principles and evolving cryptographic mechanisms. |
| [RIGOR Principles](../philosophy/RIGOR_PRINCIPLES.md) | Protocol permanence. A signature-rule change is a different protocol. |
| [Protocol Boundary](../philosophy/RIGOR_PROTOCOL_BOUNDARY.md) | The separation of protocol rules from implementation maintenance. |
| [Security Patch Boundary](../security/RIGOR_SECURITY_PATCH_BOUNDARY.md) | Which external fixes can be considered without changing the protocol. |
| [Cryptographic Continuity Policy](../security/RIGOR_CRYPTOGRAPHIC_CONTINUITY_POLICY.md) | Long-term cryptographic research discipline, including the rule that a candidate is not an approved replacement. |
| [Consensus Invariants](../protocol/RIGOR_CONSENSUS_INVARIANTS.md) | Frozen protocol properties. |
| [Mainnet Protocol Freeze Declaration](../protocol/MAINNET_PROTOCOL_FREEZE_DECLARATION.md) | Frozen mainnet parameters. |
| [Formal verification status](../formal/VerificationStatus.md) | The public boundary of current formal claims. |

---

## 9. Status of this document

The flags at the top apply to this file.

```text
research_vision_only = true
consensus_authority = false
governance_layer = false
protocol_upgrade_mechanism = false
equivalence_claimed = false
production_migration_authorized = false
cryptographic_scheme_selected = false
documentation_consensus_authority = false
```

This document records a long-term research direction. It does not constitute a consensus specification, cryptographic selection, implementation commitment, production migration authorization, or protocol upgrade mechanism.
