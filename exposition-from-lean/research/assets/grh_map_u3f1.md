---
type: lemma
title: "Adelic coordinate transport intertwines the Heisenberg operators"
status: draft
source:
  kind: note
depends_on: [grh_beta_phi, grh_is_vacuum_ext]
uses_definitions: [grh_std_map, grh_space_u3f1, grh_weil_data, grh_std, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Std.map_ϱ"
  module: "Lib.Weil.MixedModel.NameWeilAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameWeilAction.lean"
  lines: "69-71"
  statement_hash: "bacb89f48a7c"
  proof_hash: "67b45d7b810e"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ and $`n_1`$ be finite index sets, let $`s\colon n\to\mathbb Z^\times`$ and $`s_1\colon n_1\to\mathbb Z^\times`$ be sign functions, and let $`\sigma\colon\mathbb C\to\mathbb C`$ be an isometric ring homomorphism. Fix an [adelic coordinate change](../definitions/grh_std.md) $`D\in\mathrm{Std}_\sigma(s_1,s)`$, with underlying continuous additive isomorphism $`\phi\colon\mathbb A_E^n\to\mathbb A_E^{n_1}`$, where $`\mathbb A_E`$ is the adele ring of $`E`$. Let $`V`$ and $`V_1`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n_1,s_1)`$, respectively. Write $`\phi^*\colon\mathcal S(V_1)\to\mathcal S(V)`$ for the continuous $`\sigma`$-semilinear [transport](../definitions/grh_std_map.md) between their vacuum models and $`\varrho_V,\varrho_{V_1}`$ for their [Heisenberg operators](../definitions/grh_space_u3f1.md). Then for every $`x\in\mathbb A_E^n`$ and every $`f\in\mathcal S(V_1)`$,

```math
\phi^*\bigl(\varrho_{V_1}(\phi(x))f\bigr)
=\varrho_V(x)\bigl(\phi^*f\bigr).
```

## Proof

Pointwise, $`(\phi^*g)(z)=\sigma(g(\phi(z)))`$ and $`(\varrho_V(x)f)(z)=\beta_s(x,z)f(z-x)`$. So the left side at $`z`$ is $`\sigma(\beta_{s_1}(\phi(x),\phi(z)))\,\sigma(f(\phi(z-x)))=\beta_s(x,z)(\phi^*f)(z-x)`$, by additivity of $`\phi`$ and the preservation of the adelic bicharacter under $`D`$; elements of the vacuum model are determined by their values.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameWeilAction.lean#L69-L71)

```lean
/-- For a vacuum-preserving change of coordinates D with underlying map φ, the induced map from
𝒮(V₁) to 𝒮(V) intertwines the Heisenberg operators: it sends ϱ(φx)f to ϱ(x) applied to the
image of f, for all x and f. -/
lemma Std.map_ϱ x f : D.map (V₁.ϱ (D.φ x) f) = V.ϱ x (D.map f) := IsVacuum.ext fun _ ↦ by
  repeat erw [heisOp_apply, transport_apply]
  simp [beta_phi]
```
