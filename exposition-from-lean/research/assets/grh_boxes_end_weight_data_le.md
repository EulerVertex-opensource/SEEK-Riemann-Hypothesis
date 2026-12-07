---
type: lemma
title: "Bounds on the rank, weight boxes, and determinant exponents at a grid endpoint"
status: draft
source:
  kind: note
depends_on: [grh_boxes_le_of_is_hc_param, grh_abs_grid_param_le, grh_card_grid_index_le, grh_nat_le_of_has_log_bound, grh_card_grid_index, grh_has_log_bound_scales, grh_card_infinite_place_e, grh_round_up_mem_icc, grh_has_log_bound_rules]
uses_definitions: [grh_end_index, grh_data_n, grh_boxes, grh_end_weight_data, grh_data_b1, grh_end_det_exp, grh_data_b, grh_parameters_2, grh_data_2, grh_grid_index, grh_is_hc_param_2, grh_grid_param, grh_has_log_bound, grh_parameters_c, grh_data_k, grh_formalization_conventions, grh_data_n1, grh_round_up, grh_data_a]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.boxes_endWeightData_le"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "195-200"
  statement_hash: "1213e860490d"
  proof_hash: "bdccd7abf786"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$. Fix $`z\in\{\mathrm{false},\mathrm{true}\}`$ and $`j\in\mathbb N`$ with $`j\le m`$, where $`m`$ is the number of theta lifts of $`D`$. Let $`I_j=I_z(j,m)`$ be the finite [index set of the terminal node](../definitions/grh_end_index.md) $`(j,m)`$, which is the [index set](../definitions/grh_grid_index.md) of the grid node $`(z,j,m)`$, and put $`N_j=|I_j|`$. Write $`\Phi_D`$ for the set of infinite places of the CM field $`E`$ of $`D`$. Let $`\kappa^{\mathrm{end}}_z:\Phi_D\to\mathbb N\to\mathbb N`$ and $`e^{\mathrm{end}}_{z,j}:\Phi_D\to\mathbb Z`$ be the column multiplicities and determinant exponents of the [end weight data](../definitions/grh_end_weight_data.md) $`(\kappa^{\mathrm{end}}_z,(e^{\mathrm{end}}_{z,j})_j)`$. Let $`n_m`$ be the [rank at stage](../definitions/grh_data_n.md) $`m`$, $`b_1`$ the [exponent](../definitions/grh_data_b1.md) $`b_1`$ of $`D`$, $`r`$ the natural number $`r`$ of $`D`$, and $`b=\exp(\log b)`$ the [scale](../definitions/grh_data_b.md) $`b`$ of $`D`$. Then all three bounds hold:

```math
N_j\le 2n_m,\qquad
\sum_{\tau\in\Phi_D}\sum_{h=0}^{N_j-1} h\,\kappa^{\mathrm{end}}_z(\tau,h)\le b_1r^4,\qquad
\forall\tau\in\Phi_D,\quad |e^{\mathrm{end}}_{z,j}(\tau)|\le \lceil20b\rceil_+.
```

The inner sum is over natural heights $`h< N_j`$. The natural ceiling is $`\lceil y\rceil_+=\max(0,\lceil y\rceil)`$, and the absolute value of the integer exponent is taken in $`\mathbb N`$.

## Proof

Apply the [size bound for grid index sets](grh_card_grid_index_le.md) at $`(j,m)`$. The hypothesis $`j\le m`$ and the reflexive inequality $`m\le m`$ give $`N_j\le 2n_m`$.

Set $`q=\lceil20b\rceil_+`$ and $`f=|\Phi_D|`$. The Harish–Chandra parameter condition in the definition of the end weight data says that $`-l^{0}_{z,j,m}`$ is [twice the Harish–Chandra parameter](../definitions/grh_is_hc_param_2.md) of $`(\kappa^{\mathrm{end}}_z,e^{\mathrm{end}}_{z,j})`$, where $`l^{0}_{z,j,m}`$ is the [doubled Harish–Chandra parameter](../definitions/grh_grid_param.md) at the grid node $`(z,j,m)`$ with offset $`0`$. By the [absolute bound for the doubled grid parameter at offset zero](grh_abs_grid_param_le.md), with the same two index inequalities, every entry of $`l^{0}_{z,j,m}(\tau)`$ at every $`\tau\in\Phi_D`$ has absolute value at most $`q`$. Negating the entries preserves their absolute values. The [grid cardinality formula](grh_card_grid_index.md) at $`(z,j,m)`$ gives $`N_j\ge r`$, and admissibility gives $`r\ge\exp(5\log x)>0`$. Thus $`I_j`$ is nonempty, and the [bounds on the number of boxes and the absolute shifts from Harish–Chandra parameters](grh_boxes_le_of_is_hc_param.md) apply. They give $`|e^{\mathrm{end}}_{z,j}(\tau)|\le q`$ for every $`\tau\in\Phi_D`$ and, for the [number of boxes](../definitions/grh_boxes.md) in columns of height below $`N_j`$,

```math
|\kappa^{\mathrm{end}}_z|_{< N_j}\le fN_jq\le f(2n_m)q.
```

The second inequality follows from the rank bound by multiplication by the nonnegative factors $`f`$ and $`q`$.

