# RIGOR Cryptographic Continuity Policy

**Status:** Permanent Public Institutional Policy  
**Applies to:** RIGOR Protocol Research, Documentation, and Long-Term Engineering Discipline  
**Companion Research:** [`RIGOR_CRYPTOGRAPHIC_MIGRATION_RESEARCH.md`](./RIGOR_CRYPTOGRAPHIC_MIGRATION_RESEARCH.md)

```text
consensus_authority = false
governance_layer = false
protocol_upgrade_mechanism = false
new_consensus_rules = false
production_cryptography_changed = false
equivalence_claimed = false
cpp_formal_equivalence = false
documentation_consensus_authority = false
```

This policy establishes RIGOR's long-term institutional position on cryptographic evolution, protocol-transition research, asset-authorization continuity, and verifiable ownership.

It does **not** modify production consensus rules, digital signature verification, hash functions, script templates, issuance rules, Proof-of-Work identity, wallet behavior, or transaction validity. It does **not** create a governance body, a voting mechanism, an automatic algorithm-replacement path, or an emergency consensus override.

---

## 1. Institutional Position

> **RIGOR aims not only to secure digital ownership under today's cryptography, but to preserve verifiable ownership across generations of cryptographic technology.**

Guiding research principle:

> **Prepare early. Verify rigorously. Preserve ownership.**

These statements define long-term research objectives and engineering discipline. They are **not** claims of completed post-quantum functionality, operational migration infrastructure, or solved universal asset recovery.

Cryptographic security is not a one-time design event. Over multi-decade horizons, mathematical assumptions, cryptanalytic techniques, implementation models, and computational hardware evolve. At the same time, a monetary UTXO ledger derives its credibility from deterministic consensus, explicit public rules, independent full-node verification, and the absence of arbitrary authority over user assets.

RIGOR adopts this policy to treat cryptographic longevity as a permanent, disciplined engineering and research responsibility without weakening RIGOR's established institutional commitments.

---

## 2. Current Production Cryptographic Baseline and System Boundaries

Production RIGOR Mainnet operates under frozen consensus rules described in [`RIGOR_CONSENSUS_INVARIANTS.md`](../protocol/RIGOR_CONSENSUS_INVARIANTS.md) and [`MAINNET_PROTOCOL_FREEZE_DECLARATION.md`](../protocol/MAINNET_PROTOCOL_FREEZE_DECLARATION.md). Nothing in this policy alters that baseline or suggests that RIGOR's current cryptography has been compromised.

### 2.1 Production Cryptographic Components

| Layer | Production Mechanism | Consensus / Operational Notes |
|---|---|---|
| Transaction authorization | Ed25519 (RFC 8032), 32-byte public key, 64-byte detached signature, realized via `libsodium` ≥ 1.0.18 | Enforced via `VerifyRigorPredicate` (`core/src/script/predicate_verify.cpp`); secp256k1/ECDSA disabled |
| Sighash commitment | `SHA256d` with explicit `chain_id` (genesis hash) and domain tags `RGRORU01` (ORU) / `RGRRES01` (RES) | Commits to `nVersion`, prevouts, sequences, outputs, spent `scriptPubKey`, amount, `nLockTime`; no hashtype byte |
| ORU spendable template | Witness v0, 20-byte program `HASH160(pk32)` (`RIPEMD-160(SHA-256(pk32))`), Bech32 `rg1q…` | Public key is concealed behind `HASH160` until first spend (unless address is reused) |
| RES spendable template | Witness v1, 32-byte program = raw Ed25519 `pk32` (excluding retired `CVG2`/`RES2` prefixes), Bech32m `rg1p…` | Raw 32-byte public key is visible on-chain upon UTXO creation; on-curve check is non-consensus relay/wallet policy |
| Convergence destroy | 22-byte template `PUSHBYTES_20 \|\| HASH160(pk32) \|\| 0xbd` | Unspendable ORU destroy (`OP_CONVERGE`); never enters the UTXO set |
| Proof-of-Work | OpuHash = FIPS 202 `SHA3-256("RGRPOW01" \|\| header_80)` | 88-byte preimage; ASERT (`aserti3-2d`, 12-hour half-life, ±12.5% clamp) |
| Block & transaction IDs | `SHA256d` | Block header hash, Merkle root, `txid`, `wtxid` |
| Wallet key derivation | Hardened-only SLIP-0010 (`HMAC-SHA512`) over Ed25519 seeds; SQLite descriptor wallet (`wpkh()`, `res()`) | Unhardened BIP32 and public child derivation fail closed |
| Consensus limits | Closed script templates (no Script VM), `MAX_SCRIPT_ELEMENT_SIZE = 520` bytes, 1 MiB block serialized/weight ceiling | Unknown witness versions (v2–v16) fail closed as `ASSET_INVALID` / `bad-rigor-script-type` |

