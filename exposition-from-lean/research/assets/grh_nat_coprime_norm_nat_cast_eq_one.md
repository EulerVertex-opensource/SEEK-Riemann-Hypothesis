---
type: lemma
title: "Norm one for natural numbers coprime to $p$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_padic_field]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Nat.Coprime.norm_natCast_eq_one"
  module: "Lib.General.Algebra.AdicRingHomExt"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/AdicRingHomExt.lean"
  lines: "102-103"
---

## Statement

Let $`p`$ be a prime number, $`n \in \mathbb{N}`$ a natural number coprime to $`p`$, and $`F`$ a normed field equipped with a $`p`$-adic [field structure](../definitions/grh_padic_field.md) over $`\mathbb{Q}_p`$. Then $`\|n\|_F = 1`$.

## Proof

Since $`F`$ is a $`p`$-adic field over $`\mathbb{Q}_p`$, the algebra map $`\mathbb{Q}_p \to F`$ is isometric, so $`\|n\|_F = \|n\|_{\mathbb{Q}_p}`$. Because $`\gcd(p, n) = 1`$, the $`p`$-adic norm of $`n`$ in $`\mathbb{Q}_p`$ equals $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/AdicRingHomExt.lean#L102-L103)

```lean
lemma Nat.Coprime.norm_natCast_eq_one (h : p.Coprime n) F [NormedField F] [PadicField F p] :
    ‖(n : F)‖ = 1 := mod_cast (norm_algebraMap' ..).trans (norm_natCast_eq_one_iff.2 h)
```
