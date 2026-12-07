---
type: definition
title: "Extension by zero from a finite product of local fields to the finite adeles"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_af, grh_fin_place, grh_loc_prod_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "adeleOfLocal"
  module: "Lib.Adelic.Adeles.ExtensionByZero"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/ExtensionByZero.lean"
  lines: "21-23"
---

## Statement

Let $`E`$ be a number field and let $`P`$ be a finite set of [finite places](../definitions/grh_fin_place.md) of $`E`$. The extension-by-zero map $`\mathrm{adeleOfLocal}_P \colon \prod_{w \in P} E_w \to \mathbb{A}_{E,f}`$ is the non-unital ring homomorphism from the [finite product of local completions](../definitions/grh_loc_prod_2.md) $`\mathrm{LocProd}(P)`$ to the [finite adele ring](../definitions/grh_af.md) sending $`y = (y_w)_{w \in P}`$ to the finite adele whose component at $`w`$ is $`y_w`$ if $`w \in P`$ and $`0`$ if $`w \notin P`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/ExtensionByZero.lean#L21-L23)

```lean
noncomputable def adeleOfLocal :
  LocProd P →ₙ+* 𝔸f E := by use! fun y ↦ inclusion _ _ (𝓖 := .principal Pᶜ) ?_ (.mk
  (fun w ↦ if h : w ∈ P then y ⟨w, h⟩ else 0) ?_) <;> aesop (add safe (by congrm ⟨?_, _⟩))
```
