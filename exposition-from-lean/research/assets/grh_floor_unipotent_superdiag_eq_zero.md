---
type: lemma
title: "Superdiagonal frame entries of a floor unipotent element vanish off its floor"
status: draft
source:
  kind: note
depends_on: [grh_floor_group_apply]
uses_definitions: [grh_shape_2, grh_split_gram, grh_floor_unipotent, grh_floor_of, grh_fi_level, grh_bessel_frame]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "floorUnipotent_superdiag_eq_zero"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "148-149"
---

## Statement

Let $`A`$ be a commutative ring with involution, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a [shape](../definitions/grh_shape_2.md), and $`T`$ a square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$; write $`G=U(J_T)`$ for the unitary group of the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$. Let $`(f(0),\ldots,f(\varrho))=(e_0,\ldots,e_{\varrho-1},z)`$ be the [Bessel frame](../definitions/grh_bessel_frame.md), and for $`l\in\mathbb N`$ let $`\mathcal N_l=H_l\cap\mathcal N_{< l+1}`$ be the [floor unipotent subgroup](../definitions/grh_floor_unipotent.md). Let $`l\in\mathbb N`$, $`a\in\{0,\ldots,\varrho-1\}`$ and $`s\in G`$. If $`s\in\mathcal N_l`$ and $`l\ne a`$, then the entry of $`s`$ in row $`f(a)`$ and column $`f(a+1)`$ vanishes:

```math
s_{f(a),f(a+1)}=0.
```

## Proof

Write $`\mathrm{fl}`$ for the [floor](../definitions/grh_floor_of.md) and $`d`$ for the [level](../definitions/grh_fi_level.md) on the Bessel index set, and for $`m\in\mathbb N`$ put $`d_m(i)=d(i)`$ if $`\mathrm{fl}(i)< m`$ and $`d_m(i)=\varrho`$ otherwise, as in the definition of the [floor unipotent subgroup](../definitions/grh_floor_unipotent.md). By that definition, $`s\in\mathcal N_l`$ means $`s\in H_l`$ and $`s\in\mathcal N_{< l+1}`$. That is, $`s_{ij}=\delta_{ij}`$ whenever $`\mathrm{fl}(j)< l`$, and $`s_{ij}=\delta_{ij}`$ whenever $`d_{l+1}(i)\ge d_{l+1}(j)`$.

**Step 1 (floors of the frame, distinctness).** For $`0\le b\le\varrho`$ we have $`\mathrm{fl}(f(b))=b`$. Indeed, for $`b<\varrho`$, $`f(b)=e_b`$ is the index $`b`$ of the first block, of floor $`b`$; and $`f(\varrho)=z`$ has floor $`\varrho`$. Moreover $`f(a)\ne f(a+1)`$: the index $`f(a)=e_a`$ lies in the first block, and $`f(a+1)`$ is either the index $`a+1\ne a`$ of the first block (if $`a+1<\varrho`$) or the point $`z`$ of the middle block (if $`a+1=\varrho`$). Hence $`\delta_{f(a),f(a+1)}=0`$.

Since $`l\ne a`$, either $`a< l`$ or $`l< a`$.

**Step 2 (case $`a< l`$).** Put $`i=f(a)`$ and $`j=f(a+1)`$. By Step 1, $`\mathrm{fl}(i)=a< l`$, and $`\mathrm{fl}(i)=a<\varrho`$ because $`a\in\{0,\ldots,\varrho-1\}`$. Since $`s\in H_l`$, the lemma [identity entries in the low-floor columns and hyperbolic rows](grh_floor_group_apply.md) applies with the alternative $`\mathrm{fl}(i)< l\land\mathrm{fl}(i)<\varrho`$, and gives $`s_{ij}=\delta_{ij}=0`$ by Step 1.

**Step 3 (case $`l< a`$).** Then $`l+1\le a`$. By Step 1, $`\mathrm{fl}(f(a))=a\ge l+1`$ and $`\mathrm{fl}(f(a+1))=a+1\ge l+1`$, so neither floor is $`< l+1`$ and

```math
d_{l+1}(f(a))=\varrho=d_{l+1}(f(a+1)).
```

In particular $`d_{l+1}(f(a))\ge d_{l+1}(f(a+1))`$, and the defining condition of $`\mathcal N_{< l+1}`$ gives $`s_{f(a),f(a+1)}=\delta_{f(a),f(a+1)}=0`$ by Step 1.

In both cases $`s_{f(a),f(a+1)}=0`$. $`\blacksquare`$

## Formalization

```lean
lemma floorUnipotent_superdiag_eq_zero (a : Fin _) : s ∈ floorUnipotent l → l ≠ a →
  s.1 (𝔰.besselFrame a.castSucc) (𝔰.besselFrame a.succ) = 0 :=
```
