---
type: lemma
title: "Integration and the unit-frequency bound for a finite sum of sieve kernels"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_sieve_system]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "SieveSystem.step_sum"
  module: "New.Filling.EichlerFlag"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/EichlerFlag.lean"
  lines: "116-120"
  statement_hash: "1884138eb435"
  proof_hash: "6bae825cbe25"
---

## Statement

Let $`C`$ be a commutative ring equipped with a measure space structure with measure $`\mu`$, let $`U`$ be a topological space, and let $`\tau`$ be a finite index set. Let $`u\colon C\to U`$, $`\iota\colon U\to C`$, $`n\in\mathbb N`$, $`J\colon\mathbb N\times U^{\mathbb N}\times U^{\mathbb N}\to\mathbb C`$, $`\psi\colon C\to\mathbb C`$, $`E_n\in\mathbb R`$, $`\Lambda\colon\mathbb N\times U^{\mathbb N}\to\mathbb R`$, and $`\beta\colon C\to\mathbb R`$ be such that $`(u,\iota,n,J,\psi,E_n,\Lambda,\beta)`$ is a [sieve system](../definitions/grh_sieve_system.md).

For every $`i\in\mathbb N`$ with $`i\le n`$ and every family $`a\colon\tau\to U^{\mathbb N}`$, write $`a_p=a(p)`$ and let $`a_p^{(i,c)}`$ be the sequence obtained from $`a_p`$ by setting its $`i`$th entry to $`u(c)`$ and keeping all other entries fixed. Define

```math
F(c)=\sum_{p\in\tau}\sum_{q\in\tau}J(i+1,a_p^{(i,c)},a_q^{(i,c)}).
```

Then $`F`$ is integrable and

```math
\int_C F(c)\,d\mu(c)=\sum_{p\in\tau}\sum_{q\in\tau}J(i,a_p,a_q).
```

Moreover, for every $`\xi\in C`$ that is a unit,

```math
\left\|\int_C\psi(\xi c)F(c)\,d\mu(c)\right\|
\le \beta(\xi)\left(\sum_{p\in\tau}\Lambda(i,a_p)\right)^2.
```

## Proof

Fix $`i\le n`$ and the family $`a`$. For $`p,q\in\tau`$ and $`\xi\in C`$, define

```math
f_{pq,\xi}(c)=\psi(\xi c)J(i+1,a_p^{(i,c)},a_q^{(i,c)}).
```

By the integration axiom of the sieve system with $`i,a_p,a_q,\xi`$, each $`f_{pq,\xi}`$ is integrable. At $`\xi=0`$, the identities $`0c=0`$ and $`\psi(0)=1`$ make $`f_{pq,0}`$ equal to the corresponding summand in $`F`$. The zero-frequency clause of that axiom gives $`\int_C f_{pq,0}\,d\mu=J(i,a_p,a_q)`$. Since finite sums of integrable functions are integrable and integration commutes with finite sums, applying this to the inner and outer sums gives integrability of $`F`$ and the stated integral identity.

Now fix a unit $`\xi\in C`$. Distributing multiplication by $`\psi(\xi c)`$ through both finite sums gives $`\psi(\xi c)F(c)=\sum_{p\in\tau}\sum_{q\in\tau}f_{pq,\xi}(c)`$ pointwise. The summands are integrable, so the integral of this sum is the sum of their integrals. Applying the triangle inequality to both finite sums and then applying the unit-frequency clause of the integration axiom term by term yields

```math
\begin{aligned}
\left\|\int_C\psi(\xi c)F(c)\,d\mu(c)\right\|
&\le \sum_{p\in\tau}\sum_{q\in\tau}\left\|\int_C f_{pq,\xi}(c)\,d\mu(c)\right\|\\
&\le \sum_{p\in\tau}\sum_{q\in\tau}\beta(\xi)\Lambda(i,a_p)\Lambda(i,a_q)\\
&=\beta(\xi)\left(\sum_{p\in\tau}\Lambda(i,a_p)\right)^2.
\end{aligned}
```

The last equality follows by pulling out the common factor $`\beta(\xi)`$ and using distributivity to write the remaining double sum as the product of two copies of $`\sum_{p\in\tau}\Lambda(i,a_p)`$. These finite-sum identities also hold for empty $`\tau`$, with each empty sum equal to zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/EichlerFlag.lean#L116-L120)

```lean
/-- For i ≤ n and a finite family a_p, F(c) = ∑_{p,q} J_{i+1}((a_p, c), (a_q, c)) is integrable,
∫F = ∑ J_i(a_p, a_q), and |∫ψ(ξc)F(c) dc| ≤ β(ξ)(∑_p Λ_i(a_p))² for units ξ. -/
lemma SieveSystem.step_sum (K : SieveSystem u ι n J ψ En Λ β) {i} (hi : i ≤ n) (a : τ → _) :
  let F c := ∑ p, ∑ q, J (i + 1) (update (a p) i (u c)) (update (a q) i (u c))
  Integrable F ∧ ∫ c, F c = ∑ p, ∑ q, J i (a p) (a q) ∧ ∀ ξ, IsUnit ξ → ‖∫ c, ψ (ξ * c) * F c‖ ≤
    β ξ * (∑ p, Λ i (a p)) ^ 2 := by obtain ⟨⟨⟩⟩ := K, K.2 (ξ := 0); simp_all [integrable_finsetSum,
  integral_finsetSum, sq, mul_sum, ↓sum_mul, ← sum_product', norm_sum_le_of_le]
```
