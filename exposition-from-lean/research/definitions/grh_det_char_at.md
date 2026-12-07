---
type: definition
title: "Determinant character with a local norm twist"
status: draft
depends_on: [grh_local_char_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.detCharAt"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "358-358"
  statement_hash: "4ae4a1d19c12"
  proof_hash: "66e566ca1412"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Let $`n`$ be a finite index set for the rows and columns of the matrices, and let $`P`$ be a finite set of finite places of $`E`$. A finite place $`w`$ is a nonzero prime ideal of the ring of integers of $`E`$, and $`E_w`$ is the completion at $`w`$. Let $`\chi`$ be a unitary Hecke character of $`E`$, meaning a continuous homomorphism from the idele group to the complex unit circle that is trivial on principal ideles. Let $`k\in\mathbb N`$.

Write $`\chi_w(x)`$ for the value of $`\chi`$ on the idele with component $`x\in E_w^\times`$ at $`w`$ and component $`1`$ at every other place. We write $`(\chi\lvert\cdot\rvert^{-k/2})_P\circ\det`$ for the norm-twisted determinant character, the monoid homomorphism

```math
(\chi\lvert\cdot\rvert^{-k/2})_P\circ\det\colon
\mathrm{GL}_n\!\left(\prod_{w\in P} E_w\right)\longrightarrow\mathbb C^\times.
```

For an invertible matrix $`g`$, let $`g_w`$ be its projection to the $`w`$-component. The homomorphism is given by

```math
(\chi\lvert\cdot\rvert^{-k/2})_P(\det g)
=\prod_{w\in P}\chi_w(\det g_w)\,\bigl(\sqrt{\lVert\det g_w\rVert_{E_w}}\bigr)^{-k}.
```

Here $`\lVert x\rVert_{E_w}=q_w^{-\mathrm{ord}_w(x)}`$ for $`x\in E_w^\times`$ is the normalized absolute value on the completion $`E_w`$ used in the [local character](grh_local_char_2.md) $`\chi_{P,-k}`$, where $`q_w`$ is the cardinality of the residue field of $`E_w`$ and $`\mathrm{ord}_w`$ is the additive valuation taking value $`1`$ on any uniformizer of $`E_w`$; the square root is viewed as a complex unit before taking the integer power $`-k`$. Each $`\det g_w`$ is a unit, so the square root is positive. The product is $`1`$ when $`P`$ is empty. The map is the determinant followed by the restriction of $`\chi_{P,-k}`$ to units, and it preserves the identity and multiplication.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L358-L358)

```lean
/-- For a Hecke character χ, the character g ↦ ∏_{w∈P} χ_w(det g_w) |det g_w|^(−k/2) of
GL_n(∏_{w∈P} E_w), with values in ℂ^×. -/
def detCharAt χ (k : ℕ) := (localChar P χ (-k)).toUnitHom.comp (det (n := n))
```
