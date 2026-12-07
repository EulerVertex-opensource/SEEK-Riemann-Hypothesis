---
type: lemma
title: "The doubled Harish–Chandra parameter on $Y_m$"
status: draft
source:
  kind: note
depends_on: [grh_k_pos, grh_hc_parameter_eq_of_steps, grh_m_eq_two_mul_varrho_add_two, grh_diagram_weight_apply, grh_has_gap_grid_param]
uses_definitions: [grh_is_hc_param_2, grh_columns_y, grh_last_entry, grh_param_y, grh_data_y, grh_grid_block_equiv, grh_row_parameter, grh_data_h, grh_data_t, grh_kept_columns, grh_reduced_half_gap, grh_hc_parameter, grh_grid_param, grh_parameters_2, grh_data_2, grh_data_w, grh_data_kappa]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.isHCParam_Y"
  module: "New.Exchange.AlgebraicPartDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/AlgebraicPartDefs.lean"
  lines: "25-38"
  statement_hash: "9c5b90bc3574"
  proof_hash: "6d4173669793"
---

## Statement

For every [parameter record](../definitions/grh_parameters_2.md) $`P`$ and every [admissible datum](../definitions/grh_data_2.md) $`D`$ for $`P`$, let $`m`$ be the number of theta lifts and $`N=|I_{Y_m}|`$, where $`I_{Y_m}`$ is the finite [basis index set](../definitions/grh_data_y.md) of $`Y_m`$. At each infinite place $`\tau`$ of the field $`E`$ of $`D`$, let $`\ell_\tau=l_{Y_m}(\tau)\colon I_{Y_m}\to\mathbb Z`$ be the [doubled parameter](../definitions/grh_param_y.md) of $`Y_m`$, let $`c_Y(\tau,u)`$ for $`u\in\mathbb N`$ be the [number of columns of height](../definitions/grh_columns_y.md) $`u`$, and let $`e_m(\tau)=\lfloor n_{m-1}/2\rfloor-w_m(\tau)`$ be the [determinant exponent](../definitions/grh_last_entry.md), with $`n_{m-1}`$ the rank at stage $`m-1`$ and $`w_m(\tau)`$ the weight. Then $`\ell_\tau`$ is injective, and for every $`x\in I_{Y_m}`$ there exists $`p\in\mathbb N`$ with $`p< N`$ such that

```math
\ell_\tau(x)=2\left(e_m(\tau)+\sum_{p< u< N}c_Y(\tau,u)\right)+N-1-2p.
```

The sum is over natural numbers $`u`$, and the expression for the parameter is evaluated in $`\mathbb Z`$.

## Proof

Fix $`D`$ and $`\tau`$. Write $`K=k`$ for the column rank, $`A=K-1`$, $`T=t+1=5r+1`$, $`H=h=2r^8`$ for the weight gap, and $`W_j=w_j(\tau)`$ for the [weight](../definitions/grh_data_w.md), where $`r`$ is the row rank. Let $`B`$ be $`b_1`$ if $`\tau\in \mathrm{Thick}`$ and $`b_2`$ otherwise. Thus $`W_j=B+jH+H/2`$.

The requirements on $`D`$ that $`m`$ is a power of $`2`$ and $`r`$ a power of $`3`$ give that $`m\ge 2`$ is even and $`r\ge 3`$ is odd. By [the positivity of the rank](grh_k_pos.md), the natural subtraction defining $`K`$ gives $`K+m=r+1`$. Hence $`K`$ is even and at least $`2`$, $`r=A+m`$, and $`T`$ is even. Also $`H=2r^8\ge 2r^3\ge 18r\ge T`$, and $`K\le r+1\le T`$. Consequently $`C=(H-T)/2`$ is a nonnegative integer and is the value of the [reduced half-gap](../definitions/grh_reduced_half_gap.md) $`\max\{h_2-\lfloor(t+1)/2\rfloor,0\}`$.

