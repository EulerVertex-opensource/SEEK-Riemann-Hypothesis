---
type: lemma
title: "The CM lattice invariant $a_1$ is $p$-adically integral"
status: draft
source:
  kind: note
depends_on: [grh_norm_disc_eq_one]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CMLattice.norm_a₁_le_one"
  module: "Lib.CM.LocalHeight.IntegralParameter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/LocalHeight/IntegralParameter.lean"
  lines: "153-154"
  statement_hash: "c0b7b8a80283"
  proof_hash: "74dbb83a0664"
---

## Statement

Let $`d`$ be a natural prime with $`d\equiv 7\pmod 8`$, and let $`C`$ be a CM lattice of parameter $`d`$ with complex invariant $`a_1(C)`$. For every natural prime $`p`$ and every choice of a unital ring homomorphism $`\iota_p\colon\mathbb C\to\mathbb C_p`$, one has
```math
\bigl|\iota_p(a_1(C))\bigr|_p\le 1.
```

## Proof

Put $`u=\iota_p(a_1(C))`$. Then $`|u^4-64|_p=1`$ because the CM discriminant has $`p`$-adic norm one, and $`|64|_p\le1`$, so the ultrametric inequality gives $`|u|_p^4\le\max\{|u^4-64|_p,|64|_p\}=1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/LocalHeight/IntegralParameter.lean#L153-L154)

```lean
/-- For d a prime ≡ 7 mod 8, a CM lattice and any embedding ι: ℂ → ℂ_p, the invariant a₁ is
p-adically integral: |ι(a₁)| ≤ 1. -/
lemma CMLattice.norm_a₁_le_one : ‖ιₚ C.a₁‖ ≤ 1 := by
    simpa using Valued.integer.mem_iff.1 (add_mem (C.norm_disc_eq_one _).le (ofNat_mem _ 64))
```
