---
type: lemma
title: "Bounds, dominance, and holomorphic gaps for the conjugate holomorphic and kernel weights"
status: draft
source:
  kind: note
depends_on: [grh_card_row_index, grh_n_star_bounds, grh_has_gap_grid_param, grh_w_le_two_mul_b, grh_has_gap_param_w, grh_has_gap_neg, grh_two_mul_lowest_k_type]
uses_definitions: [grh_signs_w, grh_conj_hol_weight, grh_data_b, grh_is_k_dominant, grh_order_w, grh_kernel_weight, grh_has_hol_gap, grh_n_star, grh_to_hc_param, grh_param_w, grh_row_index, grh_data_w, grh_data_h, grh_signs_y, grh_basis_number, grh_data_2, grh_data_b1, grh_data_b2, grh_data_e, grh_data_f, grh_data_h2, grh_data_k, grh_data_t, grh_hc_param_has_gap, grh_lift_index, grh_lowest_k_type, grh_parameters_2, grh_pos_rank, grh_row_parameter, grh_staircase_weight, grh_aux_pair, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "Data.conjHolWeight_kernelWeight_bounds"
  module: "New.Exchange.GridModuli"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridModuli.lean"
  lines: "78-87"
  statement_hash: "3eb72f6bf546"
  proof_hash: "042c10482843"
---

## Statement

Let $`P`$ be a [parameter datum](../definitions/grh_parameters_2.md) and let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) for $`P`$. For every natural number $`j`$ in the [lift-index range](../definitions/grh_lift_index.md) $`1\le j\le m_D`$ and every infinite place $`\tau`$ of the [field](../definitions/grh_data_e.md) $`E_D`$, let $`I=I_{Y_0}`$ be the [row index set](../definitions/grh_row_index.md). Let $`s=\varepsilon_{\bullet}(j)`$ be the [sign function](../definitions/grh_signs_w.md) of $`W_j`$, and let $`o`$ be the [signed order](../definitions/grh_order_w.md) on the basis of the untwisted auxiliary pair at index $`j`$. Write $`K=\Lambda^{\mathrm{conj}}(j,\tau)`$ for the [conjugate holomorphic weight](../definitions/grh_conj_hol_weight.md) and $`U`$ for the [kernel weight](../definitions/grh_kernel_weight.md) at $`(j,\tau)`$.

The signs take values in $`\{+1,-1\}`$ and the order and both weights take values in $`\mathbb Z`$. Write $`b=\exp(\log b_D)`$ for the [scale](../definitions/grh_data_b.md) of $`D`$ and $`N_*`$ [↗](../definitions/grh_n_star.md) for $`2ft^3`$, where $`f`$ is the [number of infinite places](../definitions/grh_data_f.md) of $`E_D`$ and $`t=5r_D`$ is the [grid width](../definitions/grh_data_t.md). Then $`|K(i)|\le 5b`$ for every $`i\in I`$, with the absolute value viewed in $`\mathbb R`$. Both weights are $`K`$-dominant [↗](../definitions/grh_is_k_dominant.md) for $`(s,o)`$. For every $`i,i'\in I`$ such that $`s(i)=s(i')`$ and $`o(i)< o(i')`$, one has $`K(i')\le K(i)`$ and $`U(i')\le U(i)`$. Both weights have [holomorphic gap](../definitions/grh_has_hol_gap.md) $`300N_*`$. For every $`i,i'\in I`$ such that $`s(i)=+1`$ and $`s(i')=-1`$, one has

```math
K(i)+300N_*\le K(i'),\qquad U(i)+300N_*\le U(i').
```

## Proof

Write $`r=r_D`$, $`m=m_D`$, $`H=h_2(D)=r^8`$ for the [half-gap](../definitions/grh_data_h2.md), and $`G=300N_*`$. The [bounds for the grid parameter](grh_n_star_bounds.md) give $`2r\le b`$ in $`\mathbb R`$ and $`G+t\le H`$ in $`\mathbb N`$.

Admissibility gives that $`m\ge2`$ is a power of two and $`r\ge3`$ is a power of three. If $`m=2`$, then $`r\ge m`$. If $`m\ge4`$, the admissible scale bounds on $`m`$ and $`r`$ give

```math
r\ge \exp(5\log x^{(D)})=\bigl(\exp(\log x^{(D)}/2)\bigr)^{10}\ge (m/2)^{10}\ge m,
```

