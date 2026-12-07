---
type: definition
title: "Head density of two families of units"
status: draft
depends_on: [grh_level_2, grh_shape_k, grh_place_2, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.headDensity"
  module: "New.RealPlace.LocalTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LocalTheorem.lean"
  lines: "32-33"
  statement_hash: "fa5154c1df88"
  proof_hash: "346bb730e416"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure-space structure, and a [place structure](grh_place_2.md) $`P`$. Write $`\mathrm{mod}_A\colon A\to[0,\infty]`$ for its multiplicative modulus. Let $`\iota`$ be a finite index set, let $`m\in\mathbb N`$, and let $`\mathfrak s`$ be a shape consisting of $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Write $`k=|\kappa|`$ for the [number of indices of the shape](grh_shape_k.md).

For any $`j\in\mathbb N`$, take a square matrix $`T`$ over $`A`$ indexed by $`\kappa\sqcup\{\ast\}`$, and assume that the [split Gram matrix](grh_split_gram.md) $`J_T`$ is Hermitian and invertible. This split Gram matrix has middle block $`T`$ and identity blocks pairing the two outer blocks of size $`\varrho`$. For families $`p,q\colon\mathbb N\to A^\times`$ and a [level](grh_level_2.md) $`F`$ for $`(\iota,T,m)`$, we write $`\kappa_j\in[0,\infty]`$ for the head density of $`p`$ and $`q`$, defined by

```math
\kappa_j
=\prod_{\substack{a\in\mathbb N\\a< j}}
\left(\mathrm{mod}_A\bigl(p(a)q(a)\bigr)^{1/2}\right)^{k+1+2\max\{\varrho-(a+1),0\}}.
```

The product of units is viewed in $`A`$ when applying the modulus. The inner power has real exponent $`1/2`$, and the outer power has a natural-number exponent with the subtraction truncated at zero. The empty product for $`j=0`$ is $`1`$. The formula is independent of the choice of $`F`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LocalTheorem.lean#L32-L33)

```lean
/-- For families of units p, q, the number κ_j = ∏_{a<j} md(p_a q_a)^{d_a/2} (a counted from 0),
where d_a = |κ| − 1 + 2(ϱ − a) for a < ϱ. -/
def Level.headDensity (_ : Level ι T m) :=
  ∏ a ∈ .range j, (P.md (p a * q a) ^ (2⁻¹ : ℝ)) ^ (𝔰.k + 1 + 2 * (𝔰.ϱ - (a + 1)))
```
