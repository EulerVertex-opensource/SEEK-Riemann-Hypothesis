---
type: definition
title: "Matrix-valued cocycle relations"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "cocycleRels"
  module: "Lib.General.Algebra.FittingDuality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/FittingDuality.lean"
  lines: "94-95"
  statement_hash: "2d52b9e985c6"
  proof_hash: "6f7dc5e252b8"
---

## Statement

Let $`O`$ be a commutative ring, let $`\Gamma`$ be a set with a binary multiplication, let $`n`$ be an arbitrary index set, and let $`\rho\colon\Gamma\to\mathrm{Mat}_{n\times n}(O)`$ be any function. For $`x\in\Gamma`$ and $`A\in\mathrm{Mat}_{n\times n}(O)`$, write $`\delta_xA`$ for the finitely supported function on $`\Gamma`$ with value $`A`$ at $`x`$ and the zero matrix elsewhere. We write $`\mathrm{Rel}(\rho)`$ for the set of all finitely supported matrix-valued functions $`f`$ on $`\Gamma`$ for which there exist $`g,h\in\Gamma`$ such that

```math
f=\delta_{gh}I-\delta_gI-\delta_h\rho(g).
```

Here $`I`$ has entry $`1_O`$ on the diagonal and $`0_O`$ elsewhere. Subtraction is pointwise, so contributions at coincident indices are combined with the displayed signs.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/FittingDuality.lean#L94-L95)

```lean
/-- The set of matrix-valued relations, one for each pair (g, h), expressing the cocycle
identity c(gh) = c(g) + ρ(g)c(h). -/
def cocycleRels [Mul Γ] (ρ : Γ → Matrix n n O) :=
  {f | ∃ g h, f = .single (g * h) 1 - .single g 1 - Finsupp.single h (ρ g)}
```
