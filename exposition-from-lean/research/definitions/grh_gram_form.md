---
type: definition
title: "Sesquilinear Gram form on Weyl coordinates"
status: draft
depends_on: [grh_weyl_index, grh_weyl_gram_over, grh_is_std_tableau_set, grh_weyl_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "gramForm"
  module: "Lib.GLn.SchurModule.WeightRepBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/WeightRepBasic.lean"
  lines: "47-48"
  statement_hash: "26f50ae805c6"
  proof_hash: "d8ab8d2b5784"
uses_definitions: []
---

## Statement

Let $`\Phi`$ and $`n`$ be finite sets, and let $`\kappa\colon\Phi\to\mathbb N\to\mathbb N`$ be arbitrary. Write $`N=\#n`$. For each $`\tau\in\Phi`$, a filling assigns an element of $`n`$ to each position $`(h,j,a)`$ with $`0\le h< N`$, $`0\le j<\kappa(\tau)(h)`$, and $`0\le a< h`$. Let $`S_\tau`$ be the finite set of these fillings chosen, by a fixed choice function, to be a [standard tableau set](grh_is_std_tableau_set.md) for $`(n,N,\kappa(\tau))`$ (arbitrary if none exists). Let $`I_{n,\kappa}=\prod_{\tau\in\Phi}S_\tau`$, the [Weyl index set](grh_weyl_index.md) of families choosing one filling at each $`\tau`$.

Let $`G^{\mathbb Z}`$ be the integer [Weyl Gram matrix](grh_weyl_gram.md) for the constant family of row sets $`\tau\mapsto n`$ and the column counts $`\kappa`$, with rows and columns indexed by $`I_{n,\kappa}`$. Write $`G_{n,\kappa}`$ for its image over $`\mathbb C`$ (the [Gram matrix over a commutative ring](grh_weyl_gram_over.md)), with entries $`(G_{n,\kappa})_{ij}`$ the images of $`G^{\mathbb Z}_{ij}`$ under the canonical map $`\mathbb Z\to\mathbb C`$. We write $`\langle\cdot,\cdot\rangle_{G_{n,\kappa}}`$ for the form that sends each $`\xi\in\mathbb C^{I_{n,\kappa}}`$ to the complex-linear functional on $`\mathbb C^{I_{n,\kappa}}`$ given by

```math
\langle\xi,\eta\rangle_{G_{n,\kappa}}
=\sum_{i\in I_{n,\kappa}}\overline{\xi(i)}\left(\sum_{j\in I_{n,\kappa}}(G_{n,\kappa})_{ij}\eta(j)\right)
=\xi^*G_{n,\kappa}\eta.
```

Here $`\xi^*`$ is the conjugate transpose, and an empty sum is zero. The assignment from $`\xi`$ to this functional is conjugate-linear.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/WeightRepBasic.lean#L47-L48)

```lean
/-- The sesquilinear form (ξ,η) ↦ ξ* G η on complex coordinate vectors of weight κ, conjugate
linear in ξ, with G the integer Gram matrix. -/
def gramForm : (WeylIndex n κ → ℂ) →ₗ⋆[ℂ] (WeylIndex n κ → ℂ) →ₗ[ℂ] ℂ := (dotProductBilin ..).compl₂
  weylGramOver.mulVecLin ∘ₛₗ (starLinearEquiv ℂ).1
```