A key architectural finding documented in the companion research paper is the **asymmetry of on-chain public-key exposure** between RIGOR's two native assets: unspent, non-reused ORU Witness v0 outputs reveal only `HASH160(pk32)`, whereas Witness v1 RES outputs expose the raw 32-byte Ed25519 public key directly in `scriptPubKey` at output creation. Any long-term signature-evolution analysis for RIGOR must account for this distinction explicitly.

### 2.2 Separation of Six Architectural Boundaries

RIGOR separates six distinct layers so that cryptographic research does not blur responsibility across consensus, implementation, and custody:

1. **Mathematical cryptographic security** — hardness assumptions of primitives (elliptic-curve discrete logarithms, hash preimage/collision resistance, lattice or hash-based signature assumptions, proof-system soundness).
2. **Protocol-level authorization rules** — consensus predicates (`ClassifyRigorTxout`, `AssetTypeFromScriptPubKey`, `VerifyRigorPredicate`), sighash domain separation, and accepted output templates.
3. **UTXO ownership semantics** — what constitutes a valid spend, value conservation across ORU and RES, one-way `ORU → RES` Convergence, RFC-018 fee destruction, and double-spend prevention.
4. **Production implementation** — the C++ node (`core/src/`), cryptographic library boundary (`libsodium` ≥ 1.0.18), compiler toolchain, and serialized wire format.
5. **Wallet and user-facing key management** — seed generation, SLIP-0010 derivation, descriptor storage (`rigor-wallet.sqlite`), cold-storage PSBT signing, backup/restore, and address hygiene.
6. **Network-wide consensus behavior** — independent full-node validation, block propagation, mining coordination, and chain-reorganization behavior across uncoordinated participants.

---

## 3. Four Foundational Principles

RIGOR formally establishes the following four concepts as the permanent foundation of its long-term cryptographic research.

### 3.1 Cryptographic Longevity

RIGOR recognizes that **no cryptographic algorithm should be assumed secure forever**.

Long-term research under this principle examines the security assumptions and failure modes of:

- digital signature schemes;
- cryptographic hash functions (including 160-bit and 256-bit constructions);
- key derivation, seed management, and cold-storage workflows;
- cryptographic commitments and Merkle structures;
- zero-knowledge proof systems (where investigated for transition concepts);
- other cryptographic components relevant to consensus integrity or asset ownership.

Post-quantum cryptography is an important area of study, but Cryptographic Longevity is **not** limited to quantum computing. Classical cryptanalysis, implementation side channels, signature-malleability edge cases, hash-length erosion, and cryptographic library consensus-boundary defects are equally in scope.

RIGOR does **not** predict an exact date when any current cryptographic primitive will become insecure, and does **not** imply that Ed25519, SHA-256, RIPEMD-160, or SHA3-256 in production RIGOR are currently compromised.

### 3.2 Cryptographic Agility

RIGOR investigates the technical conditions under which cryptographic components could evolve across generations **without compromising**:

- deterministic consensus;
- verifiable asset ownership;
- unambiguous transaction validity;
- UTXO state integrity and dual-asset conservation (ORU and RES);
- network-wide validation consistency;
- long-term wallet and ecosystem compatibility.

