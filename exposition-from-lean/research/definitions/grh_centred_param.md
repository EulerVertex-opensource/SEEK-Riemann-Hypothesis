---
type: definition
title: "Integer-valued centred parameter of a Fock dual pair"
status: draft
depends_on: [grh_fock_dual_pair, grh_hc_param_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "FockDualPair.centredParam"
  module: "Lib.DiscreteSeries.Theta.OscillatorDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Theta/OscillatorDefs.lean"
  lines: "58-58"
  statement_hash: "726874f4de1b"
  proof_hash: "9c340a7a6d3d"
uses_definitions: []
---

## Statement

Let $`R`$, $`C`$, and $`\iota`$ be sets with $`C`$ finite, and let $`\varepsilon\colon R\to\mathbb Z^\times`$ and $`\varepsilon'\colon C\to\mathbb Z^\times`$ be sign maps. Let $`T=(\sigma,\gamma,\gamma',v_T)`$ be a [Fock dual pair](grh_fock_dual_pair.md) for these maps, with sign $`\sigma\in\mathbb Z^\times`$, integers $`\gamma,\gamma'\in\mathbb Z`$, and a bijection $`v_T\colon R\times C\overset{\sim}{\longrightarrow}\iota`$ assigning a variable index to each row–column pair. A [Harish–Chandra parameter](grh_hc_param_2.md) $`l`$ for $`\varepsilon`$ is an integer-valued function $`l\colon R\to\mathbb Z`$. For each $`r\in R`$, we write $`\xi_r`$ for the centred parameter, the integer

```math
\xi_r=l(r)-2\gamma+|C|,
```

where the cardinality $`|C|`$ is viewed as an integer. When $`l=2\lambda`$ in doubled Harish–Chandra parameter notation, this is twice $`\lambda(r)-\gamma+|C|/2`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Theta/OscillatorDefs.lean#L58-L58)

```lean
/-- The integer l_r − 2γ + |C|; for l = 2λ it is twice the centred parameter λ_r − γ + |C|/2. -/
@[simp] abbrev centredParam r := l r - 2 * T.γ + card C
```
