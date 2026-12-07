---
type: lemma
title: "Tame local characters have absolute value one on integral units"
status: draft
source:
  kind: note
depends_on: [grh_is_integral_unit_iff_is_unit]
uses_definitions: [grh_semilocal_field]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "TameLocalChar.norm_eq_one"
  module: "Lib.Weil.GaussSum.ShearInvariance"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/GaussSum/ShearInvariance.lean"
  lines: "27-29"
---

## Statement

Let $`F`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with distinguished subring $`O`$ and distinguished element $`\varpi \in O`$. Let $`\chi : F \to \mathbb{C}`$ be a multiplicative character that is tame; its residue datum specifies a finite commutative ring $`R`$, a surjective ring homomorphism $`\pi : O \to R`$ with kernel $`\varpi O`$, and a primitive multiplicative character $`\eta : R \to \mathbb{C}`$. Primitivity means that for every nonzero $`a \in R`$ there is a $`c \in R`$ such that $`\eta(1+ca) \notin \{0,1\}`$. For each $`x \in O`$, the value $`\eta(\pi(x))`$ equals $`\chi(x)^{-1}`$ if $`x`$ is a unit of $`O`$ and equals $`0`$ otherwise.

For every integral unit $`t \in F`$ ($`\mathrm{IsIntegralUnit}(t)`$), we have $`|\chi(t)| = 1`$.

## Proof

By [the characterization of integral units](../assets/grh_is_integral_unit_iff_is_unit.md), $`t`$ is a unit of $`O`$, so its image under the reduction map to the finite residue ring is a unit of a finite ring and hence has finite multiplicative order. Therefore its value under the residue character—which equals $`\chi(t)^{-1}`$ by the defining identity for the residue character—is a root of unity, so $`|\chi(t)^{-1}| = 1`$ and hence $`|\chi(t)| = 1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/GaussSum/ShearInvariance.lean#L27-L29)

```lean
lemma TameLocalChar.norm_eq_one {t} (u : IsIntegralUnit t) : ‖χ
  t‖ = 1 := by simpa [← h.resChar_spec.2, invOnUnits, u] using (h.resChar.isOfFinOrder
  (((@isIntegralUnit_iff_isUnit _ _ ⟨t, u.1⟩).1 u).map h.reduction).isOfFinOrder).norm_eq_one
```
