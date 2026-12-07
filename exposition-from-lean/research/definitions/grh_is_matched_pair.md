---
type: definition
title: "Matched row and column in a Fock dual pair"
status: draft
depends_on: [grh_centred_param, grh_fock_dual_pair_swap, grh_var_sign, grh_fock_dual_pair]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "FockDualPair.IsMatchedPair"
  module: "Lib.DiscreteSeries.Theta.OscillatorDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Theta/OscillatorDefs.lean"
  lines: "85-86"
  statement_hash: "c180c6474a47"
  proof_hash: "b23e1d6ed679"
uses_definitions: []
---

## Statement

Let $`R`$ and $`C`$ be finite row and column index sets, and let $`\iota`$ be a set of variable indices. Let $`\varepsilon:R\to\{\pm1\}`$ and $`\varepsilon':C\to\{\pm1\}`$ be sign functions. A [Fock dual pair](grh_fock_dual_pair.md) $`T`$ for these signs has a sign $`\sigma\in\{\pm1\}`$, two integers $`\gamma,\gamma'`$, and a bijection $`R\times C\to\iota`$ that assigns a variable index to each row–column pair. Let $`l:R\to\mathbb Z`$ and $`l':C\to\mathbb Z`$ be the respective integer Harish–Chandra parameter vectors. For $`r\in R`$ and $`c\in C`$, define the [centred integers](grh_centred_param.md) $`\xi_r=l(r)-2\gamma+\lvert C\rvert`$ and $`\xi'_c=l'(c)-2\gamma'+\lvert R\rvert`$ (the latter is the centred parameter of the [swapped pair](grh_fock_dual_pair_swap.md) $`T^{\mathrm{swap}}`$). We say that row $`r`$ and column $`c`$ are matched (for $`T,l,l'`$) if

```math
\xi_r=-\xi'_c\quad\text{and}\quad \bigl|\lvert R\rvert-\lvert C\rvert\bigr|<\sigma\,\varepsilon(r)\,\varepsilon'(c)\,\xi_r.
```

The cardinalities and signs in this formula are interpreted as integers, and the inequality is strict. The sign $`\sigma\varepsilon(r)\varepsilon'(c)`$ is the [sign of the variable](grh_var_sign.md) $`X_{rc}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Theta/OscillatorDefs.lean#L85-L86)

```lean
/-- Row r and column c are matched: ξ = l_r − 2γ + |C| equals −(l'_c − 2γ' + |R|), and σ ε_r
ε'_c ξ exceeds the absolute value of |R| − |C|. -/
abbrev IsMatchedPair r c := T.centredParam l r = -T.swap.centredParam l' c ∧
  |(card R - card C : ℤ)| < T.varSign (r, c) * T.centredParam l r
```
