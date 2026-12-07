---
type: lemma
title: "Scaling the squared Weyl norm by a complex scalar"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_weyl_norm_sq, grh_weyl_index_fam, grh_std_tableau, grh_is_std_tableau_set, grh_weyl_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weylNormSq_smul"
  module: "Lib.GLn.Branching.BranchingVector"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/Branching/BranchingVector.lean"
  lines: "28-29"
  statement_hash: "0879ec46ee10"
  proof_hash: "39c6d181b68f"
---

## Statement

Let $`\Phi`$ be a finite set. For each $`\tau\in\Phi`$, let $`n_\tau`$ be a finite set, and let $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$ be any function. Let
```math
I_{n,\kappa}=\prod_{\tau\in\Phi}\mathcal T^{\mathrm{std}}(n_\tau,|n_\tau|,\kappa_\tau)
```
be the set of [families of chosen standard tableaux](../definitions/grh_weyl_index_fam.md), where each factor consists of the [chosen standard tableaux](../definitions/grh_std_tableau.md): the fillings in the finite set selected by Hilbert's $`\varepsilon`$-operator for the condition of being a [standard tableau set](../definitions/grh_is_std_tableau_set.md). Let $`G_{n,\kappa}`$ be the integer [Weyl Gram matrix](../definitions/grh_weyl_gram.md) indexed by $`I_{n,\kappa}\times I_{n,\kappa}`$, with its entries viewed in $`\mathbb C`$ in the formula
```math
\|\xi\|_{G_{n,\kappa}}^2=\mathrm{Re}\!\left(\sum_{i\in I_{n,\kappa}}\overline{\xi_i}\sum_{j\in I_{n,\kappa}}(G_{n,\kappa})_{ij}\xi_j\right)
```
for the [Weyl squared norm](../definitions/grh_weyl_norm_sq.md). For every $`\xi\colon I_{n,\kappa}\to\mathbb C`$ and every $`t\in\mathbb C`$, with $`(t\cdot\xi)_i=t\xi_i`$, one has
```math
\|t\cdot\xi\|_{G_{n,\kappa}}^2=|t|^2\,\|\xi\|_{G_{n,\kappa}}^2.
```

## Proof

The expression $`\sum_i\overline{\xi_i}\sum_j(G_{n,\kappa})_{ij}\xi_j`$ is conjugate-linear in the first and linear in the second occurrence of $`\xi`$, so replacing $`\xi`$ by $`t\cdot\xi`$ multiplies it by $`\overline t\,t=|t|^2`$. Taking real parts commutes with multiplication by the real number $`|t|^2`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/Branching/BranchingVector.lean#L28-L29)

```lean
lemma weylNormSq_smul (t : ℂ) :
  weylNormSq (t • ξ) = ‖t‖ ^ 2 * weylNormSq ξ := by simp [weylNormSq, ← mul_assoc, mul_conj', sq]
```
