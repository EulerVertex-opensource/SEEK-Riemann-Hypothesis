---
type: definition
title: "Weyl squared norm of a coefficient vector"
status: draft
depends_on: [grh_weyl_gram, grh_weyl_index_fam]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "weylNormSq"
  module: "Lib.GLn.Branching.BranchingVector"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/Branching/BranchingVector.lean"
  lines: "23-23"
  statement_hash: "fbfb48bd1323"
  proof_hash: "23511e1b42aa"
uses_definitions: []
---

## Statement

The Weyl squared norm of a coefficient vector $`\xi`$ is the real part of the Hermitian form of the Weyl Gram matrix, evaluated at $`\xi`$.

**Scope and conventions.** Here $`\Phi`$ is a finite set and $`n`$ assigns to each $`\tau\in\Phi`$ a finite index set $`n(\tau)`$. The parameter $`\kappa`$ is fixed. $`I_{n,\kappa}`$ is the [Weyl index set](grh_weyl_index_fam.md) on which $`\xi`$ lives. The [Weyl Gram matrix](grh_weyl_gram.md) $`G_{n,\kappa}`$ is an $`I_{n,\kappa}\times I_{n,\kappa}`$ matrix, viewed entrywise in $`\mathbb C`$. For a vector $`\xi: I_{n,\kappa}\to\mathbb C`$, we write $`\|\xi\|_{G_{n,\kappa}}^2`$ for the Weyl squared norm, defined by

```math
\|\xi\|_{G_{n,\kappa}}^2 \;:=\; \mathrm{Re}\Big(\sum_{i\in I_{n,\kappa}}\overline{\xi_i}\,\sum_{j\in I_{n,\kappa}}(G_{n,\kappa})_{ij}\,\xi_j\Big)\in\mathbb R,
```

that is, $`\mathrm{Re}\big(\xi^{*}\,G_{n,\kappa}\,\xi\big)`$ with $`\xi^{*}=\bar\xi^{\,T}`$. The definition is a function of $`\xi`$ with values in $`\mathbb R`$. Nothing is asserted about positivity or Hermitian symmetry of $`G_{n,\kappa}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/Branching/BranchingVector.lean#L23-L23)

```lean
noncomputable def weylNormSq := (star ξ ⬝ᵥ (weylGram n κ).map (↑) *ᵥ ξ).re
```
