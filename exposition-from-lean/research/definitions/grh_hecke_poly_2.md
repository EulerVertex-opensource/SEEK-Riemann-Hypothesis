---
type: definition
title: "Hecke polynomial attached to a sequence"
status: draft
depends_on: [lib_gl_hecke_polynomial]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "heckePoly"
  module: "Lib.Weil.Unramified.SphericalHecke"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/SphericalHecke.lean"
  lines: "124-125"
  statement_hash: "43d7a49b4a29"
  proof_hash: "b641011bfa06"
---

## Statement

The Hecke polynomial is the polynomial in $`R[X]`$ whose coefficient of $`X^{N-j}`$ is $`(-1)^j q^{\binom{j}{2}} t(j)`$ for $`0\le j\le N`$.

**Definition.** Let $`R`$ be a commutative ring, let $`q,N\in\mathbb{N}`$, and let $`t:\mathbb{N}\to R`$. We write $`P_{q,N,t}\in R[X]`$ for the Hecke polynomial

```math
P_{q,N,t}=\sum_{j=0}^{N} C\!\left((-1)^j\, q^{\binom{j}{2}}\, t(j)\right) X^{N-j}.
```

Here $`C:R\to R[X]`$ is the constant-polynomial embedding. The factor $`(-1)^j`$ and the natural number $`q^{\binom{j}{2}}`$ are interpreted in $`R`$ through the canonical ring maps, and $`\binom{j}{2}=j(j-1)/2`$ is the natural-number binomial coefficient. The sum runs over $`j\in\{0,\dots,N\}`$. The number $`q`$ is an arbitrary natural number, with no primality or prime-power hypothesis. No hypothesis is imposed on $`t`$, including on $`t(0)`$. The coefficient of $`X^N`$ is $`t(0)`$.

## Relation to the standard definition

Assume $`N\ge 1`$, let $`F`$ be a nonarchimedean local field with ring of integers $`\mathcal O_F`$ and residue field of cardinality $`q`$, let $`G=\mathrm{GL}_N(F)`$ and $`K=\mathrm{GL}_N(\mathcal O_F)`$, and let $`R=\mathcal H(G,K)`$ be the spherical Hecke algebra of $`(G,K)`$, which is commutative. Let $`T_0,\dots,T_N\in R`$ and $`P(X)=\sum_{j=0}^{N}(-1)^j q^{j(j-1)/2} T_j X^{N-j}\in R[X]`$ be the spherical Hecke operators and Hecke polynomial of [Spherical Hecke operators](../library/shimura_arithmetic_automorphic_functions/definitions/lib_gl_hecke_polynomial.md) $`T_j`$ and the Hecke polynomial of $`\mathrm{GL}_N`$. If $`t:\mathbb{N}\to R`$ satisfies $`t(j)=T_j`$ for all $`0\le j\le N`$, then since $`\binom{j}{2}=j(j-1)/2`$, the coefficient of $`X^{N-j}`$ in $`P_{q,N,t}`$ is $`(-1)^j q^{\binom{j}{2}} t(j) = (-1)^j q^{j(j-1)/2} T_j`$ for each $`0\le j\le N`$ (and the coefficients of $`X^k`$ for $`k>N`$ vanish in both polynomials), so $`P_{q,N,t}=P(X)`$ in $`R[X]`$; the values $`t(j)`$ for $`j>N`$ do not enter. By contrast, the general definition above allows any commutative ring $`R`$, any $`q,N\in\mathbb{N}`$ (including $`N=0`$, where $`P_{q,0,t}=C(t(0))`$), and any sequence $`t:\mathbb{N}\to R`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/SphericalHecke.lean#L124-L125)

```lean
noncomputable def heckePoly {R : Type} [CommRing R] (q N : ℕ) (t : ℕ → R) := ∑ j ∈ .range (N + 1), C
    ((-1) ^ j * q ^ j.choose 2 * t j) * X ^ (N - j)
```
