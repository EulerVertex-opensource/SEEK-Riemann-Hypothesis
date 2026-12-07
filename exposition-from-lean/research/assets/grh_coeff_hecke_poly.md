---
type: lemma
title: "Coefficients of the Hecke polynomial"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_hecke_poly_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "coeff_heckePoly"
  module: "Lib.GaloisRep.Main.HeckeOperatorOfFunction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Main/HeckeOperatorOfFunction.lean"
  lines: "15-17"
  statement_hash: "e37c6fb87a3a"
  proof_hash: "979632c51a9c"
---

## Statement

Let $`R`$ be a commutative ring, let $`q,N\in\mathbb N`$, let $`t\colon\mathbb N\to R`$, and let $`j\in\mathbb N`$. Write $`a\mathbin{\dot{-}}b=\max(a-b,0)`$ for truncated subtraction on $`\mathbb N`$, and write $`\iota\colon\mathbb Z\to R`$ for the canonical ring map. Define
```math
P(X)=\sum_{k=0}^{N}\iota\!\left((-1)^kq^{\binom{k}{2}}\right)t(k)X^{N\mathbin{\dot{-}}k}\in R[X].
```
Then the coefficient of $`X^j`$ is
```math
[X^j]P=\iota\!\left(\begin{cases}
(-1)^{N\mathbin{\dot{-}}j}q^{\binom{N\mathbin{\dot{-}}j}{2}},&j\le N,\\
0,&j>N
\end{cases}\right)t(N\mathbin{\dot{-}}j).
```
The powers inside $`\iota`$ are computed in $`\mathbb Z`$, with $`q`$ viewed as an integer. In particular, $`0^0=1`$.

## Proof

The term with index $`k`$ is a multiple of $`X^{N-k}`$, so only $`k=N-j`$ contributes to $`X^j`$, and such an index exists exactly when $`j\le N`$. For $`j>N`$ the right-hand side is $`\iota(0)t(0)=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Main/HeckeOperatorOfFunction.lean#L15-L17)

```lean
@[simp] lemma coeff_heckePoly {R} [CommRing R] q N t j : (@heckePoly R _ q N t).coeff j =
    (ite (j ≤ N) ((-1) ^ (N - j) * q ^ (N - j).choose 2) 0 : ℤ) * t (N - j) := by
  simp [heckePoly, -map_mul]; grind [sum_eq_single (N - j)]
```
