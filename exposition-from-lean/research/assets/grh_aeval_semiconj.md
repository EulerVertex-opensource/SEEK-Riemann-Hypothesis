---
type: lemma
title: "Polynomial evaluation preserves matrix intertwining"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "aeval_semiconj"
  module: "Lib.General.LinearAlgebra.ValuedMatrix"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ValuedMatrix.lean"
  lines: "24-25"
---

## Statement

Let $`R`$ be a commutative ring, let $`m`$ and $`n`$ be finite index sets, and let $`c \in M_{m \times n}(R)`$, $`x \in M_n(R)`$, and $`y \in M_m(R)`$ satisfy $`c x = y c`$. Then for every polynomial $`q \in R[X]`$,

```math
c \cdot q(x) = q(y) \cdot c.
```

## Proof

We proceed by Horner induction on $`q \in R[X]`$ (`Polynomial.recOnHorner`). The identity is trivial for $`q = 0`$, preserved under adding a constant scalar multiple of the identity matrix, and, for a polynomial $`p`$ satisfying the induction hypothesis, preserved under multiplying by $`X`$ since $`c \cdot (p(x) x) = (c \cdot p(x)) x = (p(y) \cdot c) x = p(y) (c x) = p(y) (y c) = (p(y) y) \cdot c`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ValuedMatrix.lean#L24-L25)

```lean
lemma aeval_semiconj {y : Matrix m m R} (h : c * x = y * c) (q : R[X]) : c * aeval x q = aeval y q *
    c := by induction q using recOnHorner with simp_all [algebraMap_eq_smul_one, ← c.mul_assoc]
```
