# RIGOR Cryptographic Migration Research

## Historical Precedents, Comparative Migration Architectures, and Verification Obligations

**Status:** Permanent Public Companion Research Document  
**Policy Parent:** [`RIGOR_CRYPTOGRAPHIC_CONTINUITY_POLICY.md`](./RIGOR_CRYPTOGRAPHIC_CONTINUITY_POLICY.md)  
**Initiative:** RIGOR Cryptographic Continuity Initiative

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

This companion research document provides the technical audit, historical blockchain analysis, comparative architectural evaluation, migration lifecycle, formal verification proof obligations, and open-question register supporting the [`RIGOR Cryptographic Continuity Policy`](./RIGOR_CRYPTOGRAPHIC_CONTINUITY_POLICY.md).

Nothing in this document changes production RIGOR consensus rules, selects a future cryptographic algorithm, authorizes a protocol upgrade, or claims implemented post-quantum or vault functionality.

---

## 1. Taxonomy of Blockchain Protocol Transitions

Historical blockchain transitions are frequently conflated under the generic label "upgrades." Rigorous protocol research requires separating six distinct transition classes that carry different security assumptions, compatibility models, and ownership consequences:

1. **Consensus algorithm migration** — replacing the mechanism that selects the canonical chain and orders blocks (for example, Proof-of-Work to Proof-of-Stake).
2. **Proof-of-Work algorithm migration** — replacing the hash puzzle evaluated over block headers while retaining Proof-of-Work chain selection.
3. **Transaction authorization migration** — introducing, modifying, or retiring the digital signature scheme, witness structure, or predicate rules that authorize UTXO or account spends.
4. **Cryptographic primitive replacement** — substituting a hash function, elliptic curve, proving system, address checksum, or cryptographic library implementation.
5. **Ledger state migration** — preserving, snapshotting, or transforming existing UTXO sets, balances, or value pools across a protocol transition.
6. **Asset ownership recovery** — attempting to establish legitimate ownership of unmigrated assets after their original authorization primitive has become unreliable or forgeable.

Throughout this study, each historical case and each candidate RIGOR architecture is classified explicitly against these six categories. In particular, **preserving ledger state across a consensus transition is not equivalent to proving asset ownership under a replacement signature scheme**.

---

## 2. Part I — Technical Audit of Production RIGOR Architecture

This section audits the public RIGOR Mainnet codebase and normative public documentation to establish the exact baseline from which any long-term cryptographic research must start.

### 2.1 Consensus-Layer and Wallet-Layer Cryptographic Inventory

