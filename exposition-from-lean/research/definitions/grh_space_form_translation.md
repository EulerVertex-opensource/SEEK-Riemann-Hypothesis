---
type: definition
title: "Right translation on algebraic modular forms of weight $\\kappa$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cm_type_2, grh_gf, grh_space_2, grh_space_forms, grh_weight_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Space.formTranslation"
  module: "Lib.Adelic.CuspForms.SmoothFormPairing"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/SmoothFormPairing.lean"
  lines: "41-42"
---

## Statement

Let $`E`$ be a CM number field with a chosen [CM type](../definitions/grh_cm_type_2.md). For each infinite place $`w`$, the CM type specifies a complex embedding $`\Phi_w\colon E\hookrightarrow\mathbb{C}`$ inducing $`w`$. Let $`n`$ be a finite index set and take $`V\in\mathrm{Space}(E,n,1)`$, a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) and all signs $`+1`$. Let $`\kappa`$ be a [weight](../definitions/grh_weight_2.md) of $`E`$. The representation $`V.\mathrm{formTranslation}(\kappa)`$ of $`G_f(E, n)`$ [↗](../definitions/grh_gf.md) on the space of [algebraic modular forms](../definitions/grh_space_forms.md) $`V.\mathrm{forms}(\kappa)`$ is the subrepresentation of the right-regular representation acting by $`(g \cdot \varphi)(x) = \varphi(x g)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/SmoothFormPairing.lean#L41-L42)

```lean
@[simps! -fullyApplied apply_apply_coe] def Space.formTranslation :=
  (rightRegular ..).subrepresentation (V.forms κ) fun a φ h ↦ (smoothFormRep _ _ a ⟨φ, h⟩).2
```
