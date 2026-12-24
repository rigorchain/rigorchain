# RIGOR Foundational Principles

**Status:** Foundational public commitment.  
**Date:** 2026-12-16  
**Applies to:** This document only.

```text
foundational_principles_only = true
consensus_authority = false
governance_layer = false
protocol_upgrade_mechanism = false
equivalence_claimed = false
production_migration_authorized = false
cryptographic_scheme_selected = false
global_refinement_claimed = false
hash_native_authorization_established = false
documentation_consensus_authority = false
```

These principles define RIGOR's foundational direction. They do not claim that the stated technical objectives have already been achieved, formally verified, or authorized for production deployment.

This document is a philosophical and architectural commitment. It is not a consensus specification, a production proposal, a cryptographic selection, or a claim that formal verification of the production system is complete.

The protocol's fundamental principles must remain stable and verifiable. Cryptographic mechanisms remain subject to evidence-based research and to carefully defined protocol boundaries. That distinction is a design constraint. It is not a claim that RIGOR has already implemented cryptographic agility, and it is not authorization to change production cryptography.

---

## How to read these principles

The words below are not interchangeable.

| Statement | What it is | What it is not |
|---|---|---|
| Long-term objective | A standard RIGOR intends to work toward. | A completed implementation. |
| Research direction | A question under study. | An architectural selection. |
| Architectural selection | A chosen design, if one is later made in public. | Production authorization. |
| Compilation success | Evidence that a program built. | A formal proof. |
| Cryptographic research | Study of assumptions and constructions. | A consensus change. |
| Protocol constitutional invariant | A long-term protocol constraint that a later mechanism must still satisfy. | A legal constitution, a court, a legislature, or a governance body. |

A principle in this file does not amend the frozen protocol. It does not authorize a release to behave differently from the rules a full node already enforces.

---

## Five Foundational Commitments

These five commitments are the short form of RIGOR's foundational direction. Later sections state the same constraints in more detail. They do not replace these commitments, and they do not weaken them.

### 1. Trust should come from verification, not identity.

Protocol validity cannot depend on the identity or reputation of a founder, a developer, an administrator, an institution, or any other person. A participant checks the public rules and the public data. A name, a role, or a reputation is not a validation rule.

### 2. Cryptographic research does not authorize production migration.

Research, papers, experiments, candidate constructions, and future standards do not automatically change the existing production protocol. Studying a mechanism is not permission to deploy it. The production cryptographic rules remain those a full node already enforces.

### 3. The protocol must not invent ownership when ownership cannot be verified.

If ownership cannot be verified under the protocol rules, the protocol must not create ownership by administrative judgment, identity authentication, social relationship, or subjective inference. An unverifiable claim of control is not a consensus fact.

### 4. New rules are new protocol.

A substantive change to consensus rules cannot be packaged as an ordinary software update, an implicit upgrade, or an administrative operation. If the set of valid transactions or valid blocks changes, the result is a different protocol.

### 5. Do not claim more than the proof establishes.

A conclusion that a proof did not establish must not be described as established. Formal verification, code tests, compilation results, and cryptographic security analysis remain distinct. A local proof is not global refinement. A successful build is not equivalence between a binary and a mathematical specification.

---

## Rules over Individuals. Verification over Trust.

RIGOR is designed so that a participant can check the rules without treating any person as the authority for those rules.

- A user does not need to trust the founder's identity. The founder's name is not a validation rule.
- A user does not need to trust the development team as a substitute for verification. The team can publish software. Participants accept a chain by checking it.
- A cryptographic claim stands only with its security assumptions written down. An unnamed assumption is not a proof.
- Consensus behavior is independently verifiable from the public rules and the public data. Agreement among operators is not a substitute for that check.
- No individual has privileged authority to override the protocol's rules. Founders, developers, administrators, and holders are all inside the same rule set.

This is an institutional and technical design commitment. It is not a performance claim, and it is not a statement that the objectives in Principles I and II have been finished.

---

## Protocol Constitutional Invariants

RIGOR must distinguish fundamental protocol principles from concrete cryptographic implementation mechanisms.

Fundamental protocol principles are long-term constraints. Cryptographic algorithms, signature formats, and authorization implementations are technical mechanisms. Those mechanisms may be reassessed as cryptographic research and the security environment change.

A change of technical mechanism is not a reason to change a fundamental protocol principle.

> **Cryptographic mechanisms may evolve. Fundamental protocol principles must remain verifiable.**

In this document, "constitutional invariant" is a technical architecture term. It names a protocol constraint that later mechanisms must still satisfy. It does not create a legal constitution, a judicial process, a legislative process, or a governance system.

### Stable fundamental protocol principles

The following constraints are intended to remain in force across later technical work:

