---
type: lemma
title: "A prime avoiding the conductor product lies outside the square of a prime ideal above it"
status: draft
source:
  kind: note
depends_on: [grh_cyclo_conductor_mem_different, grh_dvd_different_ideal_of_mem_sq]
uses_definitions: [grh_parameters_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.natCast_notMem_sq"
  module: "New.Data.WeilDataOfE"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/WeilDataOfE.lean"
  lines: "94-95"
  statement_hash: "2dda87b1fa9a"
  proof_hash: "66d8fb15a9ae"
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](../definitions/grh_parameters_2.md) of natural numbers satisfying $`18480\mid N_0`$, with $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Let $`s\in\mathbb N`$, and set $`N_1=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$, where $`\lfloor\log_3 s\rfloor`$ is the floor of the base-$`3`$ logarithm for $`s\ge 1`$ and is read as $`0`$ for $`s=0`$. Let $`E`$ be the cyclotomic extension of $`\mathbb Q(i\sqrt d)`$ obtained by adjoining a primitive $`N_1`$-th root of unity, and write $`\iota\colon\mathbb N\to\mathcal O_E`$ for the canonical map into its ring of integers. Let $`p\in\mathbb N`$ be prime and let $`\mathfrak w`$ be the nonzero prime ideal of $`\mathcal O_E`$ corresponding to a finite place of $`E`$. If $`\iota(p)\in\mathfrak w`$ and $`p\nmid N_1d`$ in $`\mathbb N`$, then $`\iota(p)\notin\mathfrak w^2`$, where $`\mathfrak w^2`$ is the ideal product $`\mathfrak w\mathfrak w`$.

## Proof

Let $`\mathfrak D`$ be the different ideal of $`\mathcal O_E`$ over $`\mathbb Z`$. Suppose $`\iota(p)\in\mathfrak w^2`$. Since $`E`$ is a number field and $`p`$ is prime, [an ideal whose square contains a rational prime divides the different](grh_dvd_different_ideal_of_mem_sq.md), so $`\mathfrak w\mid\mathfrak D`$. Thus $`\mathfrak D=\mathfrak w\mathfrak a`$ for some ideal $`\mathfrak a`$ of $`\mathcal O_E`$. Every element of this product is a finite sum of products with one factor in $`\mathfrak w`$, so $`\mathfrak D\subseteq\mathfrak w`$. Since $`N_1d`$ [lies in the different](grh_cyclo_conductor_mem_different.md) of $`E/\mathbb Q`$, $`\iota(N_1d)\in\mathfrak D`$, and hence $`\iota(N_1d)\in\mathfrak w`$. For the finite place corresponding to $`\mathfrak w`$, the criterion for natural numbers in a prime ideal above $`p`$ uses $`\iota(p)\in\mathfrak w`$ to give $`\iota(n)\in\mathfrak w`$ if and only if $`p\mid n`$ for every $`n\in\mathbb N`$. Taking $`n=N_1d`$ yields $`p\mid N_1d`$, contradicting the hypothesis.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/WeilDataOfE.lean#L94-L95)

```lean
lemma natCast_notMem_sq : ↑p ∉ w.1 ^ 2 := hc ∘ (w.natCast_mem_iff_dvd hw).1 ∘
  (le_of_dvd · cycloConductor_mem_different) ∘ dvd_differentIdeal_of_mem_sq
```
