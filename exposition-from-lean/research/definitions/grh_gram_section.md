---
type: definition
title: "The Gram section on complex frame matrices"
status: draft
depends_on: [grh_shape_frame_mat, grh_u_of, grh_shape_open_cell, grh_section_matrix, grh_frame_cols, grh_dual_frame_cols, grh_shape_j1, grh_diag_last, grh_corner_defect, grh_section_coeff, grh_inv_corner, grh_section_frame]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "gramSection"
  module: "New.RealPlace.GramSection"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/GramSection.lean"
  lines: "25-40"
  statement_hash: "de8519443d08"
  proof_hash: "bc5f209989ab"
---

## Statement

Fix a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Set $`n=\varrho+1`$. The ambient complex space has standard basis ordered in blocks $`(e_1,\ldots,e_\varrho)`$, $`((x_k)_{k\in\kappa},z)`$, and $`(e_1^*,\ldots,e_\varrho^*)`$. Its [Gram matrix](grh_shape_j1.md) $`J_{T_1}`$ pairs $`e_a`$ with $`e_b^*`$ by $`\delta_{ab}`$, has the identity block on the span of the $`x_k`$, and has entry $`-1`$ at $`z`$. All other entries are zero except those forced by Hermitian symmetry. Write $`A^*`$ for conjugate transpose and $`G_1=\{M\in\mathrm{GL}_{2\varrho+|\kappa|+1}(\mathbb C):M^*J_{T_1}M=J_{T_1}\}`$ for the complex unitary group, with matrices indexed by this basis.

The Gram section is a map $`Z\mapsto\gamma_Z`$ from the space $`M_{\varrho+1}(\mathbb C)`$ of all [complex](grh_shape_frame_mat.md) $`n\times n`$ frame matrices to $`G_1`$. For invertible $`Z`$, let $`\xi(Z)=(Z^{-1})_{n,n}`$, using one-based indexing; this is the [last diagonal entry](grh_inv_corner.md) of $`Z^{-1}`$. The [open cell](grh_shape_open_cell.md) $`\mathbb D_{\mathfrak s}`$ consists of the invertible $`Z`$ with $`|\xi(Z)|<1`$. For $`Z\in\mathbb D_{\mathfrak s}`$, put $`W=Z^*`$ and let $`s`$ be the nonnegative square root of the [corner defect](grh_corner_defect.md) $`1-|\xi(Z)|^2`$, viewed as a complex scalar. This is the default complex square root of $`1-\xi(Z)\xi(W)`$, since $`W^{-1}=(Z^{-1})^*`$.

Let $`F=[e_1,\ldots,e_\varrho,z]`$ and $`F'=[e_1^*,\ldots,e_\varrho^*,x_{k_0}]`$ be the [frame matrix](grh_frame_cols.md) and the [dual frame matrix](grh_dual_frame_cols.md), with these columns in ambient coordinates. Write $`D(t)=\mathrm{diag}(1,\ldots,1,t)`$ for the $`n\times n`$ [diagonal matrix](grh_diag_last.md) with $`\varrho`$ initial ones. For the two ordered pairs $`(A,B)=(Z,W)`$ and $`(W,Z)`$, the [section coefficient matrix](grh_section_coeff.md) is
```math
\Upsilon(A,B)=D(0)-I_n-D(0)B^{-1}\bigl(I_n-D(1/2)\bigr)A^{-1}D(2).
```
Set $`S=(F\Upsilon(Z,W)+F'D(s))Z`$, the [section frame](grh_section_frame.md) $`\gamma_{Z,W,s}\mathbf f`$. We write $`\gamma_Z`$ for the element of $`G_1`$ whose underlying matrix is
```math
M(Z)=\begin{cases}
I_{\mathrm{amb}}+(S-F)F^*+\bigl((FW^{-1}-S\Upsilon(W,Z))D(s^{-1})-F'\bigr)(F')^*,& Z\in\mathbb D_{\mathfrak s},\\
I_{\mathrm{amb}},& Z\notin\mathbb D_{\mathfrak s},
\end{cases}
```
where $`I_{\mathrm{amb}}`$ is the ambient identity. On the open cell, $`M(Z)`$ is the [section matrix](grh_section_matrix.md) $`\gamma_{Z,W,s}`$, and $`s>0`$, so its reciprocal is defined in the usual sense. Every singular $`Z`$ and every invertible $`Z`$ with $`|\xi(Z)|\ge 1`$ gives the identity. Thus $`\gamma_Z`$ is the invertible matrix $`M(Z)`$, which satisfies $`M(Z)^*J_{T_1}M(Z)=J_{T_1}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/GramSection.lean#L25-L40)

```lean
/-- The section γ_Z: the element of G₁ with matrix `sectionMatrix` at Z if Z lies in
`Shape.openCell` (det Z ≠ 0, |ξ| < 1), and the identity otherwise. -/
noncomputable def gramSection (Z : 𝔰.FrameMat) : 𝔰.G₁ :=
  U.of isUnit (if Z ∈ 𝔰.openCell then sectionMatrix Z else 1) (by
  split_ifs with h; swap; simp
  let C := fromCols 𝔰.frameCols 𝔰.dualFrameCols; let J := Cᴴ * 𝔰.J₁ * C; let Δ :=
    @diagLast 𝔰 (√(cornerDefect Z))⁻¹
  obtain ⟨d, a, b⟩ := cornerDefect_pos h, (by simp [C, J]; lia : Cᴴ * C = 1 ∧ 𝔰.J₁ = actOnCols C J)
  let x := fromBlocks Z⁻¹ (sectionCoeff Zᴴ Z * Δ) 0 (1 : 𝔰.FrameMat)
  let y := fromBlocks (sectionCoeff Z) (Zᴴ⁻¹ * Δ) (diagLast √(cornerDefect Z)) 0; have e :
    yᴴ * J * y = xᴴ * J * x := by
                           simp +zetaDelta [sectionCoeff, map_ofNat, ← ofReal_pow, d.le, d.ne',
                             ← conjTranspose_nonsing_inv, field]
                           simp [cornerDefect, invCorner]; grind [conj_mul']
  rw [(by simp [x, y, C, Δ, inv_fromBlocks_zero₂₁_of_isUnit_iff', h, h.1, -ext_iff, sectionMatrix,
    sectionFrame, conjTranspose_fromCols_eq_fromRows_conjTranspose]; abel : sectionMatrix _ =
    actOnCols C (y * x⁻¹))]
  simpa [↓b, mul_mul_eq_of_mul_eq a, x, h.1, -ext_iff] using congr(actOnCols C (x⁻¹ᴴ * $e * x⁻¹)))
```