**Cryptographic agility does not mean unrestricted protocol mutability.**

- Researching a candidate algorithm does **not** authorize its deployment.
- Implementing a prototype does **not** make it a production feature.
- Any future production-level cryptographic transition would require an explicit public specification, independent security analysis, a clear compatibility model, deterministic activation rules, and a legitimate, non-discretionary adoption process consistent with RIGOR's institutional commitments.

### 3.3 Cryptographic Transition Vault

RIGOR establishes **Cryptographic Transition Vault** as a long-term architectural research concept — **not** an operational protocol feature and **not** a commitment to deploy a shielded pool.

Its purpose is to study whether assets can transition between distinct generations of cryptographic authorization through explicit, independently verifiable state transitions. Research areas may include:

- legacy ownership authorization and destination credential binding;
- cryptographic commitments, Merkle structures, and nullifiers;
- double-spend prevention and strict per-asset (ORU/RES) value conservation;
- transparent migration versus privacy-preserving migration;
- zero-knowledge proof systems and their soundness boundaries;
- migration of the Vault's own cryptographic assumptions and internal state across later generations.

RIGOR requires critical evaluation of whether a Vault architecture is justified at all, or whether simpler UTXO-level authorization coexistence and voluntary spend transitions are strictly preferable due to lower consensus complexity and smaller trusted computing bases.

Two strict analytical constraints govern Vault research:

1. **No direct transplantation of external shielded architectures.** Designs such as Zcash's shielded pools rely on protocol-specific assumptions, scheduled hard-fork governance, and value-pool turnstiles that cannot be assumed directly compatible with RIGOR's transparent dual-asset UTXO model.
2. **No false authentication via zero-knowledge proofs.** Zero-knowledge proofs do **not** automatically solve ownership authentication after a legacy signature scheme becomes forgeable. Proving knowledge of a compromised legacy private key is not proof of legitimate historical ownership. Narrow exceptions (such as proving knowledge of an unrevealed hash preimage or deterministic seed behind a never-exposed public-key hash) depend on strict assumptions that do not hold for all UTXOs — notably not for outputs whose raw public key is already published on-chain.

### 3.4 Verifiable Ownership Continuity

**Verifiable Ownership Continuity** is the ultimate objective of the initiative: investigating how legitimate asset ownership can remain independently verifiable across generations of cryptographic technology without delegating ownership decisions to trusted custodians or discretionary committees.

RIGOR distinguishes at least three transition scenarios:

1. **Normal migration** — the existing authorization system remains trustworthy, allowing unhurried specification, review, wallet support, and user-authorized migration.
2. **Transition under a developing cryptographic threat** — credible cryptanalytic or hardware advances indicate elevated medium-term risk while legacy signatures remain practically unforgeable, requiring accelerated preparation and voluntary migration.
3. **Legacy asset recovery after authorization failure** — the original authorization mechanism has become unreliable or forgeable, making legacy signatures insufficient as standalone proof of legitimate ownership.

RIGOR adopts five explicit honesty commitments under Verifiable Ownership Continuity:

- RIGOR does **not** promise that every legacy asset can always be recovered under every failure mode.
- RIGOR does **not** treat inactivity or dormancy as proof of abandonment.
- RIGOR does **not** support automatic confiscation, destruction, or discretionary reassignment of unmigrated assets.
- RIGOR does **not** treat a potentially forged legacy signature as proof of legitimate ownership.
- Where no technically reliable, independently verifiable recovery mechanism exists (for example, raw-key custody on an exposed public key after discrete-logarithm compromise without an independent secret preimage), RIGOR documents that limitation explicitly rather than fabricating a recovery claim.

---

## 4. Institutional Principles and Protocol-Permanence Tension

This section is mandatory and takes precedence over speculative architectural proposals.

### 4.1 Preserved Institutional Commitments

