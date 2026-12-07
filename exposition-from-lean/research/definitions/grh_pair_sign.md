---
type: definition
title: "Sign of an index pair"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "pairSign"
  module: "Lib.DiscreteSeries.Theta.OscillatorDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Theta/OscillatorDefs.lean"
  lines: "21-21"
  statement_hash: "b1977a682a05"
  proof_hash: "c4ae15d5b298"
---

## Statement

Let $`R`$ and $`C`$ be arbitrary sets. Given a sign $`\sigma\in\mathbb Z^\times`$ and sign functions $`\varepsilon\colon R\to\mathbb Z^\times`$ and $`\varepsilon'\colon C\to\mathbb Z^\times`$, the sign of an index pair is the function $`R\times C\to\mathbb Z^\times`$, denoted $`(r,c)\mapsto\sigma\varepsilon_r\varepsilon'_c`$, given by
```math
(r,c)\longmapsto\sigma\,\varepsilon(r)\,\varepsilon'(c).
```
Here $`r`$ and $`c`$ are the first and second coordinates of the index pair, respectively, and multiplication takes place in the group of integer units $`\mathbb Z^\times=\{-1,1\}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Theta/OscillatorDefs.lean#L21-L21)

```lean
/-- For a sign σ, sign vectors ε, ε' and an index pair (r,c), the sign σ ε_r ε'_c. -/
def pairSign i := σ * ε (Prod.fst i) * ε' i.2
```
