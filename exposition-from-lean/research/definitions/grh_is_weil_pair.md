---
type: definition
title: "Weil pairs of a local Galois element and Frobenius degree"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "IsWeilPair"
  module: "Lib.PadicHodge.Crystalline.Defs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/Defs.lean"
  lines: "60-60"
---

## Statement

Let $`p`$ be a prime, let $`s \in G_p = \mathrm{Gal}(\overline{\mathbb{Q}}_p / \mathbb{Q}_p)`$, and let $`m \in \mathbb{N}`$. We say that $`(s, m)`$ is a *Weil pair* ($`\mathrm{IsWeilPair}(s, m)`$) if $`s^{-1}`$ acts on the residue field of $`\mathcal{O}_{\overline{\mathbb{Q}}_p}`$ as the $`p^m`$-th power Frobenius map $`x \mapsto x^{p^m}`$ (equivalently, $`s`$ acts on the residue field as $`x \mapsto x^{1/p^m}`$; in particular, $`m = 0`$ means $`s`$ lies in the inertia group).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/Defs.lean#L60-L60)

```lean
def IsWeilPair (s : Gp p) m := IsFrob (intQpBar p) (p ^ m) s⁻¹
```
