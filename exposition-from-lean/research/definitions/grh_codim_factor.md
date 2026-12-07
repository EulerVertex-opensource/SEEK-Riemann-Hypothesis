---
type: definition
title: "Codimension factor of the filling data"
status: draft
depends_on: [grh_filling_g, grh_shape_k, grh_tail_scale, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.codimFactor"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "296-296"
  statement_hash: "f27b908690a5"
  proof_hash: "7ceef17aacc6"
uses_definitions: [grh_num_inf_places]
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. For a [filling datum](grh_filling_2.md) $`S`$ for $`E`$ and $`\mathfrak s`$, let $`b\in\mathbb R`$ be its real scale, let $`g_0,g_1\in\mathbb N`$ be its level primes, and let $`g=g_0g_1`$ be [their product](grh_filling_g.md). Write $`k=|\kappa|`$ for the [number of indices](grh_shape_k.md) of $`\mathfrak s`$ and $`f=\#\mathrm{Inf}(E)`$ for the number of infinite places of $`E`$. The [tail scale](grh_tail_scale.md) is $`\tau=\tau_S=b^{kf/4}`$, with the exponent evaluated in $`\mathbb R`$.

The codimension factor is the real number, denoted $`(b/g)^{kf}\,2\tau^2`$,

```math
\left(\frac{b}{g}\right)^{kf}\bigl(2\tau^2\bigr).
```

Here $`g`$ is viewed as a real number in the quotient, and the outer exponent $`kf`$ is a natural number. The filling data ensure $`b\ge 1000`$ and that both $`g_i`$ are prime, so the factor can equivalently be written as $`2\tau^6/g^{kf}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L296-L296)

```lean
/-- The real number 2τ⁶/g^(kf), with τ = b^(kf/4), k = |κ| and f the number of infinite places
of E. -/
abbrev codimFactor := (S.b / S.g) ^ (𝔰.k * numInfPlaces E) * (2 * S.tailScale ^ 2)
```
