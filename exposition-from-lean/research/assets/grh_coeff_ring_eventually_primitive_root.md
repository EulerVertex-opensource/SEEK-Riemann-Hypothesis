---
type: lemma
title: "Primitive roots of unity in all sufficiently large coefficient rings"
status: draft
source:
  kind: note
depends_on: [grh_coeff_ring_eventually_mem]
uses_definitions: [grh_coeff_ring]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "CoeffRing.eventually_primitiveRoot"
  module: "Lib.General.NumberTheory.Valuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/Valuation.lean"
  lines: "67-69"
---

## Statement

Let $`\ell`$ be a prime and let $`k \in \mathbb{N}`$ be nonzero. Then eventually along the directed set of [coefficient rings](../definitions/grh_coeff_ring.md) $`O \in \mathrm{CoeffRing}(\ell)`$, there exists a primitive $`k`$-th root of unity $`\zeta \in O`$.

## Proof

Since $`\overline{\mathbb{Q}}_\ell`$ is algebraically closed of characteristic $`0`$, it contains a primitive $`k`$-th root of unity $`\zeta \in \overline{\mathbb{Q}}_\ell`$. Because $`\zeta`$ has finite multiplicative order, $`\|\zeta\| = 1 \le 1`$. By [eventual membership of integral elements in coefficient rings](../assets/grh_coeff_ring_eventually_mem.md), $`\zeta \in O`$ for all sufficiently large $`O \in \mathrm{CoeffRing}(\ell)`$, and as a subring element $`\zeta`$ remains a primitive $`k`$-th root of unity in $`O`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/Valuation.lean#L67-L69)

```lean
lemma eventually_primitiveRoot [NeZero k] : ∀ᶠ O : CoeffRing ℓ in .atTop, ∃ ζ :
    ↑O, IsPrimitiveRoot ζ k := HasEnoughRootsOfUnity.prim.elim fun _ h ↦ (eventually_mem
    (h.isOfFinOrder out).norm_eq_one.le).mono fun _ ↦ (⟨⟨_, ·⟩, .coe_submonoidClass_iff.1 h⟩)
```
