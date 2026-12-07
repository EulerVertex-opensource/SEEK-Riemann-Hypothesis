---
type: lemma
title: "The modulus datum at the Gaussian vacuum"
status: draft
source:
  kind: note
depends_on: [grh_integrated_name]
uses_definitions: [grh_mod_datum, grh_vac_vector, grh_name, grh_modulus_lift_fn, grh_vec_to_mat, grh_vac_elem, grh_modulus_2, grh_weil_data, grh_space_2, grh_space_hom, grh_modulus_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "modDatum_vacVector"
  module: "Lib.Weil.Lift.Staircase"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Staircase.lean"
  lines: "147-148"
  statement_hash: "47811d32fffb"
  proof_hash: "f11e49155c1e"
---

## Statement

Let $`n,n'`$ be finite index sets and let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`\mathfrak m`$ be a [modulus](../definitions/grh_modulus_2.md), with underlying nonzero ideal $`I\subseteq\mathcal O_E`$ such that no finite prime and its complex conjugate both contain $`I`$. Assume $`E`$ is equipped with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. For sign functions $`s\colon n\to\mathbb Z^\times`$ and $`s'\colon n'\to\mathbb Z^\times`$, let $`V`$ and $`V'`$ be the corresponding [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md). Write $`W=\mathrm{Hom}(V,V')`$ for the [Hermitian Hom space](../definitions/grh_space_hom.md), indexed by $`n'\times n`$ with signs $`s'(i)s(j)`$.

Let $`\Psi\colon\mathrm{Mat}_{n'\times n}(\mathcal O_E/I)\to\mathbb C`$ be any function. Put $`S=\mathrm{places}(\mathfrak m)`$, the set of finite places dividing $`I`$, and let $`F=\mathrm{infl}_{\mathfrak m}(\Psi\circ\mathrm{vec}^{-1})`$ on $`(\mathbb A_{E,f})^{n'\times n}`$, the [inflation](../definitions/grh_modulus_lift_fn.md) of $`\Psi\circ\mathrm{vec}^{-1}`$. Here the [matrix map](../definitions/grh_vec_to_mat.md) $`\mathrm{vec}^{-1}`$ places the coordinate indexed by $`(i,j)`$ in matrix entry $`(i,j)`$. When all coordinates are integral at the places in $`S`$, the lift evaluates $`\Psi`$ on the matrix obtained by retaining those components, setting all other components to zero, and reducing each coordinate by the reduction map $`\mathrm{red}_{\mathfrak m}`$. The lift is zero otherwise.

Let $`g=\varphi^\circ_\varepsilon`$ be the [Gaussian vacuum vector](../definitions/grh_vac_vector.md) $`y\mapsto\exp(-\lVert y\rVert^2/2)`$ in the Fock space of $`W`$, with signs $`\varepsilon(w,(i,j))=s'(i)s(j)`$ for infinite places $`w`$ of $`E`$ and $`(i,j)\in n'\times n`$. Let $`\varphi^\circ_W`$ be the [adelic vacuum](../definitions/grh_vac_elem.md) in $`\mathcal S(W)`$. Write $`N=\mathcal N_S(F)`$ for the continuous linear operator on $`\mathcal S(W)`$ given by the [naming map](../definitions/grh_name.md). Then the following equality holds in $`\mathcal S(W)`$ for the [modulus datum](../definitions/grh_mod_datum.md) of $`(V,V',\mathfrak m)`$.

```math
g\otimes\Psi\otimes\varphi^\circ=N(\varphi^\circ_W).
```

## Proof

By definition the left-hand side is $`I_W(g)(N(\varphi^\circ_W))`$, where $`I_W`$ is the integrated Heisenberg action, and [the integrated Fock action commutes with the finite-adelic name operator](./grh_integrated_name.md), so it equals $`N(I_W(g)\varphi^\circ_W)`$. Integrating against the Gaussian vacuum is the real vacuum projection, which fixes the finite part of $`\mathcal S(W)`$ and in particular $`\varphi^\circ_W`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Staircase.lean#L147-L148)

```lean
/-- With the Gaussian vacuum as real part, the datum `modDatum` of Ψ on Hom(V, V') is the name
(`Space.name`), at the places dividing 𝔪, of the lift of Ψ from matrices modulo 𝔪,
applied to the vacuum. -/
@[simp↓] lemma modDatum_vacVector Ψ : modDatum V V' 𝔪 Ψ vacVector =
  name _ 𝔪.places (𝔪.liftFn (Ψ ∘ vecToMat)) (vacElem _) := by simp [modDatum, integrated_name]
```
