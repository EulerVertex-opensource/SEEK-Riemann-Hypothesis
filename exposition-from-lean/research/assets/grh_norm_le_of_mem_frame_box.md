---
type: lemma
title: "Operator-norm bound from bounded frame and dual frame vectors"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_frame_box, grh_frame_vector, grh_shape_j1, grh_e_star, grh_bessel_frame, grh_bessel_index]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "norm_le_of_mem_frameBox"
  module: "New.RealPlace.FrameNorm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FrameNorm.lean"
  lines: "64-75"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape and $`G_1`$ the complex unitary group of the full Hermitian space, with hyperbolic pairs $`(e_a,e_a^*)`$, $`0\le a<\varrho`$, the identity form on $`X_0=\mathbb C^\kappa`$ and Gram entry $`-1`$ at $`z`$. Let $`M\in\mathbb R`$ and $`x\in G_1`$. Assume that $`x`$ lies in the [frame box](../definitions/grh_frame_box.md) $`\mathrm{Box}(M)`$, i.e. every [moved frame vector](../definitions/grh_frame_vector.md) satisfies $`\|x^{-1}f_a\|\le M`$, that $`1\le M`$, and that for every $`a\in\{0,\dots,\varrho-1\}`$ the column $`x^{-1}e_a^*`$ of the matrix of $`x^{-1}`$ at the index of $`e_a^*`$ has Euclidean norm at most $`M`$. Then
```math
\|x\|+1\le 8(\varrho+1)\,M,
```
where $`\|x\|`$ is the operator norm of the underlying matrix of $`x`$ on the Euclidean coordinate space.

## Proof

**Setup.** Let $`B=F\sqcup((\kappa\sqcup\{z\})\sqcup F)`$ with $`F=\{0,\dots,\varrho-1\}`$ be the [Bessel index set](../definitions/grh_bessel_index.md). It is nonempty, since it contains $`z`$. Matrices in $`\mathrm{Mat}_B(\mathbb C)`$ act on $`\mathbb C^B`$ with the Euclidean norm, and $`\|\cdot\|`$ is the associated operator norm. Write $`\delta_i`$ ($`i\in B`$) for the standard basis vectors, $`\delta_{e_a}`$ and $`\delta_{e^*_a}`$ for those at the first-block and last-block ($`e^*_a`$ [↗](../definitions/grh_e_star.md)) indices $`a`$, and $`\delta_z`$ for the one at $`z`$. Let $`J=J_{T_1}`$ be the [Gram matrix](../definitions/grh_shape_j1.md) of the whole space. Then $`G_1=\{g\in\mathrm{GL}_B(\mathbb C):g^*Jg=J\}`$.

**Step 1 (facts about $`G_1`$).** From the block form of $`J`$, we have $`J^*=J`$ and $`J^2=1`$. Hence $`J`$ is unitary, and $`\|J\|=1`$ because $`B\ne\varnothing`$. Let $`g\in G_1`$.

- (a) $`g^{-1}=Jg^*J`$. Multiply $`g^*Jg=J`$ on the right by $`g^{-1}`$ to get $`g^*J=Jg^{-1}`$, then multiply on the left by $`J`$ and use $`J^2=1`$.
- (b) $`\|g^{-1}\|=\|g\|`$. By (a), $`\|g^{-1}\|=\|Jg^*J\|`$. Multiplying by a unitary matrix on either side does not change the operator norm, and $`\|g^*\|=\|g\|`$.
- (c) $`1\le\|g\|`$. Indeed $`1=\|1\|\le\|g^{-1}\|\,\|g\|=\|g\|^2`$ by submultiplicativity and (b), and $`\|1\|=1`$ because $`B\ne\varnothing`$.

**Step 2 (key identity).** Let $`Y`$ be the matrix of $`x^{-1}\in G_1`$. Step 1(a) applied to $`x^{-1}`$ gives $`x=(x^{-1})^{-1}=JY^*J`$. So $`1=Yx=YJY^*J`$, and multiplying on the right by $`J`$ gives

```math
YJY^*=J .
```

**Step 3 (norm inequality).** Put $`t=\|x\|`$. By Step 1(b) applied to $`x`$, $`t=\|x^{-1}\|=\|Y\|`$, and by Step 1(c), $`t\ge1`$. By the C*-identity for the operator norm on Euclidean space, the triangle inequality, Step 2 and submultiplicativity,

