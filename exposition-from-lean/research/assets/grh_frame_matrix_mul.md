---
type: lemma
title: "Multiplicativity of the Bessel frame submatrix under right multiplication by a Bessel unipotent element"
status: draft
source:
  kind: note
depends_on: [grh_submatrix_mul_bessel_frame]
uses_definitions: [grh_frame_matrix, grh_shape_2, grh_middle_index, grh_bessel_index, grh_split_gram, grh_fi_level, grh_bessel_u, grh_bessel_frame]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "frameMatrix_mul"
  module: "Lib.Adelic.Witt.FrameAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/FrameAction.lean"
  lines: "184-185"
  statement_hash: "c9f0544caa64"
  proof_hash: "9c8ce393114b"
---

## Statement

Let $`A`$ be a commutative ring with involution. Fix a [shape](../definitions/grh_shape_2.md) consisting of $`\rho\in\mathbb N`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Let $`I_{\mathrm{mid}}=\kappa\sqcup\{z\}`$ be the [middle index set](../definitions/grh_middle_index.md), where $`z`$ is the added index, and let $`I_{\mathrm{Bessel}}=\mathrm{Fin}(\rho)\sqcup I_{\mathrm{mid}}\sqcup\mathrm{Fin}(\rho)`$ be the [Bessel index set](../definitions/grh_bessel_index.md), with $`\mathrm{Fin}(r)=\{0,\ldots,r-1\}`$. Write $`e_i`$ and $`e_i^*`$ for the indices in the first and last blocks, respectively. For any $`I_{\mathrm{mid}}\times I_{\mathrm{mid}}`$ matrix $`T`$ over $`A`$, let $`J_T`$ be the [split Gram matrix](../definitions/grh_split_gram.md) and $`U(J_T)`$ the unitary group:

```math
J_T=\begin{pmatrix}0&0&I_\rho\\0&T&0\\I_\rho&0&0\end{pmatrix},
\qquad U(J_T)=\{g\in\mathrm{GL}_{I_{\mathrm{Bessel}}}(A):g^*J_Tg=J_T\},
```

where $`g^*`$ is the conjugate transpose. Let $`\mathrm{lev}`$ be the [level function](../definitions/grh_fi_level.md): $`\mathrm{lev}(e_i)=i`$, $`\mathrm{lev}(k)=\rho`$ for $`k\in I_{\mathrm{mid}}`$, and $`\mathrm{lev}(e_i^*)=2\rho-i`$. The [block unitriangular subgroup](../definitions/grh_bessel_u.md) $`\mathsf U`$ consists of the $`g\in U(J_T)`$ such that $`g_{ab}=\delta_{ab}`$ whenever $`\mathrm{lev}(a)\ge\mathrm{lev}(b)`$, where $`\delta_{ab}`$ is the corresponding identity-matrix entry. On $`F=\mathrm{Fin}(\rho+1)`$, let $`f`$ be the [Bessel frame](../definitions/grh_bessel_frame.md), $`f(i)=e_i`$ for $`i<\rho`$ and $`f(\rho)=z`$. For $`g\in U(J_T)`$, let $`g[f,f]`$ be its [frame submatrix](../definitions/grh_frame_matrix.md), $`g[f,f]_{ij}=g_{f(i),f(j)}`$ for $`i,j\in F`$.

For every $`x,x'\in U(J_T)`$ with $`x'\in\mathsf U`$,

```math
(xx')[f,f]=x[f,f]\,x'[f,f].
```

## Proof

A non-frame index has level at least $`\rho`$, hence at least the level of every frame index, so for $`x'\in\mathsf U`$ the frame columns of $`x'`$ vanish outside the frame rows. Hence in $`(xx')_{f(i),f(j)}=\sum_l x_{f(i),l}\,x'_{l,f(j)}`$ only frame indices $`l`$ contribute, which is the claimed product of frame submatrices.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/FrameAction.lean#L184-L185)

```lean
lemma frameMatrix_mul : frameMatrix (x * x') = frameMatrix x * frameMatrix x' :=
  submatrix_mul_besselFrame hx' ..
```
