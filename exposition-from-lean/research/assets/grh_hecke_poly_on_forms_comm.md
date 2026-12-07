---
type: lemma
title: "Commutativity of Hecke polynomial operators on forms"
status: draft
source:
  kind: note
depends_on: [grh_hecke_split_comm, grh_mem_spherical_at]
uses_definitions: [grh_hecke_poly_on_forms, grh_hecke_poly_eval, grh_hecke_poly_op, grh_aux_pair_2, grh_cm_type_2, grh_form_v, grh_hecke_split, grh_level_form]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "AuxPair.heckePolyOnForms_comm"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "78-82"
  statement_hash: "93d19fa57673"
  proof_hash: "610b499903d3"
---

## Statement

Let $`E`$ be a CM number field equipped with a [CM type](../definitions/grh_cm_type_2.md), let $`r,n`$ be finite index sets, and let $`O`$ be an [auxiliary pair](../definitions/grh_aux_pair_2.md) for $`(E,r,n)`$. Write $`V=\mathcal F_V(O)`$ for its complex vector space of [level forms at auxiliary level](../definitions/grh_form_v.md) and $`S=\Sigma_O\cup\overline{\Sigma_O}`$, where $`\Sigma_O`$ is the set of chosen and twist finite places of $`O`$. An overline denotes CM conjugation of a finite place or the set of conjugates of a set of finite places. For a finite place $`v`$ with $`\overline{v}\ne v`$ and $`v\notin S`$, write $`H_v(Z)`$ for the complex-linear [Hecke polynomial operator on auxiliary forms](../definitions/grh_hecke_poly_on_forms.md) at $`v`$ and parameter $`Z\in\mathbb C`$.

Fix a finite place $`w`$ of $`E`$ with $`\overline{w}\ne w`$ and $`w\notin S`$. For every finite place $`u`$ of $`E`$ with $`\overline{u}\ne u`$ and $`u\notin S`$, every $`X,Y\in\mathbb C`$, and every $`y\in V`$,
```math
H_w(X)\bigl(H_u(Y)y\bigr)=H_u(Y)\bigl(H_w(X)y\bigr).
```
The same equality holds when $`u=w`$ or $`u=\overline w`$, without any hypothesis of [Weil data](../definitions/grh_weil_data.md) on $`E`$.

## Proof

Let $`\pi`$ be the right-translation representation on algebraic forms underlying $`V`$, and let $`\widetilde y`$ denote the underlying ambient form of $`y`$. Set $`d=|n|`$. For $`v=w,u`$, write $`T_{v,i}`$ for the [Hecke operator at the split place](../definitions/grh_hecke_split.md) $`v`$ in this representation. By the definitions of the [Hecke polynomial as an operator at a split finite place](../definitions/grh_hecke_poly_op.md) and [Hecke polynomial evaluation](../definitions/grh_hecke_poly_eval.md), the ambient operator whose restriction is $`H_v(Z)`$ is
```math
P_v(Z)=\sum_{i=0}^{d}c_{v,i}(Z)T_{v,i},\qquad
c_{v,i}(Z)=(-Z)^i q_v^{\binom{i}{2}},
```
where $`q_v`$ is the absolute norm of the prime ideal defining $`v`$, viewed in $`\mathbb C`$. The sum includes both endpoints.

Let $`W_v`$ be the subspace of vectors in the representation $`\pi`$ that are spherical at $`v`$, meaning they are fixed by the elements of the standard integral subgroup whose components outside $`\{v,\overline v\}`$ are the identity. Since $`w,u\notin S`$, [level forms are spherical at both places](grh_mem_spherical_at.md), so
```math
\widetilde y\in W_w,\qquad
\widetilde y\in W_u.
```

Let $`\iota`$ be the inclusion of $`V`$ into the ambient space of algebraic forms, so that $`\iota y=\widetilde y`$. For $`v=w,u`$, the split and off-level hypotheses give the [Hecke polynomial operator on auxiliary forms](../definitions/grh_hecke_poly_on_forms.md) as the restriction of $`P_v(Z)`$ with domain and codomain $`V`$. Hence $`\iota(H_v(Z)z)=P_v(Z)\iota z`$ for every [level form](../definitions/grh_level_form.md) $`z\in V`$. Applying this identity twice in each order gives
```math
\begin{aligned}
\iota\bigl(H_w(X)(H_u(Y)y)\bigr)&=P_w(X)P_u(Y)\widetilde y,\\
\iota\bigl(H_u(Y)(H_w(X)y)\bigr)&=P_u(Y)P_w(X)\widetilde y.
\end{aligned}
```

By [commutativity of split-place Hecke operators on spherical vectors](grh_hecke_split_comm.md), the two sphericality facts and the split hypotheses imply that for every $`i,j\in\mathbb N`$,
```math
T_{w,i}\bigl(T_{u,j}\widetilde y\bigr)
=T_{u,j}\bigl(T_{w,i}\widetilde y\bigr).
```
This commutativity holds for coincident and conjugate places as well as for other pairs.

Expand the two polynomial operators using linearity. Distribute scalar multiplication over the finite sums, combine successive scalar multiplications, apply the preceding commutation identity term by term, commute the complex coefficients, and interchange the finite sums.
```math
\begin{aligned}
P_w(X)P_u(Y)\widetilde y
&=\sum_{i=0}^{d}\sum_{j=0}^{d}
 c_{w,i}(X)c_{u,j}(Y)\,
 T_{w,i}(T_{u,j}\widetilde y)\\
&=\sum_{i=0}^{d}\sum_{j=0}^{d}
 c_{u,j}(Y)c_{w,i}(X)\,
 T_{u,j}(T_{w,i}\widetilde y)\\
&=\sum_{j=0}^{d}\sum_{i=0}^{d}
 c_{u,j}(Y)c_{w,i}(X)\,
 T_{u,j}(T_{w,i}\widetilde y)\\
&=P_u(Y)P_w(X)\widetilde y.
\end{aligned}
```
Evaluating both restricted compositions as ambient compositions gives equality of their underlying forms. The inclusion of the subspace $`V`$ is injective, so the desired equality holds in $`V`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L78-L82)

```lean
lemma AuxPair.heckePolyOnForms_comm {u} (h : star u ≠ u) s X Y y : O.heckePolyOnForms hw hS X
  (O.heckePolyOnForms h s Y y) = O.heckePolyOnForms h s Y (O.heckePolyOnForms hw hS X
  y) := Subtype.ext (by (repeat erw [coe_restrict_apply]); simpa [heckeSplit_comm hw, heckePolyOp,
  heckePolyEval, Finset.smul_sum, smul_smul, *, mul_comm, ↓mem_sphericalAt, -Set.Sum.elim_range]
  using Finset.sum_comm)
```
