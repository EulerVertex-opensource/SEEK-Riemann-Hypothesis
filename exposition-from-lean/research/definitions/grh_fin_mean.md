---
type: definition
title: "Average of a complex function over a type"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "finMean"
  module: "Lib.General.Combinatorics.Average"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Combinatorics/Average.lean"
  lines: "74-74"
  statement_hash: "f0f11d20d292"
  proof_hash: "12479aeeb8fd"
---

## Statement

For any set $`G`$ and any function $`f\colon G\to\mathbb C`$, we write $`\mathbb E_{g\in G}f(g)`$ for the complex number

```math
\mathbb E_{g\in G}f(g)=\frac{\sum_{g\in G}f(g)}{\#G},
```

where the numerator is the sum of $`f`$ over its support, with the convention that it is $`0`$ when the support is infinite, and $`\#G`$ is the cardinality of $`G`$ as a natural number, with $`\#G=0`$ when $`G`$ is infinite, viewed in $`\mathbb C`$ for the division. No group structure and no finiteness hypothesis on $`G`$ is part of the definition.

Semantics:
- If $`G`$ is finite, the numerator is the ordinary sum of $`f`$ over $`G`$. Then $`\mathbb E_{g\in G}f(g)=|G|^{-1}\sum_{g\in G}f(g)`$, and for nonempty finite $`G`$ the divisor is nonzero.
- If the support of $`f`$ is infinite, the numerator is $`0`$ by the convention above.
- If $`G`$ is empty or infinite, $`\#G=0`$, so the division is by $`0`$, and with the convention that division by zero gives zero, $`\mathbb E_{g\in G}f(g)=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Combinatorics/Average.lean#L74-L74)

```lean
/-- The average of a complex function f on a finite set G: the sum of its values divided by the
cardinality of G. -/
noncomputable def finMean := finsum f / Nat.card G
```
