---
type: definition
title: "Gram matrix over the CM field in the split basis"
status: draft
depends_on: [grh_rat_middle, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.ratGram"
  module: "New.Filling.CrudeBoundDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/CrudeBoundDefs.lean"
  lines: "68-68"
  statement_hash: "edfbc92c8183"
  proof_hash: "2ac2499ba986"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`\mathfrak s`$ be a shape with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Let $`S`$ be a [filling datum](grh_filling_2.md) for $`E`$ and $`\mathfrak s`$. Write $`N\in\mathbb N`$ for its prime component and $`N_E`$ for its image in $`E`$. Put $`F=\{0,\ldots,\varrho-1\}`$, with $`F=\varnothing`$ when $`\varrho=0`$. We write $`J_S`$ for the Gram matrix over $`E`$ in the split basis. It has entries in $`E`$ and both rows and columns indexed by $`F\sqcup((\kappa\sqcup\{z\})\sqcup F)`$, where $`\{z\}`$ denotes the extra singleton in the middle block. In the block order given by the first copy of $`F`$, then $`\kappa`$, then $`\{z\}`$, then the second copy of $`F`$, it is defined by

```math
J_S=
\begin{pmatrix}
0 & 0 & 0 & I_F \\
0 & I_\kappa & 0 & 0 \\
0 & 0 & -N_E & 0 \\
I_F & 0 & 0 & 0
\end{pmatrix}.
```

Here the identity blocks between the two copies of $`F`$ pair indices with the same label, and every displayed zero denotes the zero block of the indicated size. The middle block is the [standard Gram matrix of the middle summand](grh_rat_middle.md) $`T_{S,E}=\mathrm{diag}(I_\kappa,-N_E)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/CrudeBoundDefs.lean#L68-L68)

```lean
/-- The Gram matrix over E of the form h on V: two dual isotropic blocks of rank ϱ around the
Gram matrix T of X₀⊕Ez. -/
abbrev Filling.ratGram := (S.ratMiddle E).splitGram
```
