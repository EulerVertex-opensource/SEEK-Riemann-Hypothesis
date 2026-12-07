---
type: definition
title: "Ribet normaliser"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "ribetNormaliser"
  module: "New.Selmer.RibetCramer"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/RibetCramer.lean"
  lines: "79-80"
  statement_hash: "dbdb9d755b77"
  proof_hash: "69af87b8d885"
---

## Statement

Let $`G`$ be a group and $`R`$ a commutative ring; for $`\gamma,a\in G`$, $`y,p\in R`$, and a finitely supported function $`\theta:G\to\mathbb N`$, we write $`\mathsf r_{\gamma,a}(y,p,\theta)`$ for the Ribet normaliser, the finitely supported function $`G\to R`$ defined by
```math
\mathsf r_{\gamma,a}(y,p,\theta)
=\delta_{\gamma a}-y\delta_a+p\sum_{g\in\mathrm{supp}(\theta)}\theta(g)\,\delta_g,
```
where $`\delta_h(x)=1_R`$ if $`x=h`$ and $`0_R`$ otherwise, $`\mathrm{supp}(\theta)=\{g\in G:\theta(g)\ne0\}`$, and $`\theta(g)`$ is viewed in $`R`$ through its natural-number image; addition, subtraction, and scalar multiplication are pointwise.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/RibetCramer.lean#L79-L80)

```lean
noncomputable def ribetNormaliser (γ a : G) (y p : R) (θ : G →₀ ℕ) : G →₀ R :=
  .single (γ * a) 1 - .single a y + p • θ.linearCombination ℕ (.single · 1)
```
