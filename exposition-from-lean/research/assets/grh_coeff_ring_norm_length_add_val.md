---
type: lemma
title: "Agreement of the normalized discrete valuation and the logarithmic valuation"
status: draft
source:
  kind: note
depends_on: [grh_coeff_ring_norm_le_one]
uses_definitions: [grh_coeff_ring, grh_norm_length, grh_ell_val]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "CoeffRing.normLength_addVal"
  module: "Lib.General.NumberTheory.Valuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/Valuation.lean"
  lines: "57-60"
---

## Statement

Let $`\ell`$ be a prime, let $`O \in \mathrm{CoeffRing}(\ell)`$ be a [coefficient ring](../definitions/grh_coeff_ring.md) (which is a discrete valuation ring), and let $`x \in O`$. Then the [normalized length](../definitions/grh_norm_length.md) of the discrete additive valuation $`\mathrm{addVal}_O(x) \in \mathbb{N}_\infty`$ agrees with the [logarithmic](../definitions/grh_ell_val.md) $`\ell`$-adic valuation of $`x`$ in $`\overline{\mathbb{Q}}_\ell`$:

```math
O.\mathrm{normLength}(\mathrm{addVal}_O(x)) = \mathrm{ellVal}(x).
```

## Proof

Let $`\varpi \in O`$ be the chosen uniformizer (irreducible element) used in the definition of $`O.\mathrm{normLength}`$. If $`x = 0`$, both sides equal $`\infty`$. Otherwise, since $`O`$ is a discrete valuation ring, we may write $`x = u \varpi^n`$ for a unit $`u \in O^\times`$ and $`n \in \mathbb{N}`$. Then $`\mathrm{addVal}_O(x) = n`$ and $`\|u\| = 1`$, so $`\|x\| = \|\varpi\|^n`$. Both $`x`$ and $`\varpi`$ are nonzero, so their norms are positive. Since both belong to $`O`$, their norms are at most one by the [norm bound for elements of a coefficient ring](grh_coeff_ring_norm_le_one.md). As $`\ell>1`$, both $`-\log_\ell\|x\|`$ and $`-\log_\ell\|\varpi\|`$ are nonnegative. Thus the maximum with zero in each definition equals the corresponding negative logarithm, giving

```math
\mathrm{ellVal}(x) = -\log_\ell(\|\varpi\|^n) = n \cdot (-\log_\ell \|\varpi\|) = O.\mathrm{normLength}(n).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/Valuation.lean#L57-L60)

```lean
@[simp] lemma normLength_addVal : O.normLength (addVal O x) = ellVal x.1 := by
  have i := (exists_irreducible O).choose_spec
  obtain rfl | ⟨n, u, rfl⟩ := (eq_or_ne x 0).imp_right (eq_unit_mul_pow_irreducible · i) <;>
    simp_all [← mul_neg, i.ne_zero, (isUnit_iff_norm_eq_one _).1] <;> rfl
```
