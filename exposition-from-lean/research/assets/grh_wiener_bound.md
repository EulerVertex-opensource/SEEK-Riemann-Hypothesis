---
type: lemma
title: "A Wiener-type bound for the vacuum representation"
status: draft
source:
  kind: note
depends_on: [grh_is_vacuum_continuous, grh_gap_integrated_eq_smul, grh_map_integrated_eq_integral, grh_weil_model_complete_schwartz_bruhat]
uses_definitions: [grh_is_vacuum_model, grh_is_vacuum_heis_op, grh_is_vacuum_heis_rep, grh_heisenberg_is_vacuum, grh_rep_integrated]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Heisenberg.IsVacuum.wiener_bound"
  module: "Lib.Weil.Construction.OrthogonalSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/OrthogonalSum.lean"
  lines: "37-59"
  statement_hash: "a60f0544fa39"
  proof_hash: "fca0f526b35b"
---

## Statement

Let $`W`$ and $`W_1`$ be second-countable, locally compact abelian topological groups with their Borel measurable structures and additive Haar measures $`\mu`$ and $`\mu_1`$, respectively. Assume that $`W_1`$ is Hausdorff. Let $`H`$ be a Heisenberg structure on $`W`$, given by a continuous, unit-modulus bicharacter $`\beta`$ with $`\beta(x,x)=1`$ for all $`x\in W`$. Let $`e\colon W\to\mathbb C`$ be a [vacuum](../definitions/grh_heisenberg_is_vacuum.md) for $`(H,\mu)`$. Thus $`e`$ is continuous, integrable, even, real-valued, and satisfies $`e(0)=1`$ and, for all $`y,x\in W`$,

```math
\int_W e(z)\beta(z,y)\beta(z+y,x)e(x-(z+y))\,d\mu(z)=e(y)e(x).
```

Write $`\mathcal S(H)`$ for the [vacuum model](../definitions/grh_is_vacuum_model.md), the space of integrable functions $`v\colon W\to\mathbb C`$ satisfying $`v(x)=\int_W v(y)\beta(y,x)e(x-y)\,d\mu(y)`$ at every $`x\in W`$, with its $`L^1(\mu)`$ norm. For $`a\in W`$, write $`\varrho(a)`$ for the [Heisenberg operator](../definitions/grh_is_vacuum_heis_op.md) on $`\mathcal S(H)`$ given by $`(\varrho(a)v)(z)=\beta(a,z)v(z-a)`$.

Let $`X`$ be a complex Banach space and $`T\colon \mathcal S(H)\to X`$ a continuous complex-linear map. Let $`u\in \mathcal S(H)`$ satisfy $`u(0)\ne0`$, let $`\kappa\colon W_1\to W`$ be a continuous additive homomorphism, and let $`g\colon W_1\to X`$ be $`\mu_1`$-integrable. Suppose $`t\colon W\to W_1`$ is a function such that, for every $`z\in W`$ and $`x\in W_1`$,

```math
\|T(\varrho(z+\kappa(x))u)\|_{\mathrm e}=\|g(t(z)+x)\|_{\mathrm e}.
```

Then there exist a compact set $`B\subseteq W_1`$ and a finite nonnegative real number $`M`$ such that, for every additive group $`I`$, every additive homomorphism $`\phi\colon I\to W_1`$, and every $`v\in \mathcal S(H)`$,

```math
\sum_{i\in I}\|T(\varrho(\kappa(\phi(i)))v)\|_{\mathrm e}
\le \#\phi^{-1}(B)\,M\,\|v\|_{\mathrm e}.
```

Here $`\|\cdot\|_{\mathrm e}`$ is the norm regarded as an extended nonnegative real. The sum is the supremum of the sums over finite subsets of $`I`$. The extended cardinality $`\#\phi^{-1}(B)\in[0,\infty]`$ is the ordinary cardinality for finite sets and $`\infty`$ for infinite sets, with multiplication in $`[0,\infty]`$ using $`0\cdot\infty=\infty\cdot0=0`$.

## Proof

Every vector in $`\mathcal S(H)`$ is a continuous function by the [continuity of functions in the vacuum model](grh_is_vacuum_continuous.md). In particular, $`y\mapsto |u(-\kappa(y))|`$ is continuous on $`W_1`$ and is positive at $`0`$. Choose a compact neighbourhood $`K`$ of $`0`$ in $`W_1`$. There is an open neighbourhood of $`0`$ contained in $`K`$ on which $`|u(-\kappa(y))|`$ is bounded below by a positive constant. Haar measure is positive on that neighbourhood and finite on $`K`$. Since the function is bounded on $`K`$, it follows that

