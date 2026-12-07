---
type: lemma
title: "The degree-zero linear Frobenius is the identity for crystalline representations at inertia"
status: draft
source:
  kind: note
depends_on: [grh_is_crystalline_is_pot_crys, grh_linear_frob_apply]
uses_definitions: [grh_is_crystalline, grh_is_weil_pair, grh_linear_frob]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "IsCrystalline.linearFrob_eq_one"
  module: "Lib.PadicHodge.Crystalline.RegularityFrobenius"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/RegularityFrobenius.lean"
  lines: "185-187"
---

## Statement

Let $`p`$ be a prime, let $`\rho`$ be a [crystalline](../definitions/grh_is_crystalline.md) representation of $`\Gamma`$ (equipped with $`j : \Gamma \to G_p`$ with open image) on $`T`$, and let $`s \in \Gamma`$ satisfy that $`(j(s), 0)`$ is a [Weil pair](../definitions/grh_is_weil_pair.md) (i.e., $`j(s)`$ lies in the inertia group). Then the degree-zero [linear Frobenius operator](../definitions/grh_linear_frob.md) $`\mathrm{linearFrob}(\rho, s, 0)`$ on $`B_{\mathrm{cris}} \otimes_{\mathbb{Z}_p} T`$ is the identity.

## Proof

Since $`\rho`$ is crystalline, the $`\Gamma`$-invariant periods span $`B_{\mathrm{cris}} \otimes_{\mathbb{Z}_p} T`$ over $`B_{\mathrm{cris}}`$, so it suffices to check that $`\mathrm{linearFrob}(\rho, s, 0)`$ fixes every $`\Gamma`$-invariant period $`y`$. By [crystallinity implies potential crystallinity](../assets/grh_is_crystalline_is_pot_crys.md) and the [action formula for the linear Frobenius](../assets/grh_linear_frob_apply.md), on any $`\Gamma`$-invariant period $`y`$ we have $`\mathrm{linearFrob}(\rho, s, 0)(y) = (j(s) \otimes \rho(s))(y) = y`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/RegularityFrobenius.lean#L185-L187)

```lean
lemma IsCrystalline.linearFrob_eq_one (h : IsCrystalline ρ) (hs : IsWeilPair (toGp s) 0) :
  linearFrob ρ s 0 = 1 :=
  ext_on h fun _ hd ↦ linearFrob_apply h.isPotCrys hs ((nearOne Γ).univ_mem' hd) ▸ hd s
```
