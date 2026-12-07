---
type: definition
title: "Group algebra action on the auxiliary form space"
status: draft
depends_on: [grh_aux_level_char, grh_aux_pair_2, grh_aux_pair_det_exp, grh_aux_pair_kappa, grh_chosen_gl, grh_cm_type_2, grh_form_v, grh_level_form, grh_form_action, grh_level_places, grh_aux_level]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "AuxPair.groupAlgAction"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "35-35"
  statement_hash: "c3e8587afe84"
  proof_hash: "2e5d30ce3985"
---

## Statement

Let $`E`$ be a [CM number field equipped with a choice of complex embedding for each infinite place](grh_cm_type_2.md). Let $`r`$ and $`n`$ be finite index sets and let $`O`$ be an [auxiliary pair](grh_aux_pair_2.md) for $`E`$, $`r`$, and $`n`$.

Let $`S_O`$ be the [level-place datum](grh_level_places.md) of $`O`$ and let $`u_O\colon r\hookrightarrow n`$ be its inclusion. Set $`G=\mathcal G^{\mathrm{ch}}_{O,r}`$, the [product of general linear groups over the residue fields at the chosen places](grh_chosen_gl.md), and write $`V=\mathcal F_V(O)`$ for the [space of algebraic forms at auxiliary level](grh_form_v.md). In terms of the [level-form construction](grh_level_form.md), this space is
```math
V=\mathcal F_V(O)
=\mathcal A_O\bigl(\bar K^{\mathrm{aux}}(S_O,u_O),\bar\chi_O,\kappa_O,e_O\bigr).
```
The arguments are the [auxiliary level subgroup](grh_aux_level.md), the [auxiliary level character](grh_aux_level_char.md) $`\bar\chi_O`$, the [mixed weight](grh_aux_pair_kappa.md) $`\kappa_O`$, and the [determinant exponent](grh_aux_pair_det_exp.md) $`e_O`$.

Let $`\rho=\rho_O\colon G\to\mathrm{End}_{\mathbb C}(V)`$ be the representation by [determinant-twisted right translation on algebraic forms](grh_form_action.md). For the auxiliary pair $`O`$, this representation acts by the chosen residue groups on the space with the auxiliary level, character, and weights specified above, so its source and target are precisely $`G`$ and $`\mathrm{End}_{\mathbb C}(V)`$. For any $`e_0\in\mathbb C[G]`$, its action on $`V`$ is the complex-linear endomorphism
```math
\widetilde{\rho}_O(e_0)
:=\mathrm{ext}_{\mathrm{alg}}(\rho)(e_0)
\in\mathrm{End}_{\mathbb C}(V).
```
Here $`\mathbb C[G]`$ consists of finitely supported coefficient functions on $`G`$, with multiplication induced by the group multiplication, and $`\mathrm{ext}_{\mathrm{alg}}(\rho)`$ is the complex-algebra homomorphism extending $`\rho`$. Multiplication in the endomorphism algebra is composition. Explicitly, for every $`v\in V`$,
```math
\widetilde{\rho}_O(e_0)(v)
=\sum_{g\in\mathrm{supp}(e_0)}e_0(g)\,\rho(g)(v).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L35-L35)

```lean
noncomputable abbrev AuxPair.groupAlgAction := O.formAction.asAlgebraHom e₀
```
