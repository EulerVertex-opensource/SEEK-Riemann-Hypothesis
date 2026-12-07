---
type: lemma
title: "The Weyl gauge unit ball at an element integral above p"
status: draft
source:
  kind: note
depends_on: [grh_weyl_gauge_mul]
uses_definitions: [grh_weyl_gauge, grh_weyl_rep, grh_weyl_index]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "weylGauge_le_one_iff"
  module: "Lib.Adelic.CuspForms.ClassReps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/ClassReps.lean"
  lines: "44-46"
  statement_hash: "d65bf6feaf52"
  proof_hash: "409b38b75b2a"
---

## Statement

Let $`E`$ be a field equipped with a CM type, let $`n`$ be a finite index set, and let $`p`$ be a prime natural number. Fix a $`p`$-adic place of $`\mathbb C`$, that is, an embedding $`\iota_p:\mathbb C\to\mathbb C_p`$. Let $`\kappa:V_E^\infty\to\mathbb N\to\mathbb N`$ and $`e:V_E^\infty\to\mathbb Z`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$. Write $`I=I_{n,\kappa}`$ for the [Weyl index set](../definitions/grh_weyl_index.md), the coordinate index set of the Weyl representation.

For every $`\xi:I\to\mathbb C`$ and every $`k\in G_f(E,n)`$ satisfying $`k\in K_p`$,
```math
\lVert\xi\rVert_{\iota_p,k}\leq 1
\quad\Longleftrightarrow\quad
\forall i\in I,\ \|\iota_p(\xi(i))\|\leq 1.
```
Here $`G_f(E,n)`$ is the finite adelic unitary group for the identity matrix, and $`K_p`$ is the level subgroup integral above $`p`$, defined by requiring that the component $`k_w`$ of $`k`$ at $`w`$ belong to the [integral general linear subgroup](../definitions/grh_kw.md) $`K_w`$ for every finite place $`w`$ whose prime ideal contains $`p`$. The [Weyl gauge](../definitions/grh_weyl_gauge.md) is
```math
\lVert\xi\rVert_{\iota_p,g}
=
\left\|\rho_{\kappa,e}\!\left(
\bigl(\hat\sigma_\tau(g^{-1})\bigr)_\tau
\right)(\iota_p\circ\xi)\right\|,
```
where $`\sigma_\tau=\iota_p\circ\overline\Phi_\tau`$ is the weight embedding at $`\tau`$, its extension to the finite adeles $`\hat\sigma_\tau`$ is applied entrywise, $`\rho_{\kappa,e}`$ is the [Weyl representation](../definitions/grh_weyl_rep.md), and the vector norm is the finite coordinate supremum norm.

## Proof

By right invariance of the gauge under elements of $`K_p`$, $`\lVert\xi\rVert_{\iota_p,k}=\lVert\xi\rVert_{\iota_p,1}`$, which is the supremum norm of $`\iota_p\circ\xi`$ since $`\rho_{\kappa,e}`$ sends the identity to the identity matrix. A supremum norm over the finite set $`I`$ is at most $`1`$ exactly when every coordinate is (the empty case being vacuous).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/ClassReps.lean#L44-L46)

```lean
lemma weylGauge_le_one_iff ξ (hk : k ∈ integralAbove n p) : weylGauge κ e k ξ ≤ 1 ↔
  ∀ i, ‖ιₚ (ξ i)‖ ≤ 1 := by
  rw [← one_mul k, weylGauge_mul _ hk]; simp [weylGauge, weylRep, pi_norm_le_iff_of_nonneg]
```
