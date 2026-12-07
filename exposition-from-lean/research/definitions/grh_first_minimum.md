---
type: definition
title: "First minimum of the base lattice capped at one"
status: draft
depends_on: [grh_arch_coords, grh_base_lattice, grh_space_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.firstMinimum"
  module: "Lib.Adelic.Reduction.MinkowskiSecond"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/MinkowskiSecond.lean"
  lines: "76-77"
  statement_hash: "28361192b370"
  proof_hash: "a02c82b8d1cc"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding $`\Phi_w\colon E\to\mathbb C`$ inducing each infinite place $`w`$. Let $`n`$ be a finite index set and $`s\colon n\to\mathbb Z^\times`$. Write $`V_E^\infty`$ for the set of infinite places of $`E`$ and $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ for its adelic ring. A [Hermitian space with a chosen adelic point](grh_space_2.md) $`V`$ for $`(E,n,s)`$ consists of a matrix $`J\in\mathrm{Mat}_{n\times n}(E)`$ and a point $`x\in\mathrm{GL}_n(\mathbb A_E)`$ satisfying $`x^H\iota(J)x=J_{s,\mathbb A}`$. Here $`H`$ denotes conjugate transpose, $`\iota`$ is the diagonal adelic embedding given by $`\Phi_w`$ at each infinite place and the canonical embedding into the finite adeles, and $`\iota(J)`$ is obtained entrywise. The [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity matrix at the finite places.

For $`y\in E^n`$, put $`z=x^{-1}\iota(y)`$, with $`\iota`$ applied coordinatewise. The [base lattice](grh_base_lattice.md) $`L_V`$ is the additive subgroup of $`E^n`$ consisting of those $`y`$ for which the finite adelic component of every coordinate of $`z`$ is integral at every finite place. The additive map of [archimedean coordinates](grh_arch_coords.md) $`y\mapsto(x^{-1}y)_\infty`$, from $`E^n`$ to $`\mathbb C^{V_E^\infty\times n}`$, sends $`y`$ to the vector whose $`(w,i)`$ coordinate is the component of $`z_i`$ at $`w`$. Equip the target with its Euclidean $`\ell^2`$ norm.

We write $`\lambda_V`$ for the real-valued first minimum capped at one, defined by

```math
\lambda_V=\inf\Bigl(\{1\}\cup\{\|(x^{-1}y)_\infty\|_2 : y\in L_V,\ y\ne 0\}\Bigr).
```

The set under the infimum contains $`1`$ and is bounded below by $`0`$. If $`L_V`$ has no nonzero vector, the value is $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/MinkowskiSecond.lean#L76-L77)

```lean
/-- The first minimum of the lattice of V, cut off at 1: the infimum of 1 and the lengths
(`Space.archCoords`) of the nonzero lattice vectors. -/
noncomputable def Space.firstMinimum :=
  sInf (insert 1 ((‖V.archCoords ·‖) '' {y ∈ V.baseLattice | y ≠ 0}))
```
