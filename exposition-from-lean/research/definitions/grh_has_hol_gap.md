---
type: definition
title: "Holomorphic gap condition for signs and weights: positive-sign weights lie at least γ below negative-sign weights"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "HasHolGap"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "159-159"
  statement_hash: "f1f8b821f605"
  proof_hash: "6b806425f4c6"
---

## Statement

The holomorphic gap condition says that, for a sign assignment and an integer weight vector, every weight at a $`+1`$ index is at least $`\gamma`$ below every weight at a $`-1`$ index.

**Scope and conventions.** Let $`n`$ be an index type at universe level zero. The index type need not be finite. Let $`\varepsilon : n \to \mathbb{Z}^\times`$ be a sign function, where $`\mathbb{Z}^\times = \{1,-1\}`$ is the unit group of $`\mathbb{Z}`$. Let $`w : n \to \mathbb{Z}`$ be an integer weight vector. Let $`\gamma \in \mathbb{N}`$. In the inequality, $`\gamma`$ is coerced to $`\mathbb{Z}`$.

**Definition.** The holomorphic gap condition for $`(\varepsilon, w, \gamma)`$ is the proposition

```math
\forall\, i, j \in n,\quad \varepsilon_i = 1 \;\Longrightarrow\; \varepsilon_j = -1 \;\Longrightarrow\; w_i + \gamma \le w_j .
```

The quantifier order is $`i`$, then $`j`$, then the two sign hypotheses, then the inequality in $`\mathbb{Z}`$.

**Vacuous cases.** The condition holds trivially if no index has sign $`+1`$ or no index has sign $`-1`$.

**Special case.** For $`\gamma = 0`$ the condition says $`w_i \le w_j`$ whenever $`\varepsilon_i = 1`$ and $`\varepsilon_j = -1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L159-L159)

```lean
def HasHolGap (ε : n → ℤˣ) (w : n → ℤ) (γ : ℕ) := ∀ i j, ε i = 1 → ε j = -1 → w i + γ ≤ w j
```
