---
type: lemma
title: "Lower bounds for the first minimum capped at one"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_first_minimum, grh_base_lattice, grh_arch_coords, grh_cm_type_2, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.le_firstMinimum_iff"
  module: "Lib.Adelic.Reduction.FirstMinimum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/FirstMinimum.lean"
  lines: "30-31"
  statement_hash: "11453ec40f6c"
  proof_hash: "185687cb9c7b"
---

## Statement

Let $`E`$ be a CM number field equipped with a [CM type structure](../definitions/grh_cm_type_2.md): for each infinite place $`w`$, a chosen complex embedding inducing $`w`$. Let $`I`$ be a finite index set, let $`s\colon I\to\mathbb Z^\times`$, and let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) over $`E`$ with sign pattern $`s`$. Thus $`J`$ is an $`I\times I`$ matrix over $`E`$, $`x`$ is an invertible $`I\times I`$ matrix over the adele ring of $`E`$, and $`x^*Jx`$, with $`J`$ embedded entrywise in the adeles and $`x^*`$ the adelic conjugate transpose, is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. The adelic embedding uses the chosen embeddings at infinity and the canonical embedding into the finite adeles.

For $`y\in E^I`$, let $`(x^{-1}y)_\infty`$ be the tuple of [archimedean coordinates](../definitions/grh_arch_coords.md) of $`x^{-1}y`$, indexed by the infinite places and $`I`$ and equipped with the Euclidean norm. Let $`L_V\subseteq E^I`$ be the [base lattice](../definitions/grh_base_lattice.md), consisting of those $`y`$ for which every coordinate of $`x^{-1}y`$ is integral at every finite place. The [capped first minimum](../definitions/grh_first_minimum.md) is

```math
\lambda_V=\inf\bigl(\{1\}\cup\{\|(x^{-1}y)_\infty\|_2\mid y\in L_V,\ y\ne 0\}\bigr).
```

For every $`\ell\in\mathbb R`$,

```math
\ell\le\lambda_V\quad\Longleftrightarrow\quad
\ell\le 1\ \text{ and }\ \forall y\in L_V,\; y\ne 0\implies \ell\le\|(x^{-1}y)_\infty\|_2.
```

## Proof

This is the greatest-lower-bound property of the infimum of the set $`\{1\}\cup\{\|(x^{-1}y)_\infty\|_2\mid y\in L_V,\ y\ne0\}`$, which is nonempty and bounded below by $`0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/FirstMinimum.lean#L30-L31)

```lean
lemma le_firstMinimum_iff {l} : l ≤ V.firstMinimum ↔ l ≤ 1 ∧ ∀ y ∈ V.baseLattice, y ≠ 0 →
  l ≤ ‖V.archCoords y‖ := (le_csInf_iff ⟨0, by aesop_cat⟩ (by simp)).trans (by grind)
```
