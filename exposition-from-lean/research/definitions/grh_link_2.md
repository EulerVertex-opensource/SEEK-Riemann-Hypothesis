---
type: definition
title: "The link of a unitary element"
status: draft
depends_on: [grh_isotropic_frame_pair, grh_link_matrix, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "link"
  module: "New.Filling.EichlerFlag"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/EichlerFlag.lean"
  lines: "63-63"
  statement_hash: "5a829f0522b5"
  proof_hash: "004a69add756"
uses_definitions: []
---

## Statement

Let $`R`$ be a commutative ring with involution. Let the shape consist of a natural number $`\rho`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Put $`F=\{0,\dots,\rho-1\}`$, $`M=\kappa\sqcup\{\ast\}`$ and $`I=F\sqcup M\sqcup F`$. For any matrix $`T\in R^{M\times M}`$, let $`J=J_T`$ be the [split Gram matrix](grh_split_gram.md) on $`I`$ given in these three blocks by

```math
J=\begin{pmatrix}0&0&I_\rho\\0&T&0\\I_\rho&0&0\end{pmatrix}.
```

Let $`\gamma`$ be an invertible matrix on $`I`$ satisfying $`\gamma^H J\gamma=J`$, where $`H`$ denotes conjugate transpose. For $`i\in F`$ let $`e_i`$ be the coordinate vector in the first block, and let $`F_\gamma=(f_X\mid\gamma f_X)`$ be the [isotropic frame pair](grh_isotropic_frame_pair.md), with columns $`e_i`$ in its first block of columns and $`\gamma e_i`$ in its second. If $`\pi:R^I\to R^M`$ is the middle-coordinate projection, we write $`\mathrm{link}_T(\gamma)`$ for the following $`R`$-submodule of $`R^{M\sqcup M}\cong R^M\times R^M`$, called the link of $`\gamma`$:

```math
\mathrm{link}_T(\gamma)=\bigl\{(\pi y,\pi(\gamma^{-1}y))\mid y\in R^I,\ F_\gamma^H Jy=0\bigr\}.
```

Here the map $`y\mapsto(\pi y,\pi(\gamma^{-1}y))`$ is given by the [link matrix](grh_link_matrix.md) $`L_\gamma`$. Writing $`X=\mathrm{span}_R\{e_i\}`$, the kernel condition means that $`x^H Jy=0`$ for every $`x\in X`$ and every $`x\in\gamma X`$. With $`X^\perp=\{v\in R^I\mid x^H Jv=0\text{ for every }x\in X\}`$, the block form of $`J`$ identifies $`X^\perp/X`$ with $`R^M`$ by $`\pi`$. Since $`\gamma`$ preserves $`J`$, the two coordinates in the displayed formula represent the classes of $`y`$ and $`\gamma^{-1}y`$ in this quotient.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/EichlerFlag.lean#L63-L63)

```lean
/-- The link of γ: the module of pairs (class of y, class of γ⁻¹y) in (X^⊥/X)², for y orthogonal
to X and γX, where X is spanned by e₁, …, e_ϱ. -/
def link := ((isotropicFramePair γ)ᴴ * T.splitGram).mulVecLin.ker.map (linkMatrix γ).mulVecLin
```
