---
type: lemma
title: "Invariance and near support of the weighted square of a pairing kernel"
status: draft
source:
  kind: note
depends_on: [grh_unitri_group_anti, grh_exists_floor_group_mul_unipotent_below, grh_unipotent_below_le_unitri_group, grh_floor_weight_mul_left, grh_upper_pairing_invariant]
uses_definitions: [grh_place_2, grh_shape_2, grh_split_gram, grh_level_2, grh_is_pairing_kernel, grh_weighted_square, grh_is_near, grh_floor_of, grh_fi_level, grh_floor_weight, grh_upper_pairing, grh_upper_measure, grh_simple_root_sum, grh_agree_with_one_on]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Level.IsPairingKernel.weightedSquare_invariant_support"
  module: "New.RealPlace.FloorKernels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FloorKernels.lean"
  lines: "66-71"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology and a measure-space structure, equipped with a [place structure](../definitions/grh_place_2.md). Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a [shape](../definitions/grh_shape_2.md), and $`T`$ a square matrix over $`A`$ indexed by $`\kappa\sqcup\{*\}`$ whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible; write $`G=U(J_T)`$. Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md), let $`j\in\mathbb N`$, $`d\in G`$, and let $`k\colon G\times G\to\mathbb C`$ be a [pairing kernel](../definitions/grh_is_pairing_kernel.md) for $`(j,d)`$. For $`\ell\in\mathbb N`$ let $`Q_\ell\le G`$ be the subgroup unitriangular on the first $`\ell`$ frame vectors: the elements whose $`(r,c)`$ entry equals $`\delta_{rc}`$ whenever $`\mathrm{lev}(c)\le\mathrm{lev}(r)`$ and either $`\max\{\mathrm{fl}(c),\mathrm{lev}(c)\}<\ell`$ or $`\varrho+1<\ell`$, where $`\mathrm{fl}`$ is the [floor](../definitions/grh_floor_of.md) and $`\mathrm{lev}`$ the [level](../definitions/grh_fi_level.md) of a basis index. Let $`x\in G`$ and write $`\mathsf A_j(g)=\mathsf A_j(k,x;g)`$ for the [weighted square](../definitions/grh_weighted_square.md). Then:

1. $`\mathsf A_j(sg)=\mathsf A_j(g)`$ for every $`s\in Q_{j+1}`$ and every $`g\in G`$;
2. $`\mathsf A_j(g)=0`$ for every $`g\in G`$ that is not [near](../definitions/grh_is_near.md) at $`j+1`$.

## Proof

**Notation.** Write $`K=\mathrm{av}_{\ge j+1}k`$ for the [averaged kernel](../definitions/grh_upper_pairing.md), the integral against the [upper measure](../definitions/grh_upper_measure.md) $`\theta_{\ge j+1}`$, and $`\wp_j`$ for the [floor weight](../definitions/grh_floor_weight.md). By the definition of the [weighted square](../definitions/grh_weighted_square.md), for every $`g\in G`$,

```math
\mathsf A_j(g)=\wp_j(g,gx)\,\bigl|K(g,gx)\bigr|^2\in[0,\infty],
```

where the modulus is taken in $`[0,\infty]`$ before squaring. For $`\ell\in\mathbb N`$ let $`H_\ell\le G`$ be the subgroup fixing every basis vector of floor below $`\ell`$, and $`\mathcal N_{<\ell}\le G`$ the block unitriangular subgroup, both as in the definition of a [pairing kernel](../definitions/grh_is_pairing_kernel.md) (they, like $`Q_\ell`$, are subgroups of the form $`\mathrm{GL}(A)_r`$ [↗](../definitions/grh_agree_with_one_on.md) intersected with $`G`$). Write $`a_F\in A^\times`$ for the unit of the level $`F`$, $`\psi`$ for the additive character of the [place structure](../definitions/grh_place_2.md), and $`\sigma_T`$ for the [sum of superdiagonal frame entries](../definitions/grh_simple_root_sum.md).

**Part 1 (left invariance under $`Q_{j+1}`$).** Let $`s\in Q_{j+1}`$ and $`g\in G`$.