To compare the last product with $`b_1r^4`$, put $`X=\log x`$, $`X_1=\log x_1`$ and $`L=\log b`$, the stored logarithms of $`D`$, and let $`c`$ be the [parameter constant](../definitions/grh_parameters_c.md) of $`P`$. The datum gives $`m=2^{v+1}`$ and $`s=22(v+1)`$ for some $`v\in\mathbb N`$, so $`2^s=m^{22}`$ and $`32X\ge s\ge22`$. The scale inequalities $`10^6X\le X_1`$ and $`10^6X_1\le L`$ give $`L\ge10^{12}X>\exp(1)`$. Hence $`Q=\log L\ge1`$. The inequalities $`10^{12}c\le Q`$ and $`100Q\le X`$ give

```math
X\ge100,\qquad \frac{Q}{5}+c\le \left(\frac15+10^{-12}\right)Q\le Q\le\frac{X}{100}.
```

The admissible intervals used in [parts 4–5 of the scale bounds](grh_has_log_bound_scales.md) give $`m\le2e^{X/2}`$ and $`e^{5X}\le r\le3e^{5X}`$. The [initial rank](../definitions/grh_data_k.md) $`k`$ satisfies $`k=(r+1)-m\le r+1`$ by item 7 of the [total-function conventions](../definitions/grh_formalization_conventions.md), since $`m\ge0`$. As $`X>0`$, we have $`k\le4e^{5X}`$ and $`5r+1\le16e^{5X}`$. This gives the upper logarithmic bound of [part 13 of the scale bounds](grh_has_log_bound_scales.md).

```math
n_m=k+m(5r+1)\le4e^{5X}+32e^{11X/2}\le36e^{11X/2}< e^{11X/2+12}.
```

Let $`M_0`$ be the base modulus of $`P`$, let $`T=3^{\lfloor\log_3s\rfloor+5}2^s`$, and let $`M_{\mathrm{cyc}}=M_0T`$ be the [cyclotomic order](../definitions/grh_data_n1.md) of $`D`$. The logarithm in $`T`$ is the natural-number logarithm by item 10 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The field $`E`$ is obtained from the imaginary quadratic field of $`P`$ by adjoining a primitive $`M_{\mathrm{cyc}}`$-th root of unity. The record $`P`$ supplies the required divisibility and prime conditions, so the [cyclotomic place count](grh_card_infinite_place_e.md) gives $`f=T\varphi(M_0)`$ for this $`P`$ and $`s`$.

For the same admissible datum, the upper case of [part 10 of the scale bounds](grh_has_log_bound_scales.md) gives $`T\le e^{11X+Q/5}`$. Every term in the parameter constant is nonnegative, including the chosen natural-number witness, so $`\varphi(M_0)\le M_0\le c\le e^c`$. Multiplying gives the upper bound in [part 11 of the scale bounds](grh_has_log_bound_scales.md).

```math
f=T\varphi(M_0)\le e^{11X+Q/5+c}.
```

Write $`R`$ for [rounding up](../definitions/grh_round_up.md) to a multiple of $`M_{\mathrm{cyc}}`$. The [rounded parameter](../definitions/grh_data_a.md) $`a`$ is $`R(xb)`$, and $`b_1=R(a/x)`$. Since $`xb=e^{X+L}`$, the [rounding interval bound](grh_round_up_mem_icc.md) gives $`a\ge xb`$, as in [part 18 of the scale bounds](grh_has_log_bound_scales.md). As $`x=e^X>0`$, we have $`a/x\ge b=e^L`$, which supplies the exponential lower bound needed to apply the rounding interval a second time. Thus $`b_1\ge a/x\ge b\ge e^{L-2}`$, giving the lower bound in [part 19 of the scale bounds](grh_has_log_bound_scales.md).

For the remaining factors, parts 2–4 of the [arithmetic rules for logarithmic bounds](grh_has_log_bound_rules.md) give upper exponents $`2`$, $`20`$, $`0`$ and $`L`$ for $`2`$, $`20`$, $`1`$ and $`b=e^L`$, respectively. The product rule (part 5) gives upper exponent $`20+L`$ for $`20b`$. The absolute-value and sum rules (parts 16 and 6) give upper exponent $`\max(20+L,0)+1=L+21`$ for $`|20b|+1`$, since $`L>0`$. The ceiling rule (part 15) therefore gives upper exponent $`L+21`$ for $`q`$. The product and power rules (parts 5 and 10), with natural-number products and powers viewed in the reals by parts 12 and 14, give

```math
f(2n_m)q\le\exp\bigl(L+33X/2+Q/5+c+35\bigr),\qquad
\exp(L-2+20X)\le b_1r^4.
```

The lower-bound exponent exceeds the upper-bound exponent by $`7X/2-Q/5-c-37`$, which is at least $`(7/2-1/100)X-37>0`$ because $`X\ge100`$. The two products are natural numbers, so their bounds and the strict inequality of exponents give $`f(2n_m)q\le b_1r^4`$ by the [natural-number comparison from logarithmic size bounds](grh_nat_le_of_has_log_bound.md). Combining it with the box estimate and expanding the definition of $`|\kappa^{\mathrm{end}}_z|_{< N_j}`$ proves the stated sum bound.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L195-L200)

```lean
lemma boxes_endWeightData_le (h : j ≤ D.m) : Fintype.card (D.EndIndex z j) ≤ 2 * D.n D.m ∧
  boxes (D.endWeightData z).1 (Fintype.card (D.EndIndex z j)) ≤ D.b₁ * D.r ^ 4 ∧ ∀ τ,
  (D.endDetExp z j τ).natAbs ≤ ⌈20 * D.b⌉₊ := by
  have := boxes_le_of_isHCParam ((D.endWeightData z).2.2.2 j h) (by simpa using
    (D.abs_gridParam_le · h le_rfl))
  grw [this.1, card_gridIndex_le] <;> simp [h, this]; exact D.nat_le_of_hasLogBound
```
