---
type: definition
title: "Integral lifts of a matrix of finite adeles"
status: draft
depends_on: [grh_filling_g_2, grh_bessel_index, grh_isotropic_frame_pair, grh_rat_gram, grh_class_coord, grh_link_matrix, grh_filling_classes, grh_filling_class_basis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.HasIntegralLifts"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "86-88"
  statement_hash: "1a225e61bd70"
  proof_hash: "bc2d056552fd"
uses_definitions: [grh_af]
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Let $`\mathfrak s`$ be a shape with hyperbolic rank $`\varrho`$, finite index set $`\kappa`$, and distinguished index $`k_0\in\kappa`$. Fix a filling datum $`S`$ for $`E`$ and $`\mathfrak s`$, with prime parameter $`N`$. Write $`M=\kappa\sqcup\{z\}`$ for the middle index set and $`I_{\mathrm{Bessel}}=\{0,\ldots,\varrho-1\}\sqcup(M\sqcup\{0,\ldots,\varrho-1\})`$ for the [full basis index set](grh_bessel_index.md). Write $`A=\mathbb A_{E,f}`$ for the ring of finite adeles and $`\widehat{\mathcal O}_E\subseteq A`$ for the subring of adeles integral at every finite place. For a matrix over $`E`$, write $`\iota`$ for the entrywise application of the diagonal embedding $`E\to A`$.

Let $`J_S`$ be the [Hermitian Gram matrix](grh_rat_gram.md) over $`E`$ with the middle block $`\mathrm{diag}(I_\kappa,-N)`$ and identity blocks pairing the first and last hyperbolic basis blocks. Take $`c\in\mathcal C_S`$, the [class set](grh_filling_classes.md), that is, the double-coset space $`\Gamma_f\backslash G_f(E,\kappa)/K_c`$ for the standard form on $`\kappa`$, where $`K_c`$ is the column level of $`S`$. Here $`G_f(E,\kappa)`$ is the finite adelic unitary group of that form and $`\Gamma_f`$ is the image of its rational unitary group in $`G_f(E,\kappa)`$. Let $`B_c^{-1}`$ be the [coordinate matrix](grh_class_coord.md) of $`c`$, the inverse of the specified [adelic basis matrix](grh_filling_class_basis.md) $`B_c`$ for the lattice $`h_c\Lambda_0`$.

Take $`\gamma\in G_S(E)`$, the [unitary group](grh_filling_g_2.md) of $`J_S`$ over $`E`$. Let $`(f_X\mid\gamma f_X)`$ be the [isotropic frame pair matrix](grh_isotropic_frame_pair.md), whose columns are the first hyperbolic basis vectors $`e_i`$, followed by their images $`\gamma e_i`$, with each block indexed by $`\{0,\ldots,\varrho-1\}`$. Let $`L_\gamma`$ be the [matrix](grh_link_matrix.md) of the map $`x\mapsto(P_Mx,P_M\gamma^{-1}x)`$, where $`P_M`$ projects onto the middle coordinates. Write $`(f_X\mid\gamma f_X)^*`$ for the conjugate transpose with respect to the CM involution.

For any index set $`\tau`$ and any $`m\in\mathrm{Mat}_{M\sqcup M,\tau}(A)`$, we say that $`m`$ has integral lifts for $`(c,\gamma)`$ if there exist a finite index set $`\rho`$, a matrix $`t\in\mathrm{Mat}_{I_{\mathrm{Bessel}},\rho}(E)`$, and a matrix $`w\in\mathrm{Mat}_{\rho,\tau}(A)`$ such that

```math
\begin{aligned}
(f_X\mid\gamma f_X)^*J_St &= 0,\\
\bigl(B_c^{-1}\,\iota(t)\,w\bigr)_{ij} &\in \widehat{\mathcal O}_E &&\text{for every }i\in I_{\mathrm{Bessel}}\text{ and }j\in\tau,\\
\iota(L_\gamma t)\,w &= m.
\end{aligned}
```

The second condition says that $`B_c^{-1}\iota(t)w`$ has entries in $`\widehat{\mathcal O}_E`$. The witness index set $`\rho`$ may be empty. The column index set $`\tau`$ is unrestricted.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L86-L88)

```lean
/-- The columns of m are the images under `linkMatrix` γ of vectors of the lattice h_cΛ₀ that
are adelic combinations of rational vectors orthogonal to X and γX. -/
def HasIntegralLifts (γ : S.G E) m := ∃ ρ, ∃ (_ : Fintype ρ) (t : Matrix 𝔰.BesselIndex ρ E) (w :
  Matrix ρ τ (𝔸f E)), (isotropicFramePair γ)ᴴ * S.ratGram * t = 0 ∧
  IsIntMatrix (Ô E) (S.classCoord c * finAdeleMat t * w) ∧ finAdeleMat (linkMatrix γ * t) * w = m
```