The definition of $`l_{Y_m}`$ identifies $`\ell_\tau`$ with the [doubled Harish–Chandra parameter at a grid node](../definitions/grh_grid_param.md) $`l^{0}_{\mathrm{false},0,m}(\tau)`$, at grid $`\mathrm{false}`$, offset $`0`$, and indices $`(0,m)`$. The hypothesis of [the Harish–Chandra gap at a grid node](grh_has_gap_grid_param.md) holds because the offset is zero, and a parameter with a gap is injective. For the entry calculation, the [block numbering](../definitions/grh_grid_block_equiv.md) $`\beta_{\mathrm{false},0,m}`$ gives a base index $`0\le y< r`$ or a block index $`(a,b_0)`$ with $`0\le a< m`$ and $`0\le b_0< T-1`$. The other summand is empty because the first grid index is $`0`$. In particular,

```math
N=r+m(T-1)=A+mT.
```

Since $`m`$ is even, the parity adjustment in $`l^{0}_{\mathrm{false},0,m}`$ is zero. Thus the value at a base index is $`2l^{\mathrm{row}}_\tau(y)`$, and the value at $`(a,b_0)`$ is $`T-2-2W_{a+1}-2b_0`$.

Define an integer sequence $`L`$ on $`0\le p< N`$ as follows. For $`p\ge A`$, write $`p=A+aT+b`$ by Euclidean division, with $`0\le a< m`$ and $`0\le b< T`$. Set

```math
L(p)=\begin{cases}
K-2-2p,&p< A,\\
-2\bigl(B+(a+1)H\bigr),&p=A+aT,\\
T-2W_{a+1}-2b,&p=A+aT+b,\quad 1\le b< T.
\end{cases}
```

The two branches of the [row parameter](../definitions/grh_row_parameter.md) give $`2l^{\mathrm{row}}_\tau(y)=K-2-2y`$ for $`y< A`$ and $`2l^{\mathrm{row}}_\tau(y)=-2(B+(y-A+1)H)`$ for $`y\ge A`$. Therefore a base index $`y\le A`$ has value $`L(y)`$, including $`y=A`$ by the second branch. For $`y>A`$, set $`a=y-A`$. Since $`y< r=A+m`$, the base index has value $`L(A+aT)`$ with $`a< m`$. A block index $`(a,b_0)`$ has value $`L(A+aT+b_0+1)`$ because $`1\le b_0+1< T`$. All these positions lie below $`N`$.

Write $`c(u)=\kappa'(u)`$ for the [kept columns](../definitions/grh_kept_columns.md) and $`\kappa(u)=\kappa_\tau(u)`$ for the [number of columns of height](../definitions/grh_data_kappa.md) $`u`$. By definition, $`c(u)=C`$ if $`u\ge K`$ and $`T\mid u-K`$, and $`c(u)=0`$ otherwise. If $`\mathbin{\dot{-}}`$ denotes natural subtraction truncated at zero, then

```math
c_Y(\tau,u)=c(u)+\bigl(\kappa(u+1)\mathbin{\dot{-}} c(u+1)\bigr).
```

We verify $`L(p)-L(p+1)=2+2c_Y(\tau,p+1)`$ for $`p+1< N`$. If $`p< A-1`$, both entries use the first branch. Here $`c(p+1)=0`$ and $`2\le p+2< K`$, so $`\kappa(p+2)=c(p+2)=0`$. The difference is $`2`$.

At $`p=A-1=K-2`$, we have $`c(p+1)=0`$ and $`c(p+2)=c(K)=C`$. Since $`K\ge 2`$, the height-$`K`$ branch of $`\kappa_\tau`$ applies. The inequality $`B+H\ge K/2`$ gives

```math
W_1-\frac{K+T}{2}=B+H-\frac K2+C\ge C.
```

Thus neither natural subtraction affects $`c_Y(\tau,p+1)=B+H-K/2`$. The difference of the entries is $`(2-K)+2(B+H)=2+2c_Y(\tau,p+1)`$.