where the last inequality uses $`m/2\ge2`$. Thus the [column rank](../definitions/grh_data_k.md) $`k_0=k_D^{\mathrm{col}}`$ is $`r+1-m`$, with $`1\le k_0\le r`$, by item 7 of the [total-function conventions](../definitions/grh_formalization_conventions.md) since $`m\le r+1`$. Put $`d=m-j`$ and let $`a=r-d=k_0+j-1`$ be the [positive rank](../definitions/grh_pos_rank.md), so $`1\le a\le r`$. By the [row count](grh_card_row_index.md) $`|I|=r`$, the [chosen row numbering](../definitions/grh_basis_number.md) $`\beta`$ identifies $`I`$ with $`\{0,\ldots,r-1\}`$. By the definition of $`s`$, the positive rows have numbers $`v< a`$, and the negative rows have numbers $`v\ge a`$. The ordinal of the [auxiliary pair](../definitions/grh_aux_pair.md) at the trivial twist and index $`j`$ is $`v`$ on a positive row and $`r-1-v`$ on a negative row. Consequently the signed order $`o`$ is $`-1-v`$ on positive rows and $`r-1-v`$ on negative rows. In each sign block it is strictly decreasing in $`v`$.

Write $`w_u=w^{\mathrm{stage}}(u,\tau)`$ for the [weight](../definitions/grh_data_w.md) at stage $`u`$ and $`p(v)=l^{\mathrm{row}}(\tau,v)`$ for the [row parameter](../definitions/grh_row_parameter.md). By definition, $`w_u=B+2uH+H`$, where the fixed nonnegative integer $`B`$ equals $`b_1`$ [↗](../definitions/grh_data_b1.md) if $`\tau`$ is thick and $`b_2`$ [↗](../definitions/grh_data_b2.md) otherwise. The row parameter is

```math
p(v)=\begin{cases}
\lfloor k_0/2\rfloor-1-v,&v+1< k_0,\\
H-w_{v+2-k_0},&v+1\ge k_0.
\end{cases}
```

The weight index in the second branch satisfies $`1\le v+2-k_0\le m`$. The first branch decreases by $`1`$ at each step and has $`|p(v)|\le r`$. The second branch decreases by $`2H`$ at each step and begins at $`-B-2H<-r`$. This proves strict decrease throughout, including the transition if the first branch is present. The second branch has $`|p(v)|=w_{v+2-k_0}-H\le w_{m+1}`$. Since $`w_{m+1}\ge H\ge r`$, the same upper bound holds in the first branch.

The doubled parameter defining $`K`$ is $`l(v)=-2p(v)`$. For the present lift $`j`$ and infinite place $`\tau`$, the [gap bound for the doubled row parameter with lift signs](grh_has_gap_param_w.md) gives gap $`h_D`$, the [gap of the admissible datum](../definitions/grh_data_h.md), for $`2p`$ with signs $`s`$. By [negation of a gapped parameter](grh_has_gap_neg.md), $`l`$ satisfies the same [Harish–Chandra gap condition](../definitions/grh_hc_param_has_gap.md). Thus the [coordinate formula for twice the lowest](grh_two_mul_lowest_k_type.md) $`K`$-type weight expresses $`2K(v)`$ as $`l(v)`$ plus the opposite-sign signed count minus the same-sign signed count. Each signed count has absolute value at most $`r-1`$, since each other row contributes at most one in absolute value and the row $`v`$ contributes zero. With $`W=w_{m+1}`$, the bound $`|l(v)|\le 2W`$ therefore gives $`|K(v)|\le W+r-1\le 2W+r`$. Since $`m+1\le2m`$, the [upper bound of twice the scale](grh_w_le_two_mul_b.md) $`b`$ for the weights gives $`W\le2b`$ in $`\mathbb R`$. It follows that $`|K(v)|\le4b+r\le5b`$, using $`2r\le b`$.

The strict increase of $`l`$ gives an explicit formula for $`K`$. In the signed root count $`2\rho`$ over all rows, there are $`v`$ entries below $`l(v)`$ and $`r-1-v`$ above it, giving $`2v-r+1`$. Restricting the count to the same sign gives $`2v-a+1`$ on positive rows and $`2(v-a)-d+1`$ on negative rows. Thus the row value of the rounded root shift $`\lambda+\rho`$ is $`-p(v)+v-\lfloor r/2\rfloor`$. Subtracting the same-sign count as in the definition of the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type weight gives, with $`C=a-1-\lfloor r/2\rfloor`$,

```math
K(v)=-p(v)-v+C+r\,\mathbf 1_{\{v\ge a\}}.
```

