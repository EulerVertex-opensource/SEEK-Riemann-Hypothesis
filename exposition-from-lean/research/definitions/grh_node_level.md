---
type: definition
title: "Level subgroup at a grid node"
status: draft
depends_on: [grh_node_index, grh_reduce_to_triangle, grh_grid_index, grh_grid_modulus]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.nodeLevel"
  module: "New.Seesaw.PairTensorData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/PairTensorData.lean"
  lines: "103-104"
  statement_hash: "5466ff11b111"
  proof_hash: "13bf620ca060"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record, let $`D`$ be admissible data over $`P`$, and let $`\vartheta`$ be an $`m`$-fold twist of $`D`$. For any node $`p=(z,a,b)\in\{\mathrm{false},\mathrm{true}\}\times\mathbb N\times\mathbb N`$, put $`J=I_z(a,b)`$, the finite [basis index set](grh_grid_index.md) at $`p`$.

Let $`E`$ be the CM field of $`D`$ and let $`\mathcal O_E`$ be its ring of integers. Write $`M`$ for the product of the chosen prime ideals above the level primes $`g`$ of $`D`$, and $`Q(\vartheta)`$ for the product of the prime ideals in the place set of the twist. Put $`\mathfrak b=M^{b_1}`$, where $`b_1`$ is the thick-place base weight of $`D`$. The [grid modulus](grh_grid_modulus.md) $`\mathfrak m_\vartheta`$ has ideal $`\mathfrak bQ(\vartheta)`$, and [reduction to the true triangle](grh_reduce_to_triangle.md) is the quotient map $`\rho\colon\mathcal O_E/(\mathfrak bQ(\vartheta))\to\mathcal O_E/\mathfrak b`$ given by $`[x]\mapsto[x]`$.

We write $`\bar K_{\vartheta,p}`$ for the level at $`p`$, the following subgroup of $`\mathrm{GL}_{J}(\mathcal O_E/(\mathfrak bQ(\vartheta)))`$:

```math
\bar K_{\vartheta,p}=
\begin{cases}
\{1_J\}, & z=\mathrm{false}\text{ and }a=0,\\
\ker\bigl(\mathrm{GL}_{J}(\rho)\bigr), & \text{otherwise}.
\end{cases}
```

Here $`1_J`$ is the identity matrix, and $`\mathrm{GL}_{J}(\rho)`$ applies $`\rho`$ entrywise. Thus the second branch consists exactly of the invertible $`J`$-indexed matrices that reduce to the identity modulo $`\mathfrak b`$. The first branch applies for every $`b\in\mathbb N`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/PairTensorData.lean#L103-L104)

```lean
/-- The level at node p, inside GL over O_E/𝔟Q, 𝔟 the b₁-th power of the product of the chosen
places: trivial at (false, 0, b), else the kernel of reduction modulo 𝔟. -/
def nodeLevel p := if !p.1 ∧
  p.2.1 = 0 then ⊥ else (GeneralLinearGroup.map (n := D.NodeIndex p) (reduceToTriangle ϑ true)).ker
```
