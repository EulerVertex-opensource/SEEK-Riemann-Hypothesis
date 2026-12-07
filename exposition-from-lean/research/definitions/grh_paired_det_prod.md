---
type: definition
title: "Product of determinants of $\\eta_{\\tau,k} Y_\\tau$ over $\\tau \\in \\Phi$ and $k \\in \\iota(\\tau)$."
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "pairedDetProd"
  module: "Lib.ClassField.HeckeCharacter.LevelModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LevelModulus.lean"
  lines: "106-106"
---

## Statement

Let $`\Phi`$, $`n`$, $`a`$ be finite index sets, let $`S`$ be a commutative $`\mathbb{C}`$-algebra, and for each $`\tau \in \Phi`$ let $`\iota(\tau)`$ be a finite index set. Given matrices $`Y_\tau \in M_{n \times a}(S)`$ and $`\eta_{\tau, k} \in M_{a \times n}(\mathbb{C})`$ for $`k \in \iota(\tau)`$, $`\mathrm{pairedDetProd}(Y, \eta)`$ is the element of $`S`$ defined by

```math
\mathrm{pairedDetProd}(Y, \eta) = \prod_{\tau \in \Phi} \prod_{k \in \iota(\tau)} \det\!\left(\eta_{\tau, k} \, Y_\tau\right),
```

where $`\eta_{\tau, k}`$ is mapped entrywise along $`\mathbb{C} \to S`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LevelModulus.lean#L106-L106)

```lean
noncomputable def pairedDetProd := ∏ τ, ∏ k, ((η τ k).map (algebraMap ℂ S) * of (Y τ)).det
```
