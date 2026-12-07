---
type: lemma
title: "Norm bound for elements of a coefficient ring"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_coeff_ring]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "CoeffRing.norm_le_one"
  module: "Lib.General.NumberTheory.StableLattice"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/StableLattice.lean"
  lines: "46-46"
---

## Statement

Let $`\ell`$ be a prime, let $`O`$ be a [coefficient ring](../definitions/grh_coeff_ring.md) (the ring of integers of a finite Galois extension of $`\mathbb{Q}_\ell`$ inside $`\overline{\mathbb{Q}}_\ell`$), and let $`x \in O`$. Then $`\|x\| \le 1`$ in $`\overline{\mathbb{Q}}_\ell`$.

## Proof

By definition of a coefficient ring, $`O`$ is contained in the valuation subring $`\{y \in \overline{\mathbb{Q}}_\ell \mid \|y\| \le 1\}`$, so every $`x \in O`$ satisfies $`\|x\| \le 1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/StableLattice.lean#L46-L46)

```lean
@[simp] lemma CoeffRing.norm_le_one : ‖x.1‖ ≤ 1 := by aesop
```
