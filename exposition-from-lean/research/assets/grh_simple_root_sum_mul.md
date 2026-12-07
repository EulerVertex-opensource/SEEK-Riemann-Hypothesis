---
type: lemma
title: "Additivity of the simple-root sum on the Bessel subgroup"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_simple_root_sum, grh_bessel_frame, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "simpleRootSum_mul"
  module: "Lib.Adelic.Poincare.BesselSubgroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Poincare/BesselSubgroup.lean"
  lines: "52-55"
  statement_hash: "534493514562"
  proof_hash: "79320edf1b3e"
---

## Statement

Let $`R`$ be a commutative ring with involution and let $`\mathfrak{s}=(\rho,\kappa,k_0)`$ be a shape, with $`\rho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Put $`M=\kappa\sqcup\{z\}`$ and $`I=\{0,\ldots,\rho-1\}\sqcup M\sqcup\{0,\ldots,\rho-1\}`$, with the two copies of $`\{0,\ldots,\rho-1\}`$ distinguished. For any $`M\times M`$ matrix $`T`$ over $`R`$, let $`G_T=U(J_T)`$, the subgroup of $`\mathrm{GL}_I(R)`$ preserving the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ under conjugate transpose. This matrix has middle block $`T`$ and pairs the two outer blocks by identity matrices. Write $`f_0,\ldots,f_\rho`$ for the Bessel frame indices, namely the first-block indices in order followed by $`z`$. Let $`\sigma_T(g)=\sum_{i=0}^{\rho-1}g_{f_i,f_{i+1}}`$ for $`g\in G_T`$ be the [simple-root sum](../definitions/grh_simple_root_sum.md), with the empty sum equal to zero. If $`h,u\in G_T`$ both belong to the Bessel subgroup $`\mathsf S=Q_{\rho+1}`$ (the [unitriangular subgroup](grh_mem_unitri_group.md) at cutoff $`l=\rho+1`$) (the [unitriangular subgroup](grh_mem_unitri_group.md) at cutoff $`l=\rho+1`$), then
```math
\sigma_T(hu)=\sigma_T(h)+\sigma_T(u).
```

## Proof

Elements of $`\mathsf S=Q_{\rho+1}`$ act upper unitriangularly on the frame vectors $`v_j`$ indexed by $`f_j`$, that is $`gv_j\in v_j+\mathrm{span}(v_k:k< j)`$. Expanding $`(hu)v_{i+1}=h(uv_{i+1})`$ and reading off the coefficient of $`v_i`$ gives $`(hu)_{f_i,f_{i+1}}=h_{f_i,f_{i+1}}+u_{f_i,f_{i+1}}`$, and summing over $`i`$ gives the claim (for $`\rho=0`$ it reads $`0=0+0`$).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Poincare/BesselSubgroup.lean#L52-L55)

```lean
lemma simpleRootSum_mul (a : h ∈ besselS) (b : u ∈ besselS) : simpleRootSum (h * u) =
  simpleRootSum h + simpleRootSum u := (Finset.sum_congr rfl fun i _ ↦ (Fintype.sum_eq_add
  (𝔰.besselFrame i.succ) (𝔰.besselFrame i.castSucc) (by grind [level_besselFrame]) (by grind
  [Matrix.one_apply_ne])).trans (by grind [@Matrix.one_apply_eq _ R])).trans Finset.sum_add_distrib
```
