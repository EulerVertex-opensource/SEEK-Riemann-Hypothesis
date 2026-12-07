---
type: lemma
title: "Floor weights are positive and finite"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_place_2, grh_shape_2, grh_split_gram, grh_level_2, grh_floor_weight, grh_floor_values, grh_volume_exponent, grh_e_star, grh_close_pairs]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Level.floorWeight_ne_zero_and_ne_top"
  module: "New.RealPlace.FlatCharts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FlatCharts.lean"
  lines: "72-73"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology and a measure-space structure, equipped with a [place structure](../definitions/grh_place_2.md). Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a [shape](../definitions/grh_shape_2.md), and $`T`$ a square matrix over $`A`$ indexed by $`\kappa\sqcup\{*\}`$ whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible; write $`G=U(J_T)`$. Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md). Then for every $`j\in\mathbb N`$ and all $`x,y\in G`$ the [floor weight](../definitions/grh_floor_weight.md) satisfies

```math
\wp_j(x,xy)\ne0\qquad\text{and}\qquad\wp_j(x,xy)\ne\infty
```

in $`[0,\infty]`$. Here $`\wp_j(x,xy)=\prod_{a<\min(j,\varrho)}\mathrm{vol}_A(\mathfrak g_a(x,xy))^{s_F}`$ is built from the [floor values](../definitions/grh_floor_values.md) and the [volume exponent](../definitions/grh_volume_exponent.md) $`s_F`$.

## Proof

Fix $`j\in\mathbb N`$ and $`x,y\in G`$, and write $`s=s_F\in\mathbb N`$. For $`a\in\{0,\ldots,\varrho-1\}`$ put $`v_a=\mathrm{vol}_A(\mathfrak g_a(x,xy))\in[0,\infty]`$. Let $`S_j=\{a\in\{0,\ldots,\varrho-1\}:a< j\}`$, a finite set. By the definition of the [floor weight](../definitions/grh_floor_weight.md),

```math
\wp_j(x,xy)=\prod_{a\in S_j}v_a^{\,s}.
```

**Step 1 (the factors).** By Claim 1 below, applied to each $`a\in S_j`$ and the given $`x,y`$, we have $`0< v_a<\infty`$ for every $`a\in S_j`$.

**Claim 1.** For every $`a\in\{0,\ldots,\varrho-1\}`$ we have $`v_a\ne0`$ and $`v_a\ne\infty`$.

*Proof of Claim 1.* Write $`\mathcal B=\mathcal B_F\subseteq V=A^I`$ for the open set of $`F`$ containing $`0`$ with compact closure, $`g=g_F\in A^\times`$ for its unit, and $`\mu=\mathrm{vol}_A`$, an additive Haar measure on the locally compact group $`(A,+)`$ by the [place structure](../definitions/grh_place_2.md). By the definition of the [floor values](../definitions/grh_floor_values.md) and of [close pairs](../definitions/grh_close_pairs.md), $`\mathfrak g_a(x,xy)`$ is the set of values $`w(e_a^*)`$, where $`e_a^*`$ is the [index](../definitions/grh_e_star.md) of $`a`$ in the last block, over all $`w\in V`$ with (i) $`x^{-1}w\in\mathcal B`$, (ii) $`g^{-1}\bigl(x^{-1}w-(xy)^{-1}w\bigr)\in\mathcal B`$, and (iii) $`w(e_b^*)=0`$ for all $`b< a`$. We use two standard properties of a Haar measure on a locally compact group: every nonempty open set has positive measure, and every compact set has finite measure (Folland, *A Course in Abstract Harmonic Analysis*, §2.2).

*(a) $`\mathfrak g_a(x,xy)`$ is open and contains $`0`$.* The vector $`w=0`$ satisfies (i)–(iii), since $`x^{-1}0=0\in\mathcal B`$, $`g^{-1}(0-0)=0\in\mathcal B`$, and all coordinates of $`0`$ vanish; hence $`0=0(e_a^*)\in\mathfrak g_a(x,xy)`$. Now let $`c\in\mathfrak g_a(x,xy)`$, say $`c=w(e_a^*)`$ with $`w`$ satisfying (i)–(iii). Let $`\phi\colon A\to V`$ send $`c'`$ to the vector obtained from $`w`$ by replacing its $`e_a^*`$-coordinate by $`c'`$. This map is continuous ($`V`$ carries the product topology, and each coordinate of $`\phi`$ is constant or the identity), and $`\phi(c)=w`$. Put

