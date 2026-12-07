---
type: lemma
title: "Every invertible finite adelic matrix has a saturating matrix"
status: draft
source:
  kind: note
depends_on: [grh_is_valuation_pair_ohat, grh_gap_exists_is_primitive_matrix_mul]
uses_definitions: [grh_sat]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Sat.exists_saturating"
  module: "Lib.Weil.Construction.FiniteMultiplier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteMultiplier.lean"
  lines: "45-48"
---

## Statement

Let $`E`$ be a number field and $`\iota`$ a finite index set. Write $`\widehat{\mathcal O}_E\subseteq\mathbb A_{E,f}`$ for the integral finite adeles. Then for every $`g\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$ there is $`u\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$ that [saturates](../definitions/grh_sat.md) $`g`$ relative to $`M_\iota(\widehat{\mathcal O}_E)`$: both $`u`$ and $`gu`$ have entries in $`\widehat{\mathcal O}_E`$, and there are $`\ell,m\in M_\iota(\widehat{\mathcal O}_E)`$ with

```math
u^{-1}=\ell+m\,g.
```

## Proof

Write $`A=\mathbb A_{E,f}`$ and $`R=\widehat{\mathcal O}_E`$; by [the valuation pair property of the integral finite adeles](grh_is_valuation_pair_ohat.md), $`R\subseteq A`$ is a valuation pair. Let $`X`$ be the $`(\iota\sqcup\iota)\times\iota`$ matrix over $`A`$ with blocks $`I`$ and $`g`$ stacked vertically. It has the left inverse $`(I\ \ 0)`$ over $`A`$. By [primitive column reduction over a valuation pair](grh_gap_exists_is_primitive_matrix_mul.md), with weight zero, there is $`u\in\mathrm{GL}_\iota(A)`$ such that $`Xu`$ is primitive relative to $`R`$: its entries lie in $`R`$, and there is a matrix $`L`$ over $`R`$ with $`L(Xu)=I`$. The two blocks of $`Xu`$ are $`u`$ and $`gu`$, so both have entries in $`R`$. Writing $`L=(\ell\ \ m)`$ in blocks, with $`\ell,m\in M_\iota(R)`$,

```math
I=L(Xu)=\ell u+m\,gu=(\ell+mg)\,u,
```

so $`u^{-1}=\ell+mg`$. Thus $`u`$ [saturates](../definitions/grh_sat.md) $`g`$ relative to $`M_\iota(\widehat{\mathcal O}_E)`$.

## Formalization

```lean
lemma Sat.exists_saturating : ∃ u, Sat (Ô E).matrix g u :=
```
