---
type: definition
title: "Frequency gain on a finite product of local fields"
status: draft
depends_on: [grh_gen_index_2, grh_denom_index, grh_filling_2, grh_formalization_conventions]
uses_definitions: [grh_loc_prod_2, grh_num_inf_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.frequencyGain"
  module: "New.Filling.GlobalSieve"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/GlobalSieve.lean"
  lines: "35-36"
  statement_hash: "9ed5f9f94a00"
  proof_hash: "f7d9ce2eadec"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Fix a [filling datum](grh_filling_2.md) $`S`$ over $`E`$ of shape $`\mathfrak s`$ and write $`b\in\mathbb R`$ for its scale, $`n=\varrho+1`$, $`k=|\kappa|`$, and $`f=|V_E^\infty|`$ for the number of infinite places of $`E`$.

For any finite set $`T`$ of finite places of $`E`$, put $`R_T=\prod_{w\in T}E_w`$ (the finite product of local completions) and $`O_T=\prod_{w\in T}\mathcal O_{E_w}`$, where $`E_w`$ is the completion at $`w`$ and $`\mathcal O_{E_w}`$ is its ring of integers. For $`\xi\in R_T`$, let $`J(\xi)=\mathrm{ind}_{R_T}(\xi)`$ be its [generalized index](grh_gen_index_2.md). If $`\xi`$ is a unit of $`R_T`$, then $`J(\xi)=\mu(O_T)/\mu(\xi O_T)`$ for additive Haar measure $`\mu`$ on $`R_T`$. This is the reciprocal of the factor by which multiplication by $`\xi`$ scales the measure of sets. If $`\xi`$ is a nonunit, set $`J(\xi)=0`$.

Let $`D(\xi)=[O_T:\{r\in O_T:\xi r\in O_T\}]`$ be the [additive denominator index](grh_denom_index.md). The subgroup is open in $`O_T`$ because multiplication by $`\xi`$ is continuous and $`O_T`$ is open in $`R_T`$. Its open cosets cover the compact group $`O_T`$, so a finite subcover contains every coset and $`D(\xi)`$ is a positive integer. We write $`\beta_{S,T}`$ for the frequency gain, the real-valued function defined by

```math
\beta_{S,T}(\xi)
=\frac{\bigl(\sqrt{J(\xi)}\bigr)^{\max\{k-n^7,0\}}}{D(\xi)^6}\,b^{n^9 f}.
```

The square root is the nonnegative real square root, $`D(\xi)`$ is viewed as a real number in the denominator, and the exponents are natural numbers. The exponent is computed by natural-number subtraction, as in item 7 of the [total-function conventions](grh_formalization_conventions.md). The defining bounds of $`S`$ give $`n^7\le k`$, so the exponent agrees with the ordinary difference $`k-n^7`$. The definition includes the empty set $`T`$, for which the unique element of the product has $`J(\xi)=D(\xi)=1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/GlobalSieve.lean#L35-L36)

```lean
/-- The bound [ξ]^((k − n⁷)/2) (den ξ)⁻⁶ b^(n⁹f) at a frequency ξ at the places of T, with n = ϱ
+ 1, [ξ] = [R : ξR] the generalised index. -/
noncomputable def frequencyGain (ξ : LocProd T) := √(genIndex ξ) ^ (𝔰.k - 𝔰.n ^ 7) / denomIndex O
  ξ ^ 6 * S.b ^ (𝔰.n ^ 9 * numInfPlaces E)
```
