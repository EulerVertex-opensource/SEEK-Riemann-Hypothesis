---
type: lemma
title: "finite-measure instance for the quotient measure"
status: draft
source:
  kind: note
depends_on: [grh_lintegral_encard_ne_top]
uses_definitions: [grh_space_2, grh_space_quot_measure, grh_g, grh_cm_type_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Space.isFiniteMeasure_quotMeasure"
  module: "Lib.Adelic.Reduction.Defs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/Defs.lean"
  lines: "129-131"
---

## Statement

Let $`E`$ be a number field equipped with a chosen [CM type](../definitions/grh_cm_type_2.md), let $`n`$ be a finite index set, and let $`s\colon n\to\{\pm1\}`$. Let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$. The [quotient measure](../definitions/grh_space_quot_measure.md) $`V.\mathrm{quotMeasure}`$ has finite total mass on the [adelic unitary group](../definitions/grh_g.md) $`G(E,s)`$.

## Proof

Apply the [finiteness lemma for the quotient integral of an adelic matrix count](../assets/grh_lintegral_encard_ne_top.md) with the empty column index set $`t=\varnothing`$ and with $`\Omega`$ the full space of adelic $`n\times 0`$ matrices, which is a compact singleton. The rank condition is $`2\cdot 0<|n|`$ whenever $`n`$ is nonempty. For each $`g\in G(E,s)`$, the unique rational $`n\times 0`$ matrix over $`E`$ is counted because its adelic transform lies in $`\Omega`$. Thus the count is identically $`1`$, and its finite integral is the total mass of $`V.\mathrm{quotMeasure}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/Defs.lean#L129-L131)

```lean
instance isFiniteMeasure_quotMeasure : IsFiniteMeasure V.quotMeasure :=
  ⟨by simpa [ENat.card, Cardinal.mk_eq_one]
  using (V.lintegral_encard_ne_top (t := Empty) isCompact_univ (by simp [card_pos_iff])).lt_top⟩
```
