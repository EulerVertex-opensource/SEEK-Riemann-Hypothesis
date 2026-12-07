---
type: lemma
title: "Integer powers of the inverse Frobenius image of the chart element lie in the de Rham filtration"
status: draft
source:
  kind: note
depends_on: [grh_frob_e_eq]
uses_definitions: [grh_hodge_fil, grh_t_unit_2, grh_kummer_chart, grh_frob_e]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.frobE_zpow_mem_hodgeFil"
  module: "Lib.PadicHodge.WachKisin.DeRhamValues"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/DeRhamValues.lean"
  lines: "61-63"
  statement_hash: "8fe91cbbf665"
  proof_hash: "f27b4a6d7238"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and fix a [Kummer chart](../definitions/grh_kummer_chart.md) $`k`$ for $`(\Gamma,j)`$. Write $`S\subseteq A_{\inf}`$ for the chart subalgebra, $`E\in S`$ for its distinguished element, and $`\varphi|_S`$ for its Frobenius endomorphism. Let $`\varphi`$ be the Frobenius automorphism of $`A_{\inf}`$ and let $`\varphi^{-a}\colon A_{\inf}\to B_{\mathrm{dR}}`$ be the inverse Frobenius followed by the de Rham structure map. For every $`a\in\mathbb N`$ and every $`m\in\mathbb Z`$, viewing the [Frobenius iterate](../definitions/grh_frob_e.md) $`\varphi^a(E)=(\varphi|_S)^a(E)`$ as an element of $`A_{\inf}`$, one has
```math
\bigl(\varphi^{-a}(\varphi^a(E))\bigr)^m\in \mathrm{Fil}^m B_{\mathrm{dR}}=t^m B_{\mathrm{dR}}^+.
```
Here $`t`$ is [Fontaine’s period, regarded as a unit](../definitions/grh_t_unit_2.md) of $`B_{\mathrm{dR}}=\mathrm{Frac}(B_{\mathrm{dR}}^+)`$, $`\mathrm{Fil}^m B_{\mathrm{dR}}`$ is the [de Rham filtration](../definitions/grh_hodge_fil.md), and integer powers in the displayed assertion are taken in that field.

## Proof

Since $`\varphi^{-a}`$ undoes $`\varphi^a`$, the element in question is the image of $`E`$ in $`B_{\mathrm{dR}}`$. As $`E`$ generates $`\ker\theta`$, its image is a uniformizer of the discrete valuation ring $`B_{\mathrm{dR}}^+`$, so it equals $`vt`$ with $`v`$ a unit of $`B_{\mathrm{dR}}^+`$; hence $`(vt)^m=v^mt^m\in t^mB_{\mathrm{dR}}^+`$ for every $`m\in\mathbb Z`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/DeRhamValues.lean#L61-L63)

```lean
/-- For every a ≥ 0 and every integer m, the m-th power of the image of φ^a(E) under φ^{−a}
followed by A_inf → B_dR lies in t^m B_dR^+. -/
lemma frobE_zpow_mem_hodgeFil a m : phiInvToBdR a (k.frobE a) ^ m ∈ hodgeFil m :=
  ((k.associated_E_xi.map _).trans BdRPlus.associated_xi_tPeriod).rec fun w e ↦ mem_hodgeFil.2
  ⟨↑(w ^ m)⁻¹, by cases m <;> simp [phiInvToBdR, frobE_eq, tUnit, ← e, mul_pow, field] <;> rfl⟩
```
