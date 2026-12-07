---
type: definition
title: "Auxiliary twists with a bound on the sum of tame-generator valuations"
status: draft
depends_on: [grh_is_auxiliary, grh_ell_val, grh_is_from_u1, grh_is_new_places, grh_stably_unram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsAuxTwist"
  module: "New.Selmer.Corepresentable"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/Corepresentable.lean"
  lines: "166-167"
  statement_hash: "bbbd1c776d99"
  proof_hash: "67bcfe4411bd"
uses_definitions: [grh_places_dividing]
---

## Statement

Let $`\ell`$ be a prime and let $`E`$ be a CM number field with a chosen embedding into the fixed algebraic closure $`\Omega=\overline{\mathbb Q}`$. Assume that $`E`$ contains a primitive $`5040`$th root of unity, that is, $`E`$ is [stably unramified](grh_stably_unram.md). Let $`S`$ and $`Q`$ be finite sets of finite places of $`E`$, viewed as nonzero prime ideals of $`\mathcal O_E`$. Put $`G=\mathrm{Gal}(\Omega/E)`$ and let $`L=\{w\mid\ell\}`$ be the set of finite places dividing $`\ell`$. Given a multiplicative monoid homomorphism $`\psi:G\to\overline{\mathbb Q_\ell}`$ and $`c\in[0,\infty]`$, we say that $`\psi`$ is an auxiliary twist for $`(S,Q)`$ with bound $`c`$ exactly when all three conditions hold.

1. The set $`Q`$ is [auxiliary](grh_is_auxiliary.md) for $`S`$: for every $`P\in Q`$, one has $`P\notin S`$, the absolute norm $`|\mathcal O_E/P|`$ is prime, and the complex-conjugate place $`\bar P`$ belongs to neither $`Q`$ nor $`S`$.

2. The map $`\psi`$ is locally constant and [arises from finite ideles](grh_is_from_u1.md) via $`x/\bar x`$: there exists a multiplicative monoid homomorphism $`\eta:(\mathbb A_{E,f})^\times\to\overline{\mathbb Q_\ell}`$ from the group of finite ideles with the following properties. It is trivial on the principal ideles from $`E^\times`$. It takes the value $`1`$ on every finite idele $`a`$ whose components are local units at all places outside $`L\cup\bar L`$ and whose components at every $`w\in Q\setminus(L\cup\bar L)`$ satisfy $`v_w(a_w-1)<1`$, where $`v_w`$ is the multiplicative valuation of $`E_w`$. Here $`\bar L`$ denotes the set of complex conjugates of places in $`L`$. Finally, for every finite idele $`x`$ and every $`g\in G`$, if the global Artin map sends $`x`$ to the image of $`g`$ in the topological abelianization of $`G`$, then $`\psi(g)=\eta(x/\bar x)`$, where $`\bar x`$ is the complex conjugate of $`x`$.

3. There exists a function $`\sigma:Q\to G`$ such that for each $`P\in Q`$, one has $`P\notin L`$ and there is a place $`A\in\mathrm{Spv}(\Omega)`$ of $`\Omega`$ (a closure place) lying over $`P`$ whose chosen tame inertia generator is $`\sigma(P)`$ as an element of $`G`$. Lying over $`P`$ means that an element of $`\mathcal O_E`$, viewed in $`\Omega`$, belongs to the maximal ideal of the valuation subring at $`A`$ exactly when it belongs to $`P`$. The [new-places condition](grh_is_new_places.md) used here also requires the identity element of $`G`$ to have cyclotomic character $`1`$ modulo $`\ell^0=1`$, which holds automatically. The same function $`\sigma`$ must satisfy

```math
\sum_{P\in Q} v_\ell^+\bigl(\psi(\sigma(P))-1\bigr)\le c.
```

Here $`v_\ell^+`$ is the [truncated](grh_ell_val.md) $`\ell`$-adic valuation: $`v_\ell^+(0)=\infty`$, and for $`z\ne 0`$ one sets $`v_\ell^+(z)=\max\{0,-\log_\ell\lVert z\rVert\}`$, where the $`\ell`$-adic norm satisfies $`\lVert\ell\rVert=\ell^{-1}`$. The sum and inequality are in $`[0,\infty]`$, with the empty sum equal to $`0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/Corepresentable.lean#L166-L167)

```lean
/-- Q is auxiliary for S and prime to ℓ, ψ is anticyclotomic of modulus Q, and ∑_{P∈Q} v(ψ(σ_P)
− 1) ≤ c, σ_P the tame generator at some place over P. -/
def IsAuxTwist (ψ : Gal(Ω/E) →* PadicAlgCl ℓ) c := IsAuxiliary S Q ∧ IsFromU1 (placesDividing E ℓ) Q
  ψ ∧ ∃ σ, IsNewPlaces 0 ((↑) : Q → _) σ 1 ∧ ∑ k, ellVal (ψ (σ k) - 1) ≤ c
```
