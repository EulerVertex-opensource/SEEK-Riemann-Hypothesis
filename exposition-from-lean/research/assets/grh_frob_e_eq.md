---
type: lemma
title: "Compatibility of Iterated Chart Frobenius with the Ambient Action on E"
status: draft
source:
  kind: note
depends_on: [grh_phi_pow_smul]
uses_definitions: [grh_kummer_chart, grh_chart_s, grh_chart_e, grh_chart_phi, grh_frob_group_phi, grh_frob_group, grh_frob_e]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.frobE_eq"
  module: "Lib.PadicHodge.WachKisin.KummerChart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/KummerChart.lean"
  lines: "107-107"
  statement_hash: "1923dd3ddc3c"
  proof_hash: "cf22d5a01a9c"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for this data. Write $`c`$ for the underlying chart of $`k`$, let $`S\subseteq A_{\inf}=W(\mathcal O^\flat)`$ be the [image](../definitions/grh_chart_s.md) of the chart’s power-series map, and write $`\iota\colon S\hookrightarrow A_{\inf}`$ for the inclusion. Let $`E\in S`$ be the [chart element](../definitions/grh_chart_e.md), the image of $`X^{e}A(X)+p`$, where $`A(X)`$ is the chart’s power-series unit. Write $`\varphi|_S`$ for the [Frobenius endomorphism](../definitions/grh_chart_phi.md) of $`S`$ and $`(\varphi^1,1_\Gamma)`$ for the [Frobenius element](../definitions/grh_frob_group_phi.md) of the [Frobenius group](../definitions/grh_frob_group.md) $`\varphi^{\mathbb Z}\times\Gamma`$, so that its $`a`$-th power is $`(\varphi^a,1_\Gamma)`$. Let $`\varphi`$ denote the Witt Frobenius automorphism of $`A_{\inf}`$ (induced by $`u\mapsto u^p`$ on $`\mathcal O^\flat`$). The group $`\varphi^{\mathbb Z}\times\Gamma`$ acts on $`A_{\inf}`$ via the Witt-vector action induced from $`\mathcal O^\flat`$, in which $`(\varphi^n,g)`$ acts by $`x\mapsto\varphi^{\circ n}(j(g)\cdot x)`$ for $`n\in\mathbb Z`$ and $`g\in\Gamma`$, with negative powers given by inverse iterates. For every $`a\in\mathbb N`$, the [Frobenius iterate](../definitions/grh_frob_e.md) $`\varphi^a(E)=(\varphi|_S)^{\circ a}(E)`$ satisfies the following equality in $`A_{\inf}`$.

```math
\iota\bigl(\varphi^a(E)\bigr)=(\varphi^a,1_\Gamma)\cdot\iota(E).
```

## Proof

By definition of the [Frobenius endomorphism](../definitions/grh_chart_phi.md) of $`S`$, $`\iota\bigl(\varphi|_S(s)\bigr)=\varphi(\iota(s))`$ for every $`s\in S`$, so induction on $`a\in\mathbb N`$ gives $`\iota\bigl((\varphi|_S)^{\circ a}(E)\bigr)=\varphi^{\circ a}(\iota(E))`$ (the base case $`a=0`$ being the identity). On the other hand, since $`p`$ is prime and $`j\colon\Gamma\to G_p`$ is a homomorphism with open image, [natural powers of the Frobenius element act by iterated Frobenius](grh_phi_pow_smul.md): because $`j(1_\Gamma)=1_{G_p}`$ acts trivially on $`A_{\inf}`$, we have $`(\varphi^a,1_\Gamma)\cdot\iota(E)=\varphi^{\circ a}(\iota(E))`$ for every $`a\in\mathbb N`$ (including the identity when $`a=0`$). Comparing the two expressions yields $`\iota\bigl(\varphi^a(E)\bigr)=(\varphi^a,1_\Gamma)\cdot\iota(E)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/KummerChart.lean#L107-L107)

```lean
lemma frobE_eq : (k.frobE a).1 = φ ^ a • k.E := by erw [phi_pow_smul, k.coe_φ_pow]
```
