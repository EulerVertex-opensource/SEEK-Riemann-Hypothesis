---
type: lemma
title: "Continuity of the unit-or-one map at a unit"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_unit_or_one]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "continuousAt_unitOrOne"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "78-79"
---

## Statement

Let $`A`$ be a monoid equipped with a topology, and assume that the units inclusion $`j : A^\times \hookrightarrow A`$ is an open embedding. Then for every $`c \in A^\times`$, the [unit-or-one map](../definitions/grh_unit_or_one.md) $`\mathrm{unitOrOne} : A \to A^\times`$ is continuous at $`j(c)`$.

## Proof

Because $`j`$ is an open embedding, continuity of $`\mathrm{unitOrOne}`$ at $`j(c)`$ is equivalent to continuity of $`\mathrm{unitOrOne} \circ j`$ at $`c`$. By the unit case in the definition of $`\mathrm{unitOrOne}`$, this composite is the identity on $`A^\times`$, so it is continuous at $`c`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L78-L79)

```lean
lemma continuousAt_unitOrOne [TopologicalSpace A] [h : IsOpenUnits A] :
  ContinuousAt unitOrOne c.1 := h.1.continuousAt_iff.1 (by convert continuousAt_id; aesop)
```
