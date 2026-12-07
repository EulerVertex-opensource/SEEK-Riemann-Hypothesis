---
type: lemma
title: "The standard finite adelic lattice fixes the vacuum under the finite Heisenberg operators"
status: draft
source:
  kind: note
depends_on: [grh_data_inner_vac_elem_smul_vac_elem, grh_fin_heis_op_proj_on, grh_integrated_fin_heis_op, grh_data_inner_vac_elem_vac_elem]
uses_definitions: [grh_space_2, grh_std_lattice_2, grh_fin_heis_op, grh_vac_elem, grh_proj_real, grh_weil_data, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.finHeisOp_vacElem"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "131-134"
  statement_hash: "1124e3f6344e"
  proof_hash: "41cc847c101c"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$ be a sign function, and let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Thus $`J\in M_n(E)`$ and $`x\in\mathrm{GL}_n(\mathbb A_E)`$ satisfy $`x^*J_{\mathbb A_E}x=J_{s,\mathbb A}`$, where $`J_{\mathbb A_E}`$ is the entrywise adelic image of $`J`$ and the [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Write $`\varphi^\circ_V`$ for the vacuum in the adelic Heisenberg model $`\mathcal S(V)`$ and $`T_y=\varrho_f(y)`$ for the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) on that model. If $`y\in(\mathbb A_{E,f})^n`$ belongs to the standard lattice $`\widehat{\mathcal O}_E^{\,n}`$, meaning every coordinate is integral at every finite place, then

```math
T_y \varphi^\circ_V=\varphi^\circ_V.
```

## Proof

Let $`S`$ be the set of all finite places. The finite adele $`e_{S\cup\overline S}`$, whose components are the indicator of the conjugation closure of $`S`$, is therefore $`1`$. Invariance of the [finite-place average](../definitions/grh_proj_on.md) $`P^S_V`$ under lattice translations gives $`T_yP^S_V\varphi^\circ_V=P^S_V\varphi^\circ_V`$, and applying the real vacuum projection $`P^\infty_V`$, which commutes with $`T_y`$, gives $`T_y(P^\infty_VP^S_V\varphi^\circ_V)=P^\infty_VP^S_V\varphi^\circ_V`$. Since $`P^\infty_VP^S_V`$ is the projection $`v\mapsto\langle\varphi^\circ_V,v\rangle_V\,\varphi^\circ_V`$, we have $`P^\infty_VP^S_V\varphi^\circ_V=\langle\varphi^\circ_V,\varphi^\circ_V\rangle_V\,\varphi^\circ_V`$. Because $`E`$ is a CM number field with chosen complex embeddings and Weil data $`\mathcal W_E`$, $`n`$ is finite, and $`V`$ is a Hermitian space with a chosen adelic point for $`(E,n,s)`$, the [normalization of the adelic vacuum](grh_data_inner_vac_elem_vac_elem.md) gives $`\langle\varphi^\circ_V,\varphi^\circ_V\rangle_V=1`$, so this vector is $`\varphi^\circ_V`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L131-L134)

```lean
@[simp] lemma finHeisOp_vacElem {V : Space E n s} {y} (h : y ∈ stdLattice ..) :
  V.finHeisOp y V.vacElem = V.vacElem := by
  simpa [integrated_finHeisOp, ← dataInner_vacElem_smul_vacElem]
    using congr(V.projReal $(V.finHeisOp_projOn (S := ⊤) h V.vacElem))
```
