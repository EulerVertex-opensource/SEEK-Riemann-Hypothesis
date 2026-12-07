---
type: definition
title: "Data for the filling theorem over a CM field"
status: draft
depends_on: [grh_std_space_2, grh_shape_k, grh_bessel_system, grh_shape_n, grh_class_aut]
uses_definitions: [grh_af, grh_fin_place, grh_is_level_2, grh_num_inf_places, grh_reduce_at_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "22-58"
  statement_hash: "9969a3d58aef"
  proof_hash: "393aeb7e701a"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice, for each infinite place, of a complex embedding inducing that place. Fix a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Write $`k=|\kappa|`$ for the [number of indices](grh_shape_k.md), $`n=\varrho+1`$ for the [number of frame vectors](grh_shape_n.md), $`f=\#\mathrm{Inf}(E)`$ for the number of infinite places, and $`D_E=\mathrm{rd}(E)`$ for the root discriminant. Write $`\mathbb A_{E,f}`$ for the finite adele ring, $`\widehat{\mathcal O}_E`$ for its subring of adeles integral at every finite place, $`\Sigma_f`$ for the set of finite places of $`E`$, and $`a^\ast`$ and $`w^\ast`$ for CM conjugation on elements and finite places, respectively.

A filling datum $`S`$ consists of a natural number $`N`$, level primes $`i\mapsto g_i`$ from $`\{0,1\}`$ to $`\mathbb N`$, a unit $`\bar\pi\in\mathbb A_{E,f}^{\times}`$, an element $`\varpi\in\mathcal O_E`$, a real number $`b`$, and a finite subset $`\mathcal P_i\subseteq\Sigma_f`$ of chosen places for each $`i\in\{0,1\}`$. It also includes a subgroup $`K_c`$, the column level, of the finite adelic unitary group $`G_f=\{x\in\mathrm{GL}_{\kappa}(\mathbb A_{E,f}):x^\dagger x=1\}`$, where $`\dagger`$ denotes conjugate transpose. The subgroup $`K_c`$ is a level subgroup: it is open and contained in $`G_f\cap\mathrm{GL}_{\kappa}(\widehat{\mathcal O}_E)`$. If $`\Gamma`$ denotes the image in $`G_f`$ of the $`E`$-unitary group of the identity Hermitian form on $`E^\kappa`$ (the [standard definite space](grh_std_space_2.md)), then the intersection $`\Gamma\cap xK_cx^{-1}`$ is $`\{1\}`$ for every $`x\in G_f`$.

At each infinite place $`u`$ the datum includes a local Bessel system $`S_u`$, a [Bessel system](grh_bessel_system.md) for $`\mathfrak s`$, $`b`$ and $`f`$. This is a system of full and cut Bessel functions for a unitary representation with scalar commutant, equipped with the cut-pair conditions, derivative Schur bounds, a rank bound, and band limits.

It is required that the following hold. The number $`N`$ is prime, $`\bar\pi\in\widehat{\mathcal O}_E`$, and $`\bar\pi\bar\pi^\ast=N`$ in $`\mathbb A_{E,f}`$. For every finite place $`w`$, writing $`\bar\pi_w`$ for the local component, $`v_w`$ for the multiplicative valuation on $`E_w`$, and $`q_w`$ for the order of its residue field, one has

```math
v_w(\bar\pi_w)=1\quad\lor\quad\bigl(q_w=N\ \land\ v_{w^\ast}(\bar\pi_{w^\ast})=1\bigr).
```

For each $`i\in\{0,1\}`$, the number $`g_i`$ is prime, $`g_i\ne N`$, and $`b^{10}\le g_i\le b^{11}`$ in $`\mathbb R`$. Every $`w\in \mathcal P_i`$ satisfies $`q_w=g_i`$, and $`|\mathcal P_i|=f`$. The projection $`(i,w)\mapsto w`$ on the disjoint union $`\coprod_{i\in\{0,1\}}\mathcal P_i`$ is injective. For all $`i,j\in\{0,1\}`$ and every $`w\in \mathcal P_i`$, one has $`w^\ast\notin \mathcal P_j`$.

Put $`g=g_0g_1\in\mathbb N`$. For every $`r\in\widehat{\mathcal O}_E`$, the following equivalence holds, with divisibility taken in $`\widehat{\mathcal O}_E`$ and $`\mathrm{red}_w`$ denoting reduction in the residue field at $`w`$.

```math
g\mid r\quad\Longleftrightarrow\quad
\forall(i,w)\in\coprod_{i\in\{0,1\}}\mathcal P_i,\quad
\mathrm{red}_w(r)=0\ \land\ \mathrm{red}_w(r^\ast)=0.
```

The element $`\varpi`$ satisfies $`\varpi^\ast=-\varpi`$ and generates the different ideal of $`\mathcal O_E`$ over $`\mathbb Z`$.

The natural-number bounds are

```math
\begin{aligned}
10^5&\le\varrho, & (\varrho+1)[E:\mathbb Q]&\le 2^{2\varrho},\\
1000(2\varrho+2)^9&\le k, & 1000(2\varrho+2)&\le k,\\
k&\le f, & 10^{10}n^4&\le n^6,\\
3n^6+12&\le n^7, & n^7&\le k.
\end{aligned}
```

The remaining bounds are in $`\mathbb R`$, with natural numbers cast to reals where needed.

```math
\begin{aligned}
(2^{-1})^{\varrho}&\le (b^{-1})^6, & \bigl(200(fk)D_E\bigr)^{1000}&\le b,\\
f&\le b/1000, & k&\le b,\\
D_E&\le b, & \varrho+1&\le b,\\
1000&\le b, & 1&\le b,\\
g&\le b^{23}, & b^{19}&\le g,\\
5&\le N.&&
\end{aligned}
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L22-L58)

```lean
/-- The data of the filling theorem over E: a split prime N = ππ̄, two other primes with chosen
places above them, a generator ϖ of the different, a free level Kc, and Bessel systems at
infinity. -/
structure Filling where
  (N : ℕ) (levelPrime : _ → ℕ) (piBar : (𝔸f E)ˣ) (ϖ : 𝓞 E) (b) chosenPlaces : Fin 2 → Set (FinPlace E)
  [fintypeChosen (i) : Fintype (chosenPlaces i)]
  (columnLevel) (aut_columnLevel (g) : classAut (stdSpace E 𝔰.κ).Γf columnLevel g = ⊥) [hasFiniteType_columnLevel : IsLevel columnLevel]
  besselSys : InfinitePlace E → BesselSystem 𝔰 b (numInfPlaces E)
  piBar_mul_star : piBar * star piBar.1 = N
  N_prime : N.Prime
  N_split (w : FinPlace E) : v (piBar.1 w) = 1 ∨ w.q = N ∧ v (piBar.1 (star w)) = 1
  piBar_mem : ↑piBar ∈ Ô E
  levelPrime_prime i : (levelPrime i).Prime ∧ levelPrime i ≠ N
  le_levelPrime i : b ^ 10 ≤ levelPrime i
  levelPrime_le i : levelPrime i ≤ b ^ 11
  chosenPlaces_q i : ∀ w ∈ chosenPlaces i, w.q = levelPrime i
  chosenPlaces_injective : (·.2.1 : (Σ i, chosenPlaces i) → _).Injective
  star_notMem_chosenPlaces {i j w} : w ∈ chosenPlaces i → star w ∉ chosenPlaces j
  g_dvd_iff r : ↑(levelPrime 0 * levelPrime 1) ∣ r ↔ ∀ p : Σ i, chosenPlaces i, reduceAt p.2 r = 0 ∧ reduceAt p.2.1 (star r) = 0
  card_chosenPlaces i : card (chosenPlaces i) = numInfPlaces E
  star_ϖ : star ϖ = -ϖ
  span_ϖ : differentIdeal ℤ _ = .span {ϖ}
  /-- The rank ϱ is at least 10⁵. -/
  ϱ_le : 10 ^ 5 ≤ 𝔰.ϱ
  pow_six_le : 2⁻¹ ^ 𝔰.ϱ ≤ b⁻¹ ^ 6
  degree_le : (𝔰.ϱ + 1) * Module.finrank ℚ E ≤ 2 ^ (2 * 𝔰.ϱ)
  pow_le_k : 1000 * (2 * 𝔰.ϱ + 2) ^ 9 ≤ 𝔰.k
  ϱ_le_k : 1000 * (2 * 𝔰.ϱ + 2) ≤ 𝔰.k
  k_le_f : 𝔰.k ≤ numInfPlaces E
  size_le : (200 * (numInfPlaces E * 𝔰.k) * rootDiscr E) ^ 1000 ≤ b
  f_le_b : numInfPlaces E ≤ b / 1000
  k_le_b : 𝔰.k ≤ b
  rd_le_b : rootDiscr E ≤ b
  succ_le_b : ↑(𝔰.ϱ + 1) ≤ b
  thousand_le_b : 1000 ≤ b
  one_le_b : 1 ≤ b
  g_le_b_pow : ↑(levelPrime 0 * levelPrime 1) ≤ b ^ 23
  le_g : b ^ 19 ≤ ↑(levelPrime 0 * levelPrime 1)
  le_N : (5 : ℝ) ≤ N
  pow_chain : 10 ^ 10 * 𝔰.n ^ 4 ≤ 𝔰.n ^ 6 ∧ 3 * 𝔰.n ^ 6 + 12 ≤ 𝔰.n ^ 7 ∧ 𝔰.n ^ 7 ≤ 𝔰.k
```
