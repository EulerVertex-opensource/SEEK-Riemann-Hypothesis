---
type: definition
title: "Exchanging Rows and Columns of a Fock Dual Pair"
status: draft
depends_on: [grh_fock_dual_pair]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "FockDualPair.swap"
  module: "Lib.DiscreteSeries.Theta.OscillatorDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Theta/OscillatorDefs.lean"
  lines: "37-37"
  statement_hash: "57c0a0a2e3c1"
  proof_hash: "d64d31ce3596"
---

## Statement

Let $`R`$, $`C`$, and $`\iota`$ be sets indexing rows, columns, and variables, respectively. Let $`\varepsilon\colon R\to\mathbb Z^\times`$ and $`\varepsilon'\colon C\to\mathbb Z^\times`$ be sign maps, where $`\mathbb Z^\times=\{-1,1\}`$. A [Fock dual pair](grh_fock_dual_pair.md) $`T=(\sigma,\gamma,\gamma',v)`$ indexed by $`(\varepsilon,\varepsilon',\iota)`$ consists of a sign $`\sigma\in\mathbb Z^\times`$, two integers $`\gamma,\gamma'\in\mathbb Z`$, and a bijection $`v\colon R\times C\to\iota`$ assigning a variable index to each row–column pair.

The swapped dual pair, denoted $`T^{\mathrm{swap}}`$, is indexed by $`(\varepsilon',\varepsilon,\iota)`$ and is defined by

```math
T^{\mathrm{swap}}=(-\sigma,\gamma',\gamma,v\circ\tau),
```

where $`\tau\colon C\times R\to R\times C`$ sends $`(c,r)`$ to $`(r,c)`$. Thus its variable-index bijection sends $`(c,r)`$ to $`v(r,c)`$, using the same variable index set $`\iota`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Theta/OscillatorDefs.lean#L37-L37)

```lean
/-- The dual pair data with rows and columns exchanged: sign −σ, integers γ', γ in this order,
and the same variables. -/
abbrev swap : FockDualPair ε' ε ι := ⟨-T.σ, T.γ', T.γ, .trans (.prodComm ..) T.varEquiv⟩
```
