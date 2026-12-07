---
type: lemma
title: "The capped first minimum is at most the length of every nonzero lattice vector"
status: draft
source:
  kind: note
depends_on: [grh_le_first_minimum_iff]
uses_definitions: [grh_base_lattice, grh_first_minimum, grh_arch_coords, grh_cm_type_2, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.firstMinimum_le"
  module: "Lib.Adelic.Reduction.FirstMinimum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/FirstMinimum.lean"
  lines: "33-34"
  statement_hash: "6ba05d1c17a2"
  proof_hash: "2008e6998a53"
---

## Statement

Let $`E`$ be a CM number field equipped with a [CM type structure](../definitions/grh_cm_type_2.md), a choice of complex embedding inducing each infinite place. Let $`I`$ be a finite index set, let $`s\colon I\to\mathbb Z^\times`$, and let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,I,s)`$. Thus $`J`$ is an $`I\times I`$ matrix over $`E`$, $`x\in\mathrm{GL}_I(\mathbb A_E)`$, and $`x^*J_{\mathbb A}x`$ equals $`\mathrm{diag}(s)`$ at every infinite place and the identity at every finite place. Here $`J_{\mathbb A}`$ is the entrywise diagonal adelic image of $`J`$, and $`x^*`$ is the adelic conjugate transpose.

For $`y\in E^I`$, let $`y_{\mathbb A}`$ be its diagonal adelic image and let $`(x^{-1}y)_\infty`$ be the array of [archimedean coordinates](../definitions/grh_arch_coords.md) of $`x^{-1}y_{\mathbb A}`$, indexed by the infinite places of $`E`$ and by $`I`$, with the Euclidean norm $`\|\cdot\|_2`$. Write $`L_V`$ for the [base lattice](../definitions/grh_base_lattice.md), the additive subgroup of vectors $`y\in E^I`$ for which $`x^{-1}y_{\mathbb A}`$ is integral in every coordinate at every finite place. The [first minimum capped at one](../definitions/grh_first_minimum.md) is
```math
\lambda_V=\inf\bigl(\{1\}\cup\{\|(x^{-1}z)_\infty\|_2\mid z\in L_V,\ z\ne 0\}\bigr).
```
For every $`y\in E^I`$, if $`y\in L_V`$ and $`y\ne 0`$, then $`\lambda_V\le\|(x^{-1}y)_\infty\|_2`$.

## Proof

The number $`\lambda_V`$ is the infimum of a set of reals that is bounded below by $`0`$ and contains $`\|(x^{-1}y)_\infty\|_2`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/FirstMinimum.lean#L33-L34)

```lean
lemma firstMinimum_le {y} : y ∈ V.baseLattice → y ≠ 0 → V.firstMinimum ≤ ‖V.archCoords y‖ :=
  (le_firstMinimum_iff.1 le_rfl).2 y
```
