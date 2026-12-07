---
type: definition
title: "Chosen embedding of the $p$-adic integers modulo $p^m$ into the units of $\\overline{\\mathbb Q}_p$"
status: draft
depends_on: [grh_discrete_units, grh_root_pow_hom]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "zmodPowToUnits"
  module: "Lib.PadicHodge.Limit.HodgeTateProjectors"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Limit/HodgeTateProjectors.lean"
  lines: "37-38"
  statement_hash: "d58f1dc4e0dd"
  proof_hash: "067daaab0ade"
---

## Statement

Let $`p`$ be prime and let $`m\in\mathbb N`$. Put $`N=p^m`$ and let $`U=(\overline{\mathbb Q}_p)^\times`$ be [written additively](grh_discrete_units.md) and given the discrete topology. In $`U`$, addition denotes multiplication of units, $`0`$ denotes the unit $`1`$, and $`Ny`$ denotes the $`N`$th power of the underlying unit. We write $`a\mapsto\zeta_{p^m}^{a}`$ for the additive homomorphism $`\mathbb Z_p/p^m\mathbb Z_p\to U`$ defined below, writing its values as units.

Let $`r_m\colon\mathbb Z_p\to\mathbb Z/N\mathbb Z`$ be the reduction ring homomorphism. Its kernel is $`p^m\mathbb Z_p`$, so it induces a quotient ring homomorphism $`\bar r_m`$ with $`\bar r_m([a])=r_m(a)`$. Let $`k\mapsto\zeta_N^{k}`$ be the [chosen homomorphism](grh_root_pow_hom.md) $`\mathbb Z/N\mathbb Z\to U`$ for $`\overline{\mathbb Q}_p`$ and $`N`$. This chosen homomorphism is injective and has image $`\{y\in U:Ny=0\}`$, the group of $`N`$th roots of unity. The defining formula is

```math
\zeta_{p^m}^{[a]}=\zeta_N^{\bar r_m([a])}=\zeta_N^{r_m(a)}\qquad(a\in\mathbb Z_p).
```

The composition uses the underlying additive homomorphism of $`\bar r_m`$. It is injective because $`\bar r_m`$ and $`k\mapsto\zeta_N^{k}`$ are injective. For $`m=0`$, the source is the one-element quotient and its sole element maps to the unit $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Limit/HodgeTateProjectors.lean#L37-L38)

```lean
/-- A chosen injective homomorphism from Z_p/p^m to the multiplicative group of Q̄_p, written
additively. -/
def zmodPowToUnits m : QuotSpan (p ^ m : ℤ_[p]) →+ DiscreteUnits (PadicAlgCl p) := (rootPowHom
  ..).1.comp (Ideal.Quotient.lift _ (toZModPow m) (by simp [← ker_toZModPow])).toAddMonoidHom
```
