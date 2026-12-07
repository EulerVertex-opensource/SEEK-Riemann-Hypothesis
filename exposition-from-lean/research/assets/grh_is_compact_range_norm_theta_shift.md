---
type: lemma
title: "The values at zero of the theta shifts of a theta function have compact range of absolute values"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fin_complex_space, grh_lattice_form_2, grh_is_appell_humbert, grh_theta_space, grh_theta_shift, grh_riemann_form]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsAppellHumbert.isCompact_range_norm_thetaShift"
  module: "Lib.Shimura.ComplexTheta.ThetaDimension"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/ComplexTheta/ThetaDimension.lean"
  lines: "75-77"
---

## Statement

Let $`V`$ be a [finite-dimensional complex normed space](../definitions/grh_fin_complex_space.md) and let $`L\subseteq V`$ be a $`\mathbb Z`$-submodule that is a full-rank lattice: $`L`$ is discrete and spans $`V`$ over $`\mathbb R`$. Let $`B`$ be a [real–complex form tagged](../definitions/grh_lattice_form_2.md) by $`L`$ and $`\chi\colon V\to\mathbb C`$ a function such that $`(B,\chi)`$ is [Appell–Humbert data](../definitions/grh_is_appell_humbert.md) for $`L`$. Let $`f`$ belong to the [theta space](../definitions/grh_theta_space.md) $`\Theta_L(B,\chi)`$. Then the set
```math
\bigl\{\,|(\mathrm{sh}^B_a f)(0)|\;:\;a\in V\,\bigr\}\subseteq\mathbb R
```
is compact, where $`\mathrm{sh}^B_a`$ is the [twisted translation](../definitions/grh_theta_shift.md) by $`a`$, so $`(\mathrm{sh}^B_af)(0)=\exp(-B(a,a)/2)f(a)`$.

## Proof

Define $`g\colon V\to\mathbb R`$ by $`g(a)=|(\mathrm{sh}^B_af)(0)|`$. The set in the statement is the range $`g(V)`$. We show that $`g`$ is continuous and $`L`$-periodic, and then use that a continuous $`L`$-periodic function on $`V`$ has compact range.

**Step 1 (a formula for $`g`$).** By the definition of the [twisted translation](../definitions/grh_theta_shift.md), $`(\mathrm{sh}^B_af)(0)=\exp\bigl(-B(a,0)-B(a,a)/2\bigr)f(0+a)`$. Since $`B(a)`$ is complex-linear, $`B(a,0)=0`$. Hence
```math
g(a)=\bigl|\exp\bigl(-B(a,a)/2\bigr)\,f(a)\bigr|\qquad(a\in V).
```

**Step 2 (continuity).** The map $`a\mapsto B(a,a)`$ is continuous. It is the composite of the continuous map $`a\mapsto(B(a),a)`$ from $`V`$ to $`\mathcal L_{\mathbb C}(V,\mathbb C)\times V`$, which is continuous because $`B`$ is a continuous real-linear map, with the evaluation map $`(T,v)\mapsto T(v)`$, which is continuous for the operator norm since $`|T(v)-T'(v')|\le\|T-T'\|\,\|v\|+\|T'\|\,\|v-v'\|`$. The complex exponential is continuous, so $`a\mapsto\exp(-B(a,a)/2)`$ is continuous. Since $`f`$ is in the [theta space](../definitions/grh_theta_space.md), $`f`$ is complex Fréchet differentiable at every point of $`V`$, hence continuous. The product of the two continuous complex-valued maps is continuous, and so is its absolute value. By Step 1, $`g`$ is continuous.

**Step 3 (periodicity).** Let $`u\in V`$ and $`l\in L`$.

*Claim 1 (lattice shift at $`0`$).* For every $`u\in V`$ and $`l\in L`$,
```math
(\mathrm{sh}^B_{u+l}f)(0)=\exp\bigl(-\pi i\,E_B(u,l)\bigr)\,\chi(l)\,(\mathrm{sh}^B_uf)(0).
```

