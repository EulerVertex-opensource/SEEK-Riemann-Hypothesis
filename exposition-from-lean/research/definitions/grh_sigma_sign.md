---
type: definition
title: "The sigma sign of a complex number relative to a period lattice"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "sigmaSign"
  module: "Lib.CM.Sigma.SigmaFunction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/SigmaFunction.lean"
  lines: "57-57"
  statement_hash: "8e33c7a46d53"
  proof_hash: "453f19db055a"
---

## Statement

Let $`L`$ be a period pair and let $`\Lambda_L`$ be its associated lattice. For every $`w\in\mathbb C`$, we write $`\varepsilon_L(w)`$ for the sigma sign of $`w`$, the complex number
```math
\varepsilon_L(w)=
\begin{cases}
1 & \text{if } w/2\in\Lambda_L,\\
-1 & \text{if } w/2\notin\Lambda_L.
\end{cases}
```
Division by $`2`$ is taken in $`\mathbb C`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/SigmaFunction.lean#L57-L57)

```lean
/-- For a period lattice Λ and complex number w, the complex number 1 if w/2 lies in Λ and −1
otherwise. -/
noncomputable def sigmaSign w := ite (w / 2 ∈ L.lattice) (1 : ℂ) (-1)
```
