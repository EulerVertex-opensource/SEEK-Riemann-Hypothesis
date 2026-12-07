---
type: lemma
title: "Continuous compactly supported functions are integrable for measures finite on compacts"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "HasCompactSupport.integrable"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "75-76"
---

## Statement

Let $`X`$ be a topological space with a measurable space structure in which open sets are measurable (`OpensMeasurableSpace`), let $`\nu`$ be a measure on $`X`$ that is finite on compact sets (`IsFiniteMeasureOnCompacts`), let $`E`$ be a normed additive commutative group, and let $`f : X \to E`$ be a continuous function with compact support. Then $`f`$ is $`\nu`$-integrable.

## Proof

Immediate from the standard integrability theorem for continuous compactly supported functions with respect to measures finite on compact sets (`Continuous.integrable_of_hasCompactSupport`).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L75-L76)

```lean
lemma HasCompactSupport.integrable (k : HasCompactSupport f) (c : Continuous f := by fun_prop) :
    Integrable f ν := c.integrable_of_hasCompactSupport k
```
