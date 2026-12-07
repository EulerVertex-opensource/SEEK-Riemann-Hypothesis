---
type: definition
title: "A chosen field isomorphism between the complex numbers and an algebraic closure of the ℓ-adic numbers"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "PadicIso"
  module: "Lib.General.Algebra.AdicRingHomExt"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/AdicRingHomExt.lean"
  lines: "82-84"
  statement_hash: "c1d9d8f0eea4"
  proof_hash: "4d7c6ff2ff21"
---

## Statement

Let $`\ell`$ be a prime number, and let $`\overline{\mathbb Q}_\ell`$ be the fixed algebraic closure of $`\mathbb Q_\ell`$. We write $`\iota_\ell`$ for a chosen ring isomorphism

```math
\iota_\ell : \mathbb{C} \xrightarrow{\sim} \overline{\mathbb{Q}}_\ell .
```

Here $`\iota_\ell`$ is a bijective map that preserves $`+`$, $`\cdot`$, $`0`$ and $`1`$. It is not required to be continuous or to be an algebra map. The datum consists of $`\iota_\ell`$ alone.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/AdicRingHomExt.lean#L82-L84)

```lean
class PadicIso (ℓ : outParam ℕ) [Fact ℓ.Prime] where ιℓ : ℂ ≃+* PadicAlgCl ℓ

export PadicIso (ιℓ)
```
