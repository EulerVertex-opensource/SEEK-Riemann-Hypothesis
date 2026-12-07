---
type: lemma
title: "Preservation of the Hodge filtration under powers of an inverse Frobenius image"
status: draft
source:
  kind: note
depends_on: [grh_algebra_map_mem_hodge_fil_one_iff, grh_phi_inv_to_bd_r_mem_hodge_fil_one_iff]
uses_definitions: [grh_hodge_fil, grh_kummer_chart, grh_frob_e]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.mul_mem_hodgeFil_iff_of_not_frobE_dvd"
  module: "Lib.PadicHodge.WachKisin.DeRhamValues"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/DeRhamValues.lean"
  lines: "54-57"
  statement_hash: "34d867c0f627"
  proof_hash: "81b345eaa206"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and fix a [Kummer chart](../definitions/grh_kummer_chart.md) $`k`$ over $`\Gamma`$. Write $`E\in S`$ for its chart element, where $`S\subseteq A_{\inf}`$ is the chart subalgebra, and write $`\varphi^a(E)`$ for the [Frobenius iterates](../definitions/grh_frob_e.md) of $`E`$ under the Frobenius endomorphism of $`S`$. Let $`a\in\mathbb N`$, $`r\in A_{\inf}`$, $`n\in\mathbb Z`$, and $`x\in B_{\mathrm{dR}}`$. Suppose that the image of $`\varphi^a(E)`$ in $`A_{\inf}`$ does not divide $`r`$ in $`A_{\inf}`$. Then for every $`m\in\mathbb Z`$,

```math
\bigl(\varphi^{-a}(r)\bigr)^m x\in \mathrm{Fil}^n B_{\mathrm{dR}}
\quad\Longleftrightarrow\quad
x\in \mathrm{Fil}^n B_{\mathrm{dR}}.
```

Here $`\varphi^{-a}\colon A_{\inf}\to B_{\mathrm{dR}}`$ is the inverse Frobenius followed by the de Rham structure map $`\iota\colon A_{\inf}\to B_{\mathrm{dR}}`$, and $`\mathrm{Fil}^n B_{\mathrm{dR}}=t^nB_{\mathrm{dR}}^+`$ is the [de Rham filtration](../definitions/grh_hodge_fil.md), with $`t`$ Fontaine’s nonzero period viewed in $`B_{\mathrm{dR}}`$. Integer powers are taken in $`B_{\mathrm{dR}}`$, with the convention $`0^{-1}=0`$.

## Proof

The element $`y=\varphi^{-a}(r)`$ lies in $`B_{\mathrm{dR}}^+`$, and since $`\varphi^a(E)\nmid r`$ it does not lie in $`\mathrm{Fil}^1 B_{\mathrm{dR}}=tB_{\mathrm{dR}}^+`$, the maximal ideal of the discrete valuation ring $`B_{\mathrm{dR}}^+`$. Hence $`y`$ is a unit of $`B_{\mathrm{dR}}^+`$, so $`y^m`$ is a unit for every $`m\in\mathbb Z`$, and multiplication by a unit of $`B_{\mathrm{dR}}^+`$ preserves $`t^nB_{\mathrm{dR}}^+`$ in both directions.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/DeRhamValues.lean#L54-L57)

```lean
/-- If r in A_inf is not divisible by φ^a(E), then for integers m, n and x in B_dR, φ^{−a}(r)^m·x
lies in tⁿB_dR^+ if and only if x does. -/
lemma mul_mem_hodgeFil_iff_of_not_frobE_dvd (hr : ¬↑(k.frobE a) ∣ r) (m : ℤ) :
  phiInvToBdR a r ^ m * x ∈ hodgeFil n ↔ x ∈ hodgeFil n := .trans
  (by cases m <;> simp [Units.smul_def, smul_def'] <;> rfl) (smul_mem_iff' _ ((BdRPlus.isUnit_iff.2
  (hr ∘ phiInvToBdR_mem_hodgeFil_one_iff.1 ∘ algebraMap_mem_hodgeFil_one_iff.2)).unit ^ m))
```
