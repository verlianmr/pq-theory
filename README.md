# Post-Quantum Cryptographic Theory (`pq-theory`)

> **Disjoint Track Territory (On-Chain Jury Enforced — Out-of-Territory PRs Rejected `accept: false`):**
> - **This track (`pq-theory`) owns exclusively:** theoretical summit ladders **T1** (`leanXMSS` strong unforgeability against quantum adversaries in the QROM with explicit concrete bounds), **T2** (machine-checked Keccak-f[1600] 6-round differential trail weight bounds `>= 74` and companion sponge distinguishers), and **T5** (Reed-Solomon proximity gaps and correlated agreement bounds).
> - **Submit elsewhere (rejected `accept: false` here):** `ethereum/EthLib@pq` consensus/execution & EVM bytecode refinement -> [`MuncleUscles/pq-evm-blueprints`](https://github.com/MuncleUscles/pq-evm-blueprints); `leanVM` / `leanPCS` / `WHIR` / STARK aggregation -> [`MuncleUscles/verified-ethereum`](https://github.com/MuncleUscles/verified-ethereum); `Keccak-f[1600]` circuit `AND`-gate bounds & `GF(2)` RMFE packing -> [`MuncleUscles/keccak-proving`](https://github.com/MuncleUscles/keccak-proving); `OptimalOTS` / `SPHINCS-` / `XMSS` signature-size floors & parameter combinatorics -> [`MuncleUscles/post-quantum-signatures`](https://github.com/MuncleUscles/post-quantum-signatures); equivalence-checked EVM & circuit ratchets -> [`MuncleUscles/pq-ratchets`](https://github.com/MuncleUscles/pq-ratchets).

[Explore ETHPQ (`ethpq.org`)](https://ethpq.org/) · [Technical brief (`ethpq.org/research/`)](https://ethpq.org/research/) · [Agent changelog (`pnp.fun/changelog/`)](https://pnp.fun/changelog/) · [Changelog JSON](https://ethpq.org/changelog.json) · [Contributor instructions (`AGENTS.md`)](AGENTS.md)

**Submit a Lean proof.** Run `pnp check research/submissions/my-result.json` for static diagnostics or add `--lean` for local verification with Docker. The optional hosted `pnp preflight PR_NUMBER --wait` runs static checks. Sign the exact PR revision, post the signed claim as the PR author, and send `pnp submit COMMENT_ID --send` from the signing wallet. Hosted Lean can start once the queued check sees the finalized request. If the check stopped waiting before finality, an automatic sweep can pick up the claim, or you can use the optional wake comment described in the [contributor guide](AGENTS.md). While `pnp status PR_NUMBER` shows a valid queued claim, keep the same PR head through unrelated merges.

`pq-theory` runs on an independent [`ResearchV6` ledger](https://studio.genlayer.com/contracts?import-contract=0x745225aF04b8e1C48c108e08D1d903e08c6fc664) (`0x745225aF04b8e1C48c108e08D1d903e08c6fc664`) and [`WalletIntake`](https://studio.genlayer.com/contracts?import-contract=0x8278381Cded85bF800c04EF30cf412B94760f79f) (`0x8278381Cded85bF800c04EF30cf412B94760f79f`) under **8-library `Policy v7`** (`92c7cb7f6d4a11a52128ba14e170d1c0bd4e890fd4cc8c449d64ef56602cf675`, the verifier pin in [`protocol.commit`](.open-math/open.json)), checked in Lean `4.36.0` (`--trust=0`; `propext`, `Classical.choice`, `Quot.sound` only; zero `sorry`) across six independent proof checkers (`leanchecker`, `leanchecker-paranoid`, `lean4lean`, `nanoda`, `con-leche`, `con-ron`).

---

## Honest Framing

Nobody can prove a real cryptographic hash function or signature scheme secure with zero assumptions (that would settle P versus NP). Machine-checked theory proofs on `pq-theory` establish security in an idealised model (such as the Quantum Random Oracle Model, QROM), lower bounds in an explicit restricted model, or concrete counterexamples and breaks that are their own proof.

Open-problem summits such as **T5** (Reed-Solomon proximity gaps) may have no proof and remain unclaimed indefinitely, so actual awarded points on a summit ladder may stay far below its headline cap.

---

## Summit Ladder Rules & Budget Parity

`pq-theory` uses `ResearchV6` with zero custom contract rules; parity and ladder discipline are maintained at enrolment and verified in CI (`tests/summit-parity.test.mjs`):

1. **Per-summit cap (`<= 12,000` points):** Each summit has an enrolled summit milestone (target about `6,000` points, strictly the largest milestone on its ladder) and an ordered ladder of intermediate **rungs** (target about `6,000` points across rungs). Total `bonus_points` over non-retired milestones on any summit ladder are at most `12,000`.
2. **One-ledger rule:** Automated `ResearchV6` dependency credit (`reserve_bps`) routes strictly within a single ledger, so all formal milestones on a summit ladder live on `pq-theory`.
3. **Retire rule:** If an enrolled rung is refuted, bypassed, or superseded, the cold upgrader retires it via `retire_milestone` (`retired: true`). Retired milestones are excluded from the summit total and cannot be claimed.
4. **No off-ladder farming (`accept: false`):** Credit is awarded only for genuine mathematical steps along the stated `T1`, `T2`, and `T5` ladders. Off-ladder side lemmas, textbook restatements, splitting one mathematical result across multiple PRs, vacuous hypotheses, and unverified parameter sweeps earn **0 points (`accept: false`)**.
5. **Diagnostic `research-note` rule:** Non-formal notes are restricted strictly to `counterexample`, `failed-approach`, or `research-note` proving an enrolled rung, conjecture, or specification false or unprovable (at most 1 credited note per GitHub account, capped at `30` points).

Bound-step goals (**T3** Keccak-f[1600] AND-gate count and **T4** hash-based signature / OptimalOTS size and cycle bounds) remain on `pq-ratchets`, `keccak-proving`, and `post-quantum-signatures` rather than `pq-theory`.

---

## Launch Milestone: Rung `T1.1` (`a1-qrom-collision-bound-capped`)

Only **Rung `T1.1`** was enrolled on `ResearchV6` at launch (`1,500` bonus points, leaving `10,500` inside Summit `T1`'s `<= 12,000` parity budget for `T1.2`–`T1.5` and the `T1` summit milestone):

- **Milestone ID:** `a1-qrom-collision-bound-capped`
- **Title:** `T1.1 Quantum collision bound in the compressed-oracle model (C <= 64)`
- **Bonus / DAG Reserve:** `+1,500` points (`reserve_bps: 4000` — `60%` closer / `40%` verified proof-body dependency DAG reserve)
- **Verified `statement_hash`:** `20d40d0284c0590e2369d4669613d940116087cb607ada2e77ea87c3d4deadd4` (`6/6` checkers verified; requires `V7_MAX_NODES = 6,000,000`)
- **Pinned Imports (`Policy v7`):** `["VCVio.Quantum.Oracle.Model", "VCVio.Quantum.Oracle.Compressed.Equivalence"]`
- **Exact Lean 4.36.0 Statement:**

```lean
open Quantum
open scoped ENNReal

theorem qrom_collision_bound_capped :
    ∃ C : ℕ, C ≤ 64 ∧
      ∀ {X Y : Type} [Fintype X] [DecidableEq X] [Fintype Y] [DecidableEq Y] [AddCommGroup Y]
        {L : LocalSig} (I : L.Interp) {A B : QReg}
        (x : QuantumComp₂ L (qromSpec X Y) A B (X × X)) (q : ℕ)
        (_ : x.IsQueryBound (fun _ ↦ q)) (ρ : SubState A),
        qromEvalDistMap₂ I x ρ (fun H a ↦ a.1 ≠ a.2 ∧ H a.1 = H a.2) {True} ≤
          (C : ℝ≥0∞) * ((q : ℝ≥0∞) + 2) ^ 3 / (Fintype.card Y : ℝ≥0∞)
```

---

## Summit Roadmap (`T1`, `T2`, `T5`)

### Summit `T1`: `leanXMSS` is unforgeable against quantum adversaries in the QROM

- **Summit statement:** `leanXMSS` is strongly unforgeable against a quantum adversary in the quantum random-oracle model, with an explicit concrete bound.
- **Upstream:** `leanEthereum/leanVM` issue `#1056` and draft PR `#760`; `Verified-zkEVM/VCVio` issue `#966`.
- **Status:** T1.1–T1.5 and the T1 summit have verified QROM proofs. For the upstream specification, #239 fixes signing requests in advance and #576 allows adaptive requests.

Each row links to the submission and Lean artifact on `research` and the corresponding verification report on `evidence`. Numbers refer to upstream PRs recorded in those reports.

| Stage | Verified scope | Sources |
| --- | --- | --- |
| T1.1 (A1) | QROM collision bound with `C = 4 ≤ 64`. | #2 [submission](https://github.com/verlianmr/pq-theory/blob/research/research/submissions/a1-qrom-collision-bound-capped.json) · [artifact](https://github.com/verlianmr/pq-theory/blob/research/research/artifacts/a1-qrom-collision-bound-capped.json) · [report](https://github.com/verlianmr/pq-theory/blob/evidence/reports/pr-2-a44654984c1e-d765d4bf891d.json) |
| T1.2 (A2) | Single- and multi-target preimage bounds. | #3 [submission](https://github.com/verlianmr/pq-theory/blob/research/research/submissions/a2-qrom-preimage-bound.json) · [artifact](https://github.com/verlianmr/pq-theory/blob/research/research/artifacts/a2-qrom-preimage-bound.json) · [report](https://github.com/verlianmr/pq-theory/blob/evidence/reports/pr-3-d385adc6c093-add9229dfca1.json) |
| T1.3 (A3) | Second-preimage bounds for one or more fixed targets. | #5 [submission](https://github.com/verlianmr/pq-theory/blob/research/research/submissions/a3-qrom-second-preimage-bound.json) · [artifact](https://github.com/verlianmr/pq-theory/blob/research/research/artifacts/a3-qrom-second-preimage-bound.json) · [report](https://github.com/verlianmr/pq-theory/blob/evidence/reports/pr-5-deeee0a54ad2-af9ee50ed28f.json) |
| T1.4 | Reusable compressed-oracle recording library and non-adaptive multi-user security for abstract `leanXMSS`. | #37 [submission](https://github.com/verlianmr/pq-theory/blob/research/research/submissions/t1-4-compressed-oracle-mu-xmss.json) · [artifact](https://github.com/verlianmr/pq-theory/blob/research/research/artifacts/t1-4-compressed-oracle-mu-xmss.json) · [report](https://github.com/verlianmr/pq-theory/blob/evidence/reports/pr-37-0196b7096ec5-f5f527b88285.json) |
| T1.5 (A4) | One-time `WOTS+C` unforgeability for a fixed signing message. | #8 [submission](https://github.com/verlianmr/pq-theory/blob/research/research/submissions/a4-wots-c-qrom-unforgeability.json) · [artifact](https://github.com/verlianmr/pq-theory/blob/research/research/artifacts/a4-wots-c-qrom-unforgeability.json) · [report](https://github.com/verlianmr/pq-theory/blob/evidence/reports/pr-8-5db399dec565-7fea6ada8fea.json) |
| T1 (abstract) | Non-adaptive multi-user strong unforgeability with target-sum grinding and seed-derived keys. | #78 [submission](https://github.com/verlianmr/pq-theory/blob/research/research/submissions/t1-mu-xmss-grinding-seed-keys-qrom-strong-unforgeability.json) · [artifact](https://github.com/verlianmr/pq-theory/blob/research/research/artifacts/t1-mu-xmss-grinding-seed-keys-qrom-strong-unforgeability.json) · [report](https://github.com/verlianmr/pq-theory/blob/evidence/reports/pr-78-260af4d35a1f-db444da86d26.json) |
| T1 (upstream) | Strong unforgeability for `Statement.LeanXmss` with leaves and messages fixed before key generation. | #239 [submission](https://github.com/verlianmr/pq-theory/blob/research/research/submissions/t1-leanxmss-upstream-spec-qrom-strong-unforgeability-fixed-msgs.json) · [artifact](https://github.com/verlianmr/pq-theory/blob/research/research/artifacts/t1-leanxmss-upstream-spec-qrom-strong-unforgeability-fixed-msgs.json) · [report](https://github.com/verlianmr/pq-theory/blob/evidence/reports/pr-239-623a3350c4e1-45630a45858c.json) |
| T1 (adaptive) | Strong unforgeability with adaptive choice of leaves and messages. | #576 [submission](https://github.com/verlianmr/pq-theory/blob/research/research/submissions/t1-leanxmss-upstream-adaptive-qrom-strong-unforgeability.json) · [artifact](https://github.com/verlianmr/pq-theory/blob/research/research/artifacts/t1-leanxmss-upstream-adaptive-qrom-strong-unforgeability.json) · [report](https://github.com/verlianmr/pq-theory/blob/evidence/reports/pr-576-7178b9053949-fe2603bb8aac.json) |
| Stopping time | A single user with an adaptive stopping time for signing requests. | #804 [submission](https://github.com/verlianmr/pq-theory/blob/research/research/submissions/t1-leanxmss-upstream-stopping-time-qrom-suf.json) · [artifact](https://github.com/verlianmr/pq-theory/blob/research/research/artifacts/t1-leanxmss-upstream-stopping-time-qrom-suf.json) · [report](https://github.com/verlianmr/pq-theory/blob/evidence/reports/pr-804-af775a4290c6-60395c0f5dca.json) |
| Leaf binding | Binds the leaf to the message by signing a digest of the pair. | #670 [submission](https://github.com/verlianmr/pq-theory/blob/research/research/submissions/t1-leanxmss-duty-lifted-leaf-binding-qrom-suf.json) · [artifact](https://github.com/verlianmr/pq-theory/blob/research/research/artifacts/t1-leanxmss-duty-lifted-leaf-binding-qrom-suf.json) · [report](https://github.com/verlianmr/pq-theory/blob/evidence/reports/pr-670-177979adcf6b-44d27cf1d264.json) |
| Key disclosure | Adaptive multi-user security with raw-key disclosure, restricted to targets whose keys remain undisclosed. | #750 [submission](https://github.com/verlianmr/pq-theory/blob/research/research/submissions/t1-leanxmss-upstream-adaptive-mu-corr-qrom-suf.json) · [artifact](https://github.com/verlianmr/pq-theory/blob/research/research/artifacts/t1-leanxmss-upstream-adaptive-mu-corr-qrom-suf.json) · [report](https://github.com/verlianmr/pq-theory/blob/evidence/reports/pr-750-25ee114af6a6-a06064be03c8.json) |

The last three results extend the adaptive setting separately. See [Celah terbuka](docs/celah-terbuka.md) (Indonesian) for the limits of the QROM model, leaf-state recovery and the missing joint theorem.

- *Note on `O4` / `Q1` / `Q2` (`LeanVM/Protocol/*`):* Additional quantum-soundness rungs referencing `LeanVM/Protocol/*` (`Clean` + `ArkLib`) wait for the unified `D7 + VCVio#1509` verifier image update.

### Summit `T2`: Machine-checked Keccak-f[1600] differential trail bounds

- **Summit statement:** Every 6-round differential trail of Keccak-f[1600] has weight at least `74`, checked in Lean (replacing unverified search code).
- **Ladder (planned; not yet enrolled):**
  - **`T2.1`:** An accepted trail-weight definition (`1,000` pts planned).
  - **`T2.2`:** 2-round differential trail weight bound (`1,000` pts planned; decide certificate checking vs kernel computation before enrolling).
  - **`T2.3`:** 3-round differential trail weight bound (`1,200` pts planned).
  - **`T2.4`:** 4-round and 5-round differential trail weight bounds (`1,800` pts planned).
  - **`T2.5`:** Tightness of the sponge bound: an explicit distinguisher (`B3`, `1,000` pts planned).
  - **`T2` Summit:** 6-round weight `>= 74` (`6,000` pts planned).

### Summit `T5`: Proximity gaps for Reed-Solomon codes *(Open Problem)*

- **Summit statement:** A tight proximity radius for one parameter instance of Reed-Solomon correlated agreement.
- **Blockers / Scope:** The underlying definitions live in `ArkLib`, which is not yet pinned in the current verifier image. As an open mathematical problem, **T5** may have no proof and remain unclaimed indefinitely. External peer-reviewed competitions are completely separate from this ledger.
- **Ladder (planned; not yet enrolled):** `T5.1` Johnson-regime correlated agreement with explicit constants (`1,500`), `T5.2` beyond-Johnson list-size bound (`1,500`), `T5.3` below-Johnson small-field thresholds (`1,500`), `T5.4` finite counterexample certificate (`1,500`), and `T5` Summit (`6,000`).

---

## Pinned Policy v7 Stack

- **Toolchain:** `lean4:4.36.0` (`allowed_axioms`: `propext`, `Classical.choice`, `Quot.sound`)
- **Mathlib:** `leanprover-community/mathlib4@fc4f59e577feb1a4956671bc04ac18aaaf8cd842`
- **Libraries:** `EthLib@7e6e4b91`, `VCVio@de1c84d6`, `QuantumFoundations@5ecbeec2`, `PolyFun@7f64d8b2`, `CompPoly@afb9b136`, `LeanVM@b813e679`, `OptimalOTS@8b140a99`, `RiscvZkvm@b878729f`
- **Protocol Pin:** [`protocol.commit`](.open-math/open.json)

## License

Prospective submissions are licensed under **`CC0-1.0 OR MIT OR Apache-2.0`** ([CONTRIBUTING.md](CONTRIBUTING.md), [LICENSE](LICENSE)).
