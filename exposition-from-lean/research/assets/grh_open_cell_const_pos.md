---
type: lemma
title: "Strict positivity of the open-cell constant"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [lib_unitary_group_volume, grh_open_cell_const, grh_bessel_index, grh_sphere_density]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.openCellConst_pos"
  module: "New.Filling.BesselSystem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BesselSystem.lean"
  lines: "20-20"
  statement_hash: "750a8bae61af"
  proof_hash: "48269822f6c7"
---

## Statement

For every shape $`\mathfrak{s}=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$, the real [open-cell constant](../definitions/grh_open_cell_const.md) $`c_{G,\mathfrak s}`$ satisfies $`c_{G,\mathfrak s}>0`$.

## Proof

Fix a shape $`\mathfrak{s}`$ and put $`k=|\kappa|`$ and $`r=|I_{\mathrm{Bessel}}|`$, the size of the [Bessel basis index set](../definitions/grh_bessel_index.md) of $`\mathfrak s`$. By the definitions of $`c_{G,\mathfrak s}`$ and of the [sphere density](../definitions/grh_sphere_density.md) $`\mathsf s_k(r)`$, with $`\mathrm{vol}U(j)`$ the [volume of the compact unitary group](../library/macdonald_volume_compact/definitions/lib_unitary_group_volume.md),

```math
c_{G,\mathfrak s}=\frac{\mathrm{vol}U(k)}{\mathrm{vol}U(r)}\cdot\frac{2\pi^k}{(k-1)!}.
```

Here $`k-1`$ is natural-number subtraction, and the power of $`1`$ in the sphere density equals $`1`$. The distinguished index $`k_0`$ gives $`k\ge 1`$, so the subtraction agrees with ordinary subtraction. One has $`\mathrm{vol}U(j)>0`$ for every $`j\in\mathbb N`$. Applied at $`k`$ and $`r`$, this makes the first quotient strictly positive. For the second quotient, $`\pi>0`$, so $`2\pi^k>0`$. The factorial $`(k-1)!`$ is a positive natural number, and so it is positive as a real number. Thus the second quotient is strictly positive as well. The product of the two positive factors is positive.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BesselSystem.lean#L20-L20)

```lean
lemma Shape.openCellConst_pos : 0 < 𝔰.openCellConst := by simp [openCellConst]; positivity
```