This policy preserves, without amendment or exception, RIGOR's established principles in [`RIGOR_PRINCIPLES.md`](../philosophy/RIGOR_PRINCIPLES.md), [`RIGOR_PROTOCOL_BOUNDARY.md`](../philosophy/RIGOR_PROTOCOL_BOUNDARY.md), [`RIGOR_CONSENSUS_INVARIANTS.md`](../protocol/RIGOR_CONSENSUS_INVARIANTS.md), [`MAINNET_PROTOCOL_FREEZE_DECLARATION.md`](../protocol/MAINNET_PROTOCOL_FREEZE_DECLARATION.md), [`RIGOR_SECURITY_PATCH_BOUNDARY.md`](./RIGOR_SECURITY_PATCH_BOUNDARY.md), and [`TREASURY_MARKET_NEUTRALITY_POLICY.md`](../../TREASURY_MARKET_NEUTRALITY_POLICY.md):

- deterministic consensus;
- protocol stability and minimal consensus surface;
- publicly specified, independently verifiable rules;
- no premine, founder allocation, or administrative issuance;
- no discretionary emergency consensus override;
- no unrestricted founder or developer authority over asset ownership;
- no arbitrary asset confiscation, freezing, or reassignment.

### 4.2 Explicit Non-Discretionary Boundary

**Cryptographic evolution does not mean discretionary consensus evolution.**

Specifically:

- **Research** does not authorize production deployment.
- **A research prototype** does not constitute a production feature.
- **A published policy** does not constitute a consensus change.
- **A candidate algorithm** does not constitute an approved replacement.

Any future production-level cryptographic transition — if ever proposed and independently adopted — must rest on explicit public rules, deterministic validation behavior, independently verifiable implementation, and a legitimate adoption process consistent with RIGOR's established commitments.

### 4.3 Explicit Recognition of Tension with Frozen Mainnet Rules

RIGOR does **not** silently reinterpret its existing commitments to make future migration appear automatic. Auditing the production repository reveals a concrete architectural and institutional tension that must remain transparent:

1. **No soft-fork extensibility hook in production consensus.** Unlike Bitcoin (where unknown witness versions v2–v16 were left as soft-fork upgrade hooks), RIGOR closes `ClassifyRigorTxout`, `AssetTypeFromScriptPubKey`, `CheckTransaction`, and `VerifyRigorPredicate` fail-closed. Unknown witness versions and new script templates are consensus-invalid (`bad-rigor-script-type`).
2. **No built-in consensus upgrade mechanism.** Mainnet defines genesis-only activation (`DEPLOYMENT_TESTDUMMY` is `NEVER_ACTIVE`), with no on-chain governance, no consensus voting, and no version-bit upgrade path.
3. **Protocol-permanence classification.** Existing documents explicitly classify changing Ed25519 authorization, script templates, signing domains, or `RGRPOW01` PoW as a **protocol change** (defining a different consensus rule set and a separate network), not ordinary maintenance and not a Class A/B security patch.

This policy does **not** resolve that tension by inventing an unrestricted upgrade mechanism, granting maintainer override authority, or reclassifying protocol changes as routine security patches. Under current rules, no cryptographic migration is automatically permitted. How a fixed-rule UTXO network without governance could legitimately coordinate an explicit, deterministic, non-discretionary cryptographic transition if future threats ever warrant one is recorded as an **open research and specification question** in [`RIGOR_CRYPTOGRAPHIC_MIGRATION_RESEARCH.md`](./RIGOR_CRYPTOGRAPHIC_MIGRATION_RESEARCH.md).

---

## 5. RIGOR Cryptographic Continuity Initiative

RIGOR establishes a permanent, open research framework titled the **RIGOR Cryptographic Continuity Initiative**.

### 5.1 Scope of Research Domains