```math
U=\{c'\in A:\ x^{-1}\phi(c')\in\mathcal B\ \text{and}\ g^{-1}\bigl(x^{-1}\phi(c')-(xy)^{-1}\phi(c')\bigr)\in\mathcal B\}.
```

The maps $`c'\mapsto x^{-1}\phi(c')`$ and $`c'\mapsto g^{-1}(x^{-1}\phi(c')-(xy)^{-1}\phi(c'))`$ are continuous, because matrix-vector multiplication, subtraction and scalar multiplication are continuous on the topological ring $`A`$. Since $`\mathcal B`$ is open, $`U`$ is an open subset of $`A`$, and $`c\in U`$ because $`w`$ satisfies (i) and (ii). For $`c'\in U`$, the vector $`\phi(c')`$ satisfies (i) and (ii) by definition of $`U`$, and it satisfies (iii) because for $`b< a`$ the index $`e_b^*`$ differs from $`e_a^*`$, so $`\phi(c')(e_b^*)=w(e_b^*)=0`$. Hence $`c'=\phi(c')(e_a^*)\in\mathfrak g_a(x,xy)`$, that is, $`U\subseteq\mathfrak g_a(x,xy)`$. So $`\mathfrak g_a(x,xy)`$ is a neighbourhood of each of its points, hence open. Being open and nonempty, it has $`\mu(\mathfrak g_a(x,xy))\ne0`$.

*(b) $`\mathfrak g_a(x,xy)`$ lies in a compact set.* Let $`\overline{\mathcal B}`$ be the closure of $`\mathcal B`$, which is compact. If $`w`$ satisfies (i), then $`x^{-1}w\in\overline{\mathcal B}`$, so $`w=x(x^{-1}w)\in x\overline{\mathcal B}`$. Hence

```math
\mathfrak g_a(x,xy)\subseteq\pi\bigl(x\overline{\mathcal B}\bigr),\qquad \pi\colon V\to A,\ \pi(w)=w(e_a^*).
```

The map $`w\mapsto xw`$ and the coordinate projection $`\pi`$ are continuous, so $`\pi(x\overline{\mathcal B})`$ is a continuous image of a compact set, hence compact. By monotonicity of $`\mu`$, $`\mu(\mathfrak g_a(x,xy))\le\mu(\pi(x\overline{\mathcal B}))<\infty`$.

Parts (a) and (b) give $`v_a\ne0`$ and $`v_a\ne\infty`$. $`\square`$

**Step 2 (nonvanishing).** In $`[0,\infty]`$ a product of two elements is $`0`$ if and only if one of them is $`0`$. Hence, by induction on the number of factors, a finite product is $`0`$ if and only if some factor is $`0`$; the empty product is $`1\ne0`$. If $`s=0`$, every factor $`v_a^0`$ equals $`1`$. If $`s\ge1`$, then $`v_a^s=0`$ forces $`v_a=0`$ by the same rule. In both cases Step 1 gives $`v_a^s\ne0`$ for all $`a\in S_j`$. Hence $`\wp_j(x,xy)\ne0`$.

**Step 3 (finiteness).** In $`[0,\infty]`$ the product of two finite elements is finite. Hence, by induction, a finite product of finite elements is finite, and the empty product $`1`$ is finite. In particular $`v_a^s`$ is finite for each $`a\in S_j`$, since $`v_a<\infty`$ by Step 1 (for $`s=0`$ it is $`1`$). Applying the same fact to the product over $`S_j`$ gives $`\wp_j(x,xy)\ne\infty`$.

Steps 2 and 3 together give the claim. $`\square`$

## Formalization

```lean
@[simp] lemma Level.floorWeight_ne_zero_and_ne_top : F.floorWeight j x y ≠ 0 ∧
  F.floorWeight j x y ≠ ∞ :=
```
