---
type: definition
title: "Finite places of $E$ dividing a natural number $N$"
status: draft
depends_on: [grh_fin_place]
uses_definitions: [grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "placesDividing"
  module: "Lib.ClassField.Places.SelmerDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/SelmerDefs.lean"
  lines: "36-36"
  statement_hash: "e6c94cc70943"
  proof_hash: "adbde2f59995"
---

## Statement

For a natural number $`N`$, $`\{w\mid N\}`$ is the set of [finite places](./grh_fin_place.md) $`v`$ of $`E`$ whose prime ideal contains the image of $`N`$ in $`\mathcal{O}_E`$.

**Scope and conventions.** $`E`$ is a field, here a CM number field with an embedding. Only the field structure enters the definition. Write $`\mathcal{O}_E`$ for the ring of integers of $`E`$ and $`\Sigma_f(E)`$ for its set of finite places. In the number-field setting, this is the height-one prime spectrum of $`\mathcal{O}_E`$, identified with the set of its nonzero prime ideals. For $`v\in\Sigma_f(E)`$, write $`\mathfrak{p}_v\subset\mathcal{O}_E`$ for its underlying prime ideal. The image of $`N`$ under the canonical map $`\mathbb{N}\to\mathcal{O}_E`$ is $`N\cdot 1_{\mathcal{O}_E}`$.

**Definition.** For $`N\in\mathbb{N}`$, the subset of $`\Sigma_f(E)`$ consisting of the finite places dividing $`N`$ is given by

```math
\{w\mid N\}=\{\,v\in\Sigma_f(E)\;:\;(N\cdot 1_{\mathcal{O}_E})\in\mathfrak{p}_v\,\}.
```

No hypothesis on $`N`$ is imposed. For $`N=0`$ the set is all of $`\Sigma_f(E)`$, since $`0`$ lies in every ideal. For $`N=1`$ it is empty, since prime ideals are proper.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/SelmerDefs.lean#L36-L36)

```lean
def placesDividing (N : ℕ) := {v : FinPlace E | ↑N ∈ v.1}
```
