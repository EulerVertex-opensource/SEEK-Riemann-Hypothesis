---
type: definition
title: "Sieve system for iterated integral bounds on a measure ring with positive-semidefinite top level"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "SieveSystem"
  module: "New.Filling.EichlerFlag"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/EichlerFlag.lean"
  lines: "81-91"
  statement_hash: "983ca973b739"
  proof_hash: "f73ba6691fc9"
---

## Statement

A sieve system is a collection of data satisfying a list of hypotheses, in which a family of complex kernels $`J_i`$ on sequences in $`U`$ is related level by level through twisted integrals over the ring $`C`$, with a positive-semidefinite and continuity condition at level $`n+1`$ and norm bounds at level $`0`$ and off the diagonal.

**Ambient conventions.** $`C`$ is a commutative ring equipped with a measure, which is the measure used in the integrals. $`U`$ is a topological space. A finite set $`\tau`$ is also fixed; it plays no role in the definition. Write $`S=U^{\mathbb N}`$ for the set of sequences in $`U`$. For $`p\in S`$, $`i\in\mathbb N`$, $`x\in U`$, let $`p[i\mapsto x]`$ be the sequence that agrees with $`p`$ except that its $`i`$-th term is $`x`$. Norms on $`\mathbb C`$ are the complex absolute value, and $`\int`$ is the Bochner integral over $`C`$ with respect to its measure.

**Parameters.** $`u:C\to U`$, $`\iota:U\to C`$, $`n\in\mathbb N`$, $`J:\mathbb N\to S\to S\to\mathbb C`$, $`\psi:C\to\mathbb C`$, $`E_n\in\mathbb R`$, $`\Lambda:\mathbb N\to S\to\mathbb R`$, $`\beta:C\to\mathbb R`$.

**Definition.** We say that $`(u,\iota,n,J,\psi,E_n,\Lambda,\beta)`$ is a sieve system if the following hold.

1. (Normalization.) $`\psi(0)=1`$.

2. (Step.) For all $`i\in\mathbb N`$, $`p,q\in S`$, $`\xi\in C`$ with $`i\le n`$, define $`f_{i,p,q,\xi}:C\to\mathbb C`$ by

   $`\displaystyle f(c)=\psi(\xi c)\,J_{i+1}\big(p[i\mapsto u(c)],\,q[i\mapsto u(c)]\big).`$

   Then $`f`$ is integrable, and

   $`\displaystyle \xi=0\Rightarrow \int_C f(c)\,dc=J_i(p,q),`$

   $`\displaystyle \xi\in C^\times\Rightarrow \Big\|\int_C f(c)\,dc\Big\|\le \beta(\xi)\,\Lambda_i(p)\,\Lambda_i(q).`$

3. (Positive semidefiniteness.) For every finite set $`\kappa`$, every $`a:\kappa\to S`$ and every $`t\in U`$ with $`a_k(n)=t`$ for all $`k\in\kappa`$, the $`\kappa\times\kappa`$ complex matrix

   $`\displaystyle \big(J_{n+1}(a_k,a_l)\big)_{k,l\in\kappa}`$

   is positive semidefinite (Hermitian with nonnegative quadratic form, in the complex order).

4. (Continuity.) The map $`(p,q)\mapsto J_{n+1}(p,q)`$ from $`S\times S`$ to $`\mathbb C`$ is continuous, where $`S`$ has the product topology.

5. (Bound at level $`0`$.) For all $`p,q\in S`$, $`\|J_0(p,q)\|\le E_n`$.

6. (Off-diagonal bound.) For all $`i< n`$ and $`p,q\in S`$, if $`\xi:=\iota(p_i)-\iota(q_i)`$ is a unit of $`C`$, then

   $`\displaystyle \|J_{i+1}(p,q)\|\le \beta(\xi)\,\Lambda_{i+1}(p)\,\Lambda_{i+1}(q).`$


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/EichlerFlag.lean#L81-L91)

```lean
structure SieveSystem (u : C → U) (ι : U → C) (n : ℕ) (J : ℕ → _ → _ → ℂ) (ψ : C → ℂ) (En : ℝ)
    (Λ : ℕ → _ → ℝ) (β : C → ℝ) where
  psi_zero : ψ 0 = 1
  step i p q ξ : i ≤ n → let f c := ψ (ξ * c) * J (i + 1) (update p i (u c)) (update q i (u c))
    Integrable f ∧ (ξ = 0 → ∫ c, f c = J i p q) ∧ (IsUnit ξ → ‖∫ c, f c‖ ≤ β ξ * (Λ i p * Λ i q))
  posSemidef {κ : Type} [Fintype κ] (a : κ → ℕ → U) t : (∀ i, a i n = t) →
    (of fun i j ↦ J (n + 1) (a i) (a j)).PosSemidef
  continuous : Continuous (J (n + 1)).uncurry
  norm_bot_le p q : ‖J 0 p q‖ ≤ En
  off_diagonal i p q : i < n → let ξ := ι (p i) - ι (q i)
              IsUnit ξ → ‖J (i + 1) p q‖ ≤ β ξ * (Λ (i + 1) p * Λ (i + 1) q)
```
