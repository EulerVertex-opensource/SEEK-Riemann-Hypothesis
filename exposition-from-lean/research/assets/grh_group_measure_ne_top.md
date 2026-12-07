---
type: lemma
title: "Subgroups of the integral unitary group have finite group measure"
status: draft
source:
  kind: note
depends_on: [grh_group_measure_box_set_le]
uses_definitions: [grh_semilocal_field, grh_integral_place, grh_level_2, grh_is_std_level, grh_group_measure, grh_split_gram, grh_shape_n]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IntegralPlace.IsStdLevel.groupMeasure_ne_top"
  module: "New.Filling.TopFloor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/TopFloor.lean"
  lines: "126-127"
---

## Statement

Let $`A`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with a ring involution and an [integral place structure](../definitions/grh_integral_place.md) $`P`$ with integer ring $`R`$, let $`\iota`$ be a finite index set, let $`\mathfrak s`$ be a shape, let $`T`$ be a middle Gram matrix over $`A`$ whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible, with unitary group $`G`$, let $`m\in\mathbb N`$, and let $`F`$ be a [level](../definitions/grh_level_2.md) for $`(\iota,T,m+1)`$ that is a [standard level](../definitions/grh_is_std_level.md) at $`P`$, with [group measure](../definitions/grh_group_measure.md) $`\mathsf M`$. Let $`\Gamma_{J_T}(1)`$ be the subgroup of $`G`$ of elements whose entries and inverse entries lie in $`R`$. For every subgroup $`H\le G`$ with $`H\le\Gamma_{J_T}(1)`$,
```math
\mathsf M(H)<\infty .
```

## Proof

Write $`J=J_T`$, $`n=\varrho+1`$ (the [frame length](../definitions/grh_shape_n.md)), and $`B_{\mathrm{box}}`$ for the box of $`F`$.

**Claim 1.** The group $`\Gamma_{J}(1)`$ of the statement equals the principal congruence subgroup $`\Gamma_J(1)`$ of the [standard level](../definitions/grh_is_std_level.md) definition.

*Proof.* In the standard-level definition, $`\Gamma_J(a)`$ for $`a\in A^\times`$ is the set of $`x\in G\cap\mathrm{GL}_I(R)`$ such that every entry of $`a^{-1}(x-1)`$ lies in $`R`$. An element $`x\in G`$ lies in $`\mathrm{GL}_I(R)`$ exactly when $`x`$ and $`x^{-1}`$ both have all entries in $`R`$, since $`\mathrm{GL}_I(R)`$ is the unit group of $`\mathrm{Mat}_I(R)`$ and the inverse in $`\mathrm{Mat}_I(A)`$ is unique. For $`a=1`$ the extra condition asks that $`x-1`$ have entries in $`R`$. This follows from the first condition: the entries of $`x`$ lie in $`R`$, the entries of the identity matrix are $`0,1\in R`$, and $`R`$ is closed under subtraction. So $`\Gamma_J(1)=\{x\in G: x,\ x^{-1}\text{ have all entries in }R\}`$, which is the group of the statement. $`\square`$

**Claim 2.** $`\mathsf M(\Gamma_J(1))\le 1+2^{-n}<\infty`$.

*Proof.* Since $`F`$ is a standard level, the box conditions in its definition give $`B_{\mathrm{box}}=\Gamma_J(1)`$. By [the box bound for standard levels](../assets/grh_group_measure_box_set_le.md), which applies to $`F`$ under exactly the hypotheses of the statement, $`\mathsf M(B_{\mathrm{box}})\le 1+2^{-n}`$ in $`[0,\infty]`$. The right-hand side is a finite real number. $`\square`$

**Conclusion.** Let $`H\le G`$ be a subgroup with $`H\le\Gamma_J(1)`$. Then $`H\subseteq\Gamma_J(1)`$ as sets. A measure is monotone on arbitrary subsets: for a set that need not be measurable, $`\mathsf M`$ takes its outer-measure value, the infimum of $`\mathsf M`$ over measurable supersets, and every measurable superset of $`\Gamma_J(1)`$ is a measurable superset of $`H`$. Hence, by Claims 1 and 2,
```math
\mathsf M(H)\le\mathsf M(\Gamma_J(1))\le 1+2^{-n}<\infty .
```
$`\blacksquare`$

## Formalization

```lean
lemma groupMeasure_ne_top {S} (e : S ≤ unitaryLevel R 1 T.splitGram) : F.groupMeasure S ≠ ∞
```
