---
type: lemma
title: "The powers of the chosen root of unity form a tight frame"
status: draft
source:
  kind: note
depends_on: [grh_inv_alpha_mem, grh_is_primitive_root_zeta, grh_phi_algebra_map, grh_gap_inst_weil_data_e]
uses_definitions: [grh_parameters_2, grh_parameters_n1, grh_parameters_k, grh_parameters_e, grh_parameters_zeta, grh_parameters_alpha, grh_cm_type_2, grh_weil_data, grh_is_tight_frame]
tags: [lean, filled-from-lean, tight-frame]
formal:
  system: lean4
  decl: "Parameters.isTightFrame_zeta_pow"
  module: "New.Curve.TightFrameExists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/TightFrameExists.lean"
  lines: "59-61"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), let $`s\in\mathbb N`$, let $`N_1=N_1(P,s)`$ be the [natural number](../definitions/grh_parameters_n1.md) $`N_1`$, let $`E=E(P,s)`$ be the [cyclotomic field](../definitions/grh_parameters_e.md) with its CM type and Weil datum, and let $`\zeta\in E`$ be the [chosen primitive](../definitions/grh_parameters_zeta.md) $`N_1`$-th root of unity. Then for every $`k\in\mathbb N`$ the family $`(\zeta^h)_{0\le h< N_1}`$, with constant multiplicity $`k`$, is a [tight frame](../definitions/grh_is_tight_frame.md) of length $`kN_1`$.

## Proof

