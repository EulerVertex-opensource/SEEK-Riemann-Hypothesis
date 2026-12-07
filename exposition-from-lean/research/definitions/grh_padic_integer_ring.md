---
type: definition
title: "Characteristic-zero discrete valuation ring, finite free over $\\mathbb{Z}_\\ell$, with finite quotients by nonzero ideals"
status: draft
source:
  kind: note
  location: "Appendix A, item A.31 of the paper"
depends_on: [grh_dvr]
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "PadicIntegerRing"
  module: "Lib.General.Algebra.FittingDuality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/FittingDuality.lean"
  lines: "32-33"
---

## Statement

**Description.** An $`\ell`$-adic integer ring structure on $`O`$ is the structure making a commutative ring $`O`$ into a $`\mathbb{Z}_\ell`$-algebra that is a characteristic-zero discrete valuation ring, finitely generated and free as a $`\mathbb{Z}_\ell`$-module, and all of whose quotients by nonzero ideals are finite.

**Scope and conventions.** Let $`\ell\in\mathbb{N}`$ be prime, let $`O`$ be a commutative ring, and let $`\mathbb{Z}_\ell`$ be the ring of $`\ell`$-adic integers. An $`\ell`$-adic integer ring structure includes a $`\mathbb{Z}_\ell`$-algebra structure on $`O`$, a discrete valuation ring structure on $`O`$ (that is, the conditions that $`O`$ is an integral domain and $`O`$ is a discrete valuation ring), characteristic zero for $`O`$, freeness of $`O`$ as a $`\mathbb{Z}_\ell`$-module, finite generation of $`O`$ as a $`\mathbb{Z}_\ell`$-module, and finiteness of all quotients of $`O`$ by nonzero ideals.

**Definition.** For a prime $`\ell`$ and a commutative ring $`O`$, an $`\ell`$-adic integer ring structure on $`O`$ consists of the following.

- Data: a $`\mathbb{Z}_\ell`$-algebra structure on $`O`$, with structure map $`\iota:\mathbb{Z}_\ell\to O`$.
- Properties:

  $`\displaystyle \begin{aligned} &O \text{ is an integral domain and a discrete valuation ring},\\ &\forall m,n\in\mathbb{N},\ m\cdot 1_O = n\cdot 1_O \Rightarrow m=n,\\ &\text{there exist an index set } I \text{ and a } \mathbb{Z}_\ell\text{-basis of } O \text{ indexed by } I,\\ &O \text{ is finitely generated as a } \mathbb{Z}_\ell\text{-module},\\ &\forall J\lhd O,\ J\neq 0\Rightarrow O/J \text{ is finite}. \end{aligned}`$

The upstream formalization uses the following definition.

- [Discrete valuation ring](grh_dvr.md)

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/FittingDuality.lean#L32-L33)

```lean
class PadicIntegerRing O (ℓ : outParam ℕ) [Fact ℓ.Prime] [CommRing O] extends Algebra ℤ_[ℓ] O,
  DVR O, CharZero O, Free ℤ_[ℓ] O, Module.Finite ℤ_[ℓ] O, Ring.HasFiniteQuotients O
```