```math
0< A:=\int_K |u(-\kappa(y))|\,d\mu_1(y)<\infty.
```

Choose a positive integer $`r`$ with $`rA\ge1`$, and put $`B=K-K`$ and $`M=r\int_{W_1}\|g(x)\|\,d\mu_1(x)+1`$. The set $`B`$ is compact as the image of $`K\times K`$ under subtraction. Integrability of $`g`$ makes $`M`$ finite, and $`M\ge1`$.

Fix $`I,\phi,v`$ as in the conclusion. If $`v=0`$, all summands and the right-hand side are zero. If $`v\ne0`$ and $`\phi^{-1}(B)`$ is infinite, the right-hand side is $`\infty`$. It therefore suffices to treat the case $`n=\#\phi^{-1}(B)<\infty`$. Put $`a_i=\phi(i)`$ and define the nonnegative function

```math
F(z,x)=|v(z)|\,\|T(\varrho(z+\kappa(x))u)\|.
```

This function is jointly measurable by continuity of $`v`$, $`\kappa`$, and $`T`$, and joint continuity of the action of the [Heisenberg representation](../definitions/grh_is_vacuum_heis_rep.md) $`\varrho`$. Second countability gives the product Borel measurable structure and, together with local compactness, a countable cover of each group by compact sets. The Haar measures are therefore $`\sigma`$-finite. For each fixed $`z`$, the hypothesis and translation invariance of $`\mu_1`$ give

```math
\int_{W_1}F(z,x)\,d\mu_1(x)=|v(z)|\int_{W_1}\|g(x)\|\,d\mu_1(x).
```

This uses translation by the fixed element $`t(z)`$ in each section. The joint measurability needed for Tonelli's theorem comes from the displayed definition of $`F`$. Thus the double integral of $`F`$ is $`\|v\|\int_{W_1}\|g(x)\|\,d\mu_1(x)`$, using the formula for the norm in the vacuum model.

For $`i\in I`$ and $`y\in W_1`$, apply the [evaluation-at-zero formula for the integrated Heisenberg action](grh_gap_integrated_eq_smul.md) to the [integrated form](../definitions/grh_rep_integrated.md) $`I_\varrho`$ of the model representation, with $`v`$ as the integrating vector and $`w=\varrho(\kappa(y))u`$ as the vector acted on, to get $`I_\varrho(v)w=w(0)v`$. Since $`W`$ is a second-countable topological abelian group with its Borel measurable structure and $`e`$ is a vacuum for $`(H,\mu)`$, the vacuum model $`\mathcal S(H)`$ is complete for its $`L^1(\mu)`$ norm by part 1 of [completeness of the vacuum model](grh_weil_model_complete_schwartz_bruhat.md). Because $`X`$ is also complete and $`T\circ\varrho(\kappa(a_i))\colon\mathcal S(H)\to X`$ is continuous and complex-linear, we may apply the [commutation of continuous linear maps with the integrated Heisenberg action](grh_map_integrated_eq_integral.md) with the map $`T\circ\varrho(\kappa(a_i))`$. Since $`\beta(\kappa(y),0)=1`$, we have $`w(0)=u(-\kappa(y))`$, and by complex linearity of $`T\circ\varrho(\kappa(a_i))`$ the result is

```math
u(-\kappa(y))T(\varrho(\kappa(a_i))v)
=\int_W v(z)\,T\bigl(\varrho(\kappa(a_i))\varrho(z)\varrho(\kappa(y))u\bigr)\,d\mu(z).
```

The integrand is strongly measurable by continuity and second countability of $`W`$, and its norm is bounded by $`|v(z)|\,\|T\|\,\|u\|`$ because the operators $`\varrho`$ are isometries. By the multiplication law of $`\varrho`$, the product of the three operators acts as $`\varrho(z+\kappa(a_i+y))`$ times a scalar of modulus one. Complex linearity of $`T`$ removes that scalar from the norm. Taking norms and bounding the norm of a Bochner integral by the integral of the norm gives

```math
|u(-\kappa(y))|\,\|T(\varrho(\kappa(a_i))v)\|
\le \int_W F(z,a_i+y)\,d\mu(z).
```

Integrate over $`y\in K`$, use $`rA\ge1`$, and change variables $`x=a_i+y`$ by translation invariance. By Tonelli's theorem this yields

```math
\|T(\varrho(\kappa(a_i))v)\|
\le r\int_W\int_{a_i+K} F(z,x)\,d\mu_1(x)\,d\mu(z).
```

