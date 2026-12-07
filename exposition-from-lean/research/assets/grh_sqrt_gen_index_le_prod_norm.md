---
type: lemma
title: "Archimedean bound for the generalized index of a nonzero element integral outside a finite set of places"
status: draft
source:
  kind: note
depends_on: [grh_abs_norm_eq_prod_norm_sq, grh_gen_index_eq_inv_prod_norm]
uses_definitions: [grh_cm_type_2, grh_fin_place, grh_gen_index_2, grh_loc_prod_2, grh_place_embedding, grh_rat_integral_off]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "sqrt_genIndex_le_prod_norm"
  module: "Lib.Adelic.Adeles.FinitePlaceDensity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/FinitePlaceDensity.lean"
  lines: "134-141"
---

## Statement

Let $`E`$ be a [CM number field with a CM type](../definitions/grh_cm_type_2.md) $`\Phi`$, and let $`S`$ be a finite set of [finite places](../definitions/grh_fin_place.md) of $`E`$. Let $`E_w`$ be the completion of $`E`$ at $`w`$ and $`\iota_w\colon E\to E_w`$ the canonical embedding. The map $`\mathrm{ratToPlaces}_S\colon E\to\mathrm{LocProd}(S)`$ sends $`y`$ to $`(\iota_w(y))_{w\in S}`$, where $`\mathrm{LocProd}(S)=\prod_{w\in S}E_w`$ is the [finite product of local completions](../definitions/grh_loc_prod_2.md).

For any nonzero $`y \in E`$ belonging to the ring of $`S`$-integers [↗](../definitions/grh_rat_integral_off.md) (integral at every finite place outside $`S`$),

```math
\sqrt{\mathrm{genIndex}(\mathrm{ratToPlaces}_S(y))} \le \prod_{v} \|\Phi_v(y)\|,
```

where the product runs over all infinite places $`v`$ of $`E`$ and $`\mathrm{genIndex}`$ is the [generalized index](../definitions/grh_gen_index_2.md) in $`\mathrm{LocProd}(S)`$.

## Proof

Squaring both sides (as the right-hand side is nonnegative) and applying the [absolute norm formula](../assets/grh_abs_norm_eq_prod_norm_sq.md) together with the [product formula for the generalized index](../assets/grh_gen_index_eq_inv_prod_norm.md), the desired bound is equivalent to $`(\prod_{w \in S} \|y\|_w)^{-1} \le |\mathrm{N}_{E/\mathbb{Q}}(y)|`$, i.e., $`|\mathrm{N}_{E/\mathbb{Q}}(y)|^{-1} \le \prod_{w \in S} \|y\|_w`$. By the product formula over all finite places, $`|\mathrm{N}_{E/\mathbb{Q}}(y)|^{-1} = \prod_w \|y\|_w`$, where only finitely many factors differ from $`1`$. Since $`y`$ is integral outside $`S`$, $`\|y\|_w \le 1`$ for all $`w \notin S`$, so restricting the product to $`S`$ yields $`\prod_w \|y\|_w \le \prod_{w \in S} \|y\|_w`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/FinitePlaceDensity.lean#L134-L141)

```lean
lemma sqrt_genIndex_le_prod_norm {y} (h : y ≠ 0 ∧
  y ∈ Filling.ratIntegralOff S) : √(genIndex (ratToPlaces S y)) ≤ ∏ v, ‖Φ v y‖ := by
  erw [Real.sqrt_le_left (by positivity), ← Finset.prod_pow, ← abs_norm_eq_prod_norm_sq,
    genIndex_eq_inv_prod_norm, S.prod_coe_sort (‖(y : 𝔸f E) ·‖)]
  refine inv_le_of_inv_le₀ ?_ ((Finset.prod_le_prod_of_subset_of_le_one₀ le_sup_left ?_ ?_).trans'
    (.trans (mod_cast (prod_eq_inv_abs_norm ?_).ge) ((finprod_comp_equiv
    equivHeightOneSpectrum.symm).ge.trans_eq (finprod_eq_prod_of_mulSupport_toFinset_subset _
    ((hasFiniteMulSupport ?_).preimage ?_) le_sup_right)))) <;> simp_all [mem_integralOff]
```
