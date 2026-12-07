---
type: lemma
title: "Divisibility by the Frobenius iterate of a chart element"
status: draft
source:
  kind: note
depends_on: [lib_ker_theta_generator_criterion, lib_ker_theta_generated_by_xi]
uses_definitions: [grh_lift_chart, grh_frob_e, grh_chart_s, grh_chart_e]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.frobE_dvd_iff"
  module: "Lib.PadicHodge.WachKisin.ChartScalars"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/ChartScalars.lean"
  lines: "27-29"
  statement_hash: "35f28a5b4689"
  proof_hash: "b91647643e46"
---

## Statement

Let $`p`$ be prime, and let $`A_{\inf}=W(\mathcal O_C^\flat)`$ be the ring of $`p`$-typical Witt vectors of the tilt of the ring of integers $`\mathcal O_C`$ of $`\mathbb C_p`$. Write $`\varphi`$ for the Frobenius automorphism of $`A_{\inf}`$ and $`\theta\colon A_{\inf}\to\mathcal O_C`$ for Fontaine’s homomorphism. Let $`c=(f,\alpha,A(X),\varpi^\flat,e)`$ be a [chart](../definitions/grh_lift_chart.md), let $`S\subseteq A_{\inf}`$ be the [image](../definitions/grh_chart_s.md) of its power series map $`\alpha\colon W(\mathbb F_{p^{f}})[[X]]\to A_{\inf}`$, and let $`E=\alpha(X^{e}A(X)+p)\in S`$ be the [chart element](../definitions/grh_chart_e.md), where $`e`$ and $`A(X)`$ are the chart’s exponent and unit series. For every $`n\in\mathbb N`$ and $`a\in A_{\inf}`$,

```math
\varphi^n(E)\mid a\text{ in } A_{\inf}
\quad\Longleftrightarrow\quad
\theta\bigl(\varphi^{-n}(a)\bigr)=0\text{ in }\mathcal O_C.
```

Here $`\varphi^n(E)`$ is the [Frobenius iterate of the chart element](../definitions/grh_frob_e.md), computed using the Frobenius endomorphism of $`S`$ and then viewed in $`A_{\inf}`$. The case $`n=0`$ uses the identity map.

## Proof

The [generator criterion](../library/fontaine_corps_periodes_padiques/assets/lib_ker_theta_generator_criterion.md) applies to the [chart element](../definitions/grh_chart_e.md) $`E`$ once $`E\in\ker\theta`$ is established. Since $`\alpha`$ is a $`W(\mathbb F_{p^f})`$-algebra homomorphism, $`E=\alpha(X^eA(X)+p)`$, which by the definition of a [chart](../definitions/grh_lift_chart.md) is associated in $`A_{\inf}`$ to $`\xi`$. By [the theorem](../library/bhatt_integral_padic_hodge/assets/lib_ker_theta_generated_by_xi.md) that $`\xi`$ generates $`\ker\theta`$, $`\ker\theta=\xi A_{\inf}=EA_{\inf}`$. (In terms of the cited criterion: $`E`$ lies in $`\ker\theta`$ and its reduction modulo $`p`$ has the same valuation $`1`$ as that of $`\xi`$.)

The Frobenius of $`S`$ is the restriction of $`\varphi`$, so the [Frobenius iterate](../definitions/grh_frob_e.md) $`\varphi^n(E)`$, viewed in $`A_{\inf}`$, is $`\varphi^n`$ applied to $`E`$ in $`A_{\inf}`$. As $`\varphi`$ is a ring automorphism of $`A_{\inf}`$,
```math
\varphi^n(E)\mid a\iff E\mid\varphi^{-n}(a)\iff\varphi^{-n}(a)\in\ker\theta\iff\theta\bigl(\varphi^{-n}(a)\bigr)=0 .
```
For $`n=0`$ all maps involved are the identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/ChartScalars.lean#L27-L29)

```lean
lemma Lift.frobE_dvd_iff {c : Lift.Chart} {n a} : (c.frobE n).1 ∣ a ↔
  thetaPhiInv n a = 0 := by erw [c.coe_φ_pow, theta_eq_zero_iff_xi_dvd,
  ← c.associated_E_xi.dvd_iff_dvd_left, inv_pow, ← map_dvd_iff_dvd_symm (_ : RingAut _)]; simp
```