**Step 1 (setup).** Write $`N=N_1(P,s)`$. Then $`N\ge1`$: the parameter record has $`N_0\mid2(d+1)`$, which forces $`N_0>0`$, and $`N=N_0\cdot3^{c}2^s`$, where $`c=\lfloor\log_3 s\rfloor+5`$ and $`\lfloor\log_3 0\rfloor=0`$. Let $`K=K(P)=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ be the [imaginary quadratic field](../definitions/grh_parameters_k.md), so that $`E`$ is a $`K`$-algebra. By [the Weil datum](grh_gap_inst_weil_data_e.md) on $`E`$, the finite idele of the Weil datum on $`E`$ is $`\alpha=\alpha(P,s)`$, the [finite idele](../definitions/grh_parameters_alpha.md) of $`P`$ and $`s`$. Let $`\Phi_v\colon E\to\mathbb C`$, for $`v`$ an infinite place of $`E`$, be the embeddings of the [CM type structure](../definitions/grh_cm_type_2.md) on $`E`$. Fix $`k\in\mathbb N`$. In the notation of the [tight frame definition](../definitions/grh_is_tight_frame.md), the index set is $`I=\{0,1,\dots,N-1\}`$, with $`w_h=\zeta^h`$, $`m(h)=k`$ and $`M=kN`$. We check its two conditions.

By [primitivity](grh_is_primitive_root_zeta.md) of $`\zeta`$, $`\zeta^N=1`$, and for $`m\in\mathbb N`$, $`\zeta^m=1`$ implies $`N\mid m`$.

**Step 2 (integrality).** Let $`0\le h< N`$. Since $`\zeta`$ is a root of the monic polynomial $`X^N-1\in\mathbb Z[X]`$, it is integral over $`\mathbb Z`$, so $`\zeta\in\mathcal O_E`$ and hence $`\zeta^h\in\mathcal O_E`$. Every element $`x\in\mathcal O_E`$ has $`|x|_w\le1`$ at every finite place $`w`$ of $`E`$. So its diagonal image in $`\mathbb A_{E,f}`$ lies in $`\widehat{\mathcal O}_E`$. (This is the standard inclusion $`\mathcal O_E\subseteq\widehat{\mathcal O}_E`$.) By [integrality](grh_inv_alpha_mem.md) of $`\alpha^{-1}`$, the finite adele $`\alpha^{-1}`$ lies in $`\widehat{\mathcal O}_E`$. Since $`\widehat{\mathcal O}_E`$ is a subring of $`\mathbb A_{E,f}`$, the product $`\alpha^{-1}w_h=\alpha^{-1}\zeta^h`$ lies in $`\widehat{\mathcal O}_E`$. This is condition 1, for every index $`h`$.

**Step 3 (reduction to a geometric sum).** Fix infinite places $`\sigma,\tau`$ of $`E`$, and put $`a=\Phi_\sigma(\zeta)`$, $`b=\Phi_\tau(\zeta)\in\mathbb C`$. Since $`\Phi_\sigma,\Phi_\tau`$ are ring homomorphisms, $`a^N=b^N=1`$. As $`N\ge1`$, this gives $`|b|^N=1`$, hence $`|b|=1`$, $`b\ne0`$ and $`\bar b=b^{-1}`$. Put $`u=ab^{-1}`$. Then $`u^N=a^N(b^N)^{-1}=1`$. For each $`0\le h< N`$,

```math
m(h)\,\Phi_\sigma(w_h)\,\overline{\Phi_\tau(w_h)}=k\,a^h\,\bar b^{\,h}=k\,a^hb^{-h}=k\,u^h,
```

and therefore

```math
\sum_{h=0}^{N-1}m(h)\,\Phi_\sigma(w_h)\,\overline{\Phi_\tau(w_h)}=k\sum_{h=0}^{N-1}u^h .
```

**Step 4 (the case $`\sigma=\tau`$).** Then $`a=b`$ and $`u=1`$, so the sum equals $`k\cdot N=M`$, as required.

**Step 5 (the case $`\sigma\ne\tau`$).** We first show $`u\ne1`$. Suppose $`u=1`$, i.e. $`\Phi_\sigma(\zeta)=\Phi_\tau(\zeta)`$. By [the embeddings](grh_phi_algebra_map.md) on $`K`$, $`\Phi_\sigma`$ and $`\Phi_\tau`$ restrict to the inclusion $`K\hookrightarrow\mathbb C`$ on the image of $`K`$ in $`E`$, so both are $`K`$-algebra homomorphisms $`E\to\mathbb C`$.

Next, $`E`$ is generated as a $`K`$-algebra by $`\zeta`$. Indeed, $`E`$ is the splitting field over $`K`$ of the $`N`$-th cyclotomic polynomial, so it is generated over $`K`$ by the roots of that polynomial in $`E`$. Each root $`\xi`$ satisfies $`\xi^N=1`$. The $`N`$ distinct elements $`\zeta^j`$, $`0\le j< N`$ (distinct by primitivity), are roots of $`X^N-1`$. That polynomial has at most $`N`$ roots in the field $`E`$, so $`\xi`$ is a power of $`\zeta`$. Hence $`E=K[\zeta]`$.

Two $`K`$-algebra homomorphisms that agree on a generating set are equal, so $`\Phi_\sigma=\Phi_\tau`$. By the defining axiom of a CM type structure, $`\Phi_v`$ induces the place $`v`$ for every infinite place $`v`$. Thus $`\sigma`$ is the place induced by $`\Phi_\sigma=\Phi_\tau`$, which is $`\tau`$. This contradicts $`\sigma\ne\tau`$, so $`u\ne1`$.

Hence, by the finite geometric series formula,

```math
\sum_{h=0}^{N-1}u^h=\frac{u^N-1}{u-1}=\frac{1-1}{u-1}=0,
```

and the sum in Step 3 is $`k\cdot0=0`$, as required.

Steps 4 and 5 give condition 2 for all pairs $`\sigma,\tau`$. Together with Step 2, the family $`(\zeta^h)_{0\le h< N_1}`$ with constant multiplicity $`k`$ is a tight frame of length $`kN_1`$. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/TightFrameExists.lean#L59-L61)

```lean
lemma Parameters.isTightFrame_zeta_pow k :
  IsTightFrame (fun i : Fin (N₁ P s) ↦ P.ζ s ^ i.1) (fun _ ↦ k) (k * P.N₁ s) :=
```
