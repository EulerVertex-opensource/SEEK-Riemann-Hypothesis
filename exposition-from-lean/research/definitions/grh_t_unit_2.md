---
type: definition
title: "Fontaine’s period as a unit of the de Rham period field"
status: draft
depends_on: [grh_t_period, lib_bdr, lib_amax_bmax]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "tUnit"
  module: "Lib.PadicHodge.TateSen.DeRhamFiltration"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/TateSen/DeRhamFiltration.lean"
  lines: "27-27"
  statement_hash: "f091e690cc74"
  proof_hash: "35193ad2fee9"
---

## Statement

For each prime natural number $`p`$, let $`t\in B_{\mathrm{dR}}^+`$ be the chosen [Fontaine period](grh_t_period.md), and let $`\iota\colon B_{\mathrm{dR}}^+\hookrightarrow B_{\mathrm{dR}}=\mathrm{Frac}(B_{\mathrm{dR}}^+)`$ be the canonical fraction-field embedding. Write $`u=\iota(t)`$. By primality of the de Rham period, $`t`$ is a prime element, so $`t\ne 0`$ and injectivity of $`\iota`$ gives $`u\ne 0`$. We write $`t`$ also for the unit of $`B_{\mathrm{dR}}^\times`$ obtained from the nonzero element $`u`$: its value is $`u`$, its inverse is $`u^{-1}`$, and the two identities
```math
u\,u^{-1}=1,\qquad u^{-1}u=1
```
hold.


## Relation to the standard definition

The library's element $`\log[\varepsilon]`$ of [The de Rham period field](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr.md) $`B_{\mathrm{dR}}`$, its element $`t`$ and its filtration is a uniformizer of $`B_{\mathrm{dR}}^+`$ and a unit of $`B_{\mathrm{dR}}`$. The element $`t`$ of this project is a unit multiple of it in $`B_{\mathrm{dR}}^+`$, because $`t`$ is the image of $`p\mu u`$ with $`u\in A_{\max}^\times`$, $`\log[\varepsilon]`$ is $`\mu`$ times a unit of $`A_{\max}`$ by [The period rings](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`A_{\max}`$, $`B_{\max}^+`$ and $`B_{\max}`$, and $`p`$ is invertible in $`B_{\mathrm{dR}}^+`$. So $`t`$ is also a uniformizer of $`B_{\mathrm{dR}}^+`$, and the unit defined here is the library's unit times an element of $`(B_{\mathrm{dR}}^+)^\times`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/TateSen/DeRhamFiltration.lean#L27-L27)

```lean
/-- The image in B_dR of Fontaine's period t (`tPeriod`), regarded as a unit of the field
B_dR. -/
noncomputable def tUnit : BdRˣ := .mk0 tPeriod (mod_cast prime_tPeriod.1)
```
