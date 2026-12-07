---
type: lemma
title: "Pushforward of additive Haar measure under a group action"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "map_smul_eq_inv_distribHaarChar_smul"
  module: "Lib.General.Measure.HaarModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Measure/HaarModulus.lean"
  lines: "62-64"
---

## Statement

Let $`A`$ be a locally compact Polish abelian topological group with its Borel $`\sigma`$-algebra, let $`\nu`$ be an additive Haar measure on $`A`$, and let $`G`$ be a group acting on $`A`$ by continuous additive automorphisms. Then for every $`a \in G`$, the pushforward of $`\nu`$ under the action $`x \mapsto a \cdot x`$ satisfies

```math
(a \cdot \text{--})_* \nu = \mathrm{distribHaarChar}_A(a)^{-1} \cdot \nu,
```

where $`\mathrm{distribHaarChar}_A(a) \in \mathbb{R}_{> 0}`$ is the distributive Haar modulus of $`a`$ on $`A`$.

## Proof

For any measurable set $`S \subseteq A`$, the preimage of $`S`$ under $`x \mapsto a \cdot x`$ is $`a^{-1} \cdot S`$. By the defining scaling property of the distributive Haar character, $`\nu(a^{-1} \cdot S) = \mathrm{distribHaarChar}_A(a^{-1})\,\nu(S) = \mathrm{distribHaarChar}_A(a)^{-1}\,\nu(S)`$, which gives the equality of measures.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Measure/HaarModulus.lean#L62-L64)

```lean
lemma map_smul_eq_inv_distribHaarChar_smul (a : G) : ν.map (a • ·) =
  ENNReal.ofReal (distribHaarChar A a)⁻¹ • ν := ext (by
  simp_all [coe_nnreal_eq, measurable_const_smul, preimage_smul, ← distribHaarChar_mul])
```
