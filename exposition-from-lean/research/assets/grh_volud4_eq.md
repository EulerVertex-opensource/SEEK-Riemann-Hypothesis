---
type: lemma
title: "The volume constant of a CM number field in terms of its root discriminant"
status: draft
source:
  kind: note
depends_on: [grh_abs_discr_eq_root_discr_pow, grh_root_discr_pos]
uses_definitions: [grh_volud4, grh_num_inf_places]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "volÔ_eq"
  module: "Lib.Adelic.Adeles.RationalPoints"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/RationalPoints.lean"
  lines: "156-158"
  statement_hash: "dfe62d9f633d"
  proof_hash: "6cada3988347"
---

## Statement

For every CM number field $`E`$, let $`D_E\in\mathbb Z`$ be its discriminant, let $`d=[E:\mathbb Q]`$, and put $`\delta_E=|D_E|^{1/d}\in\mathbb R`$. Let $`s`$ be the number of infinite places of $`E`$, with each conjugate pair of complex embeddings counted once, and let $`r_2`$ be the number of complex places. Define the nonnegative real number
```math
\mathrm{vol}\widehat{\mathcal O}(E)=\frac{2^{r_2}}{\sqrt{|D_E|}}.
```
Then, viewing this nonnegative real number as an element of $`\mathbb R`$,
```math
\mathrm{vol}\widehat{\mathcal O}(E)=\left(\left(\frac{\delta_E}{2}\right)^s\right)^{-1}.
```

## Proof

A CM field is totally complex, so it has no real places. Since the infinite places partition into real and complex places, $`s=r_2`$.

The [absolute discriminant identity for totally complex number fields](grh_abs_discr_eq_root_discr_pow.md) gives
```math
|D_E|=(\delta_E^s)^2.
```
The [positivity of the root discriminant](grh_root_discr_pos.md) gives $`\delta_E>0`$, hence $`\delta_E^s>0`$. Taking the nonnegative square root therefore yields
```math
\sqrt{|D_E|}=\delta_E^s.
```
In the [definition of the volume constant](../definitions/grh_volud4.md), the norm of the integer discriminant is its absolute value $`|D_E|`$, with nonnegative square root $`\sqrt{|D_E|}`$. Viewing the volume constant in $`\mathbb R`$ and substituting the preceding identities gives
```math
\mathrm{vol}\widehat{\mathcal O}(E)
=\frac{2^s}{\delta_E^s}
=\left(\frac{\delta_E^s}{2^s}\right)^{-1}
=\left(\left(\frac{\delta_E}{2}\right)^s\right)^{-1}.
```
The last equality uses the power rule for a quotient. All quantities inverted or used as denominators here are positive, so these operations are ordinary real reciprocals and divisions.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/RationalPoints.lean#L156-L158)

```lean
lemma volÔ_eq : volÔ E = ((rootDiscr E / 2) ^ numInfPlaces E)⁻¹ := by simp [volÔ, Norm.norm,
           abs_discr_eq_rootDiscr_pow, card_eq_nrRealPlaces_add_nrComplexPlaces, div_pow,
  (rootDiscr_pos E).le]
```
