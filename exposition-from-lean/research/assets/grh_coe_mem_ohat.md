---
type: lemma
title: "The diagonal finite adele of an algebraic integer is integral at every finite place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_af]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "coe_mem_Ô"
  module: "Lib.Adelic.Adeles.AdeleTopology"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/AdeleTopology.lean"
  lines: "81-81"
---

## Statement

Let $`E`$ be a number field and let $`a \in \mathcal{O}_E`$ be an algebraic integer. Then the diagonal image of $`a`$ in the [finite adele ring](../definitions/grh_af.md) $`\mathbb{A}_{E,f}`$ lies in the subring $`\widehat{\mathcal{O}}_E`$ of everywhere-integral finite adeles.

## Proof

An element of $`E`$ maps into $`\widehat{\mathcal{O}}_E`$ under the diagonal embedding if and only if it is integral over $`\mathbb{Z}`$. Since $`a \in \mathcal{O}_E`$ is integral over $`\mathbb{Z}`$ by definition, its diagonal image belongs to $`\widehat{\mathcal{O}}_E`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/AdeleTopology.lean#L81-L81)

```lean
lemma coe_mem_Ô (a : 𝓞 E) : ↑a ∈ Ô E := by simpa using! a.2
```