| Component | Exact Production Specification | Source / Normative Reference | Security Assumption & Long-Term Consideration |
|---|---|---|---|
| Digital signatures | Ed25519 (RFC 8032), 32-byte public key, 64-byte detached signature, no hashtype byte | `core/src/script/predicate_verify.cpp`, `core/src/crypto/ed25519_provider.cpp` (`libsodium` ≥ 1.0.18) | Curve25519 discrete logarithm (ECDLP) + SHA-512 internal hashing; vulnerable to a future cryptographically relevant quantum computer running Shor's algorithm; acceptance semantics pinned to `libsodium` ≥ 1.0.18 (`SODIUM_LIBRARY_VERSION` ≥ 10.3) |
| Sighash construction | `SHA256d(tag \|\| chain_id \|\| nVersion \|\| hashPrevouts \|\| hashSequence \|\| hashOutputs \|\| prevout \|\| spent_script \|\| amount \|\| nSequence \|\| nLockTime)` | `core/src/script/predicate_verify.cpp` (`SignatureHash`), `core/src/script/rigor_tags.h` | SHA-256 collision & second-preimage resistance; explicit `chain_id` (genesis hash `e2ce92cf…1468`) and 8-byte domain tags (`RGRORU01`, `RGRRES01`) provide strong cross-chain and cross-asset replay separation |
| ORU spendable UTXO | Witness v0 (`0x00 0x14 <20-byte HASH160(pk32)>`), Bech32 HRP `rg` (`rg1q…`) | `core/src/script/rigor_classify.cpp` (`WITNESS_V0_KEYHASH`), `core/src/consensus/tx_check.cpp` | `HASH160 = RIPEMD-160(SHA-256(pk32))` (160-bit digest: ~80-bit classical collision resistance, ~160-bit classical preimage resistance; Grover's algorithm halves asymptotic preimage work to ~2⁸⁰); raw `pk32` is hidden until first spend unless address is reused |
| RES spendable UTXO | Witness v1 (`0x51 0x20 <32-byte Ed25519 pk32>`), excluding retired `CVG2`/`RES2` prefixes, Bech32m (`rg1p…`) | `core/src/script/rigor_classify.cpp` (`WITNESS_V1_RES`), `core/src/crypto/ed25519_provider.h` | **Raw 32-byte Ed25519 public key is exposed on-chain at UTXO creation**, even for unspent cold-storage outputs. On-curve check (`IsCanonicalOnCurvePubkey`) is non-consensus relay/wallet policy; an off-curve v1/32 output is consensus-valid `ASSET_RES` and permanently unspendable |
| Convergence destroy | 22-byte `0x14 \|\| HASH160(pk32) \|\| 0xbd` (`RIGOR_MARKER_CONVERGE`) | `core/src/script/rigor_classify.cpp`, `core/src/consensus/res_issuance.h` | Unspendable ORU destroy (`AddCoins` skips UTXO insertion); `CheckResMintArithmetic` (`R · (2²⁵ + h)² ≤ B << 40`) is pure integer arithmetic with no signature or hash dependency |
| Proof-of-Work | OpuHash = FIPS 202 `SHA3-256("RGRPOW01" \|\| header_80)` (domain suffix `0x06`, 88-byte preimage) | `core/src/rigor_kernel/pow_digest.cpp`, `docs/specification/SPEC-008-PROOF-OF-WORK.md` | Keccak-f[1600] preimage / partial-preimage resistance; Grover's algorithm gives at most quadratic speedup, not exponential collapse |
| Block ID, Merkle root, `txid`/`wtxid` | `SHA256d` | `core/src/primitives/block.h`, `core/src/primitives/transaction.h`, `core/src/consensus/merkle.cpp` | SHA-256 collision and second-preimage resistance (256-bit output; 128-bit classical collision bound) |
| Wallet key derivation & custody | Hardened-only SLIP-0010 (`HMAC-SHA512`) over Ed25519 seeds; SQLite descriptor wallet (`rigor-wallet.sqlite`, `wpkh()`, `res()`); PSBT offline signing | `core/src/key.cpp`, `core/src/script/descriptor.cpp`, `docs/wallet/RIGOR_COLD_STORAGE_GUIDE.md` | Symmetric/HMAC preimage security for seed derivation; no public derivation (`CPubKey::Derive` fails closed); wallet encryption uses AES / ChaCha20-Poly1305 (non-consensus) |

### 2.2 Critical Architectural Constraints Discovered in the Audit

Four structural properties of production RIGOR directly constrain any future cryptographic evolution:

1. **Asymmetric ORU vs. RES Public-Key Exposure.** Unspent, single-use ORU outputs commit to `HASH160(pk32)` and do not publish `pk32` until spend time (leaving only a mempool-to-confirmation exposure window during spending). By contrast, **every Witness v1 RES output publishes its raw 32-byte Ed25519 public key directly in `scriptPubKey`**. Under a future discrete-logarithm break against Curve25519, unspent RES outputs and reused ORU addresses are immediately exposed on-chain, whereas never-spent ORU outputs retain a hash-preimage barrier until broadcast.
2. **Closed Fail-Closed Script Classification (No Bitcoin-Style Soft-Fork Witness Hook).** RIGOR intentionally removed the Bitcoin Script VM (`EvalScript`, `VerifyScript`, `interpreter.cpp`). `ClassifyRigorTxout` and `AssetTypeFromScriptPubKey` recognize only Witness v0/20 (`ORU`), native Witness v1/32 (`RES`), `CONVERGE` (`0xbd`), `NULL_DATA` (`0x6a`, value 0), and the non-creatable `RES_MINT` (`0xbb`) shape. Every other output shape — including Witness versions v2 through v16 — classifies as `TxoutType::NONSTANDARD` / `ASSET_INVALID` and is **consensus-rejected** in `CheckTransaction` (`bad-rigor-script-type`) and in `VerifyWitnessProgram` (`SCRIPT_ERR_DISCOURAGE_UPGRADABLE_WITNESS_PROGRAM` / `SCRIPT_ERR_RIGOR_SCRIPT_TYPE`). Consequently, **adding a new witness version or signature template in RIGOR cannot be deployed as a Bitcoin-style soft fork** under current consensus rules; it is a consensus-breaking change for existing nodes.
3. **Element-Size and Block-Weight Ceilings vs. Post-Quantum Signature Sizes.** Production RIGOR enforces `MAX_SCRIPT_ELEMENT_SIZE = 520` bytes (`core/src/script/script.h`, checked on every witness stack element by `WitnessStackItemTooLarge` in `predicate_verify.cpp`), `BLOCK_SERIALIZED_SIZE_LIMIT = 1,000,000` bytes, `BLOCK_WEIGHT_LIMIT = 1,000,000`, and `BLOCK_SIGOPS_COST_LIMIT = 20,000` (`core/src/consensus/rigor_consensus_lock.h`). Standardized post-quantum signatures substantially exceed 520 bytes:
   - NIST FIPS 204 **ML-DSA** (August 2024): public keys 1,312–2,592 bytes; signatures 2,420–4,627 bytes.
   - NIST FIPS 205 **SLH-DSA** (August 2024): public keys 32–64 bytes; signatures 7,856–49,856 bytes.
   Any future post-quantum authorization design on a RIGOR-like UTXO ledger must therefore address witness-element limits, block-weight economics, fee estimation, and verification CPU budgets explicitly.
4. **Library-Coupled Consensus Acceptance Boundary.** `core/src/crypto/ed25519_provider.cpp` pins `libsodium` ≥ 1.0.18 because Ed25519 verification edge cases (small-order points, canonical `S` bounds, cofactor behavior) are consensus-critical. Any future cryptographic primitive or library migration must specify canonical byte-level acceptance rules independently of a single third-party library release.

### 2.3 Six-Layer Boundary Separation

| Layer | What Lives Here | Failure Mode | What Alone Cannot Fix It |
|---|---|---|---|
| 1. Mathematical cryptography | Hardness of Curve25519 DLP, SHA-256, RIPEMD-160, SHA3-256 | Cryptanalytic breakthrough or fault-tolerant quantum algorithm | Wallet updates or P2P patches alone |
| 2. Protocol authorization | `ClassifyRigorTxout`, `VerifyRigorPredicate`, sighash domains | Ambiguous encoding, malleability, missing domain separation | Purely external explorers or off-chain conventions |
| 3. UTXO ownership semantics | Conservation of ORU & RES, one-way Convergence, RFC-018 burn, outpoint uniqueness | Double-spend, asset inflation, cross-asset bleed | Signature strength alone |
| 4. Production implementation | C++ consensus code, `libsodium`, serialization, compiler/binary | Memory bug, integer overflow, library divergence across nodes | Abstract mathematical proofs without refinement |
| 5. Wallet & key management | SLIP-0010 derivation, `rigor-wallet.sqlite`, PSBT air-gap, backups | Seed theft, address reuse, lost state, backup incompatibility | Protocol-level cryptography alone |
| 6. Network consensus | Full-node adoption, mining validation, reorg handling | Chain split, SPV-mining invalid forks, uncoordinated node upgrades | Developer publication of code without ecosystem adoption |

### 2.4 Existing Institutional Commitments and Unresolved Tension

Auditing [`RIGOR_PRINCIPLES.md`](../philosophy/RIGOR_PRINCIPLES.md), [`RIGOR_PROTOCOL_BOUNDARY.md`](../philosophy/RIGOR_PROTOCOL_BOUNDARY.md), [`RIGOR_PHILOSOPHY_INTERNAL_CONSISTENCY.md`](../philosophy/RIGOR_PHILOSOPHY_INTERNAL_CONSISTENCY.md), [`RIGOR_CONSENSUS_INVARIANTS.md`](../protocol/RIGOR_CONSENSUS_INVARIANTS.md), [`MAINNET_PROTOCOL_FREEZE_DECLARATION.md`](../protocol/MAINNET_PROTOCOL_FREEZE_DECLARATION.md), [`RIGOR_SECURITY_PATCH_BOUNDARY.md`](./RIGOR_SECURITY_PATCH_BOUNDARY.md), and [Whitepaper Chapter 12](../whitepaper/chapters/12-evolution-policy.md) reveals clear, explicit commitments:

- Modifying Ed25519 authorization, script templates, signing domains, or `RGRPOW01` PoW is classified as a **protocol change** creating a different protocol and a separate network — **not** ordinary maintenance and **not** a security patch (`DO NOT PORT` under Class D of `RIGOR_SECURITY_PATCH_BOUNDARY.md`).
- Mainnet activation is genesis-only (`DEPLOYMENT_TESTDUMMY` is `NEVER_ACTIVE`); there is no on-chain governance, no consensus voting, no version-bit upgrade path, and no emergency consensus override.
- Existing commitments must **not** be silently reinterpreted. Therefore, under current frozen rules, **a future cryptographic migration is not automatically permitted**. Any eventual transition would require explicit, transparent ecosystem-level specification and voluntary, independent adoption of a successor consensus rule set rather than discretionary maintainer action.

### 2.5 Audit of Current Formal Verification State

According to [`docs/formal/VerificationStatus.md`](../formal/VerificationStatus.md), [`docs/formal/Claims.md`](../formal/Claims.md), [`docs/specification/SPEC-007-EQUIVALENCE-BOUNDARIES.md`](../specification/SPEC-007-EQUIVALENCE-BOUNDARIES.md), and [`formal_verification/rigor_kernel/release/FinalProofInventory.md`](../../formal_verification/rigor_kernel/release/FinalProofInventory.md):

- The machine-checked Coq kernel model (`formal_verification/rigor_kernel/`) records **263 classified theorems** (122 Category A public invariants, 92 Category B supporting lemmas, 49 Category C boundary non-claims; package label `MATURITY_LEVEL=4.9`), with `Print Assumptions` closed under the global context.
- Public boundary flags remain `equivalence_claimed = false`, `refinement_proved = false`, `CPP_VERIFIED = false`, and `LEVEL_5_CLAIMED = false`.
- `formal_verification/golden_lock.json` records 127 shared vectors and 75 Coq-enforced lemmas for differential testing, which is finite vector-level evidence, not universal C++ equivalence.
- CompCert/CakeML are not in the trusted computing base, and `libsodium` Ed25519 verification is outside the Coq proof boundary.

---

## 3. Part II — Historical Blockchain Migration Research

Each historical case below is evaluated on its original engineering problem, design, activation mechanism, compatibility model, state continuity, coordination risks, primary specifications, and exact transferability (and non-transferability) to RIGOR.

### 3.1 Ethereum: Proof-of-Work to Proof-of-Stake (The Merge)

- **Transition Classification:** Consensus algorithm migration + block-header/fork-choice transition + ledger state continuity. **Not** a transaction authorization migration; **not** a user signature-scheme replacement.
- **Primary Specifications:** EIP-2982 (Serenity Phase 0 / Beacon Chain), EIP-3675 (Upgrade consensus to Proof-of-Stake / Paris), EIP-4399 (Supplant `DIFFICULTY` opcode with `PREVRANDAO`), Ethereum Consensus Specifications (`ethereum/consensus-specs`), Engine API Specification.
- **Original Problem & Engineering Design:** Ethereum sought to replace Ethash Proof-of-Work with Gasper Proof-of-Stake without disrupting live execution-layer accounts, smart contracts, or balances. Rather than rewriting consensus in place, developers launched the **Beacon Chain** in parallel on December 1, 2020 (EIP-2982) and operated it for ~21 months to battle-test validator economics, BLS12-381 attestation aggregation, fork choice, and multi-client interoperability across separate consensus-layer (CL) and execution-layer (EL) clients. The two layers were connected via the **Engine API** (authenticated local JSON-RPC), allowing EL clients to retain EVM execution, state tries, and transaction pools while delegating canonical chain selection to CL clients.
- **Activation Mechanism & Compatibility:** Two coordinated upgrades governed activation: **Bellatrix** on the Beacon Chain (epoch 144,896, September 6, 2022) configured CL clients for merge readiness, and **Paris** on the execution layer (EIP-3675) triggered deterministically when cumulative PoW difficulty crossed `TERMINAL_TOTAL_DIFFICULTY = 58,750,000,000,000,000,000,000` (terminal PoW block 15,537,393; first PoS block 15,537,394 on September 15, 2022). Using total difficulty rather than block height prevented miners from stalling or manipulating a height-based trigger on an isolated minority fork. Post-transition blocks fixed `difficulty = 0`, `nonce = 0`, and `ommers = []` (hard fork; non-upgraded PoW clients diverged onto minority PoW forks).
- **State Continuity vs. Ownership Authentication:** The Merge preserved the entire execution-layer state root across blocks 15,537,393 and 15,537,394 seamlessly. However, **user account authorization (secp256k1 ECDSA) did not change at all**. Every existing externally owned account continued signing transactions with the exact same elliptic-curve key.
- **Lessons Transferable to RIGOR:**
  1. Parallel development, multi-month shadow testing, and strict interface separation dramatically lower operational risk during complex transitions.
  2. Deterministic activation triggers must be analyzed against adversarial miner behavior and short-range forks around the transition boundary.
  3. **Critical distinction:** Preserving ledger state (UTXO sets or account roots) across a consensus transition does **not** prove asset ownership under a new signature scheme. A future signature transition on RIGOR is fundamentally harder for individual holders than The Merge was for Ethereum users, because The Merge required zero user key migration.

### 3.2 Monero: Proof-of-Work Algorithm Evolution (CryptoNight Variants to RandomX)

- **Transition Classification:** Proof-of-Work algorithm migration via height-scheduled hard forks (accompanied in several releases by separate transaction-format / proof-system hard forks such as RingCT, Bulletproofs, and CLSAG).
- **Primary Specifications:** Monero Technical Specifications (`docs.getmonero.org/technical-specs/`), Monero reference client `src/hardforks/hardforks.cpp`, Monero Project *A note on scheduled protocol upgrades* (September 1, 2020), RandomX specification.
- **Original Problem & Engineering Design:** Monero aimed to resist specialized ASIC mining hardware. When CryptoNight ASICs emerged in 2018, the project executed rapid stopgap PoW tweaks while designing a long-term CPU-oriented algorithm (**RandomX**, based on random program execution and memory-hard scratchpads):
  - **CryptoNight v0:** genesis (April 18, 2014).
  - **CryptoNight v1 (consensus v7):** block 1,546,000 (April 6, 2018).
  - **CryptoNight v2 (consensus v8):** block 1,685,555 (October 18, 2018).
  - **CryptoNight-R / v3 (consensus v10):** block 1,788,000 (March 9, 2019).
  - **RandomX (consensus v12):** block 1,978,433 (November 30, 2019).
- **Activation Mechanism & Paired Transition Windows:** Activation used explicit hardcoded block heights in consensus (`hardforks.cpp`), enforced as non-backward-compatible hard forks. For transaction-format transitions (for example, v8/v9 Bulletproofs at blocks 1,685,555 and 1,686,275; v10/v11 at blocks 1,788,000 and 1,788,720; v13/v14 CLSAG at blocks 2,210,000 and 2,210,720), Monero used **paired forks separated by 720 blocks (~1 day)**: the first height enabled the new format while still accepting the old format, and the second height retired the old format so in-flight transactions were not abruptly invalidated.
- **Costs, Risks, and Shift Toward Stability:** Frequent 6-month hard forks imposed heavy coordination costs on exchanges, wallet maintainers, mining pools, and hardware-wallet vendors, spawned minority legacy forks (e.g., Monero Classic / Monero Original), and risked social normalization of recurring consensus changes. Following RandomX, Monero explicitly stepped back from semi-annual PoW tweaks and reduced upgrade frequency (for example, remaining on consensus v16 for years after block 2,689,608 in August 2022).
- **Lessons Transferable to RIGOR:**
  1. Explicit height-based rules and two-step grace windows prevent mempool disruption during format transitions, **but** scheduled hard-fork culture carries high institutional and operational costs.
  2. Replacing a PoW hash function leaves UTXO ownership intact and requires miners/nodes to update, whereas frequent consensus mutability erodes protocol predictability — directly reinforcing RIGOR's commitment to minimal, non-routine protocol changes.

### 3.3 Bitcoin: ECDSA and Schnorr Coexistence (SegWit and Taproot)

- **Transition Classification:** Transaction authorization addition, witness restructuring, and multi-generation output coexistence via backward-compatible soft forks. **Not** forced asset migration; **not** legacy authorization retirement.
- **Primary Specifications:** BIP-141 (Segregated Witness), BIP-143 (Transaction Signature Verification for Version 0 Witness Program), BIP-144 (Peer Services), BIP-147 (Dealing with dummy stack element malleability), BIP-9 / BIP-148 (Activation), BIP-340 (Schnorr Signatures for secp256k1), BIP-341 (Taproot / P2TR Witness v1), BIP-342 (Tapscript), BIP-350 (Bech32m).
- **Original Problem & Engineering Design:**
  - **SegWit** (activated August 24, 2017 at block 481,824) separated witness signatures from `txid` calculation (eliminating third-party transaction malleability), introduced a 4,000,000 block-weight metric with witness discount, fixed quadratic sighash scaling (BIP-143), and — crucially — defined **versioned witness programs** (`OP_0` through `OP_16`, 2–40 bytes) where unallocated versions v1–v16 were left consensus-valid (anyone-can-spend under legacy rules, non-standard in relay policy) as soft-fork upgrade hooks.
  - **Taproot** (locked in via Speedy Trial at block 687,284 on June 12, 2021; activated November 14, 2021 at block 709,632) used Witness v1 (`32-byte` program) to introduce **BIP-340 Schnorr signatures** over secp256k1 alongside ECDSA, enabling key-path/script-path commitment (MAST) and batch verification while leaving all legacy P2PKH, P2SH, P2WPKH, and P2WSH UTXOs completely untouched and spendable under existing ECDSA rules.
- **Activation & Ecosystem Reality:** SegWit's activation was contentious (involving BIP-9 miner signaling deadlocks, BIP-91, and BIP-148 UASF coordination). Taproot enjoyed broad technical consensus, yet its activation mechanism alone required extensive debate (BIP-8 `LOT=true` vs. `LOT=false`, resolved via Speedy Trial with a 90% signaling threshold over 2,016 blocks and a ~5-month lock-in-to-activation delay). Even after clean activation, wallet, hardware-signer, custodian, and exchange adoption of Bech32 and Bech32m/P2TR took **years**, demonstrating that protocol readiness lags far behind ecosystem readiness.
- **Lessons Transferable to RIGOR (and Key Structural Differences):**
  1. **Adding an authorization type ≠ migrating existing assets.** Introducing BIP-340 Schnorr did not migrate a single satoshi out of legacy ECDSA UTXOs; migration remained strictly voluntary and economically paced.
  2. **Key-exposure caveat:** Like RIGOR's RES Witness v1 outputs, Bitcoin's Taproot P2TR exposes a raw 32-byte public key on-chain at UTXO creation (unlike P2PKH / P2WPKH hash commitments).
  3. **Crucial architectural contrast with RIGOR:** Bitcoin could deploy Taproot as a soft fork **only** because SegWit deliberately made unknown witness versions anyone-can-spend under older nodes. RIGOR deliberately rejected that design (`ClassifyRigorTxout` fails closed on unknown witness versions), meaning **RIGOR cannot add a new signature template via a Bitcoin-style soft fork**.

### 3.4 Zcash: Versioned Transactions, Network Upgrades, and Shielded Pool Transitions

- **Transition Classification:** Deterministic hard-fork network-upgrade architecture + transaction-versioning & replay-protection design + cryptographic proof-system replacement + shielded value-pool migration.
- **Primary Specifications:** ZIP 200 (Network Upgrade Mechanism), ZIP 201 (Peer Management for Overwinter), ZIP 202 (Version 3 Transaction Format), ZIP 203 (Transaction Expiry), ZIP 143 / ZIP 243 (Branch-ID-bound sighash), ZIP 205 (Sapling Deployment), ZIP 209 (Prohibit Out-of-Range Chain Value Pool Balances), ZIP 211 (Disabling New Value to Sprout), ZIP 224 (Orchard Shielded Protocol), ZIP 225 (Version 5 Transaction Format), ZIP 252 (NU5 Deployment).
- **Original Problem & Engineering Design:** Zcash needed to evolve both its transaction wire format and its underlying zero-knowledge proving systems across multiple generations:
  - **Overwinter** (block 347,500, June 26, 2018; `CONSENSUS_BRANCH_ID = 0x5ba81b19`) did not change shielded cryptography itself; it built upgrade infrastructure: explicit `nVersionGroupId` transaction versioning (v3), mandatory transaction expiry (`nExpiryHeight`, ZIP 203), peer eviction/disconnection of pre-upgrade nodes at activation (ZIP 201), and **branch-ID-bound sighash digests** (ZIP 143) providing two-way replay protection across upgrades.
  - **Sapling** (block 419,200, October 29, 2018; `CONSENSUS_BRANCH_ID = 0x76b809bb`) introduced v4 transactions, Jubjub/Groth16 proofs, and a new Sapling shielded pool, later disabling new deposits into Sprout (ZIP 211) while allowing holders to migrate value out.
  - **CVE-2019-7167 (BCTV14 Soundness Bug) & Turnstile Defense (ZIP 209):** On March 1, 2018, cryptographer Ariel Gabizon discovered that the BCTV14 zk-SNARK setup paper used for Zcash's original Sprout pool produced redundant "bypass elements" in the ceremony transcript that broke proof soundness and permitted undetectable counterfeiting inside the shielded pool. Sapling silently remediated the bug by migrating Sprout verification to Groth16 (disclosed February 5, 2019). Because shielded balances are hidden, Zcash added **ZIP 209** ("turnstile"), enforcing at consensus that no shielded value pool's aggregate balance may become negative when funds cross pool boundaries — capping potential undetectable inflation to the pool's visible deposit balance.
  - **NU5 / Orchard** (block 1,687,104, May 31, 2022; `CONSENSUS_BRANCH_ID = 0xc2d6d0b4`) deployed v5 transactions (ZIP 225) and the Orchard pool (ZIP 224) using **Halo 2**, eliminating trusted setup ceremonies altogether while preserving Sprout and Sapling pools for voluntary migration.
- **Lessons Transferable to RIGOR (and Non-Transferability Limits):**
  1. Explicit transaction versioning, branch-ID sighash binding (RIGOR already binds explicit `chain_id` and `nVersion` in `SignatureHash`), peer-version separation, and clear pre/post activation semantics make transitions deterministic and auditable.
  2. **Proof-system soundness failures are real:** CVE-2019-7167 demonstrates that complex zero-knowledge proof systems carry severe soundness risks that can allow invisible supply inflation in privacy pools — a decisive cautionary lesson for any Cryptographic Transition Vault research.
  3. **Why Zcash cannot be transplanted into RIGOR:** RIGOR is a transparent dual-asset UTXO ledger (`ORU`/`RES`) with no shielded pools, no recurring hard-fork cadence, and no consensus upgrade layer. Value conservation in RIGOR is verified transparently per transaction; adding shielded value pools would drastically expand RIGOR's consensus surface and trusted computing base.

### 3.5 Additional Historical Cases: Successes, Failures, and Controversies

#### 3.5.1 Cryptographic Library Migration & Soft-Fork Failure: Bitcoin BIP-66 and OpenSSL → `libsecp256k1`
- **Classification:** Cryptographic library replacement + signature-encoding standardization.
- **History & Specs:** Early Bitcoin Core relied on OpenSSL for ECDSA DER signature parsing, whose platform- and version-dependent leniency created chain-split risk. **BIP-66** (activated July 4, 2015 at block 363,725) mandated strict DER encoding at consensus, decoupling validity from OpenSSL quirks and enabling Bitcoin Core 0.12.0 (February 2016) to migrate ECDSA verification to the dedicated, audited `libsecp256k1` library. However, immediately after BIP-66 reached its 95% miner-signaling threshold, a non-upgraded miner produced a v2 block and ~50% of network hashrate — which had signaled readiness while actually **SPV-mining** without full block validation — extended it into an invalid **6-block fork** (followed by a 3-block fork on July 5).
- **Lesson for RIGOR:** Miner signaling does not guarantee operational validation readiness. Equally important, RIGOR's current dependence on `libsodium` ≥ 1.0.18 (`EnsureSodiumInit()`) mirrors Bitcoin's early OpenSSL coupling: formalizing canonical byte-level signature acceptance rules independently of a single C library is essential for long-term cryptographic agility.

#### 3.5.2 Address-Format Vulnerability and Clean Migration: Bech32 (BIP-173) → Bech32m (BIP-350)
- **Classification:** Cryptographic encoding / checksum primitive replacement (non-consensus address layer).
- **History & Specs:** After BIP-173 standardized Bech32 for SegWit v0, researchers discovered a length-extension checksum weakness: inserting or deleting any number of `'q'` characters immediately before a trailing `'p'` preserves the BCH checksum. Witness v0 was protected solely by its fixed 20- and 32-byte lengths, whereas future witness versions could be vulnerable. **BIP-350** introduced **Bech32m** (changing the final XOR constant from `1` to `0x2bc830a3`), deliberately keeping v0 on Bech32 while mandating Bech32m for v1–v16 so decoders reject cross-version confusion.
- **Lesson for RIGOR:** RIGOR already separates ORU Witness v0 (Bech32) and RES Witness v1 (Bech32m). Any future witness or authorization version must enforce strict, mutually exclusive address encoding to prevent funds being sent to unspendable or misclassified scripts.

#### 3.5.3 Hash Vulnerability & Centralized Signature Migration: IOTA Curl-P-27 (2017) and Chrysalis WOTS → Ed25519 (2021)
- **Classification:** Cryptographic hash primitive replacement (vulnerability response) + forced transaction authorization migration + ledger state snapshot migration.
- **History & Specs:** In July–September 2017, MIT Digital Currency Initiative and Boston University researchers demonstrated practical same-length collisions in IOTA's custom hash function **Curl-P-27**, breaking EUF-CMA security of its signature hashing and enabling forged payment bundles. On August 7, 2017, IOTA deployed a rapid upgrade replacing Curl in signing with **Kerl** (Keccak-384 wrapped in ternary), halting exchange deposits/withdrawals for days. Later, on April 28, 2021 (**Chrysalis**, TIP-17 "Wotsicide"), IOTA abandoned Winternitz One-Time Signatures (WOTS) — whose large signatures and catastrophic key-reuse fragility harmed usability — in favor of Ed25519. Migration required burning legacy funds via migration bundles, halting the centralized **Coordinator**, generating a new genesis snapshot, moving unmigrated supply into a `TreasuryOutput`, and minting migrated UTXOs via Coordinator-signed receipts.
- **Lessons for RIGOR:**
  1. Never deploy unvetted custom cryptographic primitives; rely on extensively analyzed, standardized constructions.
  2. Centralized coordinator receipts, genesis resets, and sweeping unmigrated balances into a treasury output violate decentralization and asset-ownership neutrality and are **fundamentally incompatible with RIGOR**.

#### 3.5.4 Stateful Hash-Based Signatures in Production: QRL and XMSS (RFC 8391)
- **Classification:** Post-quantum transaction authorization architecture (stateful hash-based signatures).
- **History & Specs:** The Quantum Resistant Ledger (QRL) launched using **XMSS** (RFC 8391), a hash-based signature scheme whose security rests solely on hash-function properties rather than elliptic curves or lattices. However, XMSS is **stateful**: each address contains a finite Merkle tree of WOTS+ one-time signature leaves, and signing two different messages with the same OTS index severely degrades private-key security (enabling key recovery within practical hash budgets). Restoring an older wallet backup, cloning a wallet across devices, or reusing an index after a failed transaction can compromise funds.
- **Lesson for RIGOR:** Statelessness is a major operational safety criterion for any UTXO wallet ecosystem relying on static seed backups, SQLite descriptor restores, and air-gapped PSBT signers. Stateful signature schemes carry severe custody failure modes that conflict with ordinary cold-storage restoration workflows.

#### 3.5.5 Replay Protection and Discretionary Asset Reassignment: Bitcoin Cash (`SIGHASH_FORKID`) and Ethereum DAO Fork (EIP-779)
- **Classification:** Replay-protection design (BCH) vs. discretionary irregular state change / asset reassignment (DAO Fork).
- **History & Specs:** During the August 2017 Bitcoin/Bitcoin Cash split, BCH introduced mandatory `SIGHASH_FORKID` (bit `0x40`) in its sighash digest, ensuring two-way replay protection so transactions valid on one chain were invalid on the other. Conversely, following the June 2016 DAO exploit, Ethereum executed **EIP-779** at block 1,920,000 (July 20, 2016): an **irregular state change** that altered no EVM opcodes or protocol rules, but unilaterally transferred ~12 million ETH from listed DAO contracts into a `WithdrawDAO` recovery contract. Opponents continued validating the unmodified rules, creating a permanent chain split (Ethereum vs. Ethereum Classic) with initial cross-chain replay hazards until EIP-155 added `chainId` to transaction signatures.
- **Lesson for RIGOR:** Explicit `chain_id` and domain separation in sighashes (already present in RIGOR) are essential engineering safeguards. Equally important, **irregular state changes that reassign user balances by committee or emergency override destroy consensus neutrality and fracture social consensus** — reinforcing RIGOR's strict ban on discretionary asset confiscation or reassignment.

### 3.6 Comparative Summary of Historical Precedents

| Case | Consensus Alg. | PoW Alg. | Tx Auth. | Crypto Primitive | Ledger State | Ownership Recovery | Primary Compatibility Model |
|---|---|---|---|---|---|---|---|
| Ethereum Merge (EIP-3675) | **Yes** (PoW→PoS) | Removed | No (ECDSA kept) | BLS added for CL | Preserved intact | No | Hard fork (TTD trigger) |
| Monero RandomX (v12) | No | **Yes** (CN→RandomX) | Separate forks (CLSAG) | **Yes** (PoW hash) | Preserved intact | No | Height-scheduled hard fork |
| Bitcoin SegWit / Taproot | No | No | **Yes** (ECDSA+Schnorr coexist) | Schnorr + Bech32m | Preserved intact | No | Soft fork (witness hook) |
| Zcash Overwinter/Sapling/NU5 | No | No | **Yes** (new shielded pools) | **Yes** (BCTV14→Groth16→Halo 2) | Multi-pool + turnstile | No | Height-scheduled hard forks |
| Bitcoin BIP-66 / `libsecp256k1` | No | No | Encoding tightened | Library replaced | Preserved intact | No | Soft fork (ISM 95%; SPV fork incident) |
| IOTA Curl→Kerl & Chrysalis | Coordinator | N/A | **Yes** (WOTS→Ed25519) | **Yes** (Curl→Keccak-384) | Snapshot + TreasuryOutput | Coordinator receipts | Breaking reset (centralized) |
| QRL XMSS (RFC 8391) | No (launch) | No | Stateful PQ from genesis | Hash-based XMSS | Native | N/A | Genesis design |
| Ethereum DAO Fork (EIP-779) | No | No | No | No | **Irregular state edit** | Discretionary reassignment | Contentious hard fork (ETH/ETC split) |

---

## 4. Part III — RIGOR-Specific Migration Architecture Analysis (Models A–E)

This section compares five conceptual migration architectures specifically against RIGOR's dual-asset UTXO structure (`ORU`/`RES`), fail-closed script classification, `MAX_SCRIPT_ELEMENT_SIZE = 520` / 1 MiB block limits, and institutional constraints. **No model is designated as an approved consensus change.**

### 4.1 Model A: New Authorization Type with Legacy Coexistence

- **Concept:** Introduce one or more new consensus output templates (for example, distinct Witness versions or versioned predicates for post-quantum `ORU` and `RES` outputs) while allowing existing Witness v0 ORU and Witness v1 RES UTXOs to coexist under legacy Ed25519 rules.
- **RIGOR-Specific Evaluation:**
  - *New UTXO creation & asset preservation:* `ClassifyRigorTxout` and `AssetTypeFromScriptPubKey` would have to map new templates deterministically to `ASSET_ORU` or `ASSET_RES` without weakening asset separation, reverse-conversion bans (`illegal-res-to-oru-conversion`), `OP_CONVERGE` semantics, or RFC-018 fee-burn accounting.
  - *Spending rules & verification:* `VerifyRigorPredicate` would dispatch by template version using distinct sighash domain tags (e.g., new 8-byte tags alongside `RGRORU01`/`RGRRES01`, retaining explicit `chain_id` and `nVersion`) and new witness-stack size bounds (since PQ signatures exceed 520 bytes).
  - *Address encoding & transaction identification:* Requires new Bech32m witness-version encodings to prevent cross-template mistakes; `txid` (witness-excluded) remains compact while `wtxid` and block weight grow substantially with larger witness stacks.
  - *Fee and block-capacity implications:* Under a fixed 1,000,000 weight-unit ceiling (`WITNESS_SCALE_FACTOR = 4`), even witness-discounted 2.4–4.6 KB (ML-DSA) or 7.8–49.8 KB (SLH-DSA) signatures significantly reduce transactions per block and increase fee per spend.
  - *Wallet & exchange integration:* Requires descriptor extensions, new SLIP-0010/HD derivation specifications for the replacement key type, PSBT updates, and multi-year exchange/custodian adoption (as observed with Bitcoin SegWit and Taproot).
  - *Node compatibility:* Unlike Bitcoin, because RIGOR rejects unknown witness versions at consensus, Model A is **not** a soft fork; non-upgraded RIGOR nodes reject blocks containing new-template outputs.
- **Advantages & Limitations:** Lowest conceptual complexity; preserves UTXO model purity, transparent verification, and zero confiscation of legacy assets. However, **coexistence alone does not migrate existing UTXOs** — and if Ed25519 later becomes forgeable, unmigrated legacy outputs remain vulnerable as long as legacy spending remains active.

### 4.2 Model B: Voluntary Asset Migration

- **Concept:** Existing holders construct standard, user-authorized transactions that spend legacy Ed25519 ORU or RES UTXOs and create outputs locked to the new authorization credential (introduced under Model A or an equivalent coexistence specification).
- **RIGOR-Specific Evaluation:**
  - *Proof of ownership & credential binding:* Legacy Ed25519 signature over the transaction sighash (committing directly to `hashOutputs`, i.e., the exact destination scriptPubKey of the new credential) binds old ownership to the new public key/hash atomically.
  - *Atomic state transition & value conservation:* Standard UTXO spend-and-create semantics guarantee atomicity, per-asset conservation (`ORU → ORU`, `RES → RES` with ORU fee and RFC-018 half-fee burn preserved), and double-spend prevention via outpoint consumption. No new ledger structure or secondary accounting pool is introduced.
  - *Replay protection:* Existing explicit `chain_id` and distinct domain tags prevent cross-chain and cross-asset replay.
  - *Failure & recovery behavior:* An unconfirmed or malformed migration transaction simply fails to confirm; funds remain intact in the original UTXO.
- **Critical Precondition:** Voluntary migration works cleanly **only while the legacy Ed25519 authorization system remains trustworthy**. Once an attacker can forge Ed25519 signatures faster than honest holders can migrate — or race an honest migration transaction in the mempool by extracting the private key from an exposed public key (already visible on-chain for every Witness v1 RES UTXO) — voluntary legacy spends cease to reliably distinguish legitimate owners from attackers.

### 4.3 Model C: Predefined Consensus Activation

- **Concept:** Specify an explicit, deterministic activation condition (such as a predetermined block height, cumulative work threshold, or publicly specified multi-stage activation rule) governing when nodes begin enforcing new authorization rules or transition windows.
- **RIGOR-Specific Evaluation:**
  - *Software readiness & network coordination:* Requires long lead times (months to years, cf. Ethereum Merge and Bitcoin Taproot) for independent node operators, miners, wallet maintainers, and exchanges to verify, build, and deploy conforming software.
  - *Chain reorganization safety:* Activation predicates must be pure functions of block height / ancestor chain context so that a reorg across the activation boundary rolls back and reapplies validation rules deterministically (including mempool re-evaluation and paired grace windows such as Monero's 720-block pattern if any legacy format is restricted).
  - *Failure scenarios:* Premature activation before ecosystem readiness causes chain splits or BIP-66-style SPV-mining invalid forks; miner-signaling mechanisms can stall or misrepresent actual full-node validation readiness.
  - *Institutional conflict:* **Do not assume Model C is compatible with current RIGOR commitments.** `MAINNET_PROTOCOL_FREEZE_DECLARATION.md` explicitly states genesis-only activation with no fork height, versionbits, or dual-rule transition, and `RIGOR_CONSENSUS_INVARIANTS.md` §8 classifies consensus-rule changes as creating a separate protocol. Model C therefore cannot be invoked unilaterally; it remains a research subject on how deterministic activation could be structured if an ecosystem-wide successor protocol were ever pursued.

### 4.4 Model D: Cryptographic Transition Vault

- **Concept:** A dedicated architectural research concept investigating whether assets can transition across cryptographic generations through explicit, verifiable state transitions involving cryptographic commitments, Merkle accumulators, nullifiers, and optionally zero-knowledge proofs.
- **RIGOR-Specific Evaluation:**
  - *Components under study:* Ownership authorization, commitment construction binding `(asset_type, amount, destination_credential, nonce)`, Merkle inclusion structures, deterministic nullifiers preventing double-migration, strict per-asset (`ORU`/`RES`) value conservation, and whether transition state should be transparent (matching RIGOR's transparent auditability) or privacy-preserving.
  - *Proof-system longevity & Vault self-migration:* Any Vault relying on a specific zero-knowledge proof system (SNARK, STARK, or hash-based proof) inherits that proof system's soundness assumptions — as vividly demonstrated by Zcash's CVE-2019-7167 (BCTV14 soundness flaw). A durable Vault concept would itself require a verifiable path to migrate its own internal commitments and proof system to later generations without trusted setups or hidden inflation risks.
  - *When a Vault is unnecessary vs. potentially justified:* Under **Normal Migration** (Scenario 1, while Ed25519 is trustworthy), a Vault adds substantial consensus complexity, state growth, and proof-system trusted computing base with little benefit over simpler Model A + Model B UTXO spends. A Vault or commit-reveal mechanism becomes technically interesting primarily in **Scenario 2 (developing threat)** or narrow sub-cases of **Scenario 3 (post-compromise recovery)**.
  - *Rigorous Analysis of the Compromised-Signature Case:*
    - **Fundamental limit:** If Ed25519 becomes forgeable (Curve25519 discrete logarithm broken), a zero-knowledge proof of knowledge of a forged/derived scalar private key **cannot** distinguish the legitimate holder from an adversary who solved the discrete logarithm from the public key.
    - **Narrow theoretical exception (and why it is NOT universal):** For an **unspent, never-reused ORU Witness v0 output**, the blockchain contains only `HASH160(pk32)` — never `pk32` itself. If the holder possesses a deterministic wallet seed `s` (e.g., SLIP-0010 / RFC 8032 SHA-512 seed expansion) where `pk32 = Ed25519_Pub(s)` and `HASH160(pk32) = program`, a post-quantum-sound ZK proof (or two-step commit-reveal binding a destination PQ key before revealing preimages) proving knowledge of `(s, pk32)` without relying on an Ed25519 signature *could* theoretically resist a Curve25519-only break — **provided** `HASH160` preimage resistance remains intact (~2⁸⁰ quantum work under Grover's algorithm) and `pk32` was never exposed.
    - **Why this fails for critical RIGOR UTXOs:**
      1. **All Witness v1 RES UTXOs** publish raw `pk32` directly on-chain. An attacker with a Curve25519 break can derive the scalar `a` from `pk32`. While deriving `a` does not directly invert SHA-512 to recover an RFC 8032 32-byte seed `s`, proving seed preimage knowledge *still* fails for any RES holder whose key was imported as a raw scalar or non-standard secret, fails if SHA-512/seed custody was lost, and requires heavy arithmetic/hash ZK circuits inside consensus!
      2. **Reused ORU addresses** already exposed `pk32` in prior spend witnesses, facing the same limitation.
      3. Introducing ZK verification into consensus dramatically enlarges the consensus attack surface, implementation risk, and formal verification difficulty relative to RIGOR's minimal-surface philosophy.

### 4.5 Model E: Legacy Authorization Retirement

- **Concept:** Gradually restricting or retiring an older authorization mechanism if its cryptographic assumptions degrade, while minimizing unfair harm to dormant or unmigrated holders.
- **Two Distinct Sub-Actions That Must Never Be Conflated:**
  1. **Disabling creation of new legacy outputs** (analogous in spirit to Zcash ZIP 211 disabling new Sprout deposits): prevents new value from entering an obsolete or weakening signature format while leaving existing UTXOs untouched. This carries low confiscation risk once wallets and exchanges support the replacement template.
  2. **Restricting or halting spends of existing legacy outputs:** carries an acute dilemma. If legacy Ed25519 signatures remain valid after practical forgery becomes possible, attackers can drain unmigrated UTXOs (especially raw-pubkey RES outputs and reused ORU outputs) and disrupt the monetary distribution. Conversely, permanently disabling legacy spending without a reliable recovery path effectively freezes dormant cold-storage wallets and lost-access-pending holdings, creating de facto asset confiscation.
- **Institutional Guardrails:**
  - RIGOR does **not** assume that a fixed calendar retirement date is appropriate.
  - RIGOR does **not** treat inactivity or long-term dormancy as proof of abandonment.
  - Any retirement analysis must treat disabling *new legacy creation* separately from restricting *existing legacy spending*, and must never authorize arbitrary confiscation or reassignment of unmigrated funds to developers, miners, or treasuries.

### 4.6 Comparative Evaluation Matrix

| Criterion | Model A: Coexistence | Model B: Voluntary Migration | Model C: Predefined Activation | Model D: Transition Vault | Model E: Legacy Retirement |
|---|---|---|---|---|---|
| **Primary Security Assumptions** | New signature scheme + existing Ed25519 on legacy UTXOs | Legacy Ed25519 remains unforgeable during migration window | Deterministic trigger + full-node / miner readiness | Hash/commitment soundness + ZK proof-system soundness + preimage assumptions | Accurate threat assessment balancing forgery theft vs. freeze risk |
| **Technical Complexity** | Moderate (new template, sighash, element/weight sizing) | Low once Model A exists (standard UTXO spend) | Moderate (activation boundary, reorg/mempool logic) | **Very High** (Merkle/nullifier state, ZK verifier, self-migration) | Moderate technically; **Very High** economically/ethically |
| **Ownership Continuity** | Preserves legacy & new ownership side-by-side | High under Scenarios 1–2; fails in Scenario 3 | Mechanism only; depends on A/B/D/E rules | Potentially extends narrow recovery in Scenario 3 (not universal) | Protects against mass forgery theft if compromised; risks freezing dormant assets |
| **Consensus Complexity** | Low–Moderate (extends closed classifier & predicate table) | Minimal (reuses UTXO spend & conservation rules) | Moderate (height/work boundary enforcement) | **Very High** (conflicts with minimal consensus surface) | Low (creation ban) to Moderate (spend restriction) |
| **Backward Compatibility** | **Hard fork** in RIGOR (closed classifier rejects unknown witness versions) | Compatible with Model A rules | **Hard fork** in RIGOR; conflicts with genesis-only freeze | **Hard fork**; major wire & state expansion | **Hard fork** or restrictive rule change |
| **Implementation Risk** | Moderate (new PQ crypto library & size limits) | Low (standard wallet/tx builder flow) | High around activation boundary (BIP-66 lesson) | **Very High** (CVE-2019-7167 soundness class risk) | High social/operational risk if premature |
| **Formal Verification Difficulty** | Moderate (predicate + conservation + serialization) | Low–Moderate (atomic UTXO transition invariants) | Moderate (state-transition activation boundary) | **Very High** (circuit/proof-system soundness + accumulator) | Low for rule; outside formal methods for threat timing |
| **Wallet & Exchange Impact** | High (new addresses, descriptors, PSBTs, fee models) | Moderate (migration UX, fee funding, cold-storage signing) | High (mandatory node/wallet upgrade coordination) | **Very High** (proving time, RAM/hardware-wallet limits, new backups) | Moderate (creation ban) to Severe (spend freeze) |
| **Governance Implications** | Requires ecosystem-wide protocol adoption | User-sovereign once new type exists | High tension with non-governance / protocol permanence | High (parameter selection, proof-system choices) | **Highest** (deciding if/when legacy spends stop is acutely contentious) |
| **Suitability for RIGOR Research** | **Primary research priority** | **Primary research priority (paired with A)** | Required research component for any transition spec | **Secondary / conditional research** (evaluate critically vs. simpler commit-reveal) | **Defensive policy research only** (strictly non-confiscatory) |

### 4.7 Recommended Long-Term Research Direction (Not an Approved Consensus Change)

Based on the RIGOR architecture audit and historical evidence, the RIGOR Cryptographic Continuity Initiative prioritizes the following research direction:

1. **Primary Track — Minimal, Stateless Coexistence + Voluntary Migration (Models A + B):** Study how a future successor specification could introduce clean, minimal, stateless post-quantum output templates for ORU and RES that preserve dual-asset separation, `OP_CONVERGE` semantics, RFC-018 fee burn, explicit `chain_id`/domain-tag replay protection, and transparent UTXO auditability, while evaluating witness-element sizing (`> 520` bytes) and block-weight scaling.
2. **Wallet & Exposure-Reduction Research (Non-Consensus):** Investigate best practices for cold-storage key hygiene, address non-reuse, descriptor backup longevity, and understanding the asymmetric exposure of RES Witness v1 raw public keys versus ORU Witness v0 hash commitments — without altering mainnet consensus.
3. **Targeted Boundary Research (Models C, D, and E):** Study deterministic activation safety (Model C), non-confiscatory distinction between halting new legacy creation versus legacy spend restrictions (Model E), and whether lightweight commit-reveal or narrow transparent Transition Vault constructions (Model D) can meaningfully strengthen Scenario 2/3 resilience for hash-committed or seed-derived outputs without importing heavyweight shielded-pool complexity or unverified proof-system soundness risks.

This recommendation defines a **research agenda only**. It does not propose or authorize any production consensus modification.

---

## 5. Part IV — Ten-Stage Migration Lifecycle

Informed by Ethereum's multi-year parallel Beacon Chain testing, Bitcoin's slow ecosystem wallet adoption after SegWit/Taproot, Monero's paired transition windows, and Zcash's explicit versioning discipline, RIGOR structures potential long-term cryptographic transitions into ten stages:

1. **Research and Threat Assessment** *(Research)* — Continuous monitoring of cryptanalysis, quantum-computing resource estimates, hash-length margins, and cryptographic library vulnerabilities. No consensus impact.
2. **Candidate Cryptographic Evaluation** *(Research)* — Comparative benchmarking of stateless hash-based, lattice-based, and alternative primitives against RIGOR's UTXO size, verification speed, side-channel resistance, key-derivation ergonomics, and standardization maturity (e.g., NIST FIPS 204/205 and successors). No consensus impact.
3. **Protocol Specification** *(Specification Draft)* — Full normative byte-level specification of candidate templates, sighash domains, element/weight limits, address encodings, compatibility rules, and explicit relationship to frozen consensus invariants. No consensus impact.
4. **Formal Modeling and Verification** *(Research / Verification)* — Machine-checked modeling of state transitions, dual-asset value conservation, credential binding, serialization, and boundary safety properties (see Section 6). No consensus impact.
5. **Prototype Implementation** *(Isolated Engineering)* — Non-production reference prototypes, test vectors, differential fuzzing, and performance benchmarks isolated from mainnet consensus binaries. No consensus impact.
6. **Independent Security Review** *(External Audit)* — Adversarial cryptographic review, third-party code audit, and public scrutiny of mathematical assumptions and edge cases. No consensus impact.
7. **Ecosystem and Wallet Preparation** *(Ecosystem Readiness)* — Wallet descriptor tooling, cold-storage PSBT support, block-explorer decoding, exchange integration testing, and public test networks prior to any mainnet consideration.
8. **Public Adoption and Deterministic Activation Planning** *(Protocol-Level Decision)* — Explicit, publicly specified activation rules, reorg-safety verification, and voluntary, independent evaluation by full-node operators, miners, and holders. Cannot be enacted unilaterally by developers.
9. **Voluntary Asset Migration** *(Protocol-Level Execution, where applicable)* — Extended window during which asset holders independently migrate ORU and RES UTXOs under trustworthy legacy authorization rules.
10. **Legacy Asset Protection and Eventual Retirement Analysis** *(Protocol-Level Analysis)* — Ongoing assessment of whether disabling *new* legacy output creation is warranted and how to protect dormant holders fairly without arbitrary confiscation or predetermined deadlines.

Stages 1–6 carry zero consensus authority. Completing Stages 1–6 never triggers Stages 7–10 automatically, and different primitives (for example, a non-consensus address checksum versus a consensus signature scheme or PoW hash) would naturally follow different scopes and timelines.

---

## 6. Part V — Formal Verification Program and Proof Obligations

Formal verification is a core engineering requirement of the RIGOR Cryptographic Continuity Initiative.

### 6.1 Target Correspondence Layers

Future migration research must investigate verifiable correspondence across nine layers, explicitly tracking every gap between adjacent layers:

```text
1. Mathematical cryptographic specification (hardness & scheme definition)
        ↓
2. Protocol-level authorization & asset-classification rules
        ↓
3. Transaction serialization and canonical parsing
        ↓
4. UTXO state transitions (outpoint consumption & creation)
        ↓
5. Dual-asset value conservation (ORU, RES, OP_CONVERGE, RFC-018 fee burn)
        ↓
6. Replay and double-spend prevention (chain_id, domain tags, outpoints/nullifiers)
        ↓
7. Production C/C++ implementation
        ↓
8. Wallet transaction construction & destination credential binding
        ↓
9. Cross-node deterministic consensus execution
```

### 6.2 Required Safety Properties and Proof Obligations by Model

| Safety Property | Proof Obligation Across Migration Models | Primary Applicable Models |
|---|---|---|
| **No asset creation or loss** | For every valid migration transaction, `sum(ORU_out) + fee + burn = sum(ORU_in)` and `sum(RES_out) = sum(RES_in)` (except explicit `OP_CONVERGE` RFC-020 minting when applicable), with no cross-asset (`RES → ORU`) leakage | A, B, D |
| **No duplicate spending** | Each UTXO outpoint (Models A/B) or commitment nullifier (Model D) can be consumed at most once across valid chain histories, including under chain reorganizations | A, B, C, D |
| **No unauthorized ownership transfer** | A valid state transition requires satisfying the consensus authorization predicate bound to the spent output's credential (subject explicitly to the mathematical unforgeability assumption of the active scheme) | A, B, D |
| **Correct credential binding** | The authorization digest commits unambiguously to the destination `scriptPubKey` / credential, asset type, value, `chain_id`, `nVersion`, and domain tag, preventing substitution or malleability | A, B, D |
| **Canonical transaction interpretation** | Bijective or strictly canonical wire-format parsing so no two distinct byte encodings produce ambiguous classification, sighash, or witness-stack verdicts | A, B, C, D |
| **Deterministic validation** | Validation of any transaction or block at a given chain context is a pure function of public consensus bytes, independent of local clock, memory layout, or library version drift | A, B, C, D, E |
| **Consistent cross-node state transition** | Any two conforming nodes validating the same block sequence across an activation boundary produce identical UTXO sets, asset classifications, and reject/accept verdicts | A, B, C, D, E |

### 6.3 Explicit Trust-Boundary Honesty

In accordance with RIGOR's verification boundary (`docs/formal/VerificationStatus.md`, `docs/formal/Claims.md`, and `formal_verification/rigor_kernel/release/FinalProofInventory.md`):

- **Coq model proofs** establish mathematical properties of an abstract protocol specification (currently 263 classified theorems in `formal_verification/rigor_kernel/`, `MATURITY_LEVEL=4.9`).
- **Model proofs do NOT prove** C/C++ source equivalence (`equivalence_claimed = false`, `refinement_proved = false`, `CPP_VERIFIED = false`), compiler correctness (GCC/Clang are unverified; CompCert/CakeML are not in the TCB), third-party cryptographic library correctness (`libsodium`), hardware execution, or deployed binary integrity.
- Closing any part of the gap between formal migration models and production C++ requires explicit refinement proofs, verified extraction, or strictly scoped differential-testing bounds reported with full trust-boundary transparency.

---

## 7. Part VI — Unresolved Technical and Policy Questions

Where rigorous answers do not yet exist, RIGOR records them explicitly as open research questions rather than fabricating premature solutions.

### 7.1 Open Technical Questions

1. **Witness-Element and Block-Weight Sizing:** How should a future post-quantum UTXO specification reconcile 1–50 KB post-quantum signatures/keys against RIGOR's `MAX_SCRIPT_ELEMENT_SIZE = 520` byte ceiling and 1,000,000 weight-unit block limit without degrading full-node validation decentralization or DoS resistance?
2. **RES Raw-Pubkey vs. ORU Hash-Commitment Asymmetry:** Because Witness v1 RES outputs expose raw 32-byte Ed25519 public keys on-chain while unspent Witness v0 ORU outputs commit to `HASH160(pk32)`, should any future output template uniformly commit to hashes of public keys (for example, 256-bit hashes rather than 160-bit hashes) to eliminate on-chain public-key exposure for unspent outputs of both assets?
3. **160-Bit `HASH160` Longevity:** Under long-term classical and quantum (Grover) models, when would 160-bit `RIPEMD-160(SHA-256(·))` commitments warrant research toward 256-bit hash commitments in new output templates?
4. **Stateless PQ Signature Selection & Cold-Storage Ergonomics:** Which stateless post-quantum signature family offers the best balance of signature size, public-key size, constant-time verification simplicity, deterministic HD key derivation (analogous to hardened SLIP-0010), and air-gapped PSBT hardware-signer compatibility?
5. **Decoupling Consensus from Cryptographic Library Quirks:** How can signature-verification acceptance boundaries be specified at the byte/mathematical level (and backed by independent reference implementations) so consensus validity never depends implicitly on a single library version such as `libsodium` ≥ 1.0.18?
6. **Narrow Commit-Reveal / Vault Feasibility:** For unspent hash-committed UTXOs or seed-derived keys under a hypothetical Scenario 3 failure, can a minimal, transparent commit-reveal or hash-based ZK construction provide meaningful recovery without introducing unacceptable proof-system TCB risk?
7. **Formal Refinement Beyond Model Level:** What practical verification methodology can narrow the gap between Coq protocol models and production C/C++ consensus validation for future cryptographic predicates?

### 7.2 Open Institutional and Policy Questions

1. **Protocol Permanence vs. Existential Cryptographic Threat:** RIGOR's frozen Mainnet invariants explicitly contain no governance layer, no soft-fork witness hook, and no upgrade mechanism, classifying authorization changes as creating a separate protocol. If a credible long-term break of Ed25519 were ever demonstrated decades in the future, what constitutes a legitimate, non-discretionary, ecosystem-wide adoption process for a cryptographic successor protocol?
2. **Threshold for Accelerating Migration Without Discretionary Override:** Under Scenario 2 (developing threat), how can independent researchers and node operators coordinate objective threat benchmarks without creating a committee or developer emergency override?
3. **Fair Treatment of Dormant UTXOs Under Scenario 3:** If a legacy signature scheme actually became forgeable, how should a decentralized network weigh the harm of allowing attackers to forge spends from unmigrated UTXOs (especially raw-pubkey RES outputs) against the harm of restricting legacy spending for dormant, honest cold-storage holders?

---

## 8. Primary References

### RIGOR Public Specifications and Source References
- [`RIGOR_CRYPTOGRAPHIC_CONTINUITY_POLICY.md`](./RIGOR_CRYPTOGRAPHIC_CONTINUITY_POLICY.md)
- [`RIGOR_SECURITY_PATCH_BOUNDARY.md`](./RIGOR_SECURITY_PATCH_BOUNDARY.md)
- [`RIGOR_PRINCIPLES.md`](../philosophy/RIGOR_PRINCIPLES.md), [`RIGOR_PROTOCOL_BOUNDARY.md`](../philosophy/RIGOR_PROTOCOL_BOUNDARY.md), [`RIGOR_PHILOSOPHY_INTERNAL_CONSISTENCY.md`](../philosophy/RIGOR_PHILOSOPHY_INTERNAL_CONSISTENCY.md)
- [`RIGOR_CONSENSUS_INVARIANTS.md`](../protocol/RIGOR_CONSENSUS_INVARIANTS.md) and [`MAINNET_PROTOCOL_FREEZE_DECLARATION.md`](../protocol/MAINNET_PROTOCOL_FREEZE_DECLARATION.md)
- [`RFC-020.md`](../protocol/RFC-020.md) and [`RFC-018.md`](../protocol/RFC-018.md)
- [`SPEC-007-EQUIVALENCE-BOUNDARIES.md`](../specification/SPEC-007-EQUIVALENCE-BOUNDARIES.md) and [`SPEC-008-PROOF-OF-WORK.md`](../specification/SPEC-008-PROOF-OF-WORK.md)
- [`VerificationStatus.md`](../formal/VerificationStatus.md), [`Claims.md`](../formal/Claims.md), and [`FinalProofInventory.md`](../../formal_verification/rigor_kernel/release/FinalProofInventory.md)
- Production realization inspected in `core/src/script/predicate_verify.cpp`, `core/src/script/rigor_classify.cpp`, `core/src/crypto/ed25519_provider.cpp`, `core/src/consensus/tx_check.cpp`, `core/src/consensus/rigor_consensus_lock.h`, `core/src/rigor_kernel/pow_digest.cpp`, and `core/src/key.cpp`

### External Primary Specifications and Historical Sources
- **Ethereum:** EIP-2982 (*Serenity Phase 0*), EIP-3675 (*Upgrade consensus to Proof-of-Stake*, Paris, TTD `58750000000000000000000`, block 15,537,394), EIP-4399 (*Supplant DIFFICULTY opcode with PREVRANDAO*), EIP-779 (*Hardfork Meta: DAO Fork*, block 1,920,000), EIP-155 (*Simple replay attack protection*), Ethereum Consensus & Execution Specifications (`specs.ethereum.foundation`).
- **Monero:** Monero Technical Specifications (`docs.getmonero.org/technical-specs/`), `monero-project/monero` (`src/hardforks/hardforks.cpp`), Monero Project *A note on scheduled protocol upgrades* (2020-09-01), RandomX specification.
- **Bitcoin:** BIP-66 (*Strict DER signatures*, block 363,725; bitcoin.org SPV-mining alert 2015-07-04), Bitcoin Core 0.12.0 release notes (`libsecp256k1` migration), BIP-141/143/144/147 (*Segregated Witness*, block 481,824), BIP-173 (*Bech32*), BIP-340 (*Schnorr Signatures for secp256k1*), BIP-341 (*Taproot*, block 709,632), BIP-342 (*Tapscript*), BIP-350 (*Bech32m*).
- **Zcash:** ZIP 143 / ZIP 243 (*Transaction Signature Validation*), ZIP 200 (*Network Upgrade Mechanism*), ZIP 201 (*Peer Management for Overwinter*, block 347,500), ZIP 202 (*Version 3 Transaction Format*), ZIP 203 (*Transaction Expiry*), ZIP 205 (*Deployment of Sapling*, block 419,200), ZIP 209 (*Prohibit Out-of-Range Chain Value Pool Balances*), ZIP 211 (*Disabling Addition of New Value to Sprout*), ZIP 224 (*Orchard Shielded Protocol*), ZIP 225 (*Version 5 Transaction Format*), ZIP 252 (*Deployment of NU5*, block 1,687,104), Electric Coin Company disclosure on CVE-2019-7167 (BCTV14 soundness remediation, 2019-02-05).
- **Cryptographic Standards & Additional Cases:** NIST FIPS 202 (*SHA-3 Standard*, 2015), NIST FIPS 204 (*ML-DSA*, August 13, 2024), NIST FIPS 205 (*SLH-DSA*, August 13, 2024), IETF RFC 8032 (*EdDSA: Ed25519*), IETF RFC 8391 (*XMSS: eXtended Merkle Signature Scheme*), SLIP-0010 (*Universal private key derivation from master private key*), Heilman et al. / MIT DCI (*Cryptanalysis of Curl-P and Other Attacks on the IOTA Cryptocurrency*, IACR ToSC 2020 & 2017 disclosure), IOTA TIP-17 (*Wotsicide* / Chrysalis Ed25519 migration, 2021).
