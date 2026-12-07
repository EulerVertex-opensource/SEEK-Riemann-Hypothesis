---
type: definition
title: "Orders on an index type that are injective and place all sign +1 indices before all sign −1 indices"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "IsPosFirstOrder"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "155-155"
  statement_hash: "cde6c54428e2"
  proof_hash: "90706ec65529"
---

## Statement

A sign vector and an integer-valued order on an index type are called a *positive-first order* when the order takes distinct values and every index of sign $`+1`$ comes strictly before every index of sign $`-1`$.

**Scope.** Let $`n`$ be an arbitrary small index type, possibly infinite.

**Definition.** For $`\varepsilon : n \to \mathbb{Z}^\times`$ and $`o : n \to \mathbb{Z}`$, the positive-first condition is defined by

```math
\mathrm{is\,positive\text{-}first\,order}(\varepsilon, o) \;\iff\; o\text{ is injective} \;\wedge\; \forall i, j : n,\ \varepsilon(i) = 1 \to \varepsilon(j) = -1 \to o(i) < o(j).
```

Here, saying that $`o`$ is injective means $`\forall i, j,\ o(i) = o(j) \to i = j`$. The elements $`1`$ and $`-1`$ are in the unit group $`\mathbb{Z}^\times = \{1, -1\}`$. The inequality $`<`$ is the usual order on $`\mathbb{Z}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L155-L155)

```lean
def IsPosFirstOrder (ε : n → ℤˣ) (o : n → ℤ) := o.Injective ∧ ∀ i j, ε i = 1 → ε j = -1 → o i < o j
```
