---
type: lemma
title: "Factorization through the Gram section on the open cell"
status: draft
source:
  kind: note
depends_on: [grh_corner_defect_pos, grh_witt_2, grh_real_frame_gram_gram_section, grh_exists_embed_h_eq_of_fix_frame_cols]
uses_definitions: [grh_real_frame_gram, grh_unipotent_of, grh_embed_h, grh_gram_section, grh_frame_pair, grh_shape_j1, grh_diag_last, grh_bessel_frame, grh_corner_defect, grh_inv_corner, grh_frame_cols, grh_section_matrix, grh_skew_of_real, grh_incl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_eq_mul_gramSection_mul"
  module: "New.RealPlace.GramSection"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/GramSection.lean"
  lines: "66-80"
  statement_hash: "6412c207cdcf"
  proof_hash: "d7f382047023"
---

## Statement

Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, with $`\rho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`J_{T_1}`$ be the [Hermitian Gram matrix](../definitions/grh_shape_j1.md) of the complex space $`V`$ with hyperbolic pairs $`(e_j,e_j^*)`$ for $`1\le j\le\rho`$, a positive summand $`X_0`$ with orthonormal basis $`(x_a)_{a\in\kappa}`$, and an orthogonal vector $`z`$ of norm squared $`-1`$ for the form. Write $`G_1=\{g\in\mathrm{GL}(V):g^*J_{T_1}g=J_{T_1}\}`$, where $`*`$ on matrices denotes conjugate transpose. Set $`n=\rho+1`$ and let $`F`$ be the [frame matrix](../definitions/grh_frame_cols.md) with columns $`(e_1,\ldots,e_\rho,z)`$. For $`s\in G_1`$ let $`Z_{\mathfrak s}(s)=F^*J_{T_1}sF`$ be the [frame Gram matrix](../definitions/grh_real_frame_gram.md).

Let $`Z\in M_n(\mathbb C)`$ satisfy $`\det Z\ne0`$ and $`|(Z^{-1})_{nn}|<1`$. For every $`\gamma\in G_1`$ with $`Z_{\mathfrak s}(\gamma)=Z`$, there exist

```math
q\in\mathbb C^{\rho\times\kappa}\times\mathbb R^{\rho\times\rho},\quad
k\in U(\kappa),\quad
r\in\mathbb C^{\rho\times\kappa}\times\mathbb R^{\rho\times\rho},\quad
l\in U(\kappa)
```

such that

```math
\gamma=u(q)\,\iota_{\mathfrak s,1}(k)\,\gamma_Z\,\bigl(u(r)\,\iota_{\mathfrak s,1}(l)\bigr)^{-1}.
```

Here $`\gamma_Z`$ is the [Gram section](../definitions/grh_gram_section.md), the fixed element given on this open cell by the [section matrix](../definitions/grh_section_matrix.md) $`\gamma_{Z,Z^*,\sqrt{1-|\xi(Z)|^2}}`$. The group $`U(\kappa)`$ is the unitary group of the identity form on $`\mathbb C^\kappa`$, and the [embedding](../definitions/grh_embed_h.md) $`\iota_{\mathfrak s,1}`$ acts on $`X_0`$ by the given unitary matrix and fixes the other basis vectors. For $`q=(a,b)`$, the [unipotent isometry](../definitions/grh_unipotent_of.md) $`u(q)=u(a,b)`$ has matrix

```math
I+XaW^*-Wa^*D^*+X\bigl(\mathrm{sk}(b)-\tfrac12aa^*\bigr)D^*,
```

where $`X,W,D`$ are the column matrices of $`(e_j)`$, $`(x_c)_{c\in\kappa}`$, and $`(e_j^*)`$, respectively. The entries of the [skew-Hermitian matrix](../definitions/grh_skew_of_real.md) $`\mathrm{sk}(b)`$ are $`i b_{jj}`$ on the diagonal and $`((1+i)b_{jm}-(1-i)b_{mj})/\sqrt 2`$ off the diagonal for distinct indices $`j,m`$ of $`b`$.

## Proof

Set $`S=\gamma_Z`$. By [the Gram section recovering the frame matrix on the open cell](grh_real_frame_gram_gram_section.md) and the open-cell hypothesis, $`Z_{\mathfrak s}(S)=Z`$. For $`s\in G_1`$ with $`Z_{\mathfrak s}(s)=Z`$, write $`P_s=[F\mid sF]`$ and let $`E=v v^*`$, where $`v`$ is the last standard basis vector of $`\mathbb C^n`$. The frame has Gram matrix $`-E`$. Since $`s^*J_{T_1}s=J_{T_1}`$ and $`J_{T_1}`$ is Hermitian, block multiplication gives

```math
P_s^*J_{T_1}P_s=\begin{pmatrix}-E&Z\\ Z^*&-E\end{pmatrix}=:B.
```

This applies to both $`s=\gamma`$ and $`s=S`$. To see that $`B`$ is invertible, multiply it on the left by the invertible matrix $`\begin{pmatrix}0&(Z^*)^{-1}\\ Z^{-1}&0\end{pmatrix}`$. The product is

```math
\begin{pmatrix}I&-(Z^*)^{-1}E\\ -Z^{-1}E&I\end{pmatrix}.
```

In each off-diagonal block, only the last column can be nonzero. Order the coordinates of the two copies of $`\mathbb C^n`$ so that their last coordinates come after all the others. The resulting matrix is block upper triangular with an identity block on the first $`2n-2`$ coordinates and a final block $`\begin{pmatrix}1&-\bar\xi\\-\xi&1\end{pmatrix}`$, where $`\xi=(Z^{-1})_{nn}`$. Its determinant is $`1-|\xi|^2>0`$. Thus $`B`$ is invertible. For each of the two column matrices $`P_s`$, the matrix $`B^{-1}P_s^*J_{T_1}`$ is a left inverse, as in a unit Gram matrix gives a left inverse.

The matrix $`J_{T_1}`$ satisfies $`J_{T_1}^*=J_{T_1}`$ and $`J_{T_1}^2=I`$. The scalar condition in [Witt's theorem for Hermitian frames with equal Gram matrices](grh_witt_2.md) holds over $`\mathbb C`$ because $`i-\bar i=2i\ne0`$. Apply this theorem to $`P_\gamma`$ and $`P_S`$, which have left inverses and the same Gram matrix. It gives $`g\in G_1`$ with $`gP_\gamma=P_S`$. Comparing the two blocks yields $`gF=F`$ and $`g\gamma F=SF`$. Consequently $`t=S^{-1}g\gamma`$ also fixes $`F`$.

Applying the [unipotent reduction of a frame-fixing isometry to the embedded unitary group](grh_exists_embed_h_eq_of_fix_frame_cols.md) to $`g`$ and $`t`$ gives parameters $`q,r`$ and unitary matrices $`k_1,l_1`$ with $`g u(q)=\iota_{\mathfrak s,1}(k_1)`$ and $`t u(r)=\iota_{\mathfrak s,1}(l_1)`$. The map $`\iota_{\mathfrak s,1}`$ is a homomorphism, so $`g^{-1}=u(q)\iota_{\mathfrak s,1}(k_1^{-1})`$ and $`t^{-1}=u(r)\iota_{\mathfrak s,1}(l_1^{-1})`$. Substituting these into $`\gamma=g^{-1}St`$ proves the asserted factorization with $`k=k_1^{-1}`$ and $`l=l_1^{-1}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/GramSection.lean#L66-L80)

```lean
/-- If γ ∈ G₁ has Z(γ) in Ω, then γ = u h γ_{Z(γ)} h' u' with u, u' in the frame-fixing
unipotent group U⁰ and h, h' in the image of U(κ). -/
lemma exists_eq_mul_gramSection_mul {γ} (y : realFrameGram γ = Z) :
    ∃ q k r l, γ = unipotentOf q * embedH k * gramSection Z * (unipotentOf r * embedH l)⁻¹ := by
  have A {s} (z : realFrameGram s = Z) : (framePair s)ᴴ * 𝔰.J₁ * framePair s =
    fromBlocks (diagLast 0 - 1) Z Zᴴ
    (diagLast 0 - 1) := by simpa [← z] using congr(submatrix $(s.2) 𝔰.besselFrame 𝔰.besselFrame)
  have B {s} z := HasLeftInv.of_isUnit_gram (isUnit_of_mul_isUnit_right (x := fromBlocks 0 Zᴴ⁻¹
    Z⁻¹ 0) (by rw [@A s z]; simp [h.1]; rw [det_of_isUpperTriangular] <;> simp [BlockTriangular,
    conj_mul', ← conjTranspose_nonsing_inv] <;> norm_cast <;> grind [cornerDefect_pos h,
    cornerDefect, invCorner]))
  obtain ⟨g, e⟩ := witt ⟨I, by simp⟩ isHermitian isUnit (B y) (B (realFrameGram_gramSection h)) (A
    (realFrameGram_gramSection h) ▸ A y)
  simp [fromCols_ext_iff, ← mul_inclMatrix, -inclMatrix, -ext_iff] at e
  obtain ⟨⟨q, k, a⟩, p, l, b⟩ := exists_embedH_eq_of_fix_frameCols e.1,
    @exists_embedH_eq_of_fix_frameCols _ ((gramSection Z)⁻¹ * g * γ) (by simp [e, -inclMatrix])
  use q, k⁻¹, p, l⁻¹, by simp_rw [map_inv, ← a, ← b]; group
```
