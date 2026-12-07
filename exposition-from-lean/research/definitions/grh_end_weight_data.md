---
type: definition
title: "Weight data for the last-column grid lifts"
status: draft
depends_on: [grh_end_index, grh_is_lift_weight, grh_grid_weight, grh_is_hc_param_2, grh_grid_param, grh_data_h, grh_data_t, grh_pair_sign, grh_fits_ranks, grh_grid_index, grh_data_w, grh_grid_block_equiv, grh_row_parameter]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.endWeightData"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "161-174"
  statement_hash: "e4831d28055e"
  proof_hash: "98917504a221"
uses_definitions: []
---

## Statement

Given parameters $`P`$, admissible data $`D:\mathrm{Data}(P)`$, and a Boolean $`z`$, let $`\delta=0`$ if $`z`$ is false and $`\delta=1`$ if $`z`$ is true. Write $`\Phi`$ for the infinite places of the CM field $`E`$ of $`D`$, let $`m`$ and $`r`$ be the natural numbers $`m`$ and $`r`$ of $`D`$, and let $`t=5r`$ be the [natural number](grh_data_t.md) $`t`$ of $`D`$. For each $`j\in\mathbb N`$, let $`I_j=I_z(j,m)`$ be the [index set](grh_grid_index.md) of the terminal grid node $`(z,j,m)`$ and set

```math
N_j=|I_j|=r+\delta+j(t+\delta)+m\max(t-\delta,0).
```

For a rank $`N\in\mathbb N`$ and a place $`\tau\in\Phi`$, the [grid weight](grh_grid_weight.md) $`\mathrm{wt}_{z,j}`$ used at step $`j`$ is

```math
G_j(N,\tau)=\left\lfloor\frac{N+1-\delta}{2}\right\rfloor-w_{j+1}(\tau),
\qquad w_a(\tau)=w(a,\tau).
```

Here $`w(a,\tau)`$ is the [weight](grh_data_w.md) of $`D`$ at $`a`$ and $`\tau`$. Set $`L_j=-l^{0}_{z,j,m}`$, the pointwise negative of the [doubled Harish–Chandra parameter](grh_grid_param.md) at $`(z,j,m)`$, so $`L_j(\tau,\cdot)`$ is an integer vector on $`I_j`$. To spell out its entries, use the [block numbering](grh_grid_block_equiv.md) $`\beta_{z,j,m}`$ to label $`I_j`$ by the disjoint union of $`r+\delta`$ base indices, $`j`$ blocks of size $`t+\delta`$, and $`m`$ blocks of size $`\max(t-\delta,0)`$. All labels start at zero. At $`\tau`$, the intermediate entry $`Y`$ is $`2\,l^{\mathrm{row}}_\tau(a)`$ at base index $`a`$, $`2w_{\ell+1}(\tau)+t-1-2b`$ at position $`b`$ of block $`\ell`$ in the second summand, and $`t-1-2(w_{\ell+1}(\tau)+\delta)-2b`$ at position $`b`$ of block $`\ell`$ in the third summand. Then $`L_j`$ has entry $`-(Y+1)`$ if $`z`$ is true, $`-(Y-1)`$ if $`z`$ is false and $`j+m`$ is odd, and $`-Y`$ otherwise. With $`k=\max(r+1-m,0)`$ and $`h_2=r^8`$, the natural numbers $`k`$ and $`h_2`$ of $`D`$, the [row parameter](grh_row_parameter.md) $`l^{\mathrm{row}}_\tau(a)`$ is $`\lfloor k/2\rfloor-1-a`$ when $`a+1< k`$ and $`h_2-w_{\max(a+2-k,0)}(\tau)`$ otherwise. The weight $`w_a(\tau)`$ is $`b_1+ah+h_2`$ at a thick place and $`b_2+ah+h_2`$ elsewhere, where $`b_1,b_2`$ are the base weights of $`D`$ and $`h=2h_2`$ is the [gap](grh_data_h.md) of $`D`$.

We write $`(\kappa^{\mathrm{end}}_z,(e^{\mathrm{end}}_{z,j})_j)`$ for the weight data of grid $`z`$ returned by the definition: a single column-multiplicity function $`\kappa=\kappa^{\mathrm{end}}_z:\Phi\times\mathbb N\to\mathbb N`$, an exponent family $`e:\mathbb N\times\Phi\to\mathbb Z`$ with $`e_j=e^{\mathrm{end}}_{z,j}`$, and the following certificates. For every $`j\in\mathbb N`$, one has $`N_j< N_{j+1}`$ and, at every $`\tau\in\Phi`$,