For $`p=A+aT+b`$, first take $`b=0`$. Then $`p+1=K+aT`$ and $`p+2=K+aT+1`$, so $`c(p+1)=C`$ and $`\kappa(p+2)=c(p+2)=0`$. The difference of the entries is $`H-T+2=2+2C`$. For $`1\le b\le T-2`$, the heights $`p+1`$ and $`p+2`$ are both incongruent to $`K`$ modulo $`T`$, and $`p+2>K`$. Hence $`c_Y(\tau,p+1)=0`$, and the third branch gives a difference of $`2`$. Finally, if $`b=T-1`$ and $`p+1< N`$, then $`c(p+1)=0`$ and $`p+2=K+(a+1)T`$. At this height $`\kappa(p+2)=H-T=2C`$ and $`c(p+2)=C`$, so $`c_Y(\tau,p+1)=C`$. The next entry is $`-2(B+(a+2)H)`$, and using $`W_{a+1}=B+(a+1)H+H/2`$ gives a difference of $`H-T+2=2+2C`$.

To identify the sequence, put $`q=N-1=A+(m-1)T+(T-1)`$. The last branch gives $`L(q)=2-T-2W_m`$. The sum in the [integer Harish–Chandra parameter](../definitions/grh_hc_parameter.md) $`l_{c_Y,e_m}`$ at $`q`$ is empty by [the coordinate formula for the diagram weight](grh_diagram_weight_apply.md). Moreover $`n_{m-1}=K+(m-1)T=N+1-T`$ is even. The definition of $`e_m`$ at $`m>0`$ therefore yields

```math
2e_m(\tau)+N-1-2q=n_{m-1}-2W_m-N+1=2-T-2W_m=L(q).
```

The adjacent differences and this equality at $`q< N`$ are the hypotheses of [the determination of the Harish–Chandra parameter by its steps and one value](grh_hc_parameter_eq_of_steps.md). Equivalently, the tail sum in $`l_{c_Y,e_m}`$ loses exactly $`c_Y(\tau,p+1)`$ from $`p`$ to $`p+1`$, so the two sequences have equal adjacent differences and agree everywhere by backward induction from $`q`$. The positions exhibited for the base and block indices now give the required equality for every $`x\in I_{Y_m}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/AlgebraicPartDefs.lean#L25-L38)

```lean
/-- At each infinite place the doubled parameter on Y_m has distinct entries, each an entry of
twice the Harish-Chandra parameter of the weight (`Data.columnsY`, `Data.lastEntry` m). -/
lemma Data.isHCParam_Y : IsHCParam D.columnsY (D.lastEntry D.m)
  (D.paramY D.m) := have ⟨k, _⟩ := Nat.exists_eq_add_one.2 D.k_pos
  have hL {T} x := ((@finProdFinEquiv D.m T x).natAdd k).2
  by refine fun τ ↦ ⟨(hasGap_gridParam ..).1,
    (?_ : _ = Fintype.card (D.Y _)) ▸ ((@gridBlockEquiv _ _ D false 0).forall_congr' fun _ ↦
    exists_congr fun _ ↦ and_congr_right (hcParameter_eq_of_steps τ (fun p ↦ 2 * (D.rowParameter
    τ (p ⊓ k) - p.sub k) - (D.h - D.t.succ) * (2 * ((p - k) / D.t.succ) + (p - k) % D.t.succ ⊓ 1 :))
    (fun p ↦ dite (p < k) ?_ ?_) (hL (⟨_, D.m_eq_two_mul_varrho_add_two.ge⟩, ⊤)) ?_
    _ · |>.congr_right)).mpr fun | .inl (.inl ⟨y, _⟩) => if _ : y ≤
    k then ⟨y, ?_⟩ else ⟨_, hL (⟨y - k, ?_⟩, 0), ?_⟩ | .inr (a, b) => ⟨_, hL (a,
    b.succ), ?_⟩⟩ <;> simp_intro .. [*, tsub_eq_zero_of_le, le_of_lt, columnsY, κ, keptColumns,
    Nat.succ_div, Nat.succ_sub, rowParameter, reducedHalfGap, w, hcParameter, lastEntry, n,
    Nat.add_mul_div_left, paramY, m_eq_two_mul_varrho_add_two, gridParam, Nat.dvd_iff_mod_eq_zero,
    Nat.mod_eq_of_lt, Nat.div_eq_of_lt] <;> grind [sum_eq_zero, diagramWeight_apply]
```
