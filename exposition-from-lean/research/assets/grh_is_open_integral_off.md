---
type: lemma
title: "Openness of the subring of finite adeles integral outside a finite set"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_af, grh_fin_place, grh_integral_off]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "isOpen_integralOff"
  module: "Lib.Adelic.Adeles.FinitePlaceDensity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/FinitePlaceDensity.lean"
  lines: "34-35"
---

## Statement

Let $`E`$ be a number field and let $`S`$ be a finite set of [finite places](../definitions/grh_fin_place.md) of $`E`$. The subring $`\mathrm{integralOff}(S)`$ [↗](../definitions/grh_integral_off.md) of [finite adeles](../definitions/grh_af.md) integral at every place outside $`S`$ is open in $`\mathbb{A}_{E,f}`$.

## Proof

The everywhere-integral subring $`\widehat{\mathcal{O}}_E`$ is an open additive subgroup of $`\mathbb{A}_{E,f}`$ (`isOpen_Ô`) contained in $`\mathrm{integralOff}(S)`$. Any additive subgroup of a topological group containing an open subgroup is open (`AddSubgroup.isOpen_mono`).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/FinitePlaceDensity.lean#L34-L35)

```lean
lemma isOpen_integralOff : @IsOpen (𝔸f E) _ (integralOff S) := AddSubgroup.isOpen_mono
    (Subring.toAddSubgroup_mono (iInf_le_iInf₂ ..)) isOpen_Ô
```
