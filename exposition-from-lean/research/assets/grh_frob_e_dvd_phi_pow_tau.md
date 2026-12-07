---
type: lemma
title: "Divisibility of Frobenius iterates of τ by chart Frobenius iterates"
status: draft
source:
  kind: note
depends_on: [lib_mu_ideal_intersection, grh_frob_group_phi_smul]
uses_definitions: [lib_ainf_cyclotomic_elements, grh_kummer_chart, grh_frob_e, grh_lift_chart]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.KummerChart.frobE_dvd_phi_pow_tau"
  module: "Lib.PadicHodge.WachKisin.KummerChart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/KummerChart.lean"
  lines: "153-155"
  statement_hash: "939d1aede1f2"
  proof_hash: "12726aa70d4b"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ whose image is open, and let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for this data. Write $`c`$ for its underlying chart and $`S_c\subseteq A_{\inf}`$ for the image of the chart’s power series map, where $`A_{\inf}=W(\mathcal O^{\flat})`$ is the ring of $`p`$-typical Witt vectors. Let $`\varphi`$ be Frobenius on $`A_{\inf}`$, let $`\varphi|_{S_c}`$ be its restriction to $`S_c`$, and let $`E\in S_c`$ be the image of the chart’s series $`X^eA(X)+p`$, with $`A(X)`$ the chart’s unit series. For $`a\in\mathbb N`$, write $`E_{c,a}`$ for the [Frobenius iterate](../definitions/grh_frob_e.md) $`\varphi^a(E)=(\varphi|_{S_c})^a(E)`$ viewed in $`A_{\inf}`$. Let $`\tau=[\varepsilon^{1/p}]-1`$ [↗](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md) be the fixed cyclotomic element of $`A_{\inf}`$, with brackets denoting the Teichmüller lift. For all $`a,b\in\mathbb N`$ with $`a< b`$, one has

```math
E_{c,a}\mid\varphi^b(\tau)\qquad\text{in }A_{\inf}.
```

## Proof

The cited [description](../library/bhatt_integral_padic_hodge/assets/lib_mu_ideal_intersection.md) of $`\mu A_{\inf}`$ is phrased with $`\xi`$ and $`\mu`$; here the chart element $`E`$ replaces $`\xi`$ (both generate $`\ker\theta`$), $`\tau=\varphi^{-1}(\mu)`$, and the indices are shifted. We use only the identity $`\mu=\xi\tau`$ (see the product $`\xi\tau`$) and the following facts.

Since the chart map is a $`W(\mathbb F_{p^f})`$-algebra homomorphism, $`E=\alpha(X^eA(X)+p)`$, which is associated to $`\xi`$ by the definition of a [chart](../definitions/grh_lift_chart.md). The Frobenius of $`S_c`$ is the restriction of $`\varphi`$, so $`E_{c,a}=\varphi^a(E)`$ in $`A_{\inf}`$, and it is associated to $`\varphi^a(\xi)`$ because $`\varphi`$ is a ring automorphism. Moreover $`\varphi(\tau)=[\varepsilon]-1=\mu`$, and $`\mu\mid\varphi(\mu)`$ because $`\varphi(\mu)=[\varepsilon]^p-1=\mu\sum_{i< p}[\varepsilon]^i`$; hence $`\mu\mid\varphi^m(\mu)`$ for every $`m\ge0`$.

Write $`b=a+m+1`$ with $`m\ge0`$. Then
```math
\varphi^b(\tau)=\varphi^{a+m}(\mu)=\varphi^a\bigl(\varphi^m(\mu)\bigr),
```
which is divisible by $`\varphi^a(\mu)=\varphi^a(\xi)\,\varphi^a(\tau)`$, hence by $`\varphi^a(\xi)`$, hence by its associate $`E_{c,a}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/KummerChart.lean#L153-L155)

```lean
lemma frobE_dvd_phi_pow_tau (h : a < b) :
  (k.frobE a).1 ∣ φ ^ b • tau := have ⟨b, e⟩ := a.exists_eq_add_of_lt h
  by simp [e, pow_add, mul_smul, frobGroup_phi_smul, phi_pow_smul b]
```
