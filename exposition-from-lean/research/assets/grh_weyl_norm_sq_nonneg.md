---
type: lemma
title: "Nonnegativity of the squared Weyl norm"
status: draft
source:
  kind: note
depends_on: [grh_weyl_gram_pos_def]
uses_definitions: [grh_weyl_norm_sq, grh_is_std_tableau_set, grh_weyl_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weylNormSq_nonneg"
  module: "Lib.GLn.Branching.BranchingVector"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/Branching/BranchingVector.lean"
  lines: "25-26"
  statement_hash: "b7cb5854fa81"
  proof_hash: "aaf75b711110"
---

## Statement

Let $`\Phi`$ be a finite set, let $`n=(n_\tau)_{\tau\in\Phi}`$ be a family of finite sets, and let $`\kappa_\tau\colon\mathbb N\to\mathbb N`$ be given for each $`\tau\in\Phi`$. Set $`N_\tau=|n_\tau|`$. Let $`S_\tau`$ be the finite set of fillings selected by Hilbert's $`\varepsilon`$-operator for the condition of being a [standard tableau set](../definitions/grh_is_std_tableau_set.md) for $`(n_\tau,N_\tau,\kappa_\tau)`$. The selection is arbitrary if no such set exists. A filling assigns an element of $`n_\tau`$ to each of the $`h`$ positions in each of the $`\kappa_\tau(h)`$ columns of height $`0\le h< N_\tau`$. Let $`I_{n,\kappa}=\prod_{\tau\in\Phi}S_\tau`$, and let $`G_{n,\kappa}`$ be the integer [Weyl Gram matrix](../definitions/grh_weyl_gram.md) indexed by $`I_{n,\kappa}`$, with its entries mapped to $`\mathbb C`$. Then every $`\xi\colon I_{n,\kappa}\to\mathbb C`$ satisfies

```math
0\le \|\xi\|_{G_{n,\kappa}}^2=\mathrm{Re}(\xi^*G_{n,\kappa}\xi),
```

where $`\|\xi\|_{G_{n,\kappa}}^2`$ is the [Weyl squared norm](../definitions/grh_weyl_norm_sq.md) and $`\xi^*`$ is the conjugate transpose of the column vector $`\xi`$.

## Proof

The complex Weyl Gram matrix is positive definite, hence positive semidefinite, so $`\mathrm{Re}(\xi^*G_{n,\kappa}\xi)\ge0`$ for every $`\xi`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/Branching/BranchingVector.lean#L25-L26)

```lean
@[simp] lemma weylNormSq_nonneg : 0 ≤ weylNormSq ξ :=
  weylGram_posDef.posSemidef.re_dotProduct_nonneg ξ
```