- Deterministic protocol rules.
- Independently verifiable transaction authorization.
- Public and explicit asset state-transition rules.
- Consensus validity that does not depend on identity, reputation, or institutional trust.
- No administrator, committee, or governance body that subjectively decides asset ownership.
- No hidden consensus override and no emergency administrative authority.
- No creation of ownership by subjective judgment when ownership cannot be verified.
- No overstatement of what a formal proof, a cryptographic security argument, or an implementation-equivalence claim actually supports.

These principles must not be quietly weakened because a cryptographic algorithm changes.

### Mechanisms that may be reassessed

The following belong to concrete technical implementation and remain objects of study:

- Digital signature algorithms.
- Public-key and address formats.
- Encoding and verification of authorization credentials.
- Cryptographic commitment structures.
- Key-migration and authorization-continuity mechanisms.
- Post-quantum cryptographic constructions.
- Later cryptographic authorization constructions that do not yet exist.

None of these items is a selected future RIGOR route. Naming a class of mechanism does not choose an algorithm, a format, or a production design. Current production cryptography remains unchanged. The [Cryptographic Continuity Policy](../security/RIGOR_CRYPTOGRAPHIC_CONTINUITY_POLICY.md) already states that a candidate is not an approved replacement, and that no future algorithm is predetermined.

### Technical evolution is not automatic upgrade

Cryptographic mechanisms may be studied, evaluated, and considered in future protocol design. That fact does not mean:

- that the current protocol can automatically replace a cryptographic algorithm;
- that a node may choose a different authorization rule for itself;
- that an administrator may temporarily substitute a validation rule;
- that a governance vote or a miner vote can authorize a protocol change;
- that existing holders must accept a new rule that has not been defined;
- that a research result automatically receives production implementation authority.

Any future change to protocol rules must be defined as an explicit new protocol rule. It cannot be introduced by a hidden switch, implicit compatibility, or an undefined administrative operation.

**New rules are new protocol.**

This document does not establish a protocol upgrade mechanism. It does not authorize a production migration. It does not claim that RIGOR has already built cryptographic agility.

---

## Principle I — End-to-End Formalized Global Refinement

RIGOR's long-term objective is a machine-checkable refinement chain connecting:

1. Mathematical protocol specifications.
2. Abstract consensus state transitions.
3. Concrete consensus implementation.
4. Actual executable consensus behavior.

The standard this objective aims at is explicit. The consensus behavior of an implementation is connected to its mathematical specification by refinement arguments that another party can review. A successful build, a passing test, or a proof about one selected function does not, by itself, meet that standard. Local arguments meet it only when their composition, and every interface they rely on, is part of the claim.

**This objective is not achieved.** Global refinement is not established. End-to-end correspondence between a mathematical specification and production execution is not established. Published formal records remain the place where current claim boundaries are stated. This principle does not raise those boundaries.

The [Long-Term Research Vision](../research/RIGOR_LONG_TERM_RESEARCH_VISION.md) records the same objective as research. This principle names the commitment. It does not replace that vision and does not report a new proof.

---

## Principle II — Hash-Native UTXO Architecture

RIGOR's long-term cryptographic research direction is to minimize dependence on algebraic public-key assumptions for two distinct jobs:

- **Authorization security.** The check that a spend is authorized.
- **UTXO state commitment security.** The commitment that binds an output to the condition under which it may be spent.

Those jobs are not the same claim. A commitment can be hash-based while the authorization check still depends on another assumption, and the reverse is also possible. Reducing algebraic assumptions in one job does not silently reduce them in the other, and it does not reduce them in layers outside ownership and authorization.

The research direction prioritizes hash-based constructions that have been carefully analyzed. Hash-based cryptography is still cryptography under assumptions. Where a construction uses them, those assumptions include collision resistance, preimage resistance, and second-preimage resistance. A particular construction may rely on a narrower or a wider set. Naming the family does not discharge the assumption.

Hash-based designs are not automatically secure against quantum adversaries. Some hash assumptions have known generic quantum costs. Those costs are a reason to state parameters and assumptions explicitly. They are not a theorem that every hash-based system is quantum-secure, and this document does not make that claim.

**This direction is not a completed architecture.** Hash-native authorization is not established. No production signature replacement is selected. Existing production cryptographic rules are unchanged. Studying a hash-based construction does not authorize its deployment. The [Cryptographic Continuity Policy](../security/RIGOR_CRYPTOGRAPHIC_CONTINUITY_POLICY.md) already states that a candidate algorithm is not an approved replacement. This principle does not narrow that policy to one construction.

---

## Principle III — Permanent Protocol Stability

RIGOR's consensus rules are not subject to arbitrary or unilateral intervention by individuals, founders, administrators, or emergency authorities.

The principle rejects:

- a privileged consensus override;
- a unilateral change of the rules;
- a special power to recover or freeze assets;
- an arbitrary exception for a particular holder;
- a change imposed without an explicit, publicly defined, and verifiable authorization basis.