```math
\begin{aligned}
\kappa(\tau,u)&=0 &&\text{for every }u\in\mathbb N\text{ with }N_j< u< N_{j+1},\\
e_j(\tau)&=G_j(N_{j+1},\tau)+\kappa(\tau,N_j),\\
e_{j+1}(\tau)&=G_j(N_j,\tau).
\end{aligned}
```

For every $`j\in\mathbb N`$ with $`j\le m`$ and every $`\tau\in\Phi`$, the vector $`L_j(\tau,\cdot)`$ is injective, and for every $`x\in I_j`$ there is a $`p\in\mathbb N`$ with $`p< N_j`$ such that

```math
L_j(\tau,x)=2\left(e_j(\tau)+\sum_{p< u< N_j}\kappa(\tau,u)\right)+N_j-1-2p.
```

The sum ranges over natural heights $`u`$. The parameter and exponent formulas use integer arithmetic, with natural ranks, indices, and multiplicities viewed as integers where they occur in those formulas.

Put $`d=t+\delta`$. Since $`t`$ [is odd](../assets/grh_t_odd.md), $`d>0`$, so $`N_{j+1}=N_j+d>N_j`$ for every $`j`$. At offset zero the [grid gap theorem](../assets/grh_has_gap_grid_param.md) applies at $`(z,0,m)`$, and [negation preserves the gap](../assets/grh_has_gap_neg.md). Thus at every $`\tau`$, $`L_0(\tau,\cdot)`$ has gap $`h`$. It is injective, $`L_0(\tau,x)+N_0-1`$ is even for every $`x`$, and entries at indices with opposite grid signs are separated by at least $`2h`$.

For the first edge we need $`1\le m`$. The upper logarithmic exponent of $`1`$ is $`0`$ by [the constant rule, part 3](../assets/grh_has_log_bound_rules.md), and the lower exponent of $`m`$ is $`(\log x)/2`$ by [the scale bound, part 4](../assets/grh_has_log_bound_scales.md). The datum has $`0< s\le 32\log x`$, since $`s=22(a+1)`$ for some $`a\in\mathbb N`$. Thus $`0<(\log x)/2`$, and [natural-number comparison](../assets/grh_nat_le_of_has_log_bound.md) gives $`1\le m`$.

Fix $`\tau`$ and suppress it in the formulas. The [single-step grid correspondence](../assets/grh_params_correspond_grid.md) applies to the horizontal edge from $`(z,0,m)`$ to $`(z,1,m)`$ at offset zero, since both target indices are at most $`m`$. It relates the negated grid parameters $`L_0,L_1`$. Both sign vectors are [constantly](../assets/grh_grid_signs_eq_one.md) $`+1`$ because the column index is $`m`$. For each source column $`x\in I_0`$, the unmatched alternative would require an absolute value to be less than $`N_0-N_1<0`$. Hence $`x`$ has a matched row. The centered entry of that row equals the negative of the centered column entry, namely $`L_0(x)-2G_0(N_1)+N_1`$, and the positive pair sign makes this exceed $`N_1-N_0`$. Consequently $`2G_0(N_1)< L_0(x)+N_0`$. The right side is odd by the gap parity, so

```math
G_0(N_1)\le \left\lfloor\frac{L_0(x)}2\right\rfloor+\left\lfloor\frac{N_0}2\right\rfloor.
```

To construct the returned data, the definition chooses $`\kappa`$ using the [existence of Harish–Chandra parameters with a prescribed tail](../assets/grh_exists_is_hc_param_of_le.md) at $`L_0`$, with input exponent $`G_0(N_1,\cdot)`$. The chosen witness satisfies the displayed parameter condition at $`j=0`$ with $`e_0(\tau)=G_0(N_1,\tau)+\kappa(\tau,N_0)`$. For every $`\tau`$ and every height $`u>N_0`$, the witness has the prescribed tail

```math
\kappa(\tau,u)=
\begin{cases}
\max(h-t-\delta,0),&u=N_a\text{ for some }a\in\mathbb N,\\
0,&\text{otherwise}.
\end{cases}
```

