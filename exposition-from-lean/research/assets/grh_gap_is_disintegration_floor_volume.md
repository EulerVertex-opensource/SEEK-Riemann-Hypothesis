---
type: lemma
title: "The floor quadric measures disintegrate the floor volume"
status: draft
source:
  kind: note
depends_on: [grh_gram_floor_basis, grh_is_disintegration_quadric_measure, grh_map_floor_basis_volume]
uses_definitions: [grh_place_2, grh_shape_form, grh_split_gram, grh_hyperbolic_basis, grh_floor_volume, grh_floor_basis, grh_quadric_measure, grh_is_disintegration]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "HyperbolicBasis.isDisintegration_floorVolume"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "428-432"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology and a measure-space structure, equipped with a [place structure](../definitions/grh_place_2.md); write $`A^-`$ for its skew-adjoint elements. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape, and $`T\in\mathrm{Mat}_{\kappa\sqcup\{*\}}(A)`$ a [square matrix](../definitions/grh_shape_form.md) whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is a Hermitian unit. Let $`F\in\mathrm{Hyp}(\iota,T,m)`$ be a [hyperbolic basis](../definitions/grh_hyperbolic_basis.md), let $`b\in\{0,\ldots,\varrho\}`$, and let $`\mu=\mathrm{vol}_{\ge b}`$ be the [floor volume](../definitions/grh_floor_volume.md) on $`A^{I_{\mathrm{Bessel}}}`$. For $`\beta\in A^-`$ let

```math
\ell_\beta=\bigl(v\mapsto B_{F,b}\,v\bigr)_*\,\delta_{J_{\mathcal Q_{b,m},I_\iota},\beta},
```

where $`B_{F,b}`$ is the [floor basis matrix](../definitions/grh_floor_basis.md) and $`\delta_{J_{\mathcal Q_{b,m},I_\iota},\beta}`$ is the [quadric measure](../definitions/grh_quadric_measure.md) for the hyperbolic Gram matrix $`J_{\mathcal Q_{b,m},I_\iota}`$ on the floor pairs $`\mathcal Q_{b,m}`$ with identity middle block. Then $`(\ell_\beta)_{\beta\in A^-}`$ is a [disintegration](../definitions/grh_is_disintegration.md) of $`\mu`$ along $`q_{J_T}`$.

## Proof

Write $`B=B_{F,b}`$, $`D=[2]\sqcup(\mathcal Q_{b,m}\sqcup(\iota\sqcup\mathcal Q_{b,m}))`$ for its column index set, $`J'=J_{\mathcal Q_{b,m},I_\iota}`$, and $`\mathsf H\oplus J'`$ for the block diagonal matrix with blocks $`\left(\begin{smallmatrix}0&1\\1&0\end{smallmatrix}\right)`$ and $`J'`$. By [the Gram matrix of the floor basis](grh_gram_floor_basis.md), $`B^*J_TB=\mathsf H\oplus J'`$. Hence $`q_{J_T}(Bx)=q_{\mathsf H\oplus J'}(x)`$ for $`x\in A^D`$. Moreover $`(\mathsf H\oplus J')^2=1`$, so $`L=(\mathsf H\oplus J')B^*J_T`$ satisfies $`LB=1`$, and $`x\mapsto Bx`$ is a closed embedding with continuous left inverse $`y\mapsto Ly`$.

The matrix $`J'`$ is Hermitian, so by [disintegration of the volume along a quadric](grh_is_disintegration_quadric_measure.md) the family $`(\delta_{J',\beta})_{\beta\in A^-}`$ is a disintegration of the volume $`\lambda_D`$ of $`A^D`$ along $`q_{\mathsf H\oplus J'}`$. By [the image of the volume under the floor basis](grh_map_floor_basis_volume.md), $`B_*\lambda_D=\mathrm{vol}_{\ge b}=\mu`$, and $`\ell_\beta=B_*\delta_{J',\beta}`$ by definition. We check the two conditions of a disintegration.

For a continuous compactly supported $`f\ge0`$ on $`A^{I_{\mathrm{Bessel}}}`$, the function $`f\circ B`$ is continuous, and its support is contained in the compact set $`L(\mathrm{supp}f)`$ because $`x=L(Bx)`$. Since $`\int f\,d\ell_\beta=\int f\circ B\,d\delta_{J',\beta}`$, continuity in $`\beta`$ and finiteness follow from the first condition for $`\delta_{J',\cdot}`$. For a measurable $`G\colon A\times A^{I_{\mathrm{Bessel}}}\to[0,\infty]`$,

```math
\int G(q_{J_T}(y),y)\,d\mu(y)=\int G\bigl(q_{\mathsf H\oplus J'}(x),Bx\bigr)\,d\lambda_D(x)=\int_{A^-}\int G(\delta^{-1}\beta,Bx)\,d\delta_{J',\beta}(x)\,d\mathrm{vol}_{A^-}(\beta),
```

by the second condition for $`\delta_{J',\cdot}`$ applied to $`(a,x)\mapsto G(a,Bx)`$, and the inner integral is $`\int G(\delta^{-1}\beta,y)\,d\ell_\beta(y)`$. So $`(\ell_\beta)_\beta`$ is a disintegration of $`\mu`$ along $`q_{J_T}`$.

## Formalization

```lean
lemma HyperbolicBasis.isDisintegration_floorVolume [H : IsHermUnit T.splitGram]
    {μ} (v : μ = floorVolume b) :
  IsDisintegration μ T.splitGram (F.floorQuadric b ·) :=
```