*Proof of Claim 1.* By the definition of the [twisted translation](../definitions/grh_theta_shift.md) and $`B(a,0)=0`$ (complex-linearity of $`B(a)`$),
```math
(\mathrm{sh}^B_{u+l}f)(0)=\exp\Bigl(-\tfrac{B(u+l,u+l)}{2}\Bigr)f(u+l),\qquad(\mathrm{sh}^B_uf)(0)=\exp\Bigl(-\tfrac{B(u,u)}{2}\Bigr)f(u).
```
Since $`f\in\Theta_L(B,\chi)`$, the defining functional equation of the [theta space](../definitions/grh_theta_space.md) at the point $`z=u`$ gives
```math
f(u+l)=\chi(l)\exp\Bigl(B(l,u)+\tfrac{B(l,l)}{2}\Bigr)f(u).
```
Because $`B`$ is real-linear in the first variable and each $`B(a)`$ is complex-linear, $`B(u+l,u+l)=B(u,u)+B(u,l)+B(l,u)+B(l,l)`$. Hence, using $`\exp(x)\exp(y)=\exp(x+y)`$,
```math
(\mathrm{sh}^B_{u+l}f)(0)=\chi(l)\exp\Bigl(-\tfrac{B(u,u)}{2}-\tfrac{B(u,l)}{2}-\tfrac{B(l,u)}{2}-\tfrac{B(l,l)}{2}+B(l,u)+\tfrac{B(l,l)}{2}\Bigr)f(u)
=\chi(l)\exp\Bigl(\tfrac{B(l,u)-B(u,l)}{2}\Bigr)(\mathrm{sh}^B_uf)(0).
```
By condition 1 of [Appell–Humbert data](../definitions/grh_is_appell_humbert.md), $`\mathrm{Re}B(l,u)=\mathrm{Re}B(u,l)`$, so $`B(l,u)-B(u,l)=i\mathrm{Im}\bigl(B(l,u)-B(u,l)\bigr)=2\pi i\,E_B(l,u)`$ by the formula for the [Riemann form](../definitions/grh_riemann_form.md). That formula also gives $`E_B(l,u)=-E_B(u,l)`$. Therefore $`\tfrac{B(l,u)-B(u,l)}{2}=-\pi i\,E_B(u,l)`$, which proves Claim 1. $`\square`$

Taking absolute values in Claim 1 gives
```math
g(u+l)=\bigl|\exp\bigl(-\pi i\,E_B(u,l)\bigr)\bigr|\,|\chi(l)|\,g(u)=g(u).
```
Indeed, the [Riemann form](../definitions/grh_riemann_form.md) $`E_B(u,l)`$ is a real number, so $`-\pi iE_B(u,l)`$ is purely imaginary and its exponential has absolute value $`1`$. Also $`|\chi(l)|=1`$ by condition 2 of [Appell–Humbert data](../definitions/grh_is_appell_humbert.md), since $`l\in L`$. So $`g(u+l)=g(u)`$ for all $`u\in V`$ and $`l\in L`$.

**Step 4 (compactness of the range).** We use the standard fact that a continuous function on a finite-dimensional real normed space that is periodic with respect to a full-rank lattice has compact range. For completeness, here is the argument. View $`V`$ as a finite-dimensional real normed space. A discrete $`\mathbb Z`$-submodule $`L`$ that spans $`V`$ over $`\mathbb R`$ is a free $`\mathbb Z`$-module with a $`\mathbb Z`$-basis $`b_1,\dots,b_n`$ that is also an $`\mathbb R`$-basis of $`V`$ by the standard structure theorem for lattices. Let
```math
P=\Bigl\{\textstyle\sum_{i=1}^nt_ib_i\;:\;t_i\in[0,1]\Bigr\}.
```
$`P`$ is the image of the compact cube $`[0,1]^n`$ under the continuous map $`(t_i)\mapsto\sum_it_ib_i`$, so $`P`$ is compact. Every $`z\in V`$ can be written as $`z=\sum_ix_ib_i`$ with $`x_i\in\mathbb R`$. Then $`z=p+l`$ with $`p=\sum_i(x_i-\lfloor x_i\rfloor)b_i\in P`$ and $`l=\sum_i\lfloor x_i\rfloor b_i\in L`$. By Step 3, $`g(z)=g(p)`$. Hence $`g(V)=g(P)`$. This set is the continuous image (Step 2) of a compact set, so it is compact.

Therefore $`\{|(\mathrm{sh}^B_af)(0)|:a\in V\}=g(V)`$ is a compact subset of $`\mathbb R`$. $`\blacksquare`$

The proof needs no positivity assumption on the Riemann form.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/ComplexTheta/ThetaDimension.lean#L75-L77)

```lean
variable {V : Type} [FinComplexSpace V] {L : Submodule ℤ V} [IsFullRankLattice L] {B :
  LatticeForm L} {χ f} [hB : IsAppellHumbert B χ] [hp : IsPosRiemann B] (hf : f ∈ B.thetaSpace χ)

include hB hf
omit hp

lemma IsAppellHumbert.isCompact_range_norm_thetaShift : IsCompact (.range (‖B.thetaShift · f 0‖)) :=
  isCompact_range_of_periodic L _
  (.norm (.mul (by fun_prop) (by simp [hf.1.continuous]))) (by simp_all [thetaShift_add_mem hf])
```
