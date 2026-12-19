# Parity and frequency of indices giving five in Bryle Morga's recursion

**Authors:** Haobo Ma, Wenlin Zhang

We answer Bryle Morga's parity question in OEIS A374911 (revision 26, penultimate comment) by showing that the least odd prime factor forces every index giving five to be divisible by four. For each fixed odd part we determine exactly which exponents of two work. Whenever one works, the successful exponents recur periodically after a finite initial segment, with an explicit positive frequency.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25417435](https://doi.org/10.5281/zenodo.25417435)
- Concept DOI: [https://doi.org/10.5281/zenodo.25417434](https://doi.org/10.5281/zenodo.25417434)
- License: CC-BY-4.0
- Version: 1
- Mathesis record: [oeis-a374911-value-five-parity](https://mathesis-omega-research.apps.chrono-ai.fun/papers/oeis-a374911-value-five-parity?version=1)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Parity and frequency of indices giving five in Bryle Morga's recursion. Mathesis, version 1. https://doi.org/10.5281/zenodo.25417435

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/249a2bca7203560af182ff16b01b1d69b21aad8b/D5/S3/Arith/Congruence/PowerResidueRecursionFive.lean) | No public receipt |
| Lemma (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/249a2bca7203560af182ff16b01b1d69b21aad8b/D5/S3/Arith/Congruence/PowerResidueRecursionFive.lean) | No public receipt |
| Theorem (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/249a2bca7203560af182ff16b01b1d69b21aad8b/D5/S3/Arith/Congruence/PowerResidueRecursionFive.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/249a2bca7203560af182ff16b01b1d69b21aad8b/D5/S3/Arith/Congruence/PowerResidueRecursionFive.lean) | No public receipt |
| Corollary (s5) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/249a2bca7203560af182ff16b01b1d69b21aad8b/D5/S3/Arith/Congruence/PowerResidueRecursionFive.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
