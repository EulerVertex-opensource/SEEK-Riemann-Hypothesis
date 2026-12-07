---
type: definition
title: "Harish-Chandra parameter with gap h"
status: draft
depends_on: [grh_hc_param_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "HCParam.HasGap"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "87-90"
  statement_hash: "e27dc6089901"
  proof_hash: "14c67773f84a"
---

## Statement

A Harish-Chandra parameter $`l`$ has gap $`h`$ when its entries are pairwise distinct, each entry $`l(i)`$ has the parity of $`|n|-1`$, and entries at indices with different signs are at least $`2h`$ apart.

**Setting.** Let $`n`$ be a finite index set with cardinality $`|n|`$. Let $`\varepsilon : n \to \mathbb{Z}^{\times}`$ be a sign assignment, so each $`\varepsilon(i)\in\{1,-1\}`$. A [Harish-Chandra parameter](grh_hc_param_2.md) for $`\varepsilon`$ is a function $`l : n \to \mathbb{Z}`$. The sign data $`\varepsilon`$ enters only through the gap condition. The real number $`h`$ is not asserted to be determined by $`l`$.

**Definition.** For $`l : n\to\mathbb{Z}`$ and $`h\in\mathbb{R}`$, we say that $`l`$ has gap $`h`$ if it satisfies the following three conditions:

```math
\text{injective: } \forall i,j\in n,\; l(i)=l(j)\Rightarrow i=j,
```

```math
\text{parity: } \forall i\in n,\; l(i)+|n|-1 \text{ is even in } \mathbb{Z},
```

```math
\text{gap: } \forall i,j\in n,\; \varepsilon(i)\neq\varepsilon(j)\Rightarrow 2h\le |l(i)-l(j)|.
```

In the parity condition, $`|n|`$ is viewed in $`\mathbb{Z}`$ and the expression is $`(l(i)+|n|)-1`$. In the gap condition, $`|l(i)-l(j)|`$ is compared with $`2h`$ in $`\mathbb{R}`$; taking the absolute value before or after passing to $`\mathbb{R}`$ gives the same value.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L87-L90)

```lean
class HCParam.HasGap (l : HCParam ε) (h : outParam ℝ) where
  injective : l.Injective
  parity i : Even (l i + card n - 1)
  gap i j : ε i ≠ ε j → 2 * h ≤ |l i - l j|
```
