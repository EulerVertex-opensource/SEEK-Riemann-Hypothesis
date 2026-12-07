---
type: definition
title: "The prime triangle condition"
status: draft
depends_on: [grh_is_new_places, grh_coeff_ring, grh_conj_gal_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsPrimeTriangle"
  module: "New.Selmer.Corepresentable"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/Corepresentable.lean"
  lines: "152-162"
  statement_hash: "2c69c04049a9"
  proof_hash: "6d0a2bd63bbd"
uses_definitions: [grh_cyc_char, grh_fin_place]
---

## Statement

Let $`\ell`$ be a prime and let $`E`$ be a CM number field with a chosen embedding into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$. Assume that $`E`$ contains a primitive $`5040`$th root of unity. Write $`G=\mathrm{Gal}(\Omega/E)`$ and let $`S_\ell`$ be the set of finite places of $`E`$ whose prime ideals contain $`\ell`$. Fix natural numbers $`\nu,t,h,c`$, a finite linearly ordered set $`J`$, maps $`w:J\to\Sigma_f`$ into the set $`\Sigma_f`$ of finite places of $`E`$ and $`\tau,\phi:J\to G`$, and an element $`a\in G`$. Put $`F_t=\{n\in\mathbb N:n< t\}`$ and $`F_t^+=\{n\in F_t:0< n\}`$. Let $`\mathrm{ty}:J\to F_t^+`$ be order-preserving. Write $`W=\{w_j:j\in J\}`$.

Let $`\chi_\ell:G\to\mathbb Z_\ell^\times`$ be the $`\ell`$-adic cyclotomic character. For a [coefficient ring](grh_coeff_ring.md) $`O\in\mathrm{Coef}_\ell`$, meaning the ring of integers of a finite Galois extension of $`\mathbb Q_\ell`$ inside the fixed $`\overline{\mathbb Q}_\ell`$, write $`\chi_{\ell,O}`$ for the image of $`\chi_\ell`$ in $`O^\times`$ and put $`B_O=O/\ell^\nu O`$. For $`S\subseteq\Sigma_f`$ and $`m\in\mathbb N`$, let $`\mathcal Z_O(S,m)`$ be the set of locally constant maps $`z:G\to B_O`$ that vanish on the inertia groups at every place of $`\Omega`$ over a finite place of $`E`$ outside $`S`$ and satisfy

```math
z(gg')=z(g)+\chi_{\ell,O}(g)^{-m}z(g')\qquad(g,g'\in G).
```

Let $`\mathcal E_O(S,m)`$ be the subset of $`\mathcal Z_O(S_\ell\cup S\cup\overline S,m)`$ consisting of maps with $`z(g^{\mathsf c})=z(g)`$ for every $`g\in G`$, where $`g^{\mathsf c}=\mathsf c g\mathsf c`$ is [conjugation](grh_conj_gal_2.md) by the chosen complex conjugation $`\mathsf c`$ and $`\overline S`$ is the set of conjugate places. These maps must also vanish on every $`g\in\ker\chi_\ell`$ that belongs to a decomposition group at a place of $`\Omega`$ above $`\ell`$. This last condition uses the same set of group elements for every $`m`$, including $`m=0`$.

We say that these data form a prime triangle if all five of the following conditions hold.

1. **New places.** The family $`(w,\tau,\phi)`$ is a family of [new places](grh_is_new_places.md) of level $`\nu`$: for every $`j\in J`$, the place $`w_j`$ lies outside $`S_\ell`$, the element $`\phi_j`$ fixes every $`\ell^\nu`$th root of unity, and there exists a place of $`\Omega`$ over $`w_j`$ whose chosen tame generator, viewed in $`G`$, equals $`\tau_j`$.
2. **Detection.** There exists a finite subset $`s\subseteq G`$ with $`(|J|+|s|)h\le c`$ such that, for every coefficient ring $`O`$, every $`m\in\mathbb N`$, and every $`z\in\mathcal Z_O(S_\ell,m)`$, if $`z(g)=0`$ for all $`g\in s`$, then $`z=0`$ as a function.
3. **Product divisibility.** For each $`e\in F_t`$, the following divisibility holds in $`\mathbb Z_\ell`$, with the character values viewed as elements of that ring and the empty product equal to $`1`$.

   $`\displaystyle \prod_{k\in F_t\setminus\{e\}}\bigl(\chi_\ell(a^{-1})^e-\chi_\ell(a^{-1})^k\bigr)\mid\ell^h.`$

4. **Step.** For every coefficient ring $`O`$, every $`j\in J`$, and every $`z\in\mathcal E_O(W,\mathrm{ty}(j))`$, suppose that for each $`i< j`$ one has $`z(\tau_i)=0`$ and that $`\mathrm{ty}(i)=\mathrm{ty}(j)`$ implies $`z(\phi_i)=0`$. Then $`\ell^h\cdot z(\tau_j)=0`$, where $`\ell^h`$ acts by natural-number scalar multiplication on the additive group of $`B_O`$.
5. **Coboundary.** For every coefficient ring $`O`$ and every $`e\in F_t^+`$, put $`d(g)=\chi_{\ell,O}(g)^{-e}-1\in O`$. Both of the following conditions hold. First, $`2^2d(a)^2\mid\ell^h`$ in $`O`$. Second, for every $`z\in\mathcal E_O(\varnothing,e)`$, if $`z(\phi_j)=0`$ for every $`j\in J`$ with $`\mathrm{ty}(j)=e`$, then for every $`g\in G`$ one has

   $`\displaystyle d(a)\cdot(z+z)(g)=d(g)\cdot(z+z)(a),`$

   with pointwise addition of maps and the $`O`$-module action on $`B_O`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/Corepresentable.lean#L152-L162)

```lean
/-- Ordered places w_j, serving twists 0 < ty_j < t, cut down the even classes modulo ℓ^ν one
after another up to ℓ^h; a separates the characters cyc^{−e} up to ℓ^h; c bounds the total
cost. -/
structure IsPrimeTriangle (w : J → FinPlace E) (τ φ : J → Gal(Ω/E)) (a : Gal(Ω/E)) [LinearOrder J]
  [Fintype J] (t) (ty : J →o {e : Fin t // 0 < e.1}) (h c) where
  isNewPlaces : IsNewPlaces ν w τ φ
  detect : ∃ s : Finset _, (card J + s.card) * h ≤ c ∧ ∀ (O : CoeffRing ℓ) e, ∀ z ∈ selmerModule
    (tateTwist ℓ E O e) (placesDividing E ℓ) ∅ (QuotSpan (ℓ ^ ν : ↑O)), (∀ g ∈ s, z g = 0) → z = 0
  prod_dvd (e : Fin t) : ∏ k ∈ {e}ᶜ, ((cycChar Ω ℓ a⁻¹ ^ e.1).1 - (cycChar Ω ℓ a⁻¹ ^ k.1).1) ∣ ℓ ^ h
  step O j : ∀ z ∈ evenClasses O (.range w) ν (ty j).1, (∀ i < j,
    z (τ i) = 0 ∧ ((ty i).1 = (ty j).1 → z (φ i) = 0)) → ℓ ^ h • z (τ j) = 0
  coboundary (O : CoeffRing ℓ) e : let d g := cycInv ℓ E O g ^ e.1.1 - 1
    2 ^ 2 * d a ^ 2 ∣ (ℓ ^ h : ↑O) ∧ ∀ z ∈ evenClasses O ∅ ν e.1, (∀ j, ty j = e → z (φ j) = 0) →
               ∀ g, d a • (z + z) g = d g • (z + z) a
```
