---
type: definition
title: "Pushforward volume on coordinates of floor at least ℓ"
status: draft
depends_on: [grh_bessel_index, grh_floor_of, grh_shape_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "floorVolume"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "231-232"
  statement_hash: "93c93236614f"
  proof_hash: "a515e548f6a6"
uses_definitions: [grh_incl_matrix]
---

## Statement

Let $`A`$ be a commutative ring equipped with a measure-space structure, and let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a [shape](grh_shape_2.md), with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Its [Bessel index set](grh_bessel_index.md) is the disjoint union $`I=I_{\mathrm{Bessel}}=\{0,\dots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\dots,\varrho-1\}`$, where $`z`$ labels the singleton summand. The [floor](grh_floor_of.md) $`\mathrm{fl}(a)`$ of an index $`a`$ in either outer block is its zero-based value $`a\in\{0,\ldots,\varrho-1\}`$. Every index in the $`\kappa`$ block has floor $`\varrho+1`$, and $`z`$ has floor $`\varrho`$.

For each $`\ell\in\mathbb N`$, put $`I_\ell=\{i\in I\mid \ell\le\mathrm{fl}(i)\}`$ and write $`u:I_\ell\hookrightarrow I`$ for the inclusion. Equip both coordinate spaces with their product measurable structures. The matrix $`P_u`$ of $`u`$ over $`A`$ has rows indexed by $`I`$ and columns indexed by $`I_\ell`$, with $`(P_u)_{ij}=1`$ if $`i=u(j)`$ and $`(P_u)_{ij}=0`$ otherwise. Thus $`E_\ell:A^{I_\ell}\to A^I`$, given by $`E_\ell(x)=P_ux`$, extends $`x`$ by zero in the omitted coordinates.

Let $`\mu^*`$ be the outer measure of the designated measure on $`A`$. Take the largest outer measure $`\nu`$ on $`A^{I_\ell}`$ satisfying $`\nu(\prod_{j\in I_\ell} S_j)\leq\prod_{j\in I_\ell}\mu^*(S_j)`$ for every family of subsets $`S_j\subseteq A`$. Let $`\mathrm{vol}_{I_\ell}`$ be the restriction of $`\nu`$ to the product $`\sigma`$-algebra, whose sets are Carathéodory measurable for $`\nu`$. We write $`\mathrm{vol}_{\ge\ell}`$ for the following measure on $`A^I`$.

```math
\mathrm{vol}_{\ge\ell}=(E_\ell)_*\mathrm{vol}_{I_\ell}.
```

Each coordinate of $`E_\ell`$ is a coordinate projection or the constant zero, so $`E_\ell`$ is measurable for the product measurable structures. Its pushforward therefore assigns each measurable $`B\subseteq A^I`$ the mass $`\mathrm{vol}_{I_\ell}(E_\ell^{-1}(B))`$. The definition applies to every natural $`\ell`$, including when $`I_\ell`$ is empty. In that case the empty product measure gives mass one to the unique input, which $`E_\ell`$ sends to the zero vector.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L231-L232)

```lean
/-- The Haar measure of V_l, as a measure on V: the image of the volume on the coordinates of
floor at least l under the inclusion. -/
abbrev floorVolume (l : ℕ) : Measure (𝔰.BesselIndex → A) :=
  map (inclMatrix A (@Subtype.val _ (l ≤ floorOf ·)) *ᵥ ·) volume
```
