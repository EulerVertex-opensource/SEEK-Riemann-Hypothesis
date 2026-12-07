---
type: lemma
title: "Continuity of the Bessel kernel for a fixed rational element"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_bessel_kernel, grh_shape_2, grh_filling_2, grh_bessel_fn, grh_filling_g_2, grh_rat_to_inf]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.continuous_besselKernel"
  module: "New.Filling.LatticeChart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LatticeChart.lean"
  lines: "16-17"
  statement_hash: "a586afbee1cc"
  proof_hash: "ba21fb3fc8d9"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a chosen complex embedding inducing each infinite place. Let $`\mathfrak{s}`$ be a [shape](../definitions/grh_shape_2.md), let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) over $`E`$ of shape $`\mathfrak{s}`$, with level $`N`$, and choose the full or cut side $`\sigma`$. Write $`V_E^\infty`$ for the set of infinite places and put $`G_\infty=\prod_{v\in V_E^\infty}G_1(\mathfrak{s})`$, with the product topology. Here $`G_1(\mathfrak{s})`$ is the complex unitary group of the form with $`\varrho`$ hyperbolic planes, the identity Gram matrix on $`X_0`$, and Gram entry $`-1`$ at $`z`$. Let $`I_v`$ be the coordinate set of the local Bessel system $`S_v`$ of $`S`$ at $`v`$, let $`W_{v,\sigma}`$ be its Bessel function on the side $`\sigma`$, and put $`I=\prod_{v\in V_E^\infty}I_v`$. For $`i\in I`$ and $`y\in G_\infty`$, write $`W_{S,\sigma}(y)_i=\prod_{v\in V_E^\infty}W_{v,\sigma}(y_v)_{i_v}`$ for the [product of local Bessel coordinates](../definitions/grh_bessel_fn.md). For every $`\gamma\in G_S(E)`$, the [unitary group](../definitions/grh_filling_g_2.md) over $`E`$ with the same hyperbolic and $`X_0`$ blocks and Gram entry $`-N`$ at $`z`$, let $`a=\gamma_\infty\in G_\infty`$ be its [tuple of rescaled images at the infinite places](../definitions/grh_rat_to_inf.md). Then the [Bessel kernel](../definitions/grh_bessel_kernel.md) $`y\mapsto\mathcal K_{S,\sigma}(\gamma,y)`$, $`G_\infty\to\mathbb C^{I\times I}`$, given by
```math
(\mathcal K_{S,\sigma}(\gamma,y))_{i,j}=W_{S,\sigma}(y)_i\,\overline{W_{S,\sigma}(a^{-1}y)_j}\qquad ((i,j)\in I\times I)
```
is continuous for the Euclidean norm on $`\mathbb C^{I\times I}`$. The group operations on $`G_\infty`$ are componentwise.

## Proof

Fix $`\gamma`$ and hence $`a`$. At each infinite place $`v`$, the map $`y\mapsto a_v^{-1}y_v`$ is continuous because projection onto the $`v`$-th factor is continuous and left multiplication by a fixed element in the complex matrix unitary group is continuous. Indeed, each entry of the product with a fixed matrix is a linear combination of the entries of the variable matrix. The product topology therefore makes $`y\mapsto a^{-1}y`$ continuous.

For each $`i\in I`$, continuity of the product of local Bessel coordinates gives continuity of $`y\mapsto W_{S,\sigma}(y)_i`$. In particular, for $`j\in I`$, composition with the continuous translation just proved gives continuity of $`y\mapsto W_{S,\sigma}(a^{-1}y)_j`$. Complex conjugation is continuous, and multiplication in $`\mathbb C`$ is jointly continuous, so $`y\mapsto W_{S,\sigma}(y)_i\overline{W_{S,\sigma}(a^{-1}y)_j}`$ is continuous for every $`(i,j)\in I\times I`$.

The set of infinite places of a number field is finite, and each $`I_v`$ is finite by the Bessel system data. Thus $`I\times I`$ is finite. For any $`y_0\in G_\infty`$ the squared Euclidean distance is
```math
\|\mathcal K_{S,\sigma}(\gamma,y)-\mathcal K_{S,\sigma}(\gamma,y_0)\|_2^2=\sum_{(i,j)\in I\times I}\bigl|(\mathcal K_{S,\sigma}(\gamma,y))_{i,j}-(\mathcal K_{S,\sigma}(\gamma,y_0))_{i,j}\bigr|^2.
```
Each summand tends to zero as $`y\to y_0`$ by the coordinate continuity, so the finite sum tends to zero. Taking the square root gives continuity at $`y_0`$, which was arbitrary.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LatticeChart.lean#L16-L17)

```lean
@[fun_prop] lemma continuous_besselKernel :
  Continuous (S.besselKernel γ) := by fun_prop [besselKernel]
```
