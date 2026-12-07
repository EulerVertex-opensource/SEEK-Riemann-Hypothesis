---
type: definition
title: "Marked finite places at a small nonsplit prime"
status: draft
depends_on: [grh_is_served, grh_tops, grh_is_small_nonsplit, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.IsMarked"
  module: "New.Exchange.CrudeModularData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CrudeModularData.lean"
  lines: "77-81"
  statement_hash: "03738937a172"
  proof_hash: "658878a38bec"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record and $`D`$ an [admissible data record](grh_data_2.md) over $`P`$. Write $`K=\mathbb Q(\sqrt{-d})`$ for the quadratic field of $`P`$, $`E`$ for its cyclotomic extension attached to $`D`$ at the exponent $`s`$ of $`D`$, and $`x_1`$ for the auxiliary real scale of $`D`$, the exponential of its stored logarithm $`\log x_1`$. Fix a prime $`p\in\mathbb N`$, a unital ring homomorphism $`\iota_p\colon\mathbb C\to\mathbb C_p`$, and a finite set $`\Lambda`$ of finite places of $`E`$, identified with nonzero prime ideals of $`\mathcal O_E`$.

We say that $`\Lambda`$ is marked for $`D`$ at $`p`$ if the following four conditions hold.

1. For every $`\mathfrak l\in\Lambda`$, its complex conjugate $`\overline{\mathfrak l}`$ lies outside $`\Lambda`$.
2. If $`\Lambda`$ is nonempty, then $`p`$ is [served](grh_is_served.md) for $`D`$. This means $`\chi_K(p)=-1`$, $`p`$ is congruent to neither $`1`$ nor $`-1`$ modulo the number $`m`$ of theta lifts of $`D`$, and $`o_0(p)`$ is odd and at most the least $`r\in\mathbb N`$ with $`m\le p^r`$. Here $`\chi_K(p)`$ is the Legendre symbol $`(p/d)`$, and $`o_0(p)`$ is the multiplicative order of the class modulo $`N_0`$ of the infinite place $`\sigma_{-p}`$ of $`E`$ labeled by the integer $`-p`$.
3. For every $`\mathfrak l\in\Lambda`$, there exists a top $`\tau\in\mathrm{Tops}`$ of $`D`$ whose induced finite place $`\mathfrak P_\tau`$ equals $`\mathfrak l`$. A [top](grh_tops.md) is an infinite place of $`E`$ whose class in $`(\mathbb Z/N_1(s)\mathbb Z)^\times`$ reduces to $`1`$ modulo $`N_0`$. If $`\Phi_\tau\colon E\to\mathbb C`$ is the chosen embedding over $`K`$ representing $`\tau`$, its induced place is the prime ideal

   $`\displaystyle \mathfrak P_\tau=\{a\in\mathcal O_E : \lVert\iota_p(\Phi_\tau(a))\rVert_p<1\}.`$

4. The prime $`p`$ is [small and nonsplit](grh_is_small_nonsplit.md): $`p< x_1`$ and $`\chi_K(p)\ne 1`$. Thus it lies below $`x_1`$ and is inert or ramified in $`K`$.

When $`\Lambda=\varnothing`$, only the fourth condition is a restriction.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CrudeModularData.lean#L77-L81)

```lean
/-- p < x₁ is non-split in K, and Λ is a set of primes of E induced by tops, disjoint from its
conjugate, and empty unless `Data.IsServed` p holds. -/
structure Data.IsMarked where
  star_notMem : ∀ l ∈ Λ, star l ∉ Λ
  served : Λ.Nonempty → D.IsServed p
  served_top : ∀ l ∈ Λ, ∃ τ ∈ D.tops, inducedPlace τ = l
  nonsplit : D.IsSmallNonsplit p
```
