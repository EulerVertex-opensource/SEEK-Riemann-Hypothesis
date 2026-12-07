---
type: definition
title: "Matching pairs of functions under a twisted norm"
status: draft
depends_on: [grh_is_norm_root, grh_is_root_quotient, grh_twisted_norm]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsMatchingPair"
  module: "Lib.GaloisRep.BaseChange.OrbitClassSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/OrbitClassSum.lean"
  lines: "39-43"
  statement_hash: "62d0eaf2addd"
  proof_hash: "d626d07f98f8"
uses_definitions: []
---

## Statement

Let $`R`$ be a commutative ring with involution $`x\mapsto x^*`$, let $`n`$ be a finite index set, and let $`A`$ be any set. Write $`U=\{g\in\mathrm{GL}_n(R)\mid g^\dagger g=I\}`$, where $`g^\dagger`$ is the conjugate transpose and the matrix indices lie in $`n`$. Let $`\sigma:R\to R`$ be a ring endomorphism satisfying $`\sigma(x^*)=\sigma(x)^*`$ for every $`x\in R`$. Fix $`q\in\mathbb N`$, $`u\in R`$, a subgroup $`D\le R^\times`$, a map $`j:A\to U`$, and a subgroup $`K\le U`$. Let $`\tau:U\to U`$ apply $`\sigma`$ entrywise, and let $`\sigma_*:R[T]\to R[T]`$ apply $`\sigma`$ to the coefficients. For a self-map $`\eta`$ of a monoid, write $`\mathrm{N}_{\eta,q}(x)`$ for the [twisted norm](grh_twisted_norm.md), the ordered product of $`\eta^i(x)`$ over $`i=0,\ldots,q-1`$, in increasing order. For $`q=0`$ this product is the monoid identity. Write $`\chi_\gamma`$ for the characteristic polynomial of the underlying matrix of $`\gamma\in U`$. Polynomial evaluation at a matrix uses scalar matrices for coefficients.

We say that a pair $`f:A\to\mathbb C`$ and $`\varphi:U\to\mathbb C`$ is a matching pair (for $`\sigma,q,u,D,j,K`$) if both conditions hold.

1. For every $`k\in K`$ and every $`\delta\in U`$,

   $`\displaystyle \varphi(k^{-1}\delta\,\tau(k))=\varphi(\delta).`$

2. For every $`P\in R[T]`$ in the set

```math
\{\chi_\gamma\mid \gamma\in j(\mathrm{supp}f)\cup \mathrm{N}_{\tau,q}(\mathrm{supp}\varphi)\},
```

where each support is the set of inputs at which the function is nonzero, if $`\sigma_*(P)=P`$, then there exists $`z\in R[T]`$ satisfying all of the following.

   - $`(1-u)z=(1-u)\cdot 1`$ as polynomials, with scalar multiplication on coefficients.
   - For every $`\gamma\in U`$ with $`\chi_\gamma=P`$, the following two requirements hold. For every $`m\in\mathbb N`$ and every matrix $`B`$ over $`R`$ indexed by $`\{0,\ldots,m-1\}`$ in both dimensions, if $`P(B)=0`$, then $`\det z(B)`$ lies in the image of $`D`$ under the canonical map $`R^\times\to R`$. Also, with $`W=\mathrm{N}_{\sigma_*,q}(z)`$, the underlying matrix of $`\gamma`$ satisfies

     $`\displaystyle \bigl(I+u(\gamma-I)\bigr)W(\gamma)^\dagger=W(\gamma).`$

   - For every $`\gamma,a\in U`$, if $`\chi_\gamma=P`$ and the underlying matrices satisfy

     $`\displaystyle a\,((uz)(\gamma))^\dagger=(uz)(\gamma),`$

     then both of the following hold. For every $`g\in A`$, if $`j(g)=\gamma`$ and $`\mathrm{N}_{\tau,q}(a)=\gamma`$, then $`f(g)=\varphi(a)`$. For every $`\delta\in U`$, if $`\mathrm{N}_{\tau,q}(\delta)=\gamma`$ and $`\varphi(\delta)\ne 0`$, then $`a^{-1}\delta\in K`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/OrbitClassSum.lean#L39-L43)

```lean
/-- φ is twisted K-invariant and, over each σ-fixed characteristic polynomial, f and φ vanish or
a root z gives a = uz(γ)/uz(γ)* with φ(a) = f(g) if jg = γ = Nm a, and δ ∈ aK if Nm δ = γ,
φ(δ) ≠ 0. -/
def IsMatchingPair f (φ : _ → ℂ) := (∀ k ∈ K, ∀ δ, φ (k⁻¹ * δ * mapEnd h k) = φ δ) ∧
  ∀ P ∈ (·.1.1.charpoly) '' (j '' Function.support f ∪ twistedNorm (mapEnd h) q '' Function.support
  φ), P.map σ = P → ∃ z, IsNormRoot n σ q u D P z ∧ ∀ γ a, γ.1.1.charpoly = P →
  IsRootQuotient γ (u • z) a.1 → (∀ g, j g = γ → twistedNorm (mapEnd h) q a = γ → f g = φ a) ∧ ∀ δ,
  twistedNorm (mapEnd h) q δ = γ → φ δ ≠ 0 → a⁻¹ * δ ∈ K
```
