---
type: definition
title: "A chosen section of general linear group reduction at a split level"
status: draft
depends_on: [grh_is_split_level_reduction]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.liftGL"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "80-81"
  statement_hash: "184103906607"
  proof_hash: "36fa8ffa7bc5"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice of complex embedding inducing each infinite place of $`E`$. Let $`I`$ be a finite matrix index set, let $`P`$ be a finite set of finite places of $`E`$, and let $`N`$ be a prime natural number. Assume the split-level conditions $`\Lambda`$: for every $`w\in P`$, the conjugate place $`\bar w`$ lies outside $`P`$, the absolute norm of $`w`$ is $`N`$, and $`N`$ has the normalized valuation of a uniformizer in $`E_w`$. For every finite place $`w`$ of $`E`$, the prime ideal corresponding to $`w`$ contains $`N`$ if and only if $`w\in P`$ or $`\bar w\in P`$.

Put $`O=\prod_{w\in P}\mathcal O_{E_w}`$, where $`E_w`$ is the completion at $`w`$ and $`\mathcal O_{E_w}`$ is its valuation ring. Write $`k_w`$ for the residue field, $`\mathrm{res}_w:\mathcal O_{E_w}\to k_w`$ for the residue map, and $`\iota_w:k_w\xrightarrow{\sim}\mathbb Z/N\mathbb Z`$ for the inverse of the canonical ring isomorphism from $`\mathbb Z/N\mathbb Z`$ to the field $`k_w`$ of order $`N`$. Define the [componentwise residue reduction](grh_is_split_level_reduction.md) $`\rho:O\to(\mathbb Z/N\mathbb Z)^P`$ by $`\rho(x)_w=\iota_w(\mathrm{res}_w(x_w))`$. This ring map is surjective by lifting each residue class to its least nonnegative integer representative in the corresponding coordinate. It reflects units because an element of each $`\mathcal O_{E_w}`$ is a unit exactly when its residue is nonzero, and a tuple is a unit exactly when every coordinate is a unit. Thus surjectivity of the general linear group map induced by a surjective local ring homomorphism gives surjectivity of the induced entrywise reduction $`\mathrm{GL}_I(\rho)`$.

We write $`k\mapsto\widetilde k`$ for the function

```math
\mathrm{GL}_I\bigl((\mathbb Z/N\mathbb Z)^P\bigr)\longrightarrow\mathrm{GL}_I(O),\qquad
k\longmapsto\widetilde k=\text{a chosen element of }\{B\in\mathrm{GL}_I(O):\mathrm{GL}_I(\rho)(B)=k\}.
```

The integer representatives establish surjectivity of the ring map. The value on a matrix is chosen from the fiber of the induced group map, so $`k\mapsto\widetilde k`$ is a set-theoretic section of $`\mathrm{GL}_I(\rho)`$. Empty products and empty matrix index sets are allowed.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L80-L81)

```lean
/-- A chosen set-theoretic section of the reduction map GL_n(O) → GL_n((ℤ/N)^P). -/
abbrev liftGL := surjInv (GL_map_surjective (n := n) Λ.reduction fun y ↦ ⟨⟨(y · |>.val),
  fun _ _ ↦ _root_.natCast_mem ..⟩, by simp [reduction_eq_iff]⟩)
```
