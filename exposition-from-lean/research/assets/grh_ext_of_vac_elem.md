---
type: lemma
title: "Extensionality on Weil Transforms of Heisenberg Translates of the Vacuum"
status: draft
source:
  kind: note
depends_on: [grh_is_vacuum_hom_ext]
uses_definitions: [grh_space_omega, grh_space_u3f1, grh_vac_elem, grh_weil_data, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.ext_of_vacElem"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "227-229"
  statement_hash: "b26ee144a335"
  proof_hash: "7217dfa9671d"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, equipped with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$ be a sign function, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Fix $`g\in G(E,s)`$, the adelic unitary group for the form with matrix $`\mathrm{diag}(s)`$ at each infinite place and the identity matrix on the finite adeles. Write $`\mathcal S(V)`$ for the adelic vacuum model with its $`L^1`$ norm, $`\varphi^\circ_V`$ for its [vacuum vector](../definitions/grh_vac_elem.md), $`\varrho_V(y)`$ for its [Heisenberg operator](../definitions/grh_space_u3f1.md) at $`y\in\mathbb A_E^n`$, and $`\omega_V`$ for its [Weil representation](../definitions/grh_space_omega.md).

Let $`Y`$ be a complex Banach space and let $`T,T'\colon\mathcal S(V)\to Y`$ be continuous complex-linear maps. If for every $`y\in\mathbb A_E^n`$,

```math
T\bigl(\omega_V(g)(\varrho_V(y)\varphi^\circ_V)\bigr)
= T'\bigl(\omega_V(g)(\varrho_V(y)\varphi^\circ_V)\bigr),
```

then $`T=T'`$.

## Proof

Because $`\omega_V`$ is a monoid homomorphism from $`G(E,s)`$ to the continuous complex-linear endomorphisms of $`\mathcal S(V)`$, the operator $`\omega_V(g)`$ is invertible with inverse $`\omega_V(g^{-1})`$ (since $`\omega_V(g)\circ\omega_V(g^{-1})=\omega_V(1)=\mathrm{id}_{\mathcal S(V)}`$ and $`\omega_V(g^{-1})\circ\omega_V(g)=\mathrm{id}_{\mathcal S(V)}`$). Thus $`T\circ\omega_V(g)`$ and $`T'\circ\omega_V(g)`$ are continuous complex-linear maps from $`\mathcal S(V)`$ to the complex Banach space $`Y`$, and the hypothesis states that they agree on $`\varrho_V(y)\varphi^\circ_V`$ for every $`y\in\mathbb A_E^n`$. Here $`\mathbb A_E^n`$ is a second-countable topological abelian group equipped with its Borel $`\sigma`$-algebra, carrying the adelic Heisenberg structure $`\mathsf H_{\mathbb A,s}`$, its additive vacuum Haar measure $`\mu_{\mathbb A}`$, and the adelic vacuum function $`\varphi^\circ_{\mathbb A}`$ (which is a vacuum for $`(\mathsf H_{\mathbb A,s},\mu_{\mathbb A})`$); by definition, $`\mathcal S(V)`$ is the corresponding vacuum model, $`\varphi^\circ_V`$ is its vacuum element, and $`\varrho_V(y)`$ is its Heisenberg operator at $`y`$. Since [bounded linear maps on the reproducing space are determined by the vacuum translates](grh_is_vacuum_hom_ext.md), it follows that $`T\circ\omega_V(g)=T'\circ\omega_V(g)`$. Composing on the right with $`\omega_V(g^{-1})`$ then gives $`T=T'`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L227-L229)

```lean
lemma ext_of_vacElem {Y} [NormedAddCommGroup Y] [NormedSpace ℂ Y] [CompleteSpace Y] {T T' :
  _ →L[ℂ] Y} (h : ∀ y, T (V.ω g (V.ϱ y V.vacElem)) = T' (V.ω g (V.ϱ y V.vacElem))) : T = T' :=
  (ContinuousLinearEquiv.arrowCongr (.ofUnit (V.ω.toHomUnits g⁻¹)) 1).injective (hom_ext h)
```
