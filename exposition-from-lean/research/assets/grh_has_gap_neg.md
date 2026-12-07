---
type: lemma
title: "Negation preserves the Harish-Chandra gap condition"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_hc_param_2, grh_hc_param_has_gap]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "HCParam.HasGap.neg"
  module: "Lib.DiscreteSeries.Rigidity.CasimirBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Rigidity/CasimirBound.lean"
  lines: "139-139"
  statement_hash: "61be8d24ad8c"
  proof_hash: "2d3b511ba834"
---

## Statement

Let $`n`$ be a finite index set, let $`\varepsilon\colon n\to\mathbb Z^\times`$ be a family of signs, let $`l\colon n\to\mathbb Z`$ be a [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$, and let $`h\in\mathbb R`$. Recall that $`l`$ [has gap](../definitions/grh_hc_param_has_gap.md) $`h`$ if it is injective, $`l(i)+|n|-1`$ is even for every $`i\in n`$, and $`2h\le|l(i)-l(j)|`$ (in $`\mathbb R`$) for all $`i,j\in n`$ with $`\varepsilon(i)\ne\varepsilon(j)`$. If $`l`$ has gap $`h`$, then its pointwise negation $`-l`$ has gap $`h`$ for the same signs.

## Proof

We check the three conditions in the definition of [having gap](../definitions/grh_hc_param_has_gap.md) $`h`$ for $`-l`$. Negation is injective, so $`-l`$ is injective because $`l`$ is. For every $`i\in n`$,

```math
(-l)(i)+|n|-1=-\bigl(l(i)+|n|-1\bigr)+2\bigl(|n|-1\bigr),
```

which is even because $`l(i)+|n|-1`$ is even. Finally, for all $`i,j\in n`$ we have $`|(-l)(i)-(-l)(j)|=|l(i)-l(j)|`$, so the inequality $`2h\le|l(i)-l(j)|`$ for $`\varepsilon(i)\ne\varepsilon(j)`$ carries over unchanged.

## Formalization

```lean
lemma HCParam.HasGap.neg : (-l).HasGap h :=
```
