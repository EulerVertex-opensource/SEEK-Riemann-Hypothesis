---
type: definition
title: "K-dominance of a weight function relative to signs and an ordering"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "IsKDominant"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "151-151"
  statement_hash: "07317d53e0c0"
  proof_hash: "8de573851220"
---

## Statement

K-dominance says that, among indices with the same sign, the weight $`w`$ is weakly decreasing as the ordering value $`o`$ increases.

**Scope and conventions.** $`n`$ is an arbitrary index type in universe 0 (with no finiteness assumption). The signs are $`\varepsilon : n \to \mathbb{Z}^\times`$, where $`\mathbb{Z}^\times=\{\pm1\}`$ is the unit group of $`\mathbb{Z}`$. The order on $`\mathbb{Z}`$ is the usual one.

**Definition.** For $`\varepsilon : n \to \mathbb{Z}^\times`$ and $`o, w : n \to \mathbb{Z}`$, the weight $`w`$ is $`K`$-dominant relative to $`\varepsilon`$ and $`o`$ if

```math
\forall i, j \in n,\ \big(\varepsilon(i)=\varepsilon(j)\ \wedge\ o(i)< o(j)\big)\ \Longrightarrow\ w(j)\le w(i).
```

The quantifier order is $`\forall i\,\forall j`$, then the hypotheses $`\varepsilon(i)=\varepsilon(j)`$ and $`o(i)< o(j)`$, then the conclusion $`w(j)\le w(i)`$. Indices with $`o(i)=o(j)`$ are not compared.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L151-L151)

```lean
def IsKDominant (ε : n → ℤˣ) (o w : n → ℤ) := ∀ i j, ε i = ε j → o i < o j → w j ≤ w i
```
