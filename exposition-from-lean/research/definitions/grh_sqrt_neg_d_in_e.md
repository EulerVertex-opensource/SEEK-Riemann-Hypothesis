---
type: definition
title: "The element √−d in the ring of integers of E"
status: draft
depends_on: [grh_parameters_2, grh_parameters_e]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.sqrtNegDInE"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "271-271"
  statement_hash: "12cce88ba382"
  proof_hash: "43e5641cc4f4"
uses_definitions: []
---

## Statement

**Description.** For a [parameter record](grh_parameters_2.md) $`P`$ and a natural number $`s`$, we write $`\sqrt{-d}\in\mathcal O_E`$ for the image of the integer $`\sqrt{-d} = 2c_0 - 1`$ of the quadratic field $`K`$ under the inclusion of the ring of integers of $`K`$ into the ring of integers of $`E = E(P,s)`$.

**Definition.** Let $`P`$ be a parameter record with prime $`d`$. Assume $`d \equiv 3 \pmod 4`$; this holds for every parameter record. Let $`K = \mathbb{Q}(\sqrt{-d}) \subset \mathbb{C}`$ be the quadratic subfield $`\mathbb{Q}(i\sqrt{d})`$ of $`\mathbb{C}`$. Here $`c_0 = (1+\sqrt{-d})/2`$. Let $`s \in \mathbb{N}`$, and let $`E = E(P,s)`$ be the [cyclotomic extension](grh_parameters_e.md) of $`K`$, a number field and a $`K`$-algebra. Write $`\mathcal{O}_E`$ for the ring of integers of $`E`$.

The quadratic integer $`\sqrt{-d} = 2c_0 - 1`$ lies in $`\mathcal{O}_K`$. It is defined for $`d \equiv 3 \pmod 4`$. Define

```math
\sqrt{-d} := \iota_{\mathcal{O}_E/\mathcal{O}_K}\big(\sqrt{-d}\big) \in \mathcal{O}_E.
```

Here $`\iota_{\mathcal{O}_E/\mathcal{O}_K}`$ is the structure map of the $`\mathcal{O}_K`$-algebra $`\mathcal{O}_E`$, applied to the element $`\sqrt{-d}\in\mathcal O_K`$; elsewhere this map is left silent.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L271-L271)

```lean
def sqrtNegDInE P s := algebraMap _ (𝓞 (E P s)) (sqrtNegDInt P.d)
```
