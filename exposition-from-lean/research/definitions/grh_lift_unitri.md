---
type: definition
title: "Lift of an upper unitriangular matrix to the complex unitary group"
status: draft
depends_on: [grh_shape_top, grh_u_of, grh_definite_cols, grh_z_col, grh_isotropic_cols, grh_dual_cols]
uses_definitions: [grh_incl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "liftUnitri"
  module: "Lib.DiscreteSeries.Bessel.UnipotentCoords"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/UnipotentCoords.lean"
  lines: "189-195"
  statement_hash: "6389cc7b8aa2"
  proof_hash: "e5096bef505f"
---

## Statement

Fix a shape $`\mathfrak{s}=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Put $`n=\varrho+1`$ and index rows and columns by $`\{0,\ldots,n-1\}`$. For any family $`x=(x_{ij})_{0\le i< j< n}`$ of complex numbers, that is, $`x\in\mathfrak n_n`$, let $`I+x`$ be the upper unitriangular matrix with entries $`x_{ij}`$ for $`i< j`$, $`1`$ on the diagonal, and $`0`$ for $`i>j`$. Let $`A=((I+x)_{ij})_{0\le i,j<\varrho}`$ be its leading square block and let $`v=((I+x)_{i,\varrho})_{0\le i<\varrho}`$ be a column vector. Thus $`I+x=\begin{pmatrix}A&v\\0&1\end{pmatrix}`$.

Use the ordered blocks $`(e_1,\ldots,e_\varrho)`$, the standard basis of $`X_0=\mathbb C^\kappa`$, $`(z)`$, and $`(e_1^*,\ldots,e_\varrho^*)`$ for the whole space. Its Hermitian Gram matrix is

```math
J_{T_1}=\begin{pmatrix}
0&0&0&I_\varrho\\
0&I_\kappa&0&0\\
0&0&-1&0\\
I_\varrho&0&0&0
\end{pmatrix},
```

where $`I_\kappa`$ is the identity indexed by $`\kappa`$. Write $`H`$ as a superscript for conjugate transpose and $`\mathrm{adj}`$ for the classical adjugate. We write $`\mathrm{lift}(x)`$ for the element of $`G_1`$ $`=\{g\in\mathrm{GL}(\mathbb C^{\varrho}\oplus X_0\oplus\mathbb Cz\oplus\mathbb C^{\varrho}) : g^H J_{T_1}g=J_{T_1}\}`$ whose underlying matrix is

```math
M=\begin{pmatrix}
A&0&v&\tfrac12 vv^H\mathrm{adj}(A)^H\\
0&I_\kappa&0&0\\
0&0&1&v^H\mathrm{adj}(A)^H\\
0&0&0&\mathrm{adj}(A)^H
\end{pmatrix}.
```

The matrix $`M`$ satisfies $`M^HJ_{T_1}M=J_{T_1}`$, so it is invertible because $`J_{T_1}`$ is, and it defines an [element of the unitary group](grh_u_of.md) of $`J_{T_1}`$. In particular, the lift fixes $`X_0`$ pointwise and acts by $`I+x`$ on the ordered frame $`(e_1,\ldots,e_\varrho,z)`$. When $`\varrho=0`$, the blocks indexed by the $`e_j`$ and $`e_j^*`$ are empty and the lift is the identity on $`X_0\oplus\mathbb Cz`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/UnipotentCoords.lean#L189-L195)

```lean
/-- The lift to G₁ of the upper unitriangular matrix `unitriMatrix` x of size ϱ+1: an explicit
isometry acting by this matrix on the frame e₁, …, e_ϱ, z and fixing X₀. -/
def liftUnitri : 𝔰.G₁ := let v := (unitriMatrix x).submatrix castSucc fun _ : Unit ↦ 𝔰.top
  let a := (unitriMatrix x).submatrix castSucc castSucc
  U.of IsHermUnit.isUnit (𝔰.definiteCols * 𝔰.definiteColsᴴ + 𝔰.zCol * 𝔰.zColᴴ + 𝔰.isotropicCols *
    (a * 𝔰.isotropicColsᴴ + v * 𝔰.zColᴴ) + (𝔰.dualCols + 𝔰.zCol * vᴴ + (2⁻¹ : ℂ) •
    (𝔰.isotropicCols * v * vᴴ)) * a.adjugateᴴ * 𝔰.dualColsᴴ) (by simp [det_eq_one_of_unitriangular
    (lev := id) (Z := a) (by simp [a]; lia), adjugate_conjTranspose, mul_mul_eq_of_mul_eq
    (mul_adjugate _), mul_mul_eq_of_mul_eq (adjugate_mul _), -inclMatrix]; module)
```
