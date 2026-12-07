---
type: definition
title: "The norm-root predicate for polynomials"
status: draft
depends_on: [grh_is_root_quotient, grh_twisted_norm]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsNormRoot"
  module: "Lib.GaloisRep.BaseChange.OrbitClassSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/OrbitClassSum.lean"
  lines: "30-32"
  statement_hash: "548279c20f9c"
  proof_hash: "5a0b0db3ed43"
---

## Statement

Let $`R`$ be a commutative ring with involution, $`S`$ a finite index set, $`\sigma\colon R\to R`$ a ring endomorphism, $`q\in\mathbb N`$, $`u\in R`$, $`D\le R^\times`$ a subgroup, and $`P,z\in R[X]`$. Let $`D_R=\{d\in R\mid d\text{ is the underlying ring element of some }v\in D\}`$. Write $`B^*`$ for conjugate transpose and $`I_S`$ for the identity matrix on $`S`$. Let $`\tau\colon R[X]\to R[X]`$ apply $`\sigma`$ to each coefficient, and let $`\mathrm{N}_{\tau,q}(z)`$ be the [twisted norm](grh_twisted_norm.md)

```math
\mathrm{N}_{\tau,q}(z)=\prod_{i=0}^{q-1}\tau^i(z),
```

with factors in increasing index order and empty product $`1`$ when $`q=0`$. Polynomial evaluation at a square matrix uses the $`R`$-algebra structure that sends scalars to scalar matrices.

We say that $`z`$ is a norm root of $`P`$ (for $`S,\sigma,q,u,D`$) precisely when

```math
(1-u)\cdot z=(1-u)\cdot 1
```

in $`R[X]`$, with coefficientwise scalar multiplication and $`1`$ the constant polynomial, and for every $`\gamma\in\mathrm{GL}_S(R)`$ satisfying $`\gamma^*\gamma=I_S`$ whose characteristic polynomial is $`P`$, both of the following hold.

- For every $`m\in\mathbb N`$ and every matrix $`A`$ over $`R`$ indexed by $`\{0,\ldots,m-1\}`$ on both axes, $`P(A)=0`$ implies $`\det(z(A))\in D_R`$. This includes $`m=0`$, where the empty matrix has determinant $`1`$.
- The following matrix identity holds.

```math
\bigl(I_S+u(\gamma-I_S)\bigr)\bigl(\mathrm{N}_{\tau,q}(z)(\gamma)\bigr)^*=\mathrm{N}_{\tau,q}(z)(\gamma).
```

If there is no such $`\gamma`$, the universal clause is vacuous.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/OrbitClassSum.lean#L30-L32)

```lean
/-- (1−u)z = 1−u and, for unitary γ of characteristic polynomial P: det z(A) ∈ D whenever P(A) =
0, and (uγ+1−u)·(Nz)(γ)* = (Nz)(γ), N the σ-norm. -/
def IsNormRoot := (1 - u) • z = (1 - u) • 1 ∧ ∀ γ : type_of% γ, γ.1.1.charpoly = P →
  (∀ m (A : Matrix (Fin m) (Fin m) R), P.aeval A = 0 → (z.aeval A).det ∈ D.1.map (Units.coeHom R)) ∧
  IsRootQuotient γ (twistedNorm (.map σ) q z) (1 + u • (γ - 1))
```