For fixed $`x\in W_1`$, let $`J_x=\{i\in I:x\in a_i+K\}`$. If $`J_x`$ is nonempty, fix $`j\in J_x`$. For every $`i\in J_x`$ one has

```math
\phi(i-j)=a_i-a_j=(x-a_j)-(x-a_i)\in K-K=B.
```

Right translation by $`-j`$ is injective on $`I`$, so $`i\mapsto i-j`$ embeds $`J_x`$ into $`\phi^{-1}(B)`$. Consequently every $`x`$ belongs to at most $`n`$ of the translates $`a_i+K`$, counted by index. For any finite subset $`J\subseteq I`$, summing the preceding integral inequality and using this multiplicity bound gives

```math
\sum_{i\in J}\|T(\varrho(\kappa(a_i))v)\|
\le rn\int_W\int_{W_1}F(z,x)\,d\mu_1(x)\,d\mu(z)
=rn\|v\|\int_{W_1}\|g(x)\|\,d\mu_1(x)
\le nM\|v\|.
```

Taking the supremum over finite $`J`$ gives the asserted extended nonnegative sum bound.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/OrthogonalSum.lean#L37-L59)

```lean
/-- Wiener-type bound: T bounded, κ: W₁ → W a continuous homomorphism, u(0) ≠ 0, ‖Tρ(z+κx)u‖ =
‖g(t(z)+x)‖, g integrable. Some compact B ⊆ W₁ and M give ∑_i ‖Tρ(κφ(i))v‖ ≤ #φ⁻¹(B)·M·‖v‖
for all homomorphisms φ: I → W₁ and all v. -/
lemma IsVacuum.wiener_bound [LocallyCompactSpace W]
    [T2Space W₁] (T : Model H →L[ℂ] X) {u} (hu : u 0 ≠ 0) (κ : _ →ₜ+ W) {g :
  _ → X} (hg : Integrable g μ₁) (t : W → _) (h : ∀ z x, ‖T (heisOp (z + κ x) u)‖ₑ = ‖g
  (t z + x)‖ₑ) : ∃ B, IsCompact B ∧ ∃ M : NNReal, ∀ {I} [AddGroup I] (φ : I →+ _) v,
  ∑' i, ‖T (heisOp (κ (φ i)) v)‖ₑ ≤ (φ ⁻¹' B).encard * M * ‖v‖ₑ := by
  obtain ⟨m, K, k, o⟩ := (continuous u).enorm.comp κ.2.neg, exists_compact_mem_nhds (0 : W₁)
  let ⟨r, hr⟩ := exists_nat_mul_gt ((setLIntegral_pos_iff m.measurable).2
    (μ₁.measure_pos_of_mem_nhds ((m.continuousAt.eventually_ne (by simpa)).and o))).ne' one_ne_top
  refine ⟨_, k.neg.add k, r * ‖hg.toL1‖₊ + 1, fun φ v ↦ ?_⟩
  cases e : encard _ <;> by_cases v = 0 <;> simp [*]
  grw [← le_self_add, mul_assoc, mul_assoc, show _ * ‖v‖ₑ = ∫⁻ z, ∫⁻ x, ‖v z‖ₑ * ‖T (heisOp (z + κ
    x) u)‖ₑ ∂μ₁ ∂μ by simp [*, v.2.1, ↓lintegral_const_mul', mul_comm, lintegral_add_left_eq_self
    (‖g ·‖ₑ), ← Integrable.enorm_toL1]; exact mul_comm .., lintegral_lintegral_swap (by fun_prop),
    ← nsmul_eq_mul,
    ← mul_smul_comm, ← μ₁.restrict_le_self, ← lintegral_smul_measure, ← sum_restrict_le (fun i ↦
    measurable_sub_const (φ i) k.measurableSet) fun _ ↦ e ▸ encard_le_encard_of_injOn (fun γ h ↦
    ⟨_, neg_mem_neg.2 h, _, (Classical.epsilon_spec_aux ⟨0⟩ _ ⟨_, h⟩ :), by simp; rfl⟩)
    sub_left_injective.injOn, lintegral_sum_measure, ← ENNReal.tsum_mul_left]; gcongr
  grw [← (measurePreserving_add_left ..).setLIntegral_comp_preimage_emb
    (measurableEmbedding_addLeft (φ i)), ← one_mul ‖_‖ₑ, hr, mul_assoc, lintegral_mul_const_le]
  gcongr; simp [preimage]
  simpa [norm_smul, ← ofReal_norm, add_left_comm] using (heisRep.map_integrated_eq_integral
    (T ∘L heisOp ..) v (heisOp _ u) ▸ enorm_integral_le_lintegral_enorm _ :)
```
