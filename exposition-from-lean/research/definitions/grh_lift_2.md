---
type: definition
title: "Common character lifts in every matrix size"
status: draft
depends_on: [grh_has_common_lift, grh_descends_to, grh_descends_on_coset]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift"
  module: "Lib.LocalGL.Shintani.LabelCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/LabelCharacters.lean"
  lines: "238-238"
  statement_hash: "4bd6a3697fc9"
  proof_hash: "3f27dd2a243c"
uses_definitions: []
---

## Statement

Let $`k`$ and $`k'`$ be fields with a specified $`k`$-algebra structure on $`k'`$. Let $`Z`$ be a commutative semiring with a specified $`Z`$-algebra structure on $`\mathbb C`$. Let $`F\in\mathrm{Hall}(k)`$ and $`F'\in\mathrm{Hall}(k')`$. Here $`\mathrm{Hall}(K)`$ is the space of complex-valued functions on similarity classes of square matrices over $`K`$ of all sizes.

For each $`m\in\mathbb N`$, write $`H_m=\mathrm{GL}_m(k')\rtimes\mathrm{Gal}(k'/k)`$, where matrices are indexed by $`\{0,\ldots,m-1\}`$ and $`\mathrm{Gal}(k'/k)`$ is the group of $`k`$-algebra automorphisms of $`k'`$ acting entrywise. Write $`p_m`$ for the projection onto this automorphism group. For $`K=k`$ or $`K=k'`$, write $`j_{m,K}\colon\mathrm{GL}_m(K)\to H_m`$ for the map obtained by applying the algebra map $`K\to k'`$ entrywise and then including the first factor. The algebra map is the identity when $`K=k'`$.

For $`X\in\mathrm{Hall}(K)`$ and $`\Phi\colon H_m\to\mathbb C`$, the condition that $`\Phi`$ [descends](grh_descends_to.md) to $`X`$ is that, for every $`\sigma\in\mathrm{Gal}(k'/k)`$ such that $`\sigma`$ has fixed field $`K`$, $`\Phi`$ [descends](grh_descends_on_coset.md) to $`g\mapsto X(g)`$ on the coset $`p_m^{-1}(\sigma)`$ along $`j_{m,K}`$:

```math
\forall\sigma\in\mathrm{Gal}(k'/k),\quad
\sigma\text{ has fixed field }K\ \Longrightarrow\
\Phi\text{ descends to }X\text{ on }p_m^{-1}(\sigma)\text{ along }j_{m,K},
```

where $`X(g)`$ is the value of $`X`$ on the similarity class of the invertible matrix $`g`$ over $`K`$.

We say that $`F`$ lifts to $`F'`$ over $`Z`$ (they have common $`Z`$-lifts in every size) if

```math
\forall m\in\mathbb N,\quad
\exists\Phi\in\mathrm{vchar}_Z(H_m),\quad
\Phi\text{ descends to }F\ \land\ \Phi\text{ descends to }F'.
```

Here $`\mathrm{vchar}_Z(H_m)`$ is the subalgebra spanned by the characters, the $`Z`$-subalgebra of the pointwise function algebra $`H_m\to\mathbb C`$ whose underlying $`Z`$-submodule is the span of the characters of $`H_m`$. The quantifier includes $`m=0`$. In each size the same $`\Phi`$ must satisfy both descent conditions. Equivalently, by definition, $`F`$ and $`F'`$ have a [common virtual-character lift](grh_has_common_lift.md) over $`Z`$ in size $`m`$ for every $`m\in\mathbb N`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Shintani/LabelCharacters.lean#L238-L238)

```lean
/-- F lifts to F' over Z: for every m, one Z-combination Φ of characters of GL_m(k')⋊Gal(k'/k)
satisfies `DescendsTo` for both F (over k) and F' (over k'). -/
def Lift := ∀ m, HasCommonLift Z F F' (Fin m)
```
