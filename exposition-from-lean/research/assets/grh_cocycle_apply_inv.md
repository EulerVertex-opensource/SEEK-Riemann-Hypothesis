---
type: lemma
title: "Value of an additive cocycle at an inverse"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_embedded_number_field]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "cocycle_apply_inv"
  module: "Lib.ClassField.GaloisCohomology.TameCocycles"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GaloisCohomology/TameCocycles.lean"
  lines: "36-37"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb{Q}`$ and let $`E`$ be a number field with a chosen embedding into $`\Omega`$, so that $`E`$ is an [embedded number field](../definitions/grh_embedded_number_field.md). Let $`O`$ be a commutative ring, $`n`$ a finite index type, and $`B`$ an $`O`$-module whose underlying additive structure is an abelian group. Let $`\rho \colon \mathrm{Gal}(\Omega/E) \to M_n(O)`$ be a unit-preserving monoid homomorphism, where $`M_n(O)`$ is the monoid of square matrices over $`O`$ with rows and columns indexed by $`n`$.

Let $`c \colon \mathrm{Gal}(\Omega/E) \to B^n`$ satisfy the $`1`$-cocycle relation $`c(gh) = c(g) + \rho(g) \cdot c(h)`$ for all $`g, h`$, where the dot denotes the matrix action on $`B^n`$. Then for every $`g`$,

```math
c(g^{-1}) = -\left(\rho(g^{-1}) \cdot c(g)\right).
```

## Proof

Setting $`g = h = 1`$ in the cocycle relation gives $`c(1) = c(1) + \rho(1) \cdot c(1) = c(1) + c(1)`$, so $`c(1) = 0`$. Then $`0 = c(1) = c(g^{-1} g) = c(g^{-1}) + \rho(g^{-1}) \cdot c(g)`$, which gives $`c(g^{-1}) = -(\rho(g^{-1}) \cdot c(g))`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GaloisCohomology/TameCocycles.lean#L36-L37)

```lean
lemma cocycle_apply_inv g :
  c g⁻¹ = -(ρ g⁻¹ • c g) := by simpa [eq_neg_iff_add_eq_zero, ← hc] using hc 1 1
```
