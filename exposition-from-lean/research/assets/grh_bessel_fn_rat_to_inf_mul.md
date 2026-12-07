---
type: lemma
title: "Bessel function transformation under rational unipotent left translation"
status: draft
source:
  kind: note
depends_on: [grh_bessel_fn_adelic_to_inf_mul]
uses_definitions: [grh_side_2, grh_bessel_fn, grh_rat_to_inf, grh_unipotent_char, grh_rat_to_fin, grh_filling_g_2, grh_bessel_u, grh_to_adele_2, grh_simple_root_sum, grh_std_add_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.besselFn_ratToInf_mul"
  module: "New.Filling.LevelBridge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LevelBridge.lean"
  lines: "98-100"
  statement_hash: "795fb49a01bd"
  proof_hash: "7a057f79f2de"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ finite, and $`k_0\in\kappa`$, and let $`S`$ be a filling datum of shape $`\mathfrak s`$ over $`E`$. Write $`G_S(E)`$ for the [unitary group](../definitions/grh_filling_g_2.md) with $`\varrho`$ hyperbolic pairs and middle Gram matrix $`\mathrm{diag}(I_\kappa,-N)`$. Write $`G_1`$ for the complex unitary group with the same hyperbolic pairs and middle Gram matrix $`\mathrm{diag}(I_\kappa,-1)`$, and put $`G_\infty=\prod_{v\mid\infty}G_1`$. Let $`\gamma\mapsto\gamma_\infty`$ and $`\gamma\mapsto\gamma_f`$ be the [rational-to-infinite map](../definitions/grh_rat_to_inf.md) and the [rational-to-finite map](../definitions/grh_rat_to_fin.md), from $`G_S(E)`$ to $`G_\infty`$ in the normalized archimedean bases and to $`G^{\mathrm{lat}}_f`$ in the finite-adelic lattice basis, respectively. Write $`\chi_S\colon G^{\mathrm{lat}}_f\to\mathbb C`$ for the [unipotent character](../definitions/grh_unipotent_char.md) of $`S`$.

Let $`\gamma\in G_S(E)`$, fix a side $`t\in\{\mathrm{full},\mathrm{cut}\}`$, and suppose $`\gamma`$ lies in $`\mathsf U`$, the [subgroup](../definitions/grh_bessel_u.md) of block upper triangular matrices with identity diagonal blocks for the levels $`\mathrm{lev}`$. These levels are $`i`$ on the first block, $`\varrho`$ on the middle block, and $`2\varrho-i`$ on the last block, with $`0\le i<\varrho`$ on the first and last blocks. If $`I_v`$ is the coordinate index set of the local Bessel system $`S_v`$ at $`v`$, and $`W_{v,t}`$ is its Bessel map on side $`t`$, let $`W_{S,t}(y)`$ be the [function](../definitions/grh_bessel_fn.md) on $`\prod_{v\mid\infty} I_v`$ whose value at $`(i_v)_v`$ is $`\prod_{v\mid\infty}W_{v,t}(y_v)_{i_v}`$. Then for every $`y\in G_\infty`$,

```math
W_{S,t}\bigl(\gamma_\infty y\bigr)
=\chi_S\bigl(\gamma_f\bigr)^{-1}\,W_{S,t}(y),
```

where the group product and the complex scalar multiplication are both pointwise.

## Proof

Let $`\iota\colon E\to\mathbb A_E`$ be the [diagonal ring homomorphism](../definitions/grh_to_adele_2.md) and let $`x\in G_S(\mathbb A_E)`$ be the diagonal image of $`\gamma`$. This map applies $`\iota`$ to every matrix entry. For every pair of indices for which membership in $`\mathsf U`$ prescribes the corresponding identity-matrix entry, that entry of $`\gamma`$ is $`0`$ or $`1`$ as prescribed. Since $`\iota`$ preserves $`0`$ and $`1`$, the entry of $`x`$ satisfies the same condition. The map already takes values in $`G_S(\mathbb A_E)`$, so $`x`$ belongs to its Bessel unipotent subgroup.

Let $`\sigma_T`$ be the [simple-root sum](../definitions/grh_simple_root_sum.md), the sum of the entries immediately above the diagonal in the frame block $`(e_1,\ldots,e_\varrho,z)`$. Set $`a=-(g\varpi)^{-1}\in E`$, where $`g`$ and $`\varpi`$ are the level product and the different generator of $`S`$, viewed in $`E`$. Fix $`y\in G_\infty`$. The [adelic transformation law](grh_bessel_fn_adelic_to_inf_mul.md), applied to $`x`$ and $`y`$, gives

```math
W_{S,t}\bigl(x_\infty y\bigr)
=\frac{\psi_E\bigl(\iota(a)\sigma_T(x)\bigr)}{\chi_S\bigl(x_f\bigr)}\,W_{S,t}(y),
```

with the numerator viewed in $`\mathbb C`$. The entries summed in $`\sigma_T(x)`$ are the diagonal adelic images of the corresponding entries of $`\gamma`$. Since $`\iota`$ preserves finite sums, $`\sigma_T(x)=\iota(\sigma_T(\gamma))`$. Multiplicativity of $`\iota`$ now gives $`\iota(a)\sigma_T(x)=\iota(a\sigma_T(\gamma))`$. The CM field $`E`$ is totally complex and has the chosen place embeddings, so the triviality of the [standard additive character](../definitions/grh_std_add_char.md) $`\psi_E`$ on the diagonal image of $`E`$ applies to $`a\sigma_T(\gamma)\in E`$. It gives $`\psi_E(\iota(a\sigma_T(\gamma)))=1`$.

By the definitions of the rational-to-infinite and rational-to-finite maps, the two adelic images $`x_\infty`$ and $`x_f`$ in the displayed equality are $`\gamma_\infty`$ and $`\gamma_f`$, respectively. Substituting these identities gives the claimed equality of functions.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LevelBridge.lean#L98-L100)

```lean
lemma besselFn_ratToInf_mul [Side] (h : γ ∈ besselU) y : S.besselFn (S.ratToInf γ * y) =
  (S.unipotentChar (S.ratToFin γ))⁻¹ • S.besselFn y := (besselFn_adelicToInf_mul
  (h.map_mem_unitriangularOn _) y).trans (by simp [← map_mul, -map_neg, ratToFin])
```
