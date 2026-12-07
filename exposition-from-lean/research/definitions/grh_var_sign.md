---
type: definition
title: "Sign of a Fock dual pair variable"
status: draft
depends_on: [grh_pair_sign, grh_fock_dual_pair]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "FockDualPair.varSign"
  module: "Lib.DiscreteSeries.Theta.OscillatorDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Theta/OscillatorDefs.lean"
  lines: "43-43"
  statement_hash: "0d60e6d36671"
  proof_hash: "a5ca55621606"
uses_definitions: []
---

## Statement

Let $`R`$, $`C`$, and $`\iota`$ be sets, and let $`\varepsilon\colon R\to\mathbb Z^\times`$ and $`\varepsilon'\colon C\to\mathbb Z^\times`$ assign signs to rows and columns. A [Fock dual pair](grh_fock_dual_pair.md) $`T`$ for these sign functions consists of an overall sign $`\sigma\in\mathbb Z^\times`$, two integers $`\gamma,\gamma'\in\mathbb Z`$, and a bijection $`v_T\colon R\times C\to\iota`$ that labels the variable $`X_{rc}`$ by $`v_T(r,c)`$. The sign of the variable $`X_{rc}`$, denoted $`\sigma\varepsilon_r\varepsilon'_c`$, is defined for every $`(r,c)\in R\times C`$ by
```math
\sigma\varepsilon_r\varepsilon'_c=\sigma\,\varepsilon(r)\,\varepsilon'(c).
```
Multiplication takes place in the group of integer units $`\mathbb Z^\times=\{-1,1\}`$. The formula uses only the overall sign and the two sign functions; it is the [sign of the index pair](grh_pair_sign.md) $`(r,c)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Theta/OscillatorDefs.lean#L43-L43)

```lean
/-- The sign σ ε_r ε'_c of the variable X_rc. -/
abbrev varSign := pairSign T.σ ε ε'
```
