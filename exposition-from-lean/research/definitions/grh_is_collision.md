---
type: definition
title: "Collision of infinite places outside an excluded set"
status: draft
depends_on: [grh_tops, grh_data_place_of_int]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.IsCollision"
  module: "New.Curve.LiveSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/LiveSum.lean"
  lines: "61-62"
  statement_hash: "aed0c16ab8eb"
  proof_hash: "b01f03a35e25"
---

## Statement

Let $`P`$ be a parameter record and $`D`$ admissible data for $`P`$. Write $`d`$ for the prime of $`P`$, $`N_1=N_1(s)`$ with $`s`$ the exponent of $`D`$, and let $`\Phi_D`$ be the group of infinite places of the field $`E`$ attached to $`D`$, identified with $`(\mathbb Z/N_1\mathbb Z)^\times`$. Let $`\mathrm{Tops}`$ be the finite set of [places whose unit classes reduce](grh_tops.md) to $`1`$ modulo $`N_0`$, where $`N_0`$ is the base cyclotomic parameter of $`P`$. For an integer $`\nu`$, let $`\sigma_\nu`$ be the [place corresponding to its residue class](grh_data_place_of_int.md) modulo $`N_1`$ if that class is a unit, and the identity place otherwise.

For $`p\in\mathbb N`$, a finite subset $`\mathrm{ev}\subseteq\Phi_D`$, a place $`\tau\in\Phi_D`$, and $`e\in\mathbb N`$, we say that $`(p,e)`$ gives a collision at $`\tau`$ outside $`\mathrm{ev}`$ (or that $`(p,e)`$ collides at $`\tau`$ outside $`\mathrm{ev}`$) exactly when

```math
\bigl(e>0\ \land\ (e\text{ is odd}\ \lor\ p=d)\bigr)
\ \land\ \tau\in \mathrm{Tops}\setminus\mathrm{ev}
\ \land\ \sigma_{-(p^e)}\,\tau\in \mathrm{Tops}\setminus\mathrm{ev}.
```

The index $`-(p^e)`$ is taken in $`\mathbb Z`$, and the product of places is taken in $`\Phi_D`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/LiveSum.lean#L61-L62)

```lean
/-- A collision outside ev: e ≥ 1, e is odd or p = d, and both τ and its product with the place
named by −p^e are tops not in ev. -/
def IsCollision ev τ e := (0 < e ∧ (Odd e ∨ p = P.d)) ∧ τ ∈ D.tops \ ev ∧
  D.placeOfInt (-p ^ e) * τ ∈ D.tops \ ev
```
