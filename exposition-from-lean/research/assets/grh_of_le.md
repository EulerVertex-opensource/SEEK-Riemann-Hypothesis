---
type: lemma
title: "Height bound from primewise norm estimates"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_prime_padic_iso, grh_height_le]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HeightLe.of_le"
  module: "New.Heights.Heights"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Heights/Heights.lean"
  lines: "42-43"
  statement_hash: "648634e0236c"
  proof_hash: "9839056bb366"
---

## Statement

Let $`\mathcal I`$ be the [set of pairs](../definitions/grh_prime_padic_iso.md) $`(\ell,\iota)`$ in which $`\ell`$ is a prime natural number and $`\iota\colon\mathbb C\simeq\overline{\mathbb Q_\ell}`$ is a field isomorphism. Let $`c\in\mathbb R`$, $`y\colon \mathcal I\to\mathbb C`$, and $`e\colon\mathbb N\to\mathbb R`$. Suppose that $`\sum_{\ell\in T}e(\ell)\le c`$ for every finite set $`T`$ of prime natural numbers and that $`\|\iota(y_{(\ell,\iota)})\|\le\exp(e(\ell))`$ for every $`(\ell,\iota)\in \mathcal I`$, with the norm taken in $`\overline{\mathbb Q_\ell}`$.

Then $`y`$ has [height at most](../definitions/grh_height_le.md) $`c`$. That is, there exist $`H\in\mathbb C\setminus\{0\}`$, $`\alpha\in\mathbb R`$, and $`f\colon\mathbb N\to\mathbb R`$ such that $`\|\sigma(H)\|\le\exp(\alpha)`$ for every field automorphism $`\sigma`$ of $`\mathbb C`$, $`\|\iota(Hy_{(\ell,\iota)})\|\le\exp(f(\ell))`$ for every $`(\ell,\iota)\in \mathcal I`$, and, for all sufficiently large $`M\in\mathbb N`$,
```math
\alpha+\sum_{\substack{\ell< M\\\ell\text{ prime}}}f(\ell)\le c.
```

## Proof

Take $`H=1`$, $`\alpha=0`$, and $`f=e`$. The number $`H`$ is nonzero, and every field automorphism $`\sigma`$ of $`\mathbb C`$ sends $`1`$ to $`1`$, so $`\|\sigma(H)\|=1=\exp(0)`$. For every $`(\ell,\iota)\in \mathcal I`$, the equality $`Hy_{(\ell,\iota)}=y_{(\ell,\iota)}`$ reduces the required norm bound to the second hypothesis.

For each $`M\in\mathbb N`$, let $`T_M=\{\ell\in\mathbb N:\ell< M\text{ and }\ell\text{ is prime}\}`$. This is the finite set of primes in $`\{0,1,\dots,M-1\}`$. Applying the first hypothesis to $`T_M`$ gives
```math
\alpha+\sum_{\substack{\ell< M\\\ell\text{ prime}}}f(\ell)
=\sum_{\ell\in T_M}e(\ell)\le c.
```
The bound holds for every $`M`$, including when $`T_M`$ is empty, so it holds for all sufficiently large $`M`$. Thus the witnesses satisfy every condition in the definition of a height bound.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Heights/Heights.lean#L42-L43)

```lean
/-- If reals e_l have sum at most c over every finite set of primes, and |ι(y_ι)| ≤ exp(e_l) for
every prime l and isomorphism ι of ℂ with the algebraic closure of ℚ_l, then the family y
has height at most c. -/
lemma HeightLe.of_le {e : ℕ → ℝ} (he : ∀ T, (∀ l ∈ T, l.Prime) → ∑ l ∈ T, e l ≤ c)
    (h : ∀ ι : PrimePadicIso, ‖ι.2 (y ι)‖ ≤ exp (e ι.1)) : HeightLe c y := ⟨1, 0, e, by aesop⟩
```
