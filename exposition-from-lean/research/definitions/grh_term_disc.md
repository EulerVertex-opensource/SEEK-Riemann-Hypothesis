---
type: definition
title: "Discriminant of the last two leading frame minors"
status: draft
depends_on: [grh_frame_products, grh_frame_disc]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.termDisc"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "167-167"
  statement_hash: "d66ff7292e85"
  proof_hash: "4212d8229d90"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Write $`x\mapsto\overline{x}`$ for the CM involution. Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Fix a filling datum $`S`$ over $`E`$ of shape $`\mathfrak{s}`$, and let $`N\in\mathbb N`$ be its natural number, viewed in $`E`$ in the formulas below.

Let $`h`$ have Gram matrix $`J`$ with $`\varrho`$ hyperbolic pairs $`(e_i,e_i^*)`$, paired by identity blocks, and an orthogonal middle block $`\mathrm{diag}(I_\kappa,-N)`$ on the basis indexed by $`\kappa`$ together with $`z`$. For $`\gamma\in G_S(E)`$, the group of invertible matrices over $`E`$ satisfying $`\overline{\gamma}^{\,\mathsf T}J\gamma=J`$, use the ordered frame $`(f_1,\ldots,f_{\varrho+1})=(e_1,\ldots,e_\varrho,z)`$. Form the [matrix of Hermitian products of the frame with its image](grh_frame_products.md)

```math
Z(\gamma)_{ij}=h(f_i,\gamma f_j)=(J\gamma)_{f_i,f_j},\qquad 1\le i,j\le\varrho+1,
```

where the subscripts on $`J\gamma`$ select the row and column indexed by the indicated basis vectors. Let $`D_\ell(\gamma)`$ be the determinant of the upper-left $`\ell\times\ell`$ block of $`Z(\gamma)`$, so $`D_{\varrho+1}(\gamma)=\det Z(\gamma)`$. We write $`\mathfrak d_S`$ for the $`E`$-valued function

```math
\mathfrak d_S(\gamma)
= D_{\varrho+1}(\gamma)\,\overline{D_{\varrho+1}(\gamma)}
  -N^2D_\varrho(\gamma)\,\overline{D_\varrho(\gamma)}.
```

Thus $`\mathfrak d_S(\gamma)=\mathfrak d_N(Z(\gamma))`$ is the [frame discriminant](grh_frame_disc.md) of $`Z(\gamma)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L167-L167)

```lean
/-- For a rational γ, the element 𝗀(γ) = |D_{ϱ+1}|² − N²|D_ϱ|² of E formed from the last two
leading
minors of Z(γ). -/
abbrev termDisc := frameDisc ↑S.N (S.frameProducts γ)
```
