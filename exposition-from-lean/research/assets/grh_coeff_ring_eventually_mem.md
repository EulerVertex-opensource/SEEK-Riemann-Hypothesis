---
type: lemma
title: "Every integral element lies in all sufficiently large coefficient rings"
status: draft
source:
  kind: note
depends_on: [grh_coeff_ring_exists_mem_of_mem_adjoin]
uses_definitions: [grh_the_prime, grh_coeff_ring]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "CoeffRing.eventually_mem"
  module: "Lib.General.NumberTheory.StableLattice"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/StableLattice.lean"
  lines: "72-73"
---

## Statement

Let $`\ell`$ be a [prime](../definitions/grh_the_prime.md) and let $`x \in \overline{\mathbb{Q}}_\ell`$ satisfy $`\|x\| \le 1`$. Then eventually along the directed set of [coefficient rings](../definitions/grh_coeff_ring.md) $`O \in \mathrm{CoeffRing}(\ell)`$ (i.e., for all $`O`$ containing some $`O_0`$), we have $`x \in O`$.

## Proof

Apply the [coefficient ring existence lemma](../assets/grh_coeff_ring_exists_mem_of_mem_adjoin.md) to the singleton $`\{x\}`$ and choose a coefficient ring $`O_0`$ it supplies. The generator $`x`$ belongs to $`\mathbb{Q}_\ell(x)`$ and satisfies $`\|x\| \le 1`$ by hypothesis, so the defining property of this witness gives $`x \in O_0`$. Every coefficient ring $`O \ge O_0`$ contains $`O_0`$ and hence contains $`x`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/StableLattice.lean#L72-L73)

```lean
lemma CoeffRing.eventually_mem {x} (a : ‖x‖ ≤ 1) : ∀ᶠ O : CoeffRing ℓ in .atTop, x ∈ O.1 :=
  eventually_atTop.2 ((exists_mem_of_mem_adjoin {x}).imp (by bound))
```
