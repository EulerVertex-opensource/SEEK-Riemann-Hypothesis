---
type: definition
title: "Floor coordinate values for a pair of unitary translates"
status: draft
depends_on: [grh_e_star, grh_close_pairs, grh_place_2, grh_level_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.floorValues"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "76-77"
  statement_hash: "6d0988886ff5"
  proof_hash: "a360ae8f70b5"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](grh_place_2.md). Let $`\iota`$ be a finite index set, let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$, and let $`m\in\mathbb N`$.

Write $`M=\kappa\sqcup\{z\}`$ for the middle index set, $`I=\{0,\ldots,\varrho-1\}\sqcup(M\sqcup\{0,\ldots,\varrho-1\})`$ for the full index set, and $`V=A^I`$. Let $`T`$ be an $`M\times M`$ matrix over $`A`$. Assume that the split Gram matrix $`J_T`$, with middle block $`T`$ and identity blocks pairing the first and last copies of $`\{0,\ldots,\varrho-1\}`$, is Hermitian and invertible. Write $`G=\{u\in\mathrm{GL}_I(A):u^{\mathrm H}J_Tu=J_T\}`$. For $`b\in\{0,\ldots,\varrho-1\}`$, let $`e_b^*`$ denote the [index](grh_e_star.md) of $`b`$ in the last block of $`I`$.

Given a [level](grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$, an index $`a\in\{0,\ldots,\varrho-1\}`$, and $`x,y\in G`$, we write $`\mathfrak g_a(x,xy)`$ for the subset of $`A`$

```math
\mathfrak g_a(x,xy)=
\left\{w(e_a^*)\ \middle|\ \begin{gathered}
 w\in V,\qquad x^{-1}w\in\mathcal B_F,\\
 g_F^{-1}\bigl(x^{-1}w-(xy)^{-1}w\bigr)\in\mathcal B_F,\\
 \forall b\in\{0,\ldots,\varrho-1\},\quad b< a\Rightarrow w(e_b^*)=0
\end{gathered}\right\}.
```

Here $`\mathcal B_F\subseteq V`$ is the level's open set containing zero with compact closure, and $`g_F\in A^\times`$ is its self-adjoint unit; the first two conditions say that $`(x^{-1}w,(xy)^{-1}w)`$ lies in the set $`\mathcal B^{(2)}`$ of [close pairs](grh_close_pairs.md). The inverse matrices act on column vectors by left multiplication, and the inverse unit acts by coordinatewise scalar multiplication. The coordinate-vanishing condition is vacuous at $`a=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L76-L77)

```lean
/-- The set 𝔤_a(x, xy) of values h(e_a, w), for w orthogonal to the e_b, b < a, with (x⁻¹w,
(xy)⁻¹w) in `Level.closePairs`. -/
def floorValues a (x y : T.G) := (· (eStar a)) ''
  {w | (x⁻¹.1.1 *ᵥ w, (x * y)⁻¹.1 *ᵥ w) ∈ F.closePairs ∧ ∀ b < a, w (eStar b) = 0}
```
