---
type: lemma
title: "Monotonicity of the height bound"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_prime_padic_iso, grh_height_le]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "HeightLe.mono"
  module: "New.Heights.Heights"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Heights/Heights.lean"
  lines: "34-37"
  statement_hash: "440d25d5a4e026d240135c799055f946976753e89ab19efc46cfb249ea217982"
  proof_hash: "e584c296a24abeb529eca069bd3a52f04b7c51053fe998f756956682225ca802"
---

## Statement

Let $`\mathcal I`$ be the [set of pairs](../definitions/grh_prime_padic_iso.md) $`(\ell,\iota)`$ of a prime $`\ell`$ and a field isomorphism $`\iota\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_\ell`$, with the $`\ell`$-adic absolute value on $`\overline{\mathbb Q}_\ell`$. Let $`c,c'\in\mathbb R`$ and $`y,y'\colon\mathcal I\to\mathbb C`$. Recall that $`y`$ [has height at most](../definitions/grh_height_le.md) $`c`$ if there are $`H\in\mathbb C\setminus\{0\}`$, $`\alpha\in\mathbb R`$ and $`e\colon\mathbb N\to\mathbb R`$ such that $`|\sigma(H)|\le\exp(\alpha)`$ for every field automorphism $`\sigma`$ of $`\mathbb C`$, $`|\iota(H\,y(\ell,\iota))|_\ell\le\exp(e(\ell))`$ for every $`(\ell,\iota)\in\mathcal I`$, and
```math
\alpha+\sum_{\substack{\ell< M\\ \ell\text{ prime}}}e(\ell)\le c
```
for all sufficiently large $`M\in\mathbb N`$. If $`y`$ has height at most $`c`$, $`c\le c'`$, and $`|\iota(y'(\ell,\iota))|_\ell\le|\iota(y(\ell,\iota))|_\ell`$ for every $`(\ell,\iota)\in\mathcal I`$, then $`y'`$ has height at most $`c'`$.

## Proof

The witnesses $`H,\alpha,e`$ for $`y`$ also serve for $`y'`$. The conditions on $`H`$ and $`\alpha`$ are unchanged. For $`(\ell,\iota)\in\mathcal I`$, multiplicativity of $`\iota`$ and of the $`\ell`$-adic absolute value gives $`|\iota(H\,y'(\ell,\iota))|_\ell=|\iota(H)|_\ell\,|\iota(y'(\ell,\iota))|_\ell\le|\iota(H\,y(\ell,\iota))|_\ell\le\exp(e(\ell))`$. Finally, $`\alpha+\sum_{\ell< M}e(\ell)\le c\le c'`$ for all sufficiently large $`M`$.

## Formalization

```lean
lemma HeightLe.mono (h : HeightLe c y) (hc : c ≤ c') (hy : ∀ ι :
  PrimePadicIso, ‖ι.2 (y' ι)‖ ≤ ‖ι.2 (y ι)‖) : HeightLe c' y' :=
```