*Step 1.1 (factorization).* Since $`j\le j+1`$, the [antitonicity of the unitriangular subgroups](grh_unitri_group_anti.md) gives $`Q_{j+1}\subseteq Q_j`$, so $`s\in Q_j`$. By the [factorization into a floor subgroup and a unipotent subgroup](grh_exists_floor_group_mul_unipotent_below.md) (at index $`j`$) there are $`\gamma\in H_j`$ and $`\nu\in\mathcal N_{< j}`$ with $`s=\gamma\nu`$. By the [inclusion](grh_unipotent_below_le_unitri_group.md) of $`\mathcal N_{< j}`$ in every $`Q_l`$ (with $`l=j+1`$), $`\nu\in Q_{j+1}`$, hence $`\nu^{-1}\in Q_{j+1}`$ since $`Q_{j+1}`$ is a subgroup, and so $`\gamma=s\nu^{-1}\in Q_{j+1}`$. Thus

```math
\gamma\in Q_{j+1}\cap H_j,\qquad \nu\in\mathcal N_{< j},\qquad s=\gamma\nu .
```

*Step 1.2 (the weight).* Since $`s\in Q_j`$, the [invariance of the floor weight under left multiplication](grh_floor_weight_mul_left.md), applied with $`\xi=s`$ and the pair $`(g,x)`$, gives

```math
\wp_j(sg,sgx)=\wp_j(g,gx).
```

*Step 1.3 (the kernel, Heisenberg factor $`\gamma`$).* We have $`sg=\gamma(\nu g)`$ and $`sgx=\gamma(\nu gx)`$. Since $`j\le j+1`$ and $`\gamma\in Q_{j+1}\cap H_j`$, the [invariance of averaged pairing kernels](grh_upper_pairing_invariant.md) (with $`l=j+1`$, applied to the pairing kernel $`k`$ for $`(j,d)`$ and the points $`\nu g,\nu gx`$) gives

```math
K(sg,sgx)=K(\gamma\,\nu g,\gamma\,\nu gx)=K(\nu g,\nu gx).
```

*Step 1.4 (the kernel, unipotent factor $`\nu`$).* Condition 2 of a pairing kernel for $`(j,d)`$, applied with $`\ell=j`$, $`n=n'=\nu\in\mathcal N_{< j}`$ and the points $`g`$ and $`y=gx`$, gives

```math
K(\nu g,\nu(gx))=\psi\!\left(a_F^{-1}\bigl[\sigma_T(d\nu d^{-1})-\sigma_T(\nu)\bigr]\right)K(g,gx).
```

The place structure gives $`|\psi(t)|=1`$ for every $`t\in A`$. Taking moduli and using multiplicativity of the complex modulus, $`|K(\nu g,\nu gx)|=|K(g,gx)|`$. Combined with Step 1.3, $`|K(sg,sgx)|=|K(g,gx)|`$ as elements of $`[0,\infty)`$, hence also in $`[0,\infty]`$.

*Step 1.5 (conclusion).* By Steps 1.2 and 1.4,

```math
\mathsf A_j(sg)=\wp_j(sg,sgx)\,|K(sg,sgx)|^2=\wp_j(g,gx)\,|K(g,gx)|^2=\mathsf A_j(g).
```

Since $`s\in Q_{j+1}`$ and $`g\in G`$ were arbitrary, this is claim 1.

**Part 2 (support).** Let $`g\in G`$ be not near at $`j+1`$. Suppose $`K(g,gx)\neq0`$. Condition 5 of a pairing kernel, applied with $`\ell=j+1`$ and the points $`g`$ and $`y=gx`$, then says that $`g`$ is [near](../definitions/grh_is_near.md) at $`j+1`$, a contradiction. Hence $`K(g,gx)=0`$, so $`|K(g,gx)|^2=0`$ and

```math
\mathsf A_j(g)=\wp_j(g,gx)\cdot0=0,
```

using $`c\cdot0=0`$ for every $`c\in[0,\infty]`$ (including $`c=\infty`$, by the convention $`\infty\cdot0=0`$). This is claim 2. $`\square`$

## Formalization

```lean
lemma weightedSquare_invariant_support : (unitriGroup (j + 1)).FixesLeft (F.weightedSquare j k x) ∧
  ∀ g, ¬F.IsNear (j + 1) g → F.weightedSquare j k x g = 0 :=
```
