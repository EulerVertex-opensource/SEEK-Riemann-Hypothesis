---
type: lemma
title: "The squared Weyl norm equals the complex Gram quadratic form"
status: draft
source:
  kind: note
depends_on: [grh_weyl_gram_pos_def]
uses_definitions: [grh_weyl_norm_sq, grh_weyl_gram_over, grh_weyl_index_fam, grh_is_std_tableau_set, grh_weyl_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "PolyRep.coe_weylNormSq"
  module: "Lib.GLn.Branching.BranchingVector"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/Branching/BranchingVector.lean"
  lines: "54-55"
  statement_hash: "eef57f472be4"
  proof_hash: "8af15fdd57c5"
---

## Statement

Let $`\Phi`$ be a finite set, let $`n_\tau`$ be a finite set for each $`\tau\in\Phi`$, and let $`\kappa\colon\Phi\to\mathbb N\to\mathbb N`$. Let $`I_{n,\kappa}`$ be the set of [families of chosen standard tableaux](../definitions/grh_weyl_index_fam.md). An element of $`I_{n,\kappa}`$ chooses, for each $`\tau`$, a filling from the finite set selected by Hilbert's $`\varepsilon`$-operator for the condition of being a [standard tableau set](../definitions/grh_is_std_tableau_set.md) with row set $`n_\tau`$, height bound $`|n_\tau|`$, and column multiplicities $`\kappa(\tau)`$. Let $`G_{n,\kappa}`$ be the [Weyl Gram matrix](../definitions/grh_weyl_gram.md) with its integer entries mapped to $`\mathbb C`$. For every $`\xi\colon I_{n,\kappa}\to\mathbb C`$, the real number $`\|\xi\|_{G_{n,\kappa}}^2`$, the [Weyl squared norm](../definitions/grh_weyl_norm_sq.md), viewed in $`\mathbb C`$, satisfies
```math
\bigl(\|\xi\|_{G_{n,\kappa}}^2\bigr)_{\mathbb C}
=\sum_{i\in I_{n,\kappa}}\overline{\xi(i)}\left(\sum_{j\in I_{n,\kappa}}(G_{n,\kappa})_{ij}\xi(j)\right).
```

## Proof

The right-hand side is $`q=\xi^*G_{n,\kappa}\xi`$, and by definition $`\|\xi\|_{G_{n,\kappa}}^2=\mathrm{Re}q`$. Since the complex Weyl Gram matrix is positive definite, in particular Hermitian, $`q`$ is real, so $`q=\mathrm{Re}q`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/Branching/BranchingVector.lean#L54-L55)

```lean
lemma coe_weylNormSq : weylNormSq ξ = star ξ ⬝ᵥ weylGramOver *ᵥ ξ :=
  Complex.ext rfl (weylGram_posDef.posSemidef.dotProduct_mulVec_nonneg ξ).2
```