1. **Signature Evolution** — long-term security, key/signature sizes, verification cost, and statelessness of alternative signature schemes.
2. **Hash Evolution** — long-term collision and preimage margins across `HASH160`, `SHA256d`, and `SHA3-256` (`RGRPOW01`), including address-commitment length.
3. **Proof-System Evolution** — soundness assumptions, trusted-setup elimination, auditability, and cross-generation proof-system migration where relevant.
4. **Ownership Recovery** — rigorous boundaries between verifiable ownership continuity and unrecoverable post-compromise states.
5. **Cryptographic Asset Migration** — comparative evaluation of coexistence, voluntary migration, activation boundaries, Transition Vault concepts, and legacy retirement analysis.
6. **Consensus Continuity** — deterministic validation, block-weight and element-size constraints (`MAX_SCRIPT_ELEMENT_SIZE`, 1 MiB ceiling), reorg safety, and dual-asset conservation (`ORU`/`RES`).
7. **Formal Refinement** — machine-checked protocol modeling, safety invariants, and closing correspondence gaps between formal models and implementation code.
8. **Long-Term Wallet Compatibility** — descriptor evolution, hardened derivation schemes, cold-storage PSBT signing, backup longevity, and public-key exposure minimization.
9. **Legacy Asset Protection** — fair, non-confiscatory analysis of dormant UTXOs, unmigrated cold storage, and asymmetric ORU/RES exposure profiles.

### 5.2 Candidate Research Areas Without Predetermination

Potential research candidates include hash-based signatures (such as stateless schemes in NIST FIPS 205 / SLH-DSA and lessons from stateful schemes such as RFC 8391 / XMSS), lattice-based signatures (such as NIST FIPS 204 / ML-DSA and compact lattice constructions), other post-quantum constructions, alternative cryptographic commitments, and long-term proof-system migration methods.

RIGOR does **not** designate a predetermined future algorithm and does **not** commit to replacing Ed25519 or any existing hash function. The production cryptographic system remains completely unchanged by this policy.

---

## 6. Long-Term Migration Lifecycle

Informed by historical blockchain transitions analyzed in [`RIGOR_CRYPTOGRAPHIC_MIGRATION_RESEARCH.md`](./RIGOR_CRYPTOGRAPHIC_MIGRATION_RESEARCH.md), RIGOR organizes long-term cryptographic transition work into ten conceptual stages.

| Stage | Activity | Authority Class |
|---|---|---|
| 1 | Research and threat assessment | Research only (no consensus impact) |
| 2 | Candidate cryptographic evaluation | Research only (no consensus impact) |
| 3 | Public protocol specification | Specification draft (no consensus impact) |
| 4 | Formal modeling and verification | Research / verification (no consensus impact) |
| 5 | Prototype implementation (isolated, non-production) | Engineering prototype (no consensus impact) |
| 6 | Independent security and cryptographic review | External audit (no consensus impact) |
| 7 | Ecosystem, wallet, and infrastructure preparation | Ecosystem readiness (requires explicit public spec) |
| 8 | Public adoption and deterministic activation planning | **Protocol-level decision** (non-discretionary; outside routine maintenance) |
| 9 | Voluntary asset migration (where applicable) | **Protocol-level execution** (user-authorized spends under active rules) |
| 10 | Legacy asset protection and eventual retirement analysis | **Protocol-level analysis** (no automatic deadline; no confiscation) |

Stages 1 through 6 are research and verification activities that do **not** alter production consensus. Stages 7 through 10 cannot be triggered unilaterally by maintainers or by completing earlier stages. RIGOR does not assume that every future cryptographic transition must follow an identical timeline, and establishes **no** automatic algorithm-replacement mechanism.

---

## 7. Formal Verification as a Core Requirement

Formal verification is a foundational engineering discipline of the RIGOR Cryptographic Continuity Initiative. Any future migration proposal studied under this initiative should investigate verifiable correspondence across:

- mathematical cryptographic specifications;
- protocol-level authorization and classification rules;
- transaction serialization and canonical parsing;
- UTXO state transitions and dual-asset (`ORU`/`RES`) value conservation;
- replay and double-spend prevention;
- production implementation behavior;
- wallet transaction construction and credential binding;
- deterministic cross-node consensus execution.