The initial formula for $`e_0`$ and the displayed formula for $`e_{j+1}`$ give the returned family at every natural index.

For each $`j`$, no rank $`N_a`$ lies strictly between $`N_j`$ and $`N_{j+1}`$, so the prescribed tail vanishes at every intermediate height. For $`j\ge1`$ the tail also gives $`\kappa(\tau,N_j)=h-d`$, since $`N_j>N_0`$ and $`d\le t+1\le h_2< h`$ by the [rank sum bound](../assets/grh_k_add_t_add_one_le_h2.md). At each place $`w_{j+1}-w_j=h`$, while $`N_{j+1}=N_{j-1}+2d`$ increases the floor in the grid weight by exactly $`d`$. Hence for $`j\ge1`$,

```math
e_j-G_j(N_{j+1})=G_{j-1}(N_{j-1})-G_j(N_{j+1})=h-d=\kappa(\tau,N_j).
```

At $`j=0`$ the choice of $`e_0`$ gives $`e_0-G_0(N_1)=\kappa(\tau,N_0)`$ directly. Together with strict rank growth and vanishing at intermediate heights, this verifies the [lift-weight condition](grh_is_lift_weight.md) on every edge.

Finally, suppose $`j+1\le m`$ and $`L_j`$ is the parameter of $`(\kappa,e_j)`$. The [single-step grid correspondence](../assets/grh_params_correspond_grid.md) relates $`L_j`$ and $`L_{j+1}`$ on the horizontal edge at offset zero, with weights $`G_j(N_j)`$ and $`G_j(N_{j+1})`$. The target indices $`j+1,m`$ are at most $`m`$, and [both sign vectors are positive](../assets/grh_grid_signs_eq_one.md) at column $`m`$. Applying the [definite parameter correspondence](../assets/grh_params_correspond_iff.md) with the induction hypothesis and the lift-weight condition just proved gives $`L_{j+1}`$ as the parameter of the same $`\kappa`$ with exponent $`G_j(N_j)=e_{j+1}`$. The base witness therefore gives the parameter condition for all $`j\le m`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L161-L174)

```lean
/-- There are column multiplicities κ and exponents e_j with (κ, e_j) going up (`IsLiftWeight`) from
node (j, m) to (j+1, m) along the weight `Data.gridWeight` at the larger rank, e_{j+1} that at
the smaller, and (κ, e_j) of parameter −`Data.gridParam` at (j, m), j ≤ m. -/
def endWeightData : let ι := D.EndIndex z; Σ' κ, Σ' e : ℕ → _, (∀ j,
    IsLiftWeight (ι j) (ι (j + 1)) κ (D.gridWeight z j (ι (j + 1))) (e j) ∧ D.gridWeight z j (ι j) =
    e (j + 1)) ∧ ∀ j ≤ D.m, IsHCParam κ (e j) (-D.gridParam z 0 j D.m) := by
  intro ι; have hp j h := D.paramsCorrespond_grid true z 0 j _ rfl h .refl
  have s :=
    @strictMono_nat_of_lt_succ _ _ (Fintype.card <| ι ·) (by simp [ι, card_gridIndex, D.t_odd.pos])
  choose κ H using exists_isHCParam_of_le (e := D.gridWeight z 0 (ι 1)) (fun _ ↦
    (Set.range (Fintype.card <| ι ·)).indicator fun _ ↦ D.h - D.t - z.toNat)
    (D.hasGap_gridParam · z 0 D.m |>.neg) (hp 0 D.nat_le_of_hasLogBound · |>.rec (by
    simp [IsMatchedPair, pairSign, gridSigns_eq_one]; grind-ring -linarith -ac -order))
  refine ⟨κ, _, (⟨·, Nat.rec (fun _ ↦ H.1) (by grind [IsHCParam.paramsCorrespond_iff,
    gridSigns_eq_one])⟩) fun j ↦ .imp_left (⟨·, s (by simp), rfl⟩) ?_⟩
  simp +contextual [ι, H, FitsRanks, s.monotone.ne_of_lt_of_lt_nat j, funext_iff, s _, (s.monotone
    j.zero_le).trans_lt]; cases z <;> simp [gridWeight, card_gridIndex] <;> grind
```
