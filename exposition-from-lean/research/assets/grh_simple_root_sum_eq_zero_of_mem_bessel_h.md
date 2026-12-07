---
type: lemma
title: "The simple-root sum vanishes on the middle subgroup"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_simple_root_sum, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "simpleRootSum_eq_zero_of_mem_besselH"
  module: "Lib.Adelic.Poincare.BesselSubgroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Poincare/BesselSubgroup.lean"
  lines: "62-63"
  statement_hash: "57795b5b5a00"
  proof_hash: "80886e9a8414"
---

## Statement

Let $`R`$ be a commutative ring with involution. Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`T`$ be any square matrix over $`R`$ indexed by $`\kappa\sqcup\{z\}`$. Write $`J_T`$ for the [split Gram matrix](../definitions/grh_split_gram.md) with middle block $`T`$ and identity blocks pairing the outer basis vectors $`e_j`$ and $`e_j^*`$ in both directions, with all remaining blocks zero. Let $`G`$ be the group of invertible matrices $`g`$ on this full basis satisfying $`g^*J_Tg=J_T`$, where $`g^*`$ is the conjugate transpose. Let $`\mathsf H=H_{\varrho+1}`$ be the middle subgroup of $`G`$, the subgroup fixing every $`e_j`$, every $`e_j^*`$, and $`z`$.

For $`h\in G`$ with $`h\in \mathsf H`$, write $`(f_1,\ldots,f_{\varrho+1})=(e_1,\ldots,e_\varrho,z)`$ and use the frame labels as row and column indices. Then the [simple-root sum](../definitions/grh_simple_root_sum.md) satisfies

```math
\sigma_T(h)=\sum_{j=1}^{\varrho} h_{f_j,f_{j+1}}=0.
```

When $`\varrho=0`$, the sum is empty.

## Proof

Elements of $`\mathsf H`$ fix $`e_1,\ldots,e_\varrho,z`$, so the columns $`f_{j+1}`$ of $`h`$ are identity columns, and $`h_{f_j,f_{j+1}}=0`$ because $`f_j\ne f_{j+1}`$ (the sum is empty when $`\varrho=0`$).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Poincare/BesselSubgroup.lean#L62-L63)

```lean
lemma simpleRootSum_eq_zero_of_mem_besselH (hh : h ∈ besselH) : simpleRootSum h = 0 :=
  Finset.sum_eq_zero (by grind [Matrix.one_apply_ne])
```
