---
type: lemma
title: "Adelic coordinate transport preserves the vacuum vector"
status: draft
source:
  kind: note
depends_on: [grh_is_vacuum_ext, grh_vacuum_fn_apply]
uses_definitions: [grh_std_map, grh_vac_elem, grh_weil_data, grh_std, grh_space_2, grh_adelic_heis, grh_vacuum_fn, grh_vacuum_measure, grh_is_vacuum_vac_elem, grh_heisenberg_is_vacuum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Std.map_vacElem"
  module: "Lib.Weil.MixedModel.NameWeilAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameWeilAction.lean"
  lines: "75-76"
  statement_hash: "12ff85e252fb"
  proof_hash: "41643ed66c4d"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set and $`s:n\to\mathbb Z^\times`$ a sign function. Let $`n_1`$ be a finite index set and $`s_1:n_1\to\mathbb Z^\times`$ a sign function. Let $`\sigma:\mathbb C\to\mathbb C`$ be an isometric unital ring homomorphism, and let $`D\in\mathrm{Std}_\sigma(s_1,s)`$ be an [adelic coordinate change](../definitions/grh_std.md), with underlying continuous additive isomorphism $`\phi:\mathbb A_E^n\to\mathbb A_E^{n_1}`$. For every [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) $`V`$ for $`(E,n,s)`$ and $`V_1`$ for $`(E,n_1,s_1)`$, write $`\varphi^\circ_V`$ and $`\varphi^\circ_{V_1}`$ for the distinguished [vacuum vectors](../definitions/grh_vac_elem.md) in the corresponding adelic reproducing models. The continuous $`\sigma`$-semilinear [transport](../definitions/grh_std_map.md) $`\phi^*:\mathcal S(V_1)\to\mathcal S(V)`$, defined by $`c\mapsto\sigma\circ c\circ\phi`$, satisfies
```math
\phi^*(\varphi^\circ_{V_1})=\varphi^\circ_V.
```

## Proof

Write $`W=\mathbb A_E^{n_1}`$ and $`W'=\mathbb A_E^n`$. Let $`\beta_1`$ and $`\beta`$ be the bicharacters of the [adelic Heisenberg data](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s_1}`$ and $`\mathsf H_{\mathbb A,s}`$, and let $`e_1`$ and $`e`$ be the respective [adelic vacuum functions](../definitions/grh_vacuum_fn.md) $`\varphi^\circ_{\mathbb A}`$ on $`W`$ and on $`W'`$. The two adelic vector spaces are locally compact, second-countable topological abelian groups with their Borel measurable structures, since the adeles are and finite products preserve these properties. On each space, the [vacuum Haar measure](../definitions/grh_vacuum_measure.md) $`\mu_{\mathbb A}`$ is an additive Haar measure, and the adelic vacuum function is a vacuum for the corresponding bicharacter and measure.

For every $`x\in W'`$, the [invariance of the adelic vacuum](grh_vacuum_fn_apply.md) gives $`e_1(\phi(x))=e(x)`$. Because $`e`$ is a [vacuum](../definitions/grh_heisenberg_is_vacuum.md) for $`\mathsf H_{\mathbb A,s}`$ and $`\mu_{\mathbb A}`$, its real-valuedness axiom gives $`\overline{e(x)}=e(x)`$, so $`e(x)\in\mathbb R`$. Since $`\sigma:\mathbb C\to\mathbb C`$ is an isometric unital ring homomorphism, it is continuous; hence it fixes $`\mathbb Q`$ and therefore $`\mathbb R`$ by density (in particular, $`\sigma`$ is either the identity or complex conjugation on $`\mathbb C`$). Thus
```math
\sigma(e_1(\phi(x)))=\sigma(e(x))=e(x)\qquad\text{for every }x\in W'.
```
By the definitions of the [vacuum vector of the space](../definitions/grh_vac_elem.md) and of the [vacuum element of a reproducing model](../definitions/grh_is_vacuum_vac_elem.md), the two vacuum vectors have underlying functions $`e_1`$ and $`e`$. By the definition of $`\phi^*`$ and the evaluation formula for the transport, the underlying function of $`\phi^*(\varphi^\circ_{V_1})`$ takes the value $`\sigma(e_1(\phi(x)))`$ at $`x`$. The displayed identity gives pointwise equality with the underlying function of $`\varphi^\circ_V`$. The [pointwise extensionality of the vacuum model](grh_is_vacuum_ext.md) gives equality in $`\mathcal S(V)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameWeilAction.lean#L75-L76)

```lean
/-- The transport c ↦ c^φ from 𝒮(V₁) to 𝒮(V) attached to a change of coordinates D sends the
vacuum of V₁ to the vacuum of V. -/
@[simp] lemma Std.map_vacElem : D.map V₁.vacElem = V.vacElem :=
  IsVacuum.ext (map_integral_and_map_vacuum D.beta_phi D.vacuumFn_apply).2
```