Core safety properties and proof obligations required for migration mechanisms include: no asset creation or loss during valid migration, no duplicate spending, no unauthorized ownership transfer, unambiguous destination credential binding, canonical transaction interpretation, deterministic validation, and identical state transitions across conforming nodes.

### 7.1 Honest Statement of Current Verification Status

RIGOR maintains strict honesty about what formal verification currently covers in the public repository, as recorded in [`docs/formal/VerificationStatus.md`](../formal/VerificationStatus.md), [`docs/formal/Claims.md`](../formal/Claims.md), [`docs/specification/SPEC-007-EQUIVALENCE-BOUNDARIES.md`](../specification/SPEC-007-EQUIVALENCE-BOUNDARIES.md), and [`formal_verification/rigor_kernel/release/FinalProofInventory.md`](../../formal_verification/rigor_kernel/release/FinalProofInventory.md):

- The public Coq consensus-kernel model (`formal_verification/rigor_kernel/`) contains 263 classified theorems (122 Category A public claims, 92 Category B supporting lemmas, 49 Category C boundary non-claims; package label `MATURITY_LEVEL=4.9`), proving critical consensus invariants **inside the Coq model**.
- RIGOR explicitly declares `equivalence_claimed = false`, `refinement_proved = false`, `CPP_VERIFIED = false`, and `LEVEL_5_CLAIMED = false`.
- Mathematical model proofs are **distinct** from C/C++ implementation proofs, compiler correctness (CompCert/CakeML are not in the trusted computing base), cryptographic library verification (`libsodium`), and deployed binary correctness.

RIGOR does **not** claim end-to-end formal verification of its production C++ consensus implementation, and will not overstate future migration proofs beyond their verified trust boundary.

---

## 8. What This Policy Does Not Claim

To prevent misinterpretation by users, exchanges, auditors, or researchers, this policy explicitly does **not** claim:

- that RIGOR currently supports post-quantum signatures in production;
- that a Cryptographic Transition Vault is implemented or operational;
- that Ed25519, SHA-256, RIPEMD-160, or SHA3-256 are broken or imminently failing;
- that a specific future algorithm has been selected or scheduled;
- that a consensus upgrade mechanism or activation height has been added to RIGOR Mainnet;
- that every legacy asset can be recovered after an arbitrary cryptographic failure;
- that RIGOR has solved cryptographic ownership migration for the blockchain industry;
- that this document modifies any frozen consensus invariant or security-patch rule.

---

## 9. Companion Research and Related Documents

| Document | Role |
|---|---|
| [`RIGOR_CRYPTOGRAPHIC_MIGRATION_RESEARCH.md`](./RIGOR_CRYPTOGRAPHIC_MIGRATION_RESEARCH.md) | Architecture audit, historical blockchain migration study, comparative Models A–E, lifecycle, and formal proof obligations |
| [`RIGOR_SECURITY_PATCH_BOUNDARY.md`](./RIGOR_SECURITY_PATCH_BOUNDARY.md) | Classification of external security fixes versus protocol changes |
| [`RIGOR_PRINCIPLES.md`](../philosophy/RIGOR_PRINCIPLES.md) | Foundational protocol-permanence and minimal-surface philosophy |
| [`RIGOR_PROTOCOL_BOUNDARY.md`](../philosophy/RIGOR_PROTOCOL_BOUNDARY.md) | Boundary between protocol rules and implementation maintenance |
| [`RIGOR_CONSENSUS_INVARIANTS.md`](../protocol/RIGOR_CONSENSUS_INVARIANTS.md) | Frozen Mainnet consensus properties |
| [`MAINNET_PROTOCOL_FREEZE_DECLARATION.md`](../protocol/MAINNET_PROTOCOL_FREEZE_DECLARATION.md) | Frozen mainnet parameters and cryptographic boundary |
| [`VerificationStatus.md`](../formal/VerificationStatus.md) | Public formal verification claim boundary |
| [`TREASURY_MARKET_NEUTRALITY_POLICY.md`](../../TREASURY_MARKET_NEUTRALITY_POLICY.md) | Project neutrality and non-discretionary market conduct |
