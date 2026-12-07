---
type: lemma
title: "The squared modulus of the finite multiplier equals a lattice index"
status: draft
source:
  kind: note
depends_on: [grh_lattice_measure_inter_eq_gl_multiplier]
uses_definitions: [grh_fin_multiplier, grh_std_lattice_2, grh_weil_data, grh_gl_multiplier]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "norm_finMultiplier_sq"
  module: "Lib.Weil.Construction.FiniteMultiplier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteMultiplier.lean"
  lines: "181-185"
  statement_hash: "1d7ca8ec1521"
  proof_hash: "3da318432ef6"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\iota`$ be a finite index set, and fix a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ on $`E`$. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$, $`\widehat{\mathcal O}_E`$ for the subring of adeles integral at every finite place, and $`\widehat{\mathcal O}_E^{\,\iota}`$ for the [standard lattice](../definitions/grh_std_lattice_2.md). For every $`g\in G_f(E,\iota)`$, the subgroup of $`\mathrm{GL}_\iota(\mathbb A_{E,f})`$ defined by $`g^*g=I`$, let $`\Delta_f(g)`$ be the [finite adelic multiplier](../definitions/grh_fin_multiplier.md), that is, the [multiplier](../definitions/grh_gl_multiplier.md) $`\Delta_{\mathrm{GL}}`$ of its underlying invertible matrix. Here $`g^*`$ is conjugate transpose for the involution induced by CM conjugation. Then

```math
|\Delta_f(g)|^2=[\widehat{\mathcal O}_E^{\,\iota}:\widehat{\mathcal O}_E^{\,\iota}\cap g^{-1}\widehat{\mathcal O}_E^{\,\iota}],
```

where $`g^{-1}\widehat{\mathcal O}_E^{\,\iota}=\{x\in\mathbb A_{E,f}^{\,\iota}:gx\in\widehat{\mathcal O}_E^{\,\iota}\}`$ and the finite additive index on the right is viewed as a real number.

## Proof

Let $`\mu_f`$ be the Haar measure on $`\mathbb A_{E,f}^{\,\iota}`$ with $`\mu_f(\widehat{\mathcal O}_E^{\,\iota})=1`$. The subgroup $`\widehat{\mathcal O}_E^{\,\iota}\cap g^{-1}\widehat{\mathcal O}_E^{\,\iota}`$ is open in the compact group $`\widehat{\mathcal O}_E^{\,\iota}`$, so it has finite index $`N`$ and measure $`N^{-1}`$. By the Haar volume formula for the lattice intersected with its inverse image, its measure is also $`|\Delta_f(g)|^{-2}`$, and inverting both sides gives the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FiniteMultiplier.lean#L181-L185)

```lean
/-- For g in the finite adelic unitary group, |Δ_f(g)|² equals the index of Ô^ι ∩ g⁻¹Ô^ι in Ô^ι. -/
lemma norm_finMultiplier_sq : ‖finMultiplier g‖ ^ 2 =
  ((stdLattice E ι).comap g.1.1.mulVecLin).relIndex (stdLattice E ι) :=
  inv_injective (flip .trans ((congrArg _ (measure_inter_eq_inv_relIndex_add isCompact_stdLattice
  (isOpen_stdLattice.preimage_of_continuous (f := (g • ·))) _ latticeMeasure_stdLattice)).trans
  (ENNReal.toReal_inv _)) (latticeMeasure_inter_eq_glMultiplier _).symm)
```
