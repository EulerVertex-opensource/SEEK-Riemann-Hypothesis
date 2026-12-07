---
type: definition
title: "Link metric matrix on two copies of the middle space"
status: draft
depends_on: [grh_rat_middle, grh_z_form_pair]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.linkMetric"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "59-60"
  statement_hash: "ec4cbb7e0e19"
  proof_hash: "e07ff838cdec"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`\mathfrak{s}`$ be a shape, with rank $`\varrho\in\mathbb{N}`$, finite index set $`\kappa`$, and distinguished index $`k_0\in\kappa`$. Given a filling datum $`S`$ for $`(E,\mathfrak{s})`$, write $`N\in\mathbb{N}`$ for its prime parameter and $`N_E`$ for its image in $`E`$. Put $`I=\kappa\sqcup\{z\}`$, the basis index set of $`X_0\oplus Ez`$. Let $`T`$ be the [standard middle Gram matrix](grh_rat_middle.md), the diagonal $`I\times I`$ matrix over $`E`$ with entries $`1`$ on $`\kappa`$ and $`-N_E`$ at $`z`$. Write $`r=T_{z,\bullet}`$ for its row indexed by $`z`$, and set $`L=\mathrm{diag}(r,r)`$, the [block-diagonal pair of this row](grh_z_form_pair.md). Thus $`L`$ has two rows and columns indexed by $`I\sqcup I`$, with each copy of $`r`$ supported on its corresponding copy of $`I`$.

The link metric, denoted $`Q_1`$, is the matrix over $`E`$ with both rows and columns indexed by $`I\sqcup I`$, defined by

```math
Q_1=2^{-1}\mathrm{diag}(T,T)+N_E^{-1}L^{*}L.
```

Here $`L^{*}`$ is the conjugate transpose for the CM involution of $`E`$, and both inverses are taken in $`E`$. The field has characteristic zero, and the filling datum requires $`N`$ to be prime, so both inverted scalars are nonzero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L59-L60)

```lean
/-- The matrix ½·diag(T,T) + N⁻¹·L*L on two copies of X₀⊕Ez, where L is `Filling.zFormPair` T and *
is the conjugate transpose. -/
def linkMetric := (2⁻¹ : E) • (S.ratMiddle E).fromBlocks 0 0 (S.ratMiddle E) + (S.N :
  E)⁻¹ • ((zFormPair (S.ratMiddle E))ᴴ * zFormPair (S.ratMiddle E))
```
