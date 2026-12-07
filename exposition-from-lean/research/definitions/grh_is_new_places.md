---
type: definition
title: "Predicate for new places"
status: draft
depends_on: [grh_stably_unram, grh_tame_generator]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsNewPlaces"
  module: "New.Selmer.Corepresentable"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/Corepresentable.lean"
  lines: "142-143"
  statement_hash: "5e97026f73bc"
  proof_hash: "0f3f3fd33589"
uses_definitions: [grh_fin_place, grh_is_place_over_2, grh_places_dividing]
---

## Statement

Let $`\ell`$ be a prime natural number and let $`\nu\in\mathbb N`$. Fix $`\Omega=\overline{\mathbb Q}`$. Let $`E`$ be a CM number field with a specified embedding $`\iota:E\hookrightarrow\Omega`$ and containing a primitive $`5040`$th root of unity, that is, $`E`$ is [stably unramified](grh_stably_unram.md). Let $`J`$ be an arbitrary index set, and take maps $`w:J\to\Sigma_f`$ and $`\tau,\phi:J\to\mathrm{Gal}(\Omega/E)`$. Here $`\Sigma_f`$ is the set of finite places of $`E`$, the nonzero prime ideals of the ring of integers $`\mathcal O_E`$.

We say that $`(w,\tau,\phi)`$ is a family of new places of level $`\nu`$ exactly when, for every $`j\in J`$, all three conditions hold.

1. The prime ideal $`w(j)`$ does not contain the image of $`\ell`$ in $`\mathcal O_E`$, that is, $`w(j)\notin\{w\mid\ell\}`$, the set of finite places dividing $`\ell`$.
2. The cyclotomic character modulo $`\ell^\nu`$ satisfies $`\bar\chi_{\ell^\nu}(\phi(j))=1`$ in $`(\mathbb Z/\ell^\nu\mathbb Z)^\times`$. Equivalently, $`\phi(j)`$ fixes every $`\ell^\nu`$th root of unity in $`\Omega`$. For $`\nu=0`$, this condition holds automatically.
3. There exists a valuation subring $`A`$ of $`\Omega`$ that lies over $`w(j)`$ such that the [chosen tame inertia generator](grh_tame_generator.md) $`\tau_A`$ equals $`\tau(j)`$ in $`\mathrm{Gal}(\Omega/E)`$. Writing $`v_A`$ for the multiplicative valuation attached to $`A`$, the condition that $`A`$ lies over $`w(j)`$ is

   $`\displaystyle \forall x\in\mathcal O_E,\qquad v_A(\iota(x))<1\ \Longleftrightarrow\ x\in w(j).`$

   The chosen tame generator is an element of the inertia subgroup at $`A`$, viewed in the ambient Galois group for this equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/Corepresentable.lean#L142-L143)

```lean
/-- Each w_j is a place not above ℓ, φ_j fixes the ℓ^ν-th roots of unity, and τ_j is the chosen
tame generator at some place over w_j. -/
def IsNewPlaces (w : J → FinPlace E) (τ φ : J → Gal(Ω/E)) := ∀ j, w j ∉ placesDividing E ℓ ∧
  cycCharMod Ω (ℓ ^ ν) (φ j) = 1 ∧ ∃ A, ∃ h : IsPlaceOver A (w j), h.tameGenerator = τ j
```
