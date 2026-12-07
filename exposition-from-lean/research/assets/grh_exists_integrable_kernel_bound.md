---
type: lemma
title: "Rapid decay gives integrability and a uniform bound for a twisted kernel"
status: draft
source:
  kind: note
depends_on: [grh_height_sum_le, grh_space_height_pos, grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_rapid_functions, grh_aut_char, grh_fock_space, grh_weighted_norm, grh_space_height, grh_space_sum, grh_space_quot_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_integrable_kernel_bound"
  module: "New.Exchange.OneSquare"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/OneSquare.lean"
  lines: "33-44"
  statement_hash: "5cba084a90ac"
  proof_hash: "389e77dbc1b8"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`n,n',n_1,n_2`$ be finite index sets with sign maps $`s,s',s_1,s_2`$, respectively, valued in $`\mathbb Z^\times`$. Let $`A,U_1,U_2`$ be pointed Hermitian spaces over $`E`$ with data $`(n',s'),(n_1,s_1),(n_2,s_2)`$, respectively. Write $`G_t=G(E,t)`$ for the adelic unitary group with signs $`t`$, $`\mathrm{ht}_V`$ for the [height](../definitions/grh_space_height.md) attached to a space $`V`$, and $`\mu_V`$ for its [quotient-integration measure](../definitions/grh_space_quot_measure.md) on the associated adelic group. Put $`U=U_1\oplus U_2`$, the [direct sum](../definitions/grh_space_sum.md), let $`s_1\sqcup s_2`$ be the sign map on the disjoint union of the index sets, and write $`g_1\oplus g_2`$ for the block-diagonal image of $`(g_1,g_2)`$.

Let $`y:G_{s_1}\to\mathbb C`$ and $`y':G_{s_2}\to\mathbb C`$ be [rapidly decreasing automorphic functions](../definitions/grh_rapid_functions.md) for $`U_1`$ and $`U_2`$, respectively. Here automorphy means continuity, left invariance under the corresponding rational subgroup, and right invariance under some open subgroup of the finite adelic group. Rapid decay for a function $`f`$ on the group associated with $`V`$ means that $`|f(g)|\mathrm{ht}_V(g)^B`$ is bounded over that group for every $`B\in\mathbb N`$.

Let $`b_1,b_2\in\widehat{[U(1)]}`$ be [continuous circle-valued characters of the norm-one adeles](../definitions/grh_aut_char.md) of $`E`$, trivial on the rational norm-one elements. Let $`K:\mathcal F_s\times G_{s_1\sqcup s_2}\times G_{s'}\to\mathbb C`$, where $`\mathcal F_s`$ is the [Fock space](../definitions/grh_fock_space.md) for the signs $`s`$. Write $`\|v\|_{(N)}\in[0,\infty]`$ for the [weighted norm](../definitions/grh_weighted_norm.md) of $`v`$, and write $`\|v\|_{(N),\mathbb R}`$ for its real value when finite. Suppose there exist $`B,N\in\mathbb N`$ and $`C\in\mathbb R`$ such that for every $`v\in\mathcal F_s`$, $`g\in G_{s_1\sqcup s_2}`$, and $`z\in G_{s'}`$, if $`\|v\|_{(N)}<\infty`$, then

```math
|K(v,g,z)|\mathrm{ht}_A(z)^0\le C\,\|v\|_{(N),\mathbb R}\,\mathrm{ht}_U(g)^B.
```

Assume also that $`(g,z)\mapsto K(v,g,z)`$ is jointly continuous for every $`v\in\mathcal F_s`$. Then there exist $`N_*\in\mathbb N`$ and $`C_*\in\mathbb R`$ such that, for every $`v\in\mathcal F_s`$ with $`\|v\|_{(N_*)}<\infty`$, the function on $`(G_{s_1}\times G_{s_2})\times G_{s'}`$ given by

```math
F_v((g_1,g_2),z)=y(g_1)y'(g_2)\bigl[b_1(\det g_1)b_2(\det g_2)\bigr]^{-1}K(v,g_1\oplus g_2,z)
```

is integrable with respect to $`(\mu_{U_1}\otimes\mu_{U_2})\otimes\mu_A`$ and satisfies $`|F_v(q)|\le C_*\|v\|_{(N_*),\mathbb R}`$ at every point $`q`$ of that product.

## Proof

Choose $`B,N,C`$ from the kernel bound. Applying rapid decay at this same exponent $`B`$ gives constants $`a_1,a_2\in\mathbb R`$ such that for all $`g_1\in G_{s_1}`$ and $`g_2\in G_{s_2}`$,

```math
|y(g_1)|\mathrm{ht}_{U_1}(g_1)^B\le a_1,\qquad |y'(g_2)|\mathrm{ht}_{U_2}(g_2)^B\le a_2.
```

Both constants are nonnegative, since each bound applies at the identity and the heights are positive by the [positivity of the adelic height](grh_space_height_pos.md). Take $`N_*=N`$ and $`C_*=|C|a_1a_2`$. Fix $`v`$ with finite $`\|v\|_{(N)}`$ and set $`m=\|v\|_{(N),\mathbb R}\ge0`$.

The inverse character factor has modulus one, and $`\mathrm{ht}_A(z)^0=1`$. Since [the height of a direct sum is at most the product of the heights](grh_height_sum_le.md),

```math
\mathrm{ht}_U(g_1\oplus g_2)\le \mathrm{ht}_{U_1}(g_1)\mathrm{ht}_{U_2}(g_2).
```

The heights are positive, so taking the $`B`$th power preserves the inequality, including the case $`B=0`$. Replacing $`C`$ by $`|C|`$ in the kernel estimate is valid because $`m`$ and the height power are nonnegative. Multiplicativity of the complex modulus now gives, at every $`q=((g_1,g_2),z)`$,

```math
\begin{aligned}
|F_v(q)|
&=|y(g_1)|\,|y'(g_2)|\,|K(v,g_1\oplus g_2,z)|\\
&\le |C|m\,\bigl(|y(g_1)|\mathrm{ht}_{U_1}(g_1)^B\bigr)\bigl(|y'(g_2)|\mathrm{ht}_{U_2}(g_2)^B\bigr)\\
&\le |C|m a_1a_2=C_*m.
\end{aligned}
```

For integrability, $`y`$ and $`y'`$ are continuous because they are automorphic. The determinant maps are continuous. Multiplication and inversion on the circle and the inclusion of the circle in $`\mathbb C`$ are continuous, so the inverse character factor is continuous. The block-diagonal map is continuous, since it is a closed embedding. Thus the kernel factor is continuous by joint continuity of $`K(v,\cdot,\cdot)`$, and so is their product $`F_v`$.

The adelic groups have the Borel measurable structures of their second-countable topologies. The archimedean groups are finite products of second-countable matrix groups, and the finite adelic groups are second-countable. Hence the product Borel structure agrees with the product measurable structure, and $`F_v`$ is measurable and therefore almost everywhere strongly measurable as a complex-valued function. Each of $`U_1,U_2,A`$ is a pointed Hermitian space over $`E`$ with a finite index set (including the case of an empty index set), so [part 5 of Cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md) directly gives finite total mass $`\mu_{U_1}(G_{s_1})<\infty`$, $`\mu_{U_2}(G_{s_2})<\infty`$, and $`\mu_A(G_{s'})<\infty`$. Hence the product measure $`(\mu_{U_1}\otimes\mu_{U_2})\otimes\mu_A`$ has finite total mass $`\mu_{U_1}(G_{s_1})\mu_{U_2}(G_{s_2})\mu_A(G_{s'})<\infty`$, so the pointwise bound $`|F_v|\le C_*m`$ gives a finite integral of $`|F_v|`$. This is the criterion that a bounded measurable function on a finite measure space is integrable, and it proves the required integrability.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/OneSquare.lean#L33-L44)

```lean
lemma exists_integrable_kernel_bound {y y'} (r : y ∈ U₁.rapidFunctions) (r' :
  y' ∈ U₂.rapidFunctions) {b₁ b₂ : AutChar E} {K : fockSpace s → _ → _ → ℂ} (h : ∃ B N C, ∀ v g z,
  weightedNorm N v ≠ ⊤ → ‖K v g z‖ * A.height z ^ 0 ≤ C * (weightedNorm N v).toReal * (U₁.sum
  U₂).height g ^ B) (hK : ∀ v, Continuous ↿(K v) := by fun_prop) : ∃ N C, ∀ v, weightedNorm N
  v ≠ ⊤ → let F q := y q.1.1 * y' q.1.2 * (b₁.1 q.1.1.det * b₂.1 q.1.2.det)⁻¹.1 * K v (.sum q.1) q.2
  Integrable F ((U₁.quotMeasure.prod U₂.quotMeasure).prod A.quotMeasure) ∧ ∀ q, ‖F q‖ ≤
    C * (weightedNorm N v).toReal := by
  obtain ⟨⟨⟨⟩, r⟩, ⟨⟨⟩, r'⟩, B, N, C, h⟩ := r, r', by simpa using h
  obtain ⟨⟨a, r⟩, b, r'⟩ := r B, r' B
  use N, |C| * |a| * b, fun v hv ↦ (⟨.of_bound (by fun_prop) _ (.of_forall ‹_›), ·⟩) fun _ ↦ ?_
  grw [norm_mul, h, le_abs_self C, height_sum_le, ← r', ← le_abs_self a, ← r] <;>
    simp [le_of_lt, mul_pow, field, *]
```
