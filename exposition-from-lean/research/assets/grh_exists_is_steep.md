---
type: lemma
title: "A common steep ordering at the base node of either grid"
status: draft
source:
  kind: note
depends_on: [grh_nat_le_of_has_log_bound, grh_two_mul_lowest_k_type, grh_has_gap_grid_param, grh_entry_sign_eq, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_has_log_bound_weights, grh_round_up_mem_icc]
uses_definitions: [grh_data_2, grh_init_index, grh_data_u3f1, grh_is_steep, grh_grid_param, grh_data_w, grh_grid_index, grh_grid_number, grh_grid_signs, grh_entry_sign, grh_data_k, grh_row_parameter, grh_data_h, grh_parameters_2, grh_lowest_k_type, grh_formalization_conventions, grh_data_a, grh_nominal_weight]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.exists_isSteep"
  module: "New.Exchange.SteepParameters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/SteepParameters.lean"
  lines: "13-29"
  statement_hash: "cafecb2e2db7"
  proof_hash: "b2c2b430f7c9"
---

## Statement

Let $`P`$ be a [parameter datum](../definitions/grh_parameters_2.md), let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$, and let $`z\in\{\mathrm{false},\mathrm{true}\}`$. Put $`u\in\{0,1\}`$ equal to $`0`$ for false and $`1`$ for true, $`M=2\varrho+2+u`$, and let $`I=I_z(0,0)`$ be the [index set of the grid node](../definitions/grh_grid_index.md) $`(z,0,0)`$. Write $`\mathrm{Fin}(q)=\{a\in\mathbb N:a< q\}`$. At node $`(0,0)`$ and offset $`0`$, let $`\varepsilon=\epsilon^{0}_{z,0,0}`$ be the [grid sign function](../definitions/grh_grid_signs.md) on $`I`$. For each infinite place $`\tau`$ of the CM field $`E`$ of $`D`$, let $`l_\tau=l^{0}_{z,0,0}(\tau)\colon I\to\mathbb Z`$ be the [doubled parameter](../definitions/grh_grid_param.md), let $`\Lambda_\tau=\Lambda(l_\tau)`$ be its [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type, and regard $`B_\tau=w_0(\tau)`$, the [weight](../definitions/grh_data_w.md) of $`D`$ at stage $`0`$ and place $`\tau`$, as a real number. In this notation, if $`T_R(l,x)`$ is the number of $`y\in I`$ with $`R(x,y)`$ and $`l(y)< l(x)`$ minus the number with $`R(x,y)`$ and $`l(x)< l(y)`$, the lowest $`K`$-type convention is

```math
\Lambda_\tau(x)=\left\lfloor\frac{l_\tau(x)+T_{I\times I}(l_\tau,x)}{2}\right\rfloor-T_{R_=}(l_\tau,x),\qquad R_=(x,y)\iff\varepsilon(x)=\varepsilon(y).
```

There exists a bijection

```math
e:\mathrm{Fin}(n_0-1)\sqcup\mathrm{Fin}(M)\longrightarrow I
```

such that for every infinite place $`\tau`$ of $`E`$, the following hold. On the first summand, $`\varepsilon(e(x))=1`$ and $`\Lambda_\tau(e(x))=0`$ for every $`x`$. On the second summand, $`\varepsilon(e(i))=(-1)^i`$ for every $`i`$, the function $`i\mapsto\Lambda_\tau(e(i))`$ is strictly decreasing in the natural order on $`\mathrm{Fin}(M)`$, and each of its values, viewed as real, belongs to $`[-3B_\tau,-B_\tau]`$. Here the first summand is the set of [initial basis indices](../definitions/grh_init_index.md) $`\mathrm{Fin}(n_0-1)`$, with the subtraction truncated at $`0`$, and $`\varrho=\max(\lfloor m/2\rfloor-1,0)`$, where $`n_0`$ is the rank at stage $`0`$ and $`m`$ is stored in $`D`$.

## Proof

Let $`r`$, $`m`$, and $`s`$ be the natural numbers stored in $`D`$, and put $`h_2=r^8`$ and $`h=2h_2`$. The requirements on admissible data give that $`m`$ is even and at least $`2`$, that $`r`$ is odd and at least $`3`$, and that $`s\ge22`$. Let $`\log x`$ be the stored logarithmic scale of $`D`$. Since $`s\le32\log x`$, we have $`\log x\ge22/32`$ and hence $`\exp(\tfrac92\log x)\ge1+\tfrac92\log x>2`$. The size intervals $`x^5\le r\le3x^5`$ and $`\sqrt x\le m\le2\sqrt x`$ now give

```math
r\ge\exp(5\log x)>2\exp(\tfrac12\log x)\ge m.
```

Thus the truncated subtraction in $`k=(r+1)-m`$ gives $`k=r+1-m`$ in ordinary integer arithmetic, and $`k`$ is even. Set $`A=k-1=r-m`$ and $`N=r+u`$. Since $`n_0=k`$ and $`\varrho=m/2-1`$, the first summand is $`\mathrm{Fin}(A)`$, the second has size $`M=m+u`$, and $`A+M=N`$. At the base node the two added-block counts are zero, so the [grid numbering](../definitions/grh_grid_number.md) gives a bijection $`\beta_z:I\to\mathrm{Fin}(N)`$. Define $`e`$ by sending $`x`$ in the first summand to $`\beta_z^{-1}(x)`$ and $`i`$ in the second to $`\beta_z^{-1}(A+i)`$. This bijection depends only on $`D`$ and $`z`$.

Fix an infinite place $`\tau`$. Write $`B=w_0(\tau)`$, and let $`b_\tau`$ be $`b_1`$ at a thick place and $`b_2`$ otherwise. The weight formula gives $`B=b_\tau+h_2`$ and $`w_j(\tau)=B+jh`$. Let $`L=\log x`$, $`L_1=\log x_1`$, and $`L_b=\log b`$ be the stored scales. Part 17 of the [bounds for the scales and ranks](grh_has_log_bound_scales.md) gives the gap $`h`$ upper exponent $`40L+27`$ for this admissible datum. Applying parts 10 and 14 of the [arithmetic rules for logarithmic bounds](grh_has_log_bound_rules.md) with power $`2`$ to the nonnegative natural number $`h`$ gives $`|h^2|=h^2\le \exp(2(40L+27))`$ in the reals.

For the lower bound, let $`a_{\mathrm{rnd}}`$ be the [rounded parameter](../definitions/grh_data_a.md). Part 18 of the scale bounds gives $`a_{\mathrm{rnd}}\ge \exp(L+L_b)`$. The [nominal weight](../definitions/grh_nominal_weight.md) is $`a_{\mathrm{rnd}}/x`$ at a thick place and $`a_{\mathrm{rnd}}/x_1`$ otherwise. These quotients are at least $`\exp(L_b)`$ and $`\exp(L+L_b-L_1)`$, respectively. Both lower bounds imply the exponent $`L_b-L_1`$ of part 1 of the [bounds for nominal and lift weights](grh_has_log_bound_weights.md), since $`L_1\ge10^6L>0`$. The two quotients have the positive exponential lower bounds just established, so the [rounding bound](grh_round_up_mem_icc.md) shows that $`b_1`$ and $`b_2`$ are at least their respective quotients. Adding $`h_2\ge0`$ gives the transfer in part 3 of the weight bounds at stage $`0`$, hence $`\exp(L_b-L_1)\le B`$.

By $`L\ge22/32`$, we have $`54<80L`$. The scale inequalities $`10^6L\le L_1`$ and $`10^6L_1\le L_b`$ then give

```math
2(40L+27)=80L+54<160L\le10^6L\le L_1\le L_b-L_1,
```

where the last inequality uses $`L_1>0`$ and hence $`2L_1\le10^6L_1`$. The [natural-number comparison from logarithmic size bounds](grh_nat_le_of_has_log_bound.md) now gives $`h^2\le B`$ for the underlying natural numbers. Thus $`w_h(\tau)=B+h^2\le2B`$.

Use $`a\in\mathrm{Fin}(N)`$ to denote the index $`\beta_z^{-1}(a)`$, and write $`l_a`$, $`\varepsilon_a`$, and $`\Lambda_a`$ for the corresponding entries. The base-node grid formulas give $`l_a=2l^{\mathrm{row}}_\tau(a)+u`$, with $`l^{\mathrm{row}}_\tau`$ the [row parameter](../definitions/grh_row_parameter.md), and sign $`(-1)^{\max(a+1-k,0)}`$ by the [parity formula for the entry sign](grh_entry_sign_eq.md) with offset and second grid coordinate both zero. The index shift uses item 7 of the [total-function conventions](../definitions/grh_formalization_conventions.md), so the exponent is zero when $`a+1< k`$. In the first branch of the row parameter, $`k/2`$ is integral because $`k`$ is even. In the second branch, $`a=A+i`$ gives $`a+2-k=i+1`$. Substituting gives

```math
\begin{aligned}
 l_a&=k-2-2a+u, &\varepsilon_a&=1 &&(0\le a< A),\\
 l_{A+i}&=2\bigl(h_2-B-(i+1)h\bigr)+u, &\varepsilon_{A+i}&=(-1)^i &&(0\le i< M).
\end{aligned}
```

The entries $`l_a`$ decrease strictly within both blocks. Across the boundary, the last entry of the first block is $`2-k+u`$ and the first entry of the second block is $`-2(b_\tau+h)+u\le-2h+u`$. Since $`k\le r`$ and $`h\ge2r`$, the latter is strictly below the former. It follows that $`l_c< l_a`$ exactly when $`c>a`$.

The [Harish–Chandra gap at a grid node](grh_has_gap_grid_param.md) applies at offset zero and supplies injectivity, parity, and the opposite-sign gap. The [coordinate formula for twice the lowest](grh_two_mul_lowest_k_type.md) $`K`$-type weight therefore gives $`L_a=l_a-2\Lambda_a`$ as the signed count $`T_{R_=}`$ minus the signed count $`T_{R_{\ne}}`$, both evaluated at $`(l_\tau,\beta_z^{-1}(a))`$, where $`R_{\ne}(x,y)`$ means $`\varepsilon(x)\ne\varepsilon(y)`$. Reindexing the counts by $`\beta_z`$ and using the strict order just proved gives

```math
L_a=\sum_{c>a}\varepsilon_a\varepsilon_c-\sum_{c< a}\varepsilon_a\varepsilon_c,
\qquad |L_a|\le N-1,
```

where both sums range over $`c\in\mathrm{Fin}(N)`$. Indeed, a same-sign pair contributes a factor of $`1`$ and an opposite-sign pair a factor of $`-1`$, with the sign of the count determined by whether $`c>a`$ or $`c< a`$. There are $`N-1`$ terms in total. For $`a< A`$, the other entries of the first block contribute $`A-1-2a`$. The second block contributes $`\sum_{i=0}^{M-1}(-1)^i=u`$ because $`M=m+u`$ and $`m`$ is even. Consequently $`L_a=A-1-2a+u=l_a`$, so $`\Lambda_a=0`$ on the first block.

For $`0\le i< j< M`$, the formulas give

```math
2(\Lambda_{A+i}-\Lambda_{A+j})=2h(j-i)-L_{A+i}+L_{A+j}\ge 2h-2(N-1)>0,
```

since $`N-1\le r< h`$. For each $`0\le i< M`$ the second-block weight is

```math
\Lambda_{A+i}=-B+h_2-(i+1)h+\frac{u-L_{A+i}}{2}.
```

Here $`(N-1)/2\le h_2`$ and $`(u+N-1)/2\le h_2`$, since $`u\le1`$ and $`h_2\ge r\ge1`$. Using $`|L_{A+i}|\le N-1`$ and $`h=2h_2`$ yields

```math
-B-Mh\le \Lambda_{A+i}\le -B+2h_2-h=-B.
```

Finally, $`M=m+u\le r\le h`$, so the weight formula gives $`B+Mh=w_M(\tau)\le w_h(\tau)\le2B`$. Hence $`\Lambda_{A+i}\ge-w_M(\tau)\ge-2B\ge-3B`$, using $`B\ge0`$. The sign formulas and these weight properties give all five conditions for $`l_\tau`$ to be [steep](../definitions/grh_is_steep.md) for $`(\varepsilon,B_\tau,e)`$. Since $`\tau`$ was arbitrary and the construction of $`e`$ is independent of it, the same bijection works at every infinite place.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/SteepParameters.lean#L13-L29)

```lean
/-- For either grid z, one ordering e of the indices gives the signs and parameter of the node
(0, 0), offset 0, the shape `IsSteep` with bound w₀(τ) = `Data.w` 0 τ at every
infinite place τ. -/
lemma Data.exists_isSteep {P} (D : Data P) z : ∃ e : D.InitIndex 0 ⊕ Fin (2 * D.ϱ + 2 + z.toNat) ≃
  _, ∀ τ, IsSteep (D.gridParam z 0 0 0 τ) (D.w 0 τ) e := by
  let ν : D.GridIndex z 0 0 ≃ _ := D.gridNumber z
  use finSumFinEquiv.trans ((finCongr (by grind [n])).trans ν.symm), fun τ ↦ ?_
  have p x : D.gridSigns z 0 0 0 x = entrySign 0 0 (ν x + 1 - D.k) ∧ D.gridParam z 0 0 0 τ x =
    2 * D.rowParameter τ (ν x) + z.toNat := by cases z <;> aesop
  have : D.w D.h τ ≤ 2 * D.w 0 τ := by grind [(D.nat_le_of_hasLogBound : D.h ^ 2 ≤ D.w 0 τ)]
  have g
    y : let L := 2 * D.rowParameter τ (ν y) + z.toNat - 2 * (D.gridParam z 0 0 0 τ).lowestKType y
    let N := D.r + z.toNat; |L| ≤ N ∧
    (ν y + 1 < D.k → L + N = ↑(N + N ⊓ D.k - 1 - 2 * ν y - (N - D.k) % 2)) := by
    simp_rw [two_mul_lowestKType (hasGap_gridParam ..), twoRho, Finset.card_filter,
      reindex_equiv ν.symm, p, ν.apply_symm_apply, entrySign_eq]; generalize (ν y).1 = a
    induction D.r + _ <;> simp [Finset.univ_eq_empty, ↓Fin.sum_univ_castSucc,
      eq_ite_iff] at *; grind (splits:=20) [rowParameter]
  constructor <;> simp [StrictAnti, neg_one_pow_eq_ite] <;> norm_cast <;> grind [rowParameter, Bool,
    entrySign_eq]
```
