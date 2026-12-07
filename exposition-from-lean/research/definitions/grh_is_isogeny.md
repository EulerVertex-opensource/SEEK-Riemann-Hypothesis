---
type: definition
title: "The period-pair isogeny predicate"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "PeriodPair.IsIsogeny"
  module: "Lib.CM.Sigma.SigmaFunction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/SigmaFunction.lean"
  lines: "49-50"
  statement_hash: "5171f6c651a0"
  proof_hash: "4aba565aa4a6"
---

## Statement

Let $`L`$ and $`M`$ be period pairs, let $`a\in\mathbb C`$, and let $`N\in\mathbb N`$ (including $`0`$). A period pair $`P=(\omega_1(P),\omega_2(P))`$ is an ordered pair of complex numbers linearly independent over $`\mathbb R`$. Its period lattice is $`\Lambda_P=\mathbb Z\omega_1(P)+\mathbb Z\omega_2(P)`$, and its fundamental parallelogram has area $`\mathrm{area}(P)=|\mathrm{Im}(\overline{\omega_1(P)}\,\omega_2(P))|>0`$. We say that multiplication by $`a`$ is an isogeny $`L\to M`$ of degree $`N`$ if both of the following conditions hold:

- For every $`x\in\Lambda_L`$, one has $`ax\in\Lambda_M`$.
- In $`\mathbb C`$, with the real areas and the natural number $`N`$ viewed as complex numbers,

  $`\displaystyle a\overline a\,\mathrm{area}(L)=N\,\mathrm{area}(M).`$

The definition permits $`a=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/SigmaFunction.lean#L49-L50)

```lean
/-- Multiplication by a maps the lattice of L into that of M, and aā·area(L) = N·area(M); for a
≠ 0, an isogeny of degree N. -/
@[simp] def PeriodPair.IsIsogeny M a (N : ℕ) := (∀ x ∈ L.lattice, a * x ∈ lattice M) ∧ a * conj a *
    L.area = N * M.area
```
