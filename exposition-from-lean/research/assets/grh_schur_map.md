---
type: lemma
title: "Schur matrices commute with extension of coefficients"
status: draft
source:
  kind: note
depends_on: [grh_schur_eq_of_expansion, grh_sum_schur_smul_nabla_basis]
uses_definitions: [grh_schur_2, grh_row_subst, grh_weyl_index_fam]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "schur_map"
  module: "Lib.GLn.SchurModule.SchurMatrix"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/SchurMatrix.lean"
  lines: "155-156"
  statement_hash: "0316f98fb3dd"
  proof_hash: "ca50d7abc776"
---

## Statement

Let $`R`$ and $`S`$ be commutative rings and $`\Phi`$ a finite set. For each $`\tau\in\Phi`$, let $`n_\tau`$ and $`n'_\tau`$ be finite index sets, and let $`\kappa\colon\Phi\times\mathbb N\to\mathbb N`$. Assume that for every $`\tau\in\Phi`$, $`|n_\tau|\le |n'_\tau|`$ and $`\kappa(\tau,h)=0`$ for every natural number $`h`$ with $`|n_\tau|< h<|n'_\tau|`$. Let $`z=(z_\tau)_{\tau\in\Phi}`$ with $`z_\tau\in\mathrm{Mat}_{n'_\tau\times n_\tau}(R)`$, and let $`\varphi\colon R\to S`$ be a unital ring homomorphism.

For a coefficient ring $`A`$, write $`S_\kappa^A(w)`$ for the [Schur matrix](../definitions/grh_schur_2.md) $`S_\kappa(w)`$ over $`A`$, with rows indexed by $`I_{n',\kappa}`$ and columns by $`I_{n,\kappa}`$, the [index sets of families of chosen standard tableaux](../definitions/grh_weyl_index_fam.md). If $`z^\varphi_\tau(b,a)=\varphi(z_\tau(b,a))`$, then

```math
S_\kappa^S(z^\varphi)=\varphi\bigl(S_\kappa^R(z)\bigr),
```

where $`\varphi`$ acts entrywise on the matrix on the right.

## Proof

Apply the coefficient map induced by $`\varphi`$ to the Schur matrix expansion $`\sum_jS^R_\kappa(z)_{ij}\,b_j^{R,n,\kappa}\Delta_n^{e^{\mathrm{sch}}}=b_i^{R,n',\kappa}(zy)`$, valid under the rank hypotheses. Since coefficient change commutes with the basis polynomials, the determinant powers and row substitution, this gives the corresponding expansion over $`S`$ with coefficients $`\varphi(S^R_\kappa(z)_{ij})`$, and the [identification of the Schur matrix from row expansions](./grh_schur_eq_of_expansion.md) yields $`S^S_\kappa(z^\varphi)=\varphi\bigl(S^R_\kappa(z)\bigr)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/SchurMatrix.lean#L155-L156)

```lean
/-- Base change: if the sizes fit κ (`FitsRanks`), then for a ring homomorphism φ the Schur
matrix of φ(z), φ applied entrywise, is φ applied entrywise to the Schur matrix S_κ(z). -/
@[simp ←] lemma schur_map : schur κ (z · |>.map φ) = (schur κ z).map φ := schur_eq_of_expansion (by
  simpa [rowSubst, map_bind₁] using congr(map (φ : R →+* S) $(sum_schur_smul_nablaBasis h z ·)))
```
