---
type: definition
title: "The Frobenius–Galois monoid ℕ × G_p acting as φ^n g"
status: draft
depends_on: [grh_the_prime]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "FrobGal"
  module: "Lib.PadicHodge.PeriodRings.Ainf"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/PeriodRings/Ainf.lean"
  lines: "24-24"
  statement_hash: "1c0772b68c73"
  proof_hash: "7b4f31fc2dda"
uses_definitions: []
---

## Statement

Let $`p`$ be [the fixed prime](grh_the_prime.md). Let $`\varphi^{\mathbb N}=\{\varphi^n: n\in\mathbb N\}`$ be the natural numbers with addition written multiplicatively, so that it is the free monoid on one generator $`\varphi`$; its element corresponding to $`n`$ represents the $`n`$-th power $`\varphi^n`$ of a Frobenius $`\varphi`$. Let $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ be the absolute Galois group of $`\mathbb Q_p`$, where $`\overline{\mathbb Q}_p`$ is a fixed algebraic closure of $`\mathbb Q_p`$. We write $`\varphi^{\mathbb N}\times G_p`$ for the product of these two monoids, with componentwise multiplication. On period rings with a Frobenius $`\varphi`$, the pair $`(\varphi^n,g)`$ is meant to act as $`\varphi^n g`$. The definition gives only the monoid $`\varphi^{\mathbb N}\times G_p`$; it does not define an action on any period ring.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/PeriodRings/Ainf.lean#L24-L24)

```lean
/-- The monoid ℕ × G_p, with G_p the absolute Galois group of Q_p; on the period rings with a
Frobenius φ, the pair (n, g) acts as φ^n g. -/
abbrev FrobGal := Multiplicative ℕ × Gp p
```
