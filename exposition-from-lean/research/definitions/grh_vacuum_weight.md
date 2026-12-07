---
type: definition
title: "Vacuum weight at a row sign"
status: draft
depends_on: [grh_fock_dual_pair]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "FockDualPair.vacuumWeight"
  module: "Lib.DiscreteSeries.Theta.OscillatorDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Theta/OscillatorDefs.lean"
  lines: "51-51"
  statement_hash: "7d9991a5c4b7"
  proof_hash: "698321aaaeec"
uses_definitions: []
---

## Statement

Let $`R`$, $`C`$, and $`\iota`$ be sets, with $`C`$ finite, and let $`\varepsilon\colon R\to\mathbb Z^\times`$ and $`\varepsilon'\colon C\to\mathbb Z^\times`$ be the row and column sign functions, where $`\mathbb Z^\times=\{1,-1\}`$. A [Fock dual pair](grh_fock_dual_pair.md) $`T`$ for these sign functions and variable index set $`\iota`$ consists of a sign $`\sigma\in\mathbb Z^\times`$, two integers $`\gamma,\gamma'\in\mathbb Z`$, and a bijection $`v_T\colon R\times C\xrightarrow{\sim}\iota`$ that assigns a variable index to each row–column pair. For each sign $`s\in\mathbb Z^\times`$, we write $`\nu^0_T(s)`$ for its vacuum weight, the integer

```math
\nu^0_T(s)=\gamma-\#\{c\in C\mid \sigma s\varepsilon'(c)\ne 1\}.
```

The set counts precisely the columns with $`\sigma s\varepsilon'(c)=-1`$. The subtraction takes place in $`\mathbb Z`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Theta/OscillatorDefs.lean#L51-L51)

```lean
/-- The weight of the vacuum on a row of sign s: γ minus the number of columns c with σ s ε'_c =
−1. -/
def vacuumWeight s := T.γ - #{c | T.σ * s * ε' c ≠ 1}
```
