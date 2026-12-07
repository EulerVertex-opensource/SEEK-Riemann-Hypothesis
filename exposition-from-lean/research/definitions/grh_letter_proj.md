---
type: definition
title: "Letter projection on the Witt vector scalar extension of a jump lattice"
status: draft
depends_on: [grh_letter_op, grh_kummer_chart_letter, grh_jump_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.letterProj"
  module: "Lib.PadicHodge.WachGamma.KisinModuleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/KisinModuleDefs.lean"
  lines: "280-280"
  statement_hash: "d50e8887ed0d"
  proof_hash: "40aaa05e3d46"
uses_definitions: []
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and fix a Kummer chart $`k`$ for $`\Gamma`$. Write $`f`$ for its positive integer parameter. The set of [letters](grh_kummer_chart_letter.md) of $`k`$ is $`\mathbb F_{p^f}^\times`$, with $`\mathbb F_{p^f}`$ realized inside the tilt $`\mathcal O^\flat`$ of the ring of integers of $`\mathbb C_p`$. Put $`q=|\mathbb F_{p^f}^\times|=p^f-1`$.

Fix a coefficient object $`O`$ for $`k`$, whose coefficient ring is a commutative $`\mathbb Z_p`$-algebra that is a characteristic-zero discrete valuation ring, finite free over $`\mathbb Z_p`$, with finite quotient $`O/I`$ for every nonzero ideal $`I`$ of $`O`$, and whose chosen element $`\zeta\in O`$ satisfies $`\zeta^q=1`$. Let $`L`$ be a [jump lattice](grh_jump_lattice.md) over $`O`$. Write $`T`$ for its underlying finite free $`O`$-module with its compatible $`\mathbb Z_p`$-module structure. Let $`W=W(C^\flat)`$ be the ring of $`p`$-typical Witt vectors of $`C^\flat=\mathrm{Frac}(\mathcal O^\flat)`$, and set $`M=W\otimes_{\mathbb Z_p}T`$, with $`W`$ acting on the left tensor factor.

For each $`i\in\mathbb F_{p^f}^\times`$, let $`[i]\in W`$ be the image of its Teichmüller lift in the chart ring $`S\subseteq A_{\inf}`$ under the map $`S\to A_{\inf}\to W`$. The [letter endomorphism](grh_letter_op.md) $`[i]^{-1}\zeta`$ is $`[i]^{-1}`$ times the scalar extension of multiplication by $`\zeta`$ on $`T`$. On pure tensors it acts by
```math
([i]^{-1}\zeta)(w\otimes t)=[i^{-1}]w\otimes(\zeta t).
```
The letter projection is the $`W`$-linear endomorphism $`\mathrm{pr}_i`$ of $`M`$ defined by
```math
\mathrm{pr}_i=(q\cdot 1_{\mathbb Z_p})^{-1}\cdot\sum_{n=0}^{q-1}([i]^{-1}\zeta)^n.
```
The inverse of $`q\cdot 1_{\mathbb Z_p}`$ is taken in $`\mathbb Z_p`$, where it is a unit since $`p\nmid q`$, and acts through the algebra map $`\mathbb Z_p\to W`$. The powers are taken under composition, with $`([i]^{-1}\zeta)^0=\mathrm{id}_M`$. For $`q=1`$ the formula gives $`\mathrm{id}_M`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/KisinModuleDefs.lean#L280-L280)

```lean
/-- The endomorphism q⁻¹ Σ_{n<q} (ω(i)⁻¹ζ)^n of W(C^♭) ⊗ L, q = p^f − 1; it projects to the
letter i when ζ^q = 1. -/
def letterProj := ⅟(card Letter : ℤ_[p]) • ∑ n ∈ .range (card Letter), L.letterOp i ^ n
```