Since the strictly decreasing integer sequence $`p`$ drops by at least $`1`$ at every step, $`-p(v)-v`$ is nondecreasing. The displayed formula and the decreasing order within each sign block give $`K`$-dominance. If $`d>0`$, the smallest negative-row value of $`K`$ is $`K(a)`$ and the largest positive-row value is $`K(a-1)`$. Both row numbers belong to the second branch of $`p`$, with weight indices $`j+1`$ and $`j`$ respectively. Hence

```math
K(a)-K(a-1)=p(a-1)-p(a)+r-1=2H+r-1\ge G.
```

For the kernel weight let $`N=|\mathcal I^\circ|`$, where $`\mathcal I^\circ`$ is the disjoint union of the row index set and the padding indices specified in the [definition of the kernel weight](../definitions/grh_kernel_weight.md). Let $`O=O_{\bullet,1}(j)`$ be the auxiliary pair at the trivial twist, put $`c(q)=k^-_O(\tau,q)`$ for the multiplicity of negative columns of height $`q`$ at $`\tau`$, and write $`\gamma`$ for the integer shift in $`U`$. After swapping the two spaces, the standard pair in the [staircase-weight construction](../definitions/grh_staircase_weight.md) for $`U`$ has row shift $`\gamma+N`$, oscillator sign $`-1`$, and $`N`$ positive columns. Its vacuum weight therefore subtracts $`N`$ on positive rows and subtracts zero on negative rows. Only the negative sign has staircase multiplicities. Writing $`o_0`$ for the auxiliary ordinal, the defining formula becomes

```math
U(v)=\begin{cases}
\gamma,&v< a,\\
\displaystyle\gamma+N+\sum_{o_0(v)< q< N}c(q),&v\ge a,
\end{cases}
```

where $`q`$ ranges over natural numbers. This is constant on positive rows. On negative rows $`o=o_0`$, and decreasing the ordinal enlarges the sum's index set. Since $`c(q)\ge0`$, this proves $`K`$-dominance for $`U`$.

Suppose $`d>0`$. For every negative row, $`o_0(v)=r-1-v\le d-1`$. Also $`d< r\le N`$, since $`\mathcal I^\circ`$ contains the row index set as a summand. Thus $`q=d`$ occurs in every negative-row sum, and each negative-row value exceeds the positive-row value by at least $`N+c(d)`$. At height $`d`$, the two row numbers in the [auxiliary-pair formula](../definitions/grh_aux_pair.md) for the negative column multiplicities $`k^-_O`$ are $`a-1`$ and $`a`$. In particular, $`p(a-1)=H-w_j`$ and $`p(a)=-H-w_j`$. The quotient in the negative column count is $`\lfloor t/2\rfloor`$ by item 8 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Substitution gives the following, since $`-\lfloor t/2\rfloor\le H`$.

```math
c(d)=\max\!\left(0,\min\!\left(H-w_j,-w_j-\lfloor t/2\rfloor\right)-(-H-w_j)-1\right)
=\max\!\left(0,H-\lfloor t/2\rfloor-1\right).
```

As $`t\ge1`$, one has $`\lfloor t/2\rfloor+1\le t`$. The bound $`G+t\le H`$ now gives $`c(d)\ge G`$, proving the required gap for $`U`$. If $`d=0`$, there are no negative rows, so both holomorphic-gap conditions hold vacuously.

Related results and definitions include the [Harish–Chandra gap at a grid node](grh_has_gap_grid_param.md) and the [signs on the basis indices](../definitions/grh_signs_y.md) of $`Y_j`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridModuli.lean#L78-L87)

```lean
lemma conjHolWeight_kernelWeight_bounds τ : let s := D.signsW j; let k := conjHolWeight j τ; (∀ i,
      |↑(k i)| ≤ 5 * D.b) ∧ IsKDominant s (orderW j) k ∧ IsKDominant s (orderW j) (kernelWeight j
      τ) ∧ HasHolGap s k (300 * nStar D) ∧ HasHolGap s (kernelWeight j τ) (300 * nStar D) := by
  and_intros <;> repeat intro
  grw [← Int.cast_abs, abs_lowestKType_le (D.hasGap_paramW _ τ).neg (L := 2 * D.w (D.m + 1) τ)
    (by grind [Pi.neg_apply, paramW]), card_rowIndex]; simp; grind [nStar_bounds, w_le_two_mul_b]
  iterate 2 cases Int.units_eq_one_or (D.signsW j ‹_›) <;> simp_all
    [orderW, -tsub_le_iff_right] <;> gcongr
  all_goals simp [*, -Nat.cast_sum]; grw [← Finset.single_le_sum (f := (untwistedAuxPair
    j).colsMinus τ) (a := D.m - j)] <;> grind [-Sum, Int.ofNat_le.2 D.nStar_bounds.2.1]
```