```math
t^2=\|YY^*\|\le\|J\|+\|YY^*-J\|=1+\|YY^*-YJY^*\|=1+\|(Y-YJ)Y^*\|\le1+\|Y-YJ\|\,\|Y^*\|=1+\|Y-YJ\|\,t .
```

**Step 4 (column bound).** For every $`Z\in\mathrm{Mat}_B(\mathbb C)`$, $`\|Z\|\le\sum_{i\in B}\|Z\delta_i\|`$. Indeed, for $`v\in\mathbb C^B`$ we have $`Zv=\sum_iv_iZ\delta_i`$ and $`|v_i|\le\|v\|`$, so $`\|Zv\|\le\sum_i|v_i|\,\|Z\delta_i\|\le\|v\|\sum_i\|Z\delta_i\|`$. (Equivalently, $`Z=\sum_i(Z\delta_i)\delta_i^*`$ is a sum of rank-one maps with $`\|(Z\delta_i)\delta_i^*\|=\|Z\delta_i\|`$.)

**Step 5 (columns of $`Y-YJ`$).** The column $`J\delta_i`$ is read off from the block form of $`J`$:

```math
J\delta_{e_a}=\delta_{e^*_a},\qquad J\delta_{e^*_a}=\delta_{e_a},\qquad J\delta_{j}=\delta_{j}\ (j\in\kappa),\qquad J\delta_z=-\delta_z .
```

Put $`D=Y-YJ`$, so that $`D\delta_i=Y\delta_i-Y(J\delta_i)`$. Then

```math
D\delta_{e_a}=Y\delta_{e_a}-Y\delta_{e^*_a},\qquad D\delta_{e^*_a}=Y\delta_{e^*_a}-Y\delta_{e_a},\qquad D\delta_j=0\ (j\in\kappa),\qquad D\delta_z=2\,Y\delta_z .
```

Now $`Y\delta_i=x^{-1}\delta_i`$ is the column of the matrix of $`x^{-1}`$ at $`i`$. By the definition of the [Bessel frame](../definitions/grh_bessel_frame.md), the [moved frame vectors](../definitions/grh_frame_vector.md) are $`x^{-1}f_a=Y\delta_{e_a}`$ for $`a<\varrho`$ and $`x^{-1}f_\varrho=Y\delta_z`$. So the hypothesis $`x\in\mathrm{Box}(M)`$ (the [frame box](../definitions/grh_frame_box.md)) gives $`\|Y\delta_{e_a}\|\le M`$ for $`a<\varrho`$ and $`\|Y\delta_z\|\le M`$. The dual hypothesis gives $`\|Y\delta_{e^*_a}\|\le M`$ for $`a<\varrho`$. By the triangle inequality, $`\|D\delta_{e_a}\|\le2M`$, $`\|D\delta_{e^*_a}\|\le2M`$ and $`\|D\delta_z\|\le2M`$. Step 4 then gives

```math
\|Y-YJ\|\le\sum_{a<\varrho}\bigl(\|D\delta_{e_a}\|+\|D\delta_{e^*_a}\|\bigr)+\|D\delta_z\|\le4\varrho M+2M .
```

**Step 6 (conclusion).** Steps 3 and 5 give $`t^2\le1+(4\varrho+2)Mt`$. Since $`M\ge1`$ and $`t\ge1`$, we have $`1\le Mt`$ and $`t\le Mt`$. Hence

```math
t^2+t\le1+(4\varrho+2)Mt+t\le(4\varrho+4)Mt\le8(\varrho+1)Mt,
```

where the last inequality uses $`Mt\ge0`$. Dividing by $`t>0`$ gives $`\|x\|+1=t+1\le8(\varrho+1)M`$. $`\square`$

## Formalization

```lean
lemma norm_le_of_mem_frameBox (h : x ∈ frameBox M) (h1 : 1 ≤ M) (h' :
  ∀ a, ‖toLp 2 (x⁻¹.1 · (eStar a))‖ ≤ M) : ‖x.1.1‖ + 1 ≤ 8 * (𝔰.ϱ + 1) * M :=
```
