---
type: lemma
title: "Ultrametric bound for the p-adic Weyl gauge of a finite sum"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_weyl_gauge, grh_weyl_rep]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "weylGauge_sum_le"
  module: "Lib.Adelic.CuspForms.ClassReps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/ClassReps.lean"
  lines: "48-50"
  statement_hash: "4260a3207f90"
  proof_hash: "bf0c1d695fd6"
---

## Statement

Fix the ambient data: a CM field $`E`$ with CM type, a finite index set $`n`$, weight data $`\kappa`$ and $`e`$, a prime $`p`$, a $`p`$-adic place of $`\mathbb C`$ (a ring map $`\iota_p:\mathbb{C}\to\mathbb{C}_p`$), and $`g\in G_f(E,n)`$. Write

```math
M_g := \rho_{\kappa,e}\Big(\big(\hat\sigma_\tau(g^{-1})\big)_\tau\Big),
```

where $`\rho_{\kappa,e}`$ is the [Weyl representation](../definitions/grh_weyl_rep.md), $`\sigma_\tau=\iota_p\circ\overline\Phi_\tau`$ is the weight embedding at $`\tau`$, and its extension to the finite adeles $`\hat\sigma_\tau`$ is applied entrywise. This is a matrix over $`\mathbb{C}_p`$ indexed by the index set $`I=I_{n,\kappa}`$ of the Schur/Weyl module. For $`\xi:I\to\mathbb C`$, the [Weyl gauge](../definitions/grh_weyl_gauge.md) is

```math
\lVert\xi\rVert_{\iota_p,g}=\big\|M_g\,(\iota_p\circ\xi)\big\|,
```

where $`\|\cdot\|`$ is the sup norm on $`\mathbb{C}_p^{I}`$.

Claim. Let $`\alpha`$ be any set, $`s\subseteq\alpha`$ a finite subset, $`C\in\mathbb{R}`$, and $`f:\alpha\to\mathbb C^I`$. If $`0\le C`$ and $`\lVert f(a)\rVert_{\iota_p,g}\le C`$ for every $`a\in s`$, then

```math
\Big\lVert\sum_{a\in s} f(a)\Big\rVert_{\iota_p,g}\le C .
```

## Proof

Since $`\iota_p`$ is additive and $`M_g`$ is linear, the vector defining the gauge of $`\sum_{a\in s}f(a)`$ is the sum of the vectors defining the gauges of the $`f(a)`$. The supremum norm on $`\mathbb C_p^I`$ is ultrametric, so by induction on $`s`$ the norm of the sum is at most $`C`$, the empty sum having norm $`0\le C`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/ClassReps.lean#L48-L50)

```lean
lemma weylGauge_sum_le : 0 ≤ C → (∀ a ∈ s, weylGauge κ e g (f a) ≤ C) →
  weylGauge κ e g (∑ a ∈ s, f a) ≤ C := by
  simp_all [weylGauge, comp_def, ← s.sum_fn, mulVec_sum, norm_sum_le_of_forall_le_of_nonneg]
```