Permanent protocol stability is stability of the consensus rules. It is not a promise that the software will never be released again. Implementations may still be fixed, built, and distributed when the set of valid transactions and valid blocks stays the same. That work is maintenance. [RIGOR Principles](./RIGOR_PRINCIPLES.md) separate maintenance of an implementation from a change of monetary properties, asset rules, validation rules, or transaction validity. The [Security Patch Boundary](../security/RIGOR_SECURITY_PATCH_BOUNDARY.md) classifies external fixes by the same line. A signature-rule change is not a security patch.

A change that alters which transactions are valid is a protocol-level change. Under the published principles, that change specifies a different protocol. It is not an in-place revision of RIGOR Mainnet by the people who can edit a repository.

Any such change, if it were ever proposed, would have to rest on explicit, transparent, and independently verifiable rules. **This document does not provide those rules.** It does not authorize a protocol change. It does not create a governance body, a vote, a version-bit monetary path, or an emergency override. The absence of that mechanism is itself part of the frozen protocol described by the [Consensus Invariants](../protocol/RIGOR_CONSENSUS_INVARIANTS.md). Adding one would be a different protocol, not a feature of this document.

---

## Verifiable Ownership Boundaries

RIGOR distinguishes four different facts:

- legal ownership in the real world;
- user identity;
- actual control of a private key or other authorization credential;
- transaction authorization that a blockchain protocol can verify.

A blockchain protocol can check only whether publicly specified, deterministic authorization conditions are satisfied. A cryptographically valid transaction does not, by itself, prove real-world legal ownership or the real identity of a person.

If a legacy cryptographic authorization mechanism fails, and the protocol cannot distinguish a genuine holder from a party that can forge a valid authorization, the protocol cannot promise to restore every asset by subjective judgment.

> **The protocol must verify authorization, not presume identity or invent ownership.**

RIGOR does not claim that every asset can be recovered without loss under an arbitrary cryptographic failure. This boundary does not introduce administrator freezes, asset reassignment, recovery of inactive assets, or any other discretionary mechanism.

---

## Evidence-Bounded Technical Claims

Every technical conclusion must match the evidence that actually supports it.

1. Successful compilation is not a formal proof of the code.
2. Passing unit tests is not a proof that the complete protocol implementation is correct.
3. A local module proof is not completed global refinement.
4. A proof about an abstract model is not a proof of the binary that actually runs.
5. Standardization of a cryptographic algorithm is not a finding that the algorithm already fits RIGOR's protocol and system constraints.
6. A research candidate is not a selected construction.
7. Selection of a construction, if one is later made in public, is not automatic authorization for production migration.

Formal verification of the current system has not reached end-to-end global refinement closure. This document does not change that status, and it does not imply that the status has changed. The public claim boundary remains the one recorded in [Formal verification status](../formal/VerificationStatus.md).

---

## Relationship to published documents

This file is the short foundational layer. It does not override the documents below.

| Document | What remains authoritative |
|---|---|
| [RIGOR Principles](./RIGOR_PRINCIPLES.md) | Protocol permanence and the separation of maintenance from a new protocol. |
| [Protocol Boundary](./RIGOR_PROTOCOL_BOUNDARY.md) | The boundary between protocol rules and implementation maintenance. |
| [Security Patch Boundary](../security/RIGOR_SECURITY_PATCH_BOUNDARY.md) | Which external fixes can be considered without changing validity. |
| [Cryptographic Continuity Policy](../security/RIGOR_CRYPTOGRAPHIC_CONTINUITY_POLICY.md) | Long-term cryptographic research discipline, including the rule that research is not deployment. |
| [Long-Term Research Vision](../research/RIGOR_LONG_TERM_RESEARCH_VISION.md) | The research statement of refinement, verifiable execution, hash-based authorization, and cryptographic evolution under stable protocol principles. |
| [Consensus Invariants](../protocol/RIGOR_CONSENSUS_INVARIANTS.md) | Frozen protocol properties. |
| [Mainnet Protocol Freeze Declaration](../protocol/MAINNET_PROTOCOL_FREEZE_DECLARATION.md) | Frozen mainnet parameters. |
| [Formal verification status](../formal/VerificationStatus.md) | The public boundary of current formal claims. |

---

## Status of this document

```text
foundational_principles_only = true
consensus_authority = false
governance_layer = false
protocol_upgrade_mechanism = false
equivalence_claimed = false
production_migration_authorized = false
cryptographic_scheme_selected = false
global_refinement_claimed = false
hash_native_authorization_established = false
documentation_consensus_authority = false
```

These principles define RIGOR's foundational direction. They do not claim that the stated technical objectives have already been achieved, formally verified, or authorized for production deployment.
