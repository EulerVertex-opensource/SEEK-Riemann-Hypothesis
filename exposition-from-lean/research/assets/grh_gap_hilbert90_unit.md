---
type: lemma
title: "Hilbert 90 for units congruent to one under a tame endomorphism"
status: draft
source:
  kind: note
depends_on: [grh_hilbert90_gl]
uses_definitions: [grh_is_tame_at_level, grh_is_profinite_ring]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsTameAtLevel.hilbert90_unit"
  module: "Lib.GaloisRep.Hilbert90.TameDescent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Hilbert90/TameDescent.lean"
  lines: "161-163"
---

## Statement

Let $`R`$ be a commutative ring, let $`\sigma\colon R\to R`$ be a unital ring endomorphism, let $`p\in\mathbb N`$, and let $`m\in R`$. Assume that $`\sigma`$ is [tame of order](../definitions/grh_is_tame_at_level.md) $`p`$ at level $`m`$, and that $`R`$ is Artinian or [profinite](../definitions/grh_is_profinite_ring.md). Let $`x\in R`$ be a unit with $`m\mid x-1`$ and

```math
\prod_{i=0}^{p-1}\sigma^i(x)=1 .
```

Then there is a unit $`g\in R^\times`$ with $`m\mid g-1`$ and $`x\,\sigma(g)=g`$. Here divisibility means membership in the principal ideal $`mR`$.

## Proof

This is the case of [Hilbert 90](grh_hilbert90_gl.md) for $`\mathrm{GL}_n`$ at level $`m`$ for a one-element index set. Write $`x-1=my`$ with $`y\in R`$, and let $`c=(x)\in\mathrm{GL}_1(R)`$, which is invertible because $`x`$ is a unit. Then $`c=I+mY`$ with $`Y=(y)`$, and $`\prod_{i=0}^{p-1}\sigma^i(c)`$ is the $`1\times1`$ matrix with entry $`\prod_{i=0}^{p-1}\sigma^i(x)=1`$. The remaining hypotheses (tameness of $`\sigma`$ of order $`p`$ at level $`m`$, and $`R`$ Artinian or profinite) are those of the present statement. Hence there are $`k\in\mathrm{GL}_1(R)`$ and $`W\in M_1(R)`$ with $`c\,\sigma(k)=k`$ and $`k=I+mW`$. The entry $`g`$ of $`k`$ is a unit of $`R`$, satisfies $`x\,\sigma(g)=g`$, and $`g-1`$ is $`m`$ times the entry of $`W`$, so $`m\mid g-1`$.

## Formalization

```lean
lemma hilbert90_unit (u : IsUnit x) (h₁ : m ∣ x - 1) (hc : ∏ i ∈ range p, (σ ^ i) x = 1) : ∃ g :
    Rˣ, m ∣ g - 1 ∧ x * σ g = g :=
```
