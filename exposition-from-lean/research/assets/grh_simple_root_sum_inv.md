---
type: lemma
title: "Negation of the simple-root sum under inversion"
status: draft
source:
  kind: note
depends_on: [grh_simple_root_sum_eq_zero_of_mem_bessel_h, grh_simple_root_sum_mul]
uses_definitions: [grh_simple_root_sum, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.simpleRootSum_inv"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "99-100"
  statement_hash: "e5e46473d524"
  proof_hash: "39c50bfeb03f"
---

## Statement

Let $`A`$ be a commutative ring with involution, and let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`T`$ be any matrix over $`A`$ with rows and columns indexed by $`I_{\mathrm{mid}}=\kappa\sqcup\{z\}`$. Write $`J_T`$ for the [split Gram matrix](../definitions/grh_split_gram.md) on the full index set $`I_{\mathrm{Bessel}}=[\varrho]\sqcup I_{\mathrm{mid}}\sqcup[\varrho]`$, where $`[\varrho]=\{0,\ldots,\varrho-1\}`$, with middle block $`T`$, identity blocks pairing the two outer copies of $`[\varrho]`$, and zero blocks elsewhere. Let $`G=U(J_T)`$ be the group of invertible $`I_{\mathrm{Bessel}}\times I_{\mathrm{Bessel}}`$ matrices $`g`$ over $`A`$ satisfying $`g^*J_Tg=J_T`$, where $`g^*`$ is the conjugate transpose. Let $`\mathsf S=Q_{\varrho+1}`$ be the Bessel subgroup of $`G`$, where $`Q_l`$ is the subgroup unitriangular on the first $`l`$ frame vectors.

For $`g\in G`$, let $`\sigma_T(g)=\sum_{i=1}^{\varrho}g_{f_i,f_{i+1}}`$ be the [simple-root sum](../definitions/grh_simple_root_sum.md), where $`(f_1,\ldots,f_{\varrho+1})=(e_1,\ldots,e_\varrho,z)`$ is the Bessel frame, with the $`e_i`$ indexed by the first outer copy of $`[\varrho]`$. The sum is zero when $`\varrho=0`$. For every $`u\in G`$, if $`u\in\mathsf S`$, then

```math
\sigma_T(u^{-1})=-\sigma_T(u).
```

## Proof

By additivity of the simple-root sum on $`\mathsf S`$, we get $`\sigma_T(u^{-1})+\sigma_T(u)=\sigma_T(1)`$, and $`\sigma_T(1)=0`$ because the identity has no nonzero off-diagonal entries.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L99-L100)

```lean
lemma simpleRootSum_inv : u ∈ besselS → simpleRootSum u⁻¹ = -simpleRootSum u := by simp_all
  [eq_neg_iff_add_eq_zero, ← simpleRootSum_mul, simpleRootSum_eq_zero_of_mem_besselH]
```
