---
type: definition
title: "Count of lower-weight indices related by their signs"
status: draft
depends_on: [grh_hc_param_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HCParam.lowerCount"
  module: "Lib.DiscreteSeries.Character.LaurentAlternants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Character/LaurentAlternants.lean"
  lines: "52-52"
  statement_hash: "fed3b031ebcb"
  proof_hash: "c4dcb4b23078"
uses_definitions: []
---

## Statement

Let $`I`$ be a finite index set and let $`\varepsilon\colon I\to\mathbb Z^\times=\{-1,1\}`$ assign a sign to each index. A [Harish-Chandra parameter](grh_hc_param_2.md) $`l`$ for $`\varepsilon`$ is an integer-valued function $`l\colon I\to\mathbb Z`$. Given a decidable binary relation $`r`$ on $`\mathbb Z^\times`$, we write, for each $`a\in I`$,

```math
\#^{<}_{l,r}(a)=\bigl|\{b\in I:r(\varepsilon(a),\varepsilon(b))\text{ and }l(b)< l(a)\}\bigr|\in\mathbb Z.
```

The finite cardinality is taken as an integer. Each qualifying index is counted once, even when several indices have the same sign and weight.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Character/LaurentAlternants.lean#L52-L52)

```lean
/-- For a relation r on signs and an index a, the number of indices b with r(ε_a, ε_b) and l_b <
l_a, as an integer. -/
def _root_.HCParam.lowerCount a := (#{b | r (ε a) (ε b) ∧ l b < l a} : ℤ)
```
