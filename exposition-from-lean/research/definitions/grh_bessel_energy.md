---
type: definition
title: "Bessel energy of a filling datum"
status: draft
depends_on: [grh_reduced_image, grh_column_dim, grh_filling_2, grh_filling_g_fin, grh_lat_middle]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.besselEnergy"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "289-289"
  statement_hash: "23c34ff95d04"
  proof_hash: "a095fb40383a"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`\mathfrak s`$ be a shape, with $`\varrho`$ hyperbolic pairs, a finite index set $`\kappa`$ for the standard definite Hermitian space $`X_0`$, and a distinguished index $`k_0\in\kappa`$. Fix a [filling datum](grh_filling_2.md) $`S`$ for $`E`$ and $`\mathfrak s`$.

Let $`G^{\mathrm{lat}}_f`$ be the [finite adelic unitary group in lattice coordinates](grh_filling_g_fin.md), with $`\varrho`$ hyperbolic pairs and middle Gram matrix $`T^{\mathrm{lat}}_{S,\mathbb A_f}`$, the [middle Gram matrix in the lattice basis](grh_lat_middle.md). Let $`B\le G^{\mathrm{lat}}_f`$ be the Bessel subgroup of elements that act unitriangularly on the ordered frame $`(e_1,\ldots,e_{\varrho},z)`$. Let $`K^{\mathrm{lat}}\le G^{\mathrm{lat}}_f`$ be the lattice stabilizer, consisting of matrices invertible over the ring of integral finite adeles of $`E`$. For $`i\in\{0,1\}`$, let $`\mathcal P_i`$ be the set of finite places chosen by $`S`$ for the $`i`$th level prime. Reducing matrix entries at every $`w\in\mathcal P_i`$ gives the reduction homomorphism

```math
\mathrm{red}\colon K^{\mathrm{lat}}\longrightarrow \mathsf G_S=\prod_{i\in\{0,1\}}\prod_{w\in \mathcal P_i}\mathrm{GL}_{2\varrho+|\kappa|+1}(k_w),
```

where $`k_w`$ is the residue field of the completion $`E_w`$. Put $`\overline B=\mathrm{red}(B\cap K^{\mathrm{lat}})`$, the [reduced image](grh_reduced_image.md) of $`B`$.

Let $`H_f`$ be the finite adelic unitary group of $`X_0`$ with its standard form, let $`\Gamma_f`$ be the image of the rational unitary group of $`X_0`$ in $`H_f`$, and let $`K_c`$ be the column level of $`S`$. For each infinite place $`v`$, let $`I_v`$ be the coordinate index set of the Bessel system specified by $`S`$ at $`v`$. The [column dimension](grh_column_dim.md) is the natural number

```math
\dim_{\mathrm{col}}S=|\Gamma_f\backslash H_f/K_c|\,\left|\prod_{v\in V_E^\infty} I_v\right|.
```

The Bessel energy is the real number, denoted $`d_1(S)`$,

```math
 d_1(S)=|\overline B|\,\dim_{\mathrm{col}}S.
```

All cardinalities here count elements of finite sets, and the two natural-number factors in the defining formula for $`d_1(S)`$ are viewed as real numbers.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L289-L289)

```lean
/-- The real number 𝖽₁ (or d₁) = |S̄| · `Filling.columnDim`,
where S̄ is the image of the Bessel subgroup S in
Gq. -/
def besselEnergy : ℝ := Nat.card (S.reducedImage besselS) * S.columnDim
```
