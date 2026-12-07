---
type: lemma
title: "The Kummer chart Galois monoid preserves each step of the de Rham filtration"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_hodge_fil, grh_kummer_chart, grh_gal_monoid]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.galMonoid_smul_mem_hodgeFil"
  module: "Lib.PadicHodge.WachKisin.DeRhamValues"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/DeRhamValues.lean"
  lines: "45-45"
  statement_hash: "5f1984ec876b"
  proof_hash: "3e79404e3cba"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for $`\Gamma`$. Write $`\Gamma'`$ for its designated subgroup, and also for its [Galois monoid](../definitions/grh_gal_monoid.md) $`\Gamma'=\{(\varphi^0,\gamma):\gamma\in\Gamma'\}`$ in $`\varphi^{\mathbb Z}\times\Gamma`$. The action of $`(\varphi^0,\gamma)`$ on $`B_{\mathrm{dR}}=\mathrm{Frac}(B_{\mathrm{dR}}^+)`$ is the action of $`j(\gamma)`$. For $`n\in\mathbb Z`$, let $`\mathrm{Fil}^n B_{\mathrm{dR}}=t^n B_{\mathrm{dR}}^+`$ be the [de Rham filtration](../definitions/grh_hodge_fil.md), where $`t`$ is the nonzero image of Fontaine's period in $`B_{\mathrm{dR}}`$ and negative powers use its inverse. For every $`n\in\mathbb Z`$, every $`g`$ in the monoid $`\Gamma'`$, and every $`x\in B_{\mathrm{dR}}`$, if $`x\in\mathrm{Fil}^n B_{\mathrm{dR}}`$, then $`g\cdot x\in\mathrm{Fil}^n B_{\mathrm{dR}}`$.

## Proof

Writing $`g=(\varphi^0,\gamma)`$, the element $`g`$ acts on $`B_{\mathrm{dR}}`$ as $`j(\gamma)\in G_p`$, and every element of $`G_p`$ preserves $`\mathrm{Fil}^n B_{\mathrm{dR}}`$, since $`\sigma\in G_p`$ preserves $`B_{\mathrm{dR}}^+`$ and multiplies $`t^n`$ by the unit $`\chi_{\mathrm{cyc}}(\sigma)^n\in\mathbb Z_p^\times`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/DeRhamValues.lean#L45-L45)

```lean
lemma galMonoid_smul_mem_hodgeFil : x ∈ hodgeFil n → g • x ∈ hodgeFil n := smul_mem_hodgeFil _
```
