---
type: lemma
title: "Projection of finite adelic Haar measure restricted to adeles integral outside a finite set"
status: draft
source:
  kind: note
depends_on: [grh_is_open_integral_off, grh_map_restrict_haar_eq, grh_mem_ohat_iff, grh_mem_o_loc_prod]
uses_definitions: [grh_adele_of_local, grh_af, grh_eval_places, grh_fin_place, grh_integral_off, grh_loc_prod_2, grh_volud4]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "map_evalPlaces_restrict_volume"
  module: "Lib.Adelic.Adeles.FinitePlaceDensity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/FinitePlaceDensity.lean"
  lines: "67-71"
---

## Statement

Let $`E`$ be a number field and let $`S`$ be any finite set of [finite places](../definitions/grh_fin_place.md) of $`E`$, including the empty set. Write $`\widehat{\mathcal{O}}_E`$ for the subring of the [finite adele ring](../definitions/grh_af.md) $`\mathbb{A}_{E,f}`$ consisting of adeles integral at every finite place. The pushforward along $`\mathrm{evalPlaces}_S`$ [↗](../definitions/grh_eval_places.md) of the finite adelic Haar measure restricted to $`\mathrm{integralOff}(S)`$ [↗](../definitions/grh_integral_off.md) equals $`\mathrm{vol}(\widehat{\mathcal{O}}_E)`$ [↗](../definitions/grh_volud4.md) times the Haar measure on the [product of local completions](../definitions/grh_loc_prod_2.md) $`\mathrm{LocProd}(S)`$. The target measure is the product of the additive Haar measures $`\mu_w`$ on the completions $`E_w`$, each normalized by $`\mu_w(\mathcal O_w)=1`$ for the valuation ring $`\mathcal O_w`$. When $`S`$ is empty, the product measure gives its unique point mass one.

```math
(\mathrm{evalPlaces}_S)_*\!\left(\mathrm{vol}|_{\mathrm{integralOff}(S)}\right) = \mathrm{vol}(\widehat{\mathcal{O}}_E) \cdot \mathrm{vol}_{\mathrm{LocProd}(S)}.
```

## Proof

The additive homomorphism $`\mathrm{evalPlaces}_S`$ is measurable, and $`\mathrm{integralOff}(S)`$ is [open](../assets/grh_is_open_integral_off.md) and hence measurable. Every tuple in $`\mathrm{LocProd}(S)`$ has an [extension-by-zero lift](../definitions/grh_adele_of_local.md) in $`\mathrm{integralOff}(S)`$. Translation by that lift preserves $`\mathrm{integralOff}(S)`$ because it is an additive subgroup.

Choose a uniformizer $`\pi_w`$ at each finite place $`w`$, and write $`\mathcal O_w`$ for its valuation ring. For a finite set $`F`$ of finite places and $`k\ge 0`$ an integer, take the box with factors $`\pi_w^{-k}\mathcal O_w`$ for $`w\in F`$ and $`\mathcal O_w`$ elsewhere. Each box is compact, being the image of $`\widehat{\mathcal O}_E`$ under multiplication by the adele equal to $`\pi_w^{-k}`$ on $`F`$ and $`1`$ elsewhere. There are countably many such boxes because the finite places are countable. They cover the finite adeles because each adele has only finitely many poles, whose orders admit a common bound. On the target, the compact boxes $`\prod_{w\in S}\pi_w^{-k}\mathcal O_w`$ cover the product as $`k`$ varies. For $`S=\varnothing`$ each box is the singleton empty product. Haar measure is finite on compact sets, so both ambient measures are $`\sigma`$-finite and hence s-finite.

Write $`p`$ for the projection to the places in $`S`$. Apply the [additive pushforward formula for a restricted Haar measure](../assets/grh_map_restrict_haar_eq.md) with the compact open target subring $`O=\prod_{w\in S}\mathcal O_w`$. By the [coordinate criterion for the target integer subring](grh_mem_o_loc_prod.md), membership in $`O`$ means that each coordinate lies in its valuation ring. The product measure formula therefore gives $`\mathrm{vol}(O)=\prod_{w\in S}\mu_w(\mathcal O_w)=1`$, also for the empty product. The target additive Haar measure is invariant under negation. The formula therefore gives the target Haar measure scaled by the source volume of $`p^{-1}(O)`$ intersected with the adeles integral outside $`S`$. By the [criterion for integrality on and off](../assets/grh_mem_ohat_iff.md) $`S`$, this intersection is $`\widehat{\mathcal O}_E`$. The source Haar normalization gives $`\mathrm{vol}(\widehat{\mathcal O}_E)=2^{r_2}/\sqrt{|d_E|}`$, where $`r_2`$ is the number of complex places and $`d_E`$ is the discriminant of $`E`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/FinitePlaceDensity.lean#L67-L71)

```lean
lemma map_evalPlaces_restrict_volume : (volume.restrict (integralOff S)).map (evalPlaces S) =
  volÔ E • volume := by simpa [← mem_Ô_iff, volume_O, inter_def] using
  (map_restrict_addHaar_eq volume volume (evalPlaces S) (by measurability) (isOpen_integralOff
  S).measurableSet (⟨adeleOfLocal S ·, by simp_all [integralOff,
  evalAt_adeleOfLocal_of_notMem, -evalAt_apply]⟩) isCompact_O.measurableSet rfl).1
```
