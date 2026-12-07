---
type: lemma
title: "Holomorphicity of the product of minor quotients with prescribed weight"
status: draft
source:
  kind: note
depends_on: [grh_is_hol_of_weight_weight_minors, grh_is_k_dominant_shift, grh_neg_sum_abs_le_and_le_sum_abs, grh_weight_minors_ite_eq_zpow, grh_diag_ne_zero, grh_is_accretive_block_diag_part_inv_mul, grh_principal_minor_of_forall_not]
uses_definitions: [grh_is_pos_first_order, grh_is_k_dominant, grh_is_hol_of_weight, grh_hol_minors_pi, grh_diag_char, grh_is_borel_matrix, grh_u_sign, grh_weight_minors]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "isHolOfWeight_holMinorsPi"
  module: "Lib.DiscreteSeries.Holomorphic.HolomorphicMinor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Holomorphic/HolomorphicMinor.lean"
  lines: "34-38"
---

## Statement

Let $`n`$ and $`\Phi`$ be finite index types, $`\varepsilon : n \to \mathbb{Z}^\times`$ a sign assignment, $`o : n \to \mathbb{Z}`$ an [injective labeling putting indices of sign](../definitions/grh_is_pos_first_order.md) $`+1`$ first, and $`u : \Phi \to (n \to \mathbb{Z})`$ a family of weights such that each $`u_\tau`$ is $`K`$-dominant for $`(\varepsilon, o)`$ [↗](../definitions/grh_is_k_dominant.md). Then the [product of holomorphic minor quotients](../definitions/grh_hol_minors_pi.md) $`\mathrm{holMinorsPi}(\varepsilon, u)`$ on $`U(\mathrm{diag}(\varepsilon))^\Phi`$ [↗](../definitions/grh_u_sign.md) is [holomorphic of weight](../definitions/grh_is_hol_of_weight.md) $`u`$ (for $`(\varepsilon, o)`$).

## Proof

For each $`\tau \in \Phi`$ and each $`a \in \{\text{true}, \text{false}\}`$, define the shifted weight $`w_{a,\tau}(i) = \mathbf{1}_{a=\text{true}} u_\tau(i) + \mathbf{1}_{\varepsilon_i = 1} \cdot 2 \sum_j |u_\tau(j)|`$. Fix $`\tau`$, put $`S=\sum_k |u_\tau(k)|`$, and take $`i,j`$ with $`o(i)< o(j)`$. If the signs agree, the shifts cancel. The difference between the entries at $`i`$ and $`j`$ is $`u_\tau(i)-u_\tau(j)\ge 0`$ by $`K`$-dominance for the true weight, and zero for the false weight. If the signs differ, the positive-first order forces $`\varepsilon_i=1`$ and $`\varepsilon_j=-1`$. The false-weight difference is then $`2S\ge 0`$. For the true weight, the [coordinate bounds](grh_neg_sum_abs_le_and_le_sum_abs.md) give $`u_\tau(i)\ge -S`$ and $`u_\tau(j)\le S`$, so $`2S+u_\tau(i)-u_\tau(j)\ge 2S-S-S=0`$. Thus both weights are dominant for the constant sign $`1`$, as asserted by the [shifted-weight dominance lemma](grh_is_k_dominant_shift.md). Applying [the weight-minor extension theorem](../assets/grh_is_hol_of_weight_weight_minors.md) using the injectivity of $`o`$ and the identity matrix (of determinant $`1`$) as left multiplier gives analytic extensions $`f_{\text{true}}`$ and $`f_{\text{false}}`$ for the products of [weight minors](../definitions/grh_weight_minors.md) with weights $`w_{\text{true}}`$ and $`w_{\text{false}}`$, respectively.

Take $`h \in U(\mathrm{diag}(\varepsilon))^\Phi`$ and let each $`b_\tau`$ be a [Borel matrix](../definitions/grh_is_borel_matrix.md) for $`o`$. Write $`(h_\tau)_{++}`$ for the submatrix obtained by restricting both rows and columns to indices of sign $`+1`$. Equivariance of $`f_{\text{false}}`$ gives
```math
f_{\text{false}}(hb)
= \prod_{\tau \in \Phi}
\left(\mathrm{diagChar}(w_{\text{false},\tau}, b_\tau)
\,\det\big((h_\tau)_{++}\big)^{2\sum_{j \in n}|u_\tau(j)|}\right),
```
where the [formula for a weight constant on a subset](grh_weight_minors_ite_eq_zpow.md) applies to the positive-sign indices because $`h_\tau`$ is invertible and $`2\sum_j|u_\tau(j)|\ge 0`$. Each [diagonal character](../definitions/grh_diag_char.md) is nonzero because $`o`$ is injective and the Borel matrix $`b_\tau`$ has [nonzero diagonal entries](grh_diag_ne_zero.md). For the determinant factor, let $`B_\tau`$ be the sign-block diagonal part of $`h_\tau`$. Since $`h_\tau`$ preserves $`\mathrm{diag}(\varepsilon)`$, [invertibility of the sign-block diagonal part](grh_is_accretive_block_diag_part_inv_mul.md) gives $`\det B_\tau\ne 0`$. Grouping rows and columns by sign gives a block diagonal matrix with blocks $`(h_\tau)_{++}`$ and $`(h_\tau)_{--}`$, the latter indexed by the negative signs. Thus $`\det B_\tau=\det((h_\tau)_{++})\det((h_\tau)_{--})`$, with an [empty sign block contributing](grh_principal_minor_of_forall_not.md) $`1`$. Since this product is nonzero, both determinants are nonzero.

Thus $`f_{\text{false}}(hb)\ne 0`$, so $`f_{\text{true}}/f_{\text{false}}`$ is analytic at $`hb`$. Since $`w_{\text{true},\tau}-w_{\text{false},\tau}=u_\tau`$, the character quotient at each $`b_\tau`$ is $`\mathrm{diagChar}(u_\tau,b_\tau)`$. The remaining quotient of the two products of weight minors at $`h`$ is $`\mathrm{holMinorsPi}(\varepsilon,u)(h)`$ by definition. This gives the required equivariance for the analytic quotient.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Holomorphic/HolomorphicMinor.lean#L34-L38)

```lean
lemma isHolOfWeight_holMinorsPi : IsHolOfWeight ε o u (holMinorsPi ε u) := by
  choose f _ using (isHolOfWeight_weightMinors (ε := ε) ho.1 1 <| ho.isKDominant_shift hu ·)
  use f true / f false
  simp_all (maxDischargeDepth := 4) [AnalyticAt.div, diagChar,
    IsBorelMatrix.diag_ne_zero ho.1, -mul_ite]
```
