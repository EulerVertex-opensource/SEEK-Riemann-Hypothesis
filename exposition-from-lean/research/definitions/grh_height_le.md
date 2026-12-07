---
type: definition
title: "Height bound: $y$ has height at most $c$"
status: draft
depends_on: [grh_prime_padic_iso]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "HeightLe"
  module: "New.Heights.Heights"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Heights/Heights.lean"
  lines: "21-23"
  statement_hash: "1cc0aa3b4600"
  proof_hash: "8b81cb878067"
---

## Statement

**Description.** We say that a family $`y`$ of complex numbers, indexed by the set $`\mathcal I`$ of pairs of a prime and a ring isomorphism from $`\mathbb C`$ to an algebraic closure of the corresponding $`p`$-adic field, has height at most $`c`$ if it can be scaled by a nonzero $`H\in\mathbb C`$ so that the archimedean sizes of the conjugates of $`H`$ and the $`\ell`$-adic sizes of the images of the scaled values under their indexing isomorphisms admit exponential bounds with one archimedean exponent and one exponent per prime. These exponents satisfy condition 4 below.

**Scope and conventions.** Here $`c\in\mathbb R`$ and $`y:\mathcal I\to\mathbb C`$, where $`\mathcal I`$ is the [set of prime-indexed isomorphisms](grh_prime_padic_iso.md)
```math
\mathcal I=\coprod_{\ell\ \text{prime}}\ \mathrm{Isom}_{\mathrm{ring}}\bigl(\mathbb C,\overline{\mathbb Q}_\ell\bigr),
```
so an element $`\iota=(\ell,\iota_2)`$ is a prime $`\ell`$ together with a ring isomorphism $`\iota_2:\mathbb C\to\overline{\mathbb Q}_\ell`$. The norm on $`\mathbb C`$ is the usual absolute value. The norm on $`\overline{\mathbb Q}_\ell`$ is the spectral norm extending the usual $`\ell`$-adic norm on $`\mathbb Q_\ell`$, normalized by $`\|\ell\|_\ell=\ell^{-1}`$. The field automorphisms $`\sigma`$ are arbitrary ring automorphisms of $`\mathbb C`$, not necessarily continuous.

**Definition.** The family $`y`$ has height at most $`c`$ if and only if there exist $`H\in\mathbb C`$, $`\alpha\in\mathbb R`$ and $`e:\mathbb N\to\mathbb R`$ such that

1. $`H\neq 0`$;
2. for every ring automorphism $`\sigma`$ of $`\mathbb C`$,

   $`\displaystyle \|\sigma(H)\|\le \exp(\alpha);`$

3. for every $`\iota=(\ell,\iota_2)\in\mathcal I`$,

   $`\displaystyle \bigl\|\iota_2\bigl(H\,y(\iota)\bigr)\bigr\|_{\ell}\le \exp\bigl(e(\ell)\bigr);`$

4. there is $`M_0`$ such that for all $`M\ge M_0`$,

   $`\displaystyle \alpha+\sum_{\substack{0\le l< M\\ l\ \text{prime}}} e(l)\le c.`$

The quantifier order is $`\exists H,\alpha,e`$, then the conjunction of 1, 2, 3 and 4. In condition 4 the sum is over the primes $`l\in\{0,1,\dots,M-1\}`$, and the condition holds for all sufficiently large $`M`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Heights/Heights.lean#L21-L23)

```lean
def HeightLe c (y : _ → ℂ) := ∃ᵉ (H) (α) (e : ℕ → ℝ), H ≠ 0 ∧ (∀ σ : ℂ ≃+* ℂ, ‖σ H‖ ≤ α.exp) ∧
  (∀ ι : PrimePadicIso, ‖ι.2 (H * y ι)‖ ≤ (e ι.1).exp) ∧ ∀ᶠ M in atTop,
  α + ∑ l ∈ range M with l.Prime, e l ≤ c
```
