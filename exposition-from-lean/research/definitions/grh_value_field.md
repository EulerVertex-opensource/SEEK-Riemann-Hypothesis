---
type: definition
title: "The de Rham value field of a Kummer chart"
status: draft
depends_on: [grh_bicommutant, grh_kummer_chart, lib_bdr, lib_bdr_plus, grh_bd_r_plus_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.valueField"
  module: "Lib.PadicHodge.WachKisin.DeRhamValues"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/DeRhamValues.lean"
  lines: "22-23"
  statement_hash: "9147a64ce271"
  proof_hash: "95fbcde2fc35"
uses_definitions: []
---

## Statement

Let $`p`$ be a prime and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image. Fix a [Kummer chart](grh_kummer_chart.md) $`k`$ for $`\Gamma`$, and write $`\Gamma'\leq\Gamma`$ for its distinguished subgroup. Since $`j(\Gamma)`$ is open in $`G_p`$ and the chart condition gives a neighborhood $`V`$ of $`1`$ in $`G_p`$ with $`j^{-1}(V)\subseteq\Gamma'`$, the subgroup $`j(\Gamma')\le G_p`$ is also open. Set $`K'=\overline{\mathbb Q}_p^{\,j(\Gamma')}`$ for its fixed field in $`\overline{\mathbb Q}_p`$. Let $`B_{\mathrm{dR}}^+`$ be the [positive de Rham period ring](grh_bd_r_plus_2.md) and let $`B_{\mathrm{dR}}=\mathrm{Frac}(B_{\mathrm{dR}}^+)`$ be the [de Rham period field](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr.md). Using the $`\theta`$-compatible $`\mathbb Q_p`$-algebra [embedding](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr_plus.md) of $`\overline{\mathbb Q}_p`$ into $`B_{\mathrm{dR}}^+`$, we view $`K'\subseteq\overline{\mathbb Q}_p`$ inside $`B_{\mathrm{dR}}`$ via the induced fraction-field algebra structure $`K'\hookrightarrow\overline{\mathbb Q}_p\to B_{\mathrm{dR}}^+\to B_{\mathrm{dR}}`$ ([parts 11–12](../assets/grh_period_ring_actions.md) of the period-ring actions).

Write $`S\subseteq A_{\inf}`$ for the image of the chart's $`W(\mathbb F_{p^f})`$-algebra map $`\alpha\colon W(\mathbb F_{p^f})[[X]]\to A_{\inf}`$, where $`f`$ is the positive integer parameter of $`k`$. Write $`S_B\subseteq B^+=A_{\max}[1/p]`$ for the [bicommutant](grh_bicommutant.md), the $`S`$-subalgebra of elements $`b`$ for which multiplication by $`b`$ commutes with every $`S`$-linear endomorphism of $`B^+`$ that preserves the image of $`A_{\max}`$ in $`B^+`$. The canonical algebra map $`A_{\inf}\to B^+`$ through $`A_{\max}`$ and the $`(\xi)`$-adic completion map $`B^+\to B_{\mathrm{dR}}^+`$ of the [positive de Rham period ring](grh_bd_r_plus_2.md) compose with the fraction-field inclusion $`B_{\mathrm{dR}}^+\to B_{\mathrm{dR}}`$ ([parts 11–12](../assets/grh_period_ring_actions.md) of the period-ring actions) to give compatible structure maps $`A_{\inf}\to B^+\to B_{\mathrm{dR}}^+\to B_{\mathrm{dR}}`$. Let $`\iota_{\inf}\colon A_{\inf}\to B_{\mathrm{dR}}`$ be this composite structure map from $`A_{\inf}`$, and let $`\iota_B\colon S_B\to B_{\mathrm{dR}}`$ be the restriction of the composite $`B^+\to B_{\mathrm{dR}}^+\to B_{\mathrm{dR}}`$ to $`S_B\subseteq B^+`$. Let $`\varphi`$ be the Witt-vector Frobenius on $`A_{\inf}`$.

For each $`a\in\mathbb N`$, we write $`\mathcal K_a`$ for the value field, the smallest intermediate field of $`B_{\mathrm{dR}}/K'`$ containing all the products in the following formula:

```math
\mathcal K_a=K'\bigl(\{\,\iota_B(b)\,\iota_{\inf}(\varphi^{-a}(s))\mid (b,s)\in S_B\times S\,\}\bigr).
```

Here $`\varphi^{-a}`$ is the inverse of the $`a`$-fold Frobenius on $`A_{\inf}`$, with $`\varphi^0`$ the identity when $`a=0`$; the composite $`s\mapsto\iota_{\inf}(\varphi^{-a}(s))`$ is the inverse Frobenius followed by the de Rham structure map.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/DeRhamValues.lean#L22-L23)

```lean
/-- The subfield 𝒦_a of B_dR generated over the fixed field K' of Γ' by the images of S_B and
φ^{−a}S. -/
noncomputable def Lift.KummerChart.valueField a := IntermediateField.adjoin (localFieldOf Γ')
    (.range fun x : k.bicommutant × k.S ↦ algebraMap _ _ x.1 * phiInvToBdR a x.2)
```
