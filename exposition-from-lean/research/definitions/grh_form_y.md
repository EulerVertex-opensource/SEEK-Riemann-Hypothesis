---
type: definition
title: "Space of adelic automorphic forms of the prescribed type on the unitary group of $`Y_j`$"
status: draft
depends_on: [grh_space_y, grh_type_kernel, grh_param_y, grh_signs_y, grh_row_index, grh_ds_kernel, grh_formal_degree, grh_ds_coeff]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.FormY"
  module: "New.Seesaw.GradingsOfY"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GradingsOfY.lean"
  lines: "76-76"
  statement_hash: "71c94d7fc05b"
  proof_hash: "aa39fd546268"
uses_definitions: [grh_space_form, grh_space_petersson, grh_space_quot_measure]
---

## Statement

Let $`P`$ be a parameter datum, let $`D`$ be admissible data for $`P`$, and let $`j\in\mathbb N`$. Write $`E`$ for the CM field of $`D`$, let $`I_j`$ be the basis index set of $`Y_j`$, and put $`\epsilon_{Y_j}\colon I_j\to\{1,-1\}`$ for its [signs](grh_signs_y.md). The set $`I_j`$ consists of the base block $`I_Y`$ of [row indices](grh_row_index.md) followed by $`j`$ disjoint blocks of $`t=5r`$ indices each. Let $`Y_j`$ be the [Hermitian space with its adelic frame](grh_space_y.md) chosen by [the existence of a Hermitian space](../assets/grh_exists_space_y.md) for $`Y_j`$ with a prescribed finite adelic frame. In this frame the Gram matrix is $`\mathrm{diag}(\epsilon_{Y_j})`$ at every infinite place and the identity at the finite adeles.

Let $`G_{\infty,j}=\prod_{w\mid\infty}U(\mathrm{diag}\epsilon_{Y_j})`$, with one factor for each infinite place of $`E`$, and let $`G_j=G_{\infty,j}\times G_{f,j}`$, where $`G_{f,j}`$ is the finite adelic unitary group in the identity Gram model. For each infinite place $`w`$, let $`l_{Y_j}(w)\colon I_j\to\mathbb Z`$ be the [doubled parameter](grh_param_y.md). The [type kernel](grh_type_kernel.md) $`e_j=e_{l_{Y_j},\epsilon_{Y_j}}`$ on $`G_{\infty,j}`$ is

```math
e_j(x)=\prod_{w\mid\infty}e_{l_{Y_j}(w)/2}(x_w),
\qquad
e_{\lambda}(u)=\deg_\lambda\,\overline{\psi_\lambda(u)},
```

where $`e_\lambda`$ is the [discrete-series kernel](grh_ds_kernel.md), $`\deg_\lambda`$ the [formal degree](grh_formal_degree.md), and $`\psi_\lambda`$ the [normalized Flensted–Jensen coefficient](grh_ds_coeff.md). The local kernel uses the signs $`\epsilon_{Y_j}`$. We write $`\mathcal F(Y_j)=\mathcal A(Y_j,e_j)`$ for the [space of forms of type](grh_space_form.md) $`e_j`$ on $`Y_j`$. The chosen frame makes $`Y_j`$ a pointed Hermitian space with the prescribed sign form, and $`e_j`$ is a complex-valued function on its archimedean group. The space consists of the functions $`F\colon G_j\to\mathbb C`$ satisfying all three conditions:

- $`F`$ is continuous, left invariant under the image of the rational unitary group in the chosen frame, and right invariant under $`\{1\}\times K`$ for some open subgroup $`K\le G_{f,j}`$.
- There exists $`C\in\mathbb R`$ such that $`|F(g)|\le C`$ for every $`g\in G_j`$.
- If $`e_j`$ is integrable with respect to the product of the compact-dual Haar measures on the infinite factors of $`G_{\infty,j}`$, then $`R_\infty(e_j)F=F`$ as functions on $`G_j`$, where $`R_\infty`$ is the archimedean right convolution operator.

Addition and complex scalar multiplication are pointwise. The inner product is the [Petersson product](grh_space_petersson.md) for $`Y_j`$. For $`F,F'\in\mathcal F(Y_j)`$ it is

```math
\langle F,F'\rangle=\int_{G_j}\overline{F(g)}\,F'(g)\,d\mu_{Y_j}(g),
```

where $`\mu_{Y_j}`$ is the [cutoff-weighted quotient measure](grh_space_quot_measure.md) on $`G_j`$ for the image of the rational unitary group in the chosen frame.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GradingsOfY.lean#L76-L76)

```lean
/-- The forms on U(Y_j) of the type given by the parameter `Data.paramY` and the signs of Y_j,
with the Petersson product. -/
abbrev Data.FormY := (D.spaceY j).Form (typeKernel (D.paramY j) _)
```
