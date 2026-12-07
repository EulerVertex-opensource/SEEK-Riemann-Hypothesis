---
type: lemma
title: "Integration against the orbit measure in Iwasawa coordinates"
status: draft
source:
  kind: note
depends_on: [grh_is_mul_right_invariant_of_finite_covolume, grh_lintegral_iwasawa, grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_subgroup_qms]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "integral_orbitMeasure_iwasawa"
  module: "Lib.Adelic.QuotientMeasure.IwasawaIntegration"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/QuotientMeasure/IwasawaIntegration.lean"
  lines: "53-82"
  statement_hash: "6d32fe538b7d"
  proof_hash: "86ba7ab5a77c"
---

## Statement

Let $`G`$ and $`M`$ be locally compact Polish topological groups with their Borel measurable structures, and let $`w:M\to\mathbb R`$. Let $`\mu`$ and $`\nu`$ be Haar measures on $`G`$ and $`M`$, respectively, each also right invariant. Let $`N,K,\Gamma\le G`$, with $`K`$ compact, and let $`\kappa`$ and $`\lambda`$ be Haar measures on $`K`$ and $`N`$, respectively. Let $`i:M\to G`$ be a group homomorphism. Assume $`N`$ is closed, $`w`$ is continuous and strictly positive, and $`i`$ is continuous. Assume every $`g\in G`$ has a factorization $`g=n i(m)k`$ with $`n\in N`$, $`m\in M`$, and $`k\in K`$. For every $`m\in M`$ and every measurable $`f:G\to[0,\infty]`$, assume

```math
\int_N f(i(m)n i(m)^{-1})\,d\lambda(n)
= w(m)\int_N f(n)\,d\lambda(n).
```

Assume that $`i(a)\in N`$ implies $`a=1`$ for every $`a\in M`$. Let $`D`$ be a countable index set, let $`\delta:D\to M`$ be injective, and let $`\alpha`$ be an s-finite measure on $`M`$. For every measurable $`f:M\to[0,\infty]`$, assume

```math
\int_M f(m)\,d\nu(m)
=\int_M \sum_{d\in D}f(\delta(d)m)\,d\alpha(m).
```

Assume $`i(\delta(d))\in\Gamma`$ for every $`d\in D`$, and for every $`g\in\Gamma`$ assume there is a $`d\in D`$ with $`g i(\delta(d))\in N`$. Suppose $`\Gamma`$ has the discrete subspace topology and $`S=\Gamma\cap N`$ is cocompact in $`N`$. Here cocompactness means that some compact $`C\subseteq N`$ contains a left $`S`$-translate of every point of $`N`$.

Write $`\beta_\Gamma\mu`$ for the [cutoff-weighted measure](../definitions/grh_subgroup_qms.md) on $`G`$ with density $`\beta_\Gamma`$ relative to $`\mu`$, where $`\beta_\Gamma:G\to[0,\infty]`$ is the chosen measurable cutoff satisfying $`\sum_{\gamma\in\Gamma}\beta_\Gamma(\gamma x)=1`$ for every $`x\in G`$. There exists a real $`c\ne 0`$ such that for every measurable $`F:G\to\mathbb C`$ invariant under left multiplication by both $`N`$ and $`\Gamma`$, the following holds. If

```math
\Theta(m,k)=w(m)F(i(m)k),\qquad (m,k)\in M\times K,
```

is integrable with respect to $`\alpha\otimes\kappa`$, then $`F`$ is integrable with respect to $`\beta_\Gamma\mu`$ and

```math
\int_G F(x)\,d(\beta_\Gamma\mu)(x)
=c\int_{M\times K}\Theta(m,k)\,d(\alpha\otimes\kappa)(m,k).
```

## Proof

Let $`S=\Gamma\cap N`$, viewed as a subgroup of $`N`$, and consider the cutoff-weighted measure $`\beta_S\lambda`$ on $`N`$. Since $`G`$ is a locally compact Polish topological group with its Borel measurable structure, $`G`$ is locally compact, second countable, and Hausdorff; its closed subgroup $`N`$ inherits local compactness, second countability, and the Hausdorff property, with its Borel measurable structure. As a subspace of the discrete subgroup $`\Gamma`$, the subgroup $`S`$ has the discrete subspace topology in $`N`$, and both $`\Gamma`$ and $`S`$ are countable as discrete subspaces of second-countable spaces. Applying part 3 of [Cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md) to $`\Gamma\le G`$ and to $`S\le N`$ yields measurable cutoffs $`\beta_\Gamma:G\to[0,\infty]`$ and $`\beta_S:N\to[0,\infty]`$ satisfying $`\sum_{\gamma\in\Gamma}\beta_\Gamma(\gamma g)=1`$ for all $`g\in G`$ and $`\sum_{s\in S}\beta_S(sn)=1`$ for all $`n\in N`$, so the chosen densities in $`\beta_\Gamma\mu`$ and $`\beta_S\lambda`$ have these cutoff properties. For any measurable $`g:N\to[0,\infty]`$, Tonelli's theorem for the countable sum, left invariance of $`\lambda`$, and $`\sum_{s\in S}\beta_S(s^{-1}x)=\sum_{s\in S}\beta_S(sx)=1`$ give the unfolding identity $`\int_N\sum_{s\in S}g(sn)\,d(\beta_S\lambda)(n)=\int_N g(x)\,d\lambda(x)`$. Let $`C\subseteq N`$ be a compact set meeting every left $`S`$-orbit; then $`C`$ is closed (hence Borel measurable) in the Hausdorff group $`N`$ and $`\sum_{s\in S}\mathbf 1_C(sn)\ge 1`$ for every $`n\in N`$, so unfolding with $`g=\mathbf 1_C`$ gives $`v=(\beta_S\lambda)(N)\le\lambda(C)<\infty`$ because the Haar measure $`\lambda`$ is finite on compact sets. Unfolding with $`g=1`$ shows $`v>0`$, since $`v=0`$ would force $`\lambda(N)=0`$, contradicting that $`\lambda`$ is a nonzero Haar measure. Thus $`0< v<\infty`$, and [Unimodularity from finite covolume](grh_is_mul_right_invariant_of_finite_covolume.md) then gives right invariance of $`\lambda`$.

Apply the [Iwasawa integration formula for nonnegative measurable functions](grh_lintegral_iwasawa.md) to obtain $`b\in[0,\infty]`$ such that for every measurable $`f:G\to[0,\infty]`$,

```math
b\int_G f(x)\,d\mu(x)
=\int_K\int_M\int_N f(i(m)n k)\,d\lambda(n)\,d\nu(m)\,d\kappa(k).
```

Taking $`f=1`$ shows $`b\ne 0`$, since the right-hand side is the product of the strictly positive total masses of $`\lambda`$, $`\nu`$, and $`\kappa`$.

For fixed $`k`$, the function $`m\mapsto\int_N f(i(m)n k)\,d\lambda(n)`$ is measurable by joint measurability of the integrand and measurability of the parameter integral. Apply the hypothesis on $`\alpha`$ to this function. For each $`d\in D`$, the homomorphism property gives $`i(\delta(d)m)=i(\delta(d))i(m)`$. Apply the conjugation hypothesis at $`m`$ to the measurable function $`x\mapsto f(i(\delta(d))x i(m)k)`$. This replaces the inner integral of $`f(i(\delta(d))i(m)n k)`$ by $`w(m)`$ times the integral of $`f(i(\delta(d))n i(m)k)`$. Tonelli's theorem therefore gives

```math
b\int_G f\,d\mu
=\int_{M\times K} w(m)\sum_{d\in D}\int_N
f(i(\delta(d))n i(m)k)\,d\lambda(n)\,d(\alpha\otimes\kappa)(m,k).
```

All sums and integrals in this identity are nonnegative. The Haar measures here are sigma-finite, and the Tonelli step with $`\alpha`$ uses s-finiteness, by writing $`\alpha`$ as a countable sum of finite measures and applying monotone convergence.

The map $`(d,s)\mapsto i(\delta(d))s`$ is a bijection $`D\times S\to\Gamma`$. Indeed, if $`i(\delta(d))s=i(\delta(e))t`$, then $`i(\delta(e)^{-1}\delta(d))=t s^{-1}\in N`$. The hypothesis on $`i`$ implies $`\delta(d)=\delta(e)`$, so injectivity of $`\delta`$ gives $`d=e`$, and cancellation gives $`s=t`$. For surjectivity, apply the hypothesis on $`\Gamma`$ to $`\gamma^{-1}`$. It gives $`d`$ such that $`s_0=\gamma^{-1}i(\delta(d))\in N`$. Since also $`s_0\in\Gamma`$, we have $`s_0\in S`$ and $`\gamma=i(\delta(d))s_0^{-1}`$.

Apply unfolding a nonnegative integral against the orbit measure on $`N`$ to $`n\mapsto f(i(\delta(d))n i(m)k)`$ for each $`d,m,k`$. Its hypotheses hold because the action is measurable left multiplication, $`\lambda`$ is left invariant, and counting measure on $`S`$ is sigma-finite and invariant under inversion. This expresses the integral against $`\lambda`$ as the integral against $`\beta_S\lambda`$ of the sum over left translates by $`S`$. Interchanging the nonnegative sum over $`D`$ with the $`\beta_S\lambda`$ integral and using the bijection gives

```math
b\int_G f\,d\mu
=\int_{M\times K} w(m)\int_N\sum_{\gamma\in\Gamma}
 f(\gamma n i(m)k)\,d(\beta_S\lambda)(n)\,d(\alpha\otimes\kappa)(m,k).
```

Let $`H:G\to[0,\infty]`$ be measurable and left invariant under $`\Gamma`$ and $`N`$. Substitute $`f=\beta_\Gamma H`$. The density formula makes the left-hand side $`b\int_G H\,d(\beta_\Gamma\mu)`$. On the right, $`\Gamma`$-invariance of $`H`$ makes its value constant in the sum over $`\gamma`$, and the cutoff identity makes the sum of the cutoff factors equal to one. The resulting value is $`H(n i(m)k)=H(i(m)k)`$ by $`N`$-invariance. Thus

```math
b\int_G H\,d(\beta_\Gamma\mu)
=v\int_{M\times K} w(m)H(i(m)k)\,d(\alpha\otimes\kappa)(m,k).
\qquad\text{(1)}
```

Choose $`c=v/b`$ if $`b<\infty`$, interpreting $`v`$ and $`b`$ as real numbers in that case, and choose $`c=1`$ if $`b=\infty`$. In both cases $`c`$ is nonzero and depends only on the data fixed before $`F`$. Now let $`F`$ satisfy the stated hypotheses. With $`H=|F|`$, the integral on the right of (1) is the integral of $`|\Theta|`$, since $`w`$ is positive. It is finite by the assumed integrability.

If $`b<\infty`$, then $`b>0`$, so (1) gives $`\int_G|F|\,d(\beta_\Gamma\mu)<\infty`$. Measurability into the separable Banach space $`\mathbb C`$ gives strong measurability, hence $`F`$ is integrable. Apply (1) to the positive and negative parts of each of $`\Re F`$ and $`\Im F`$. These functions are measurable and have the required invariances. Their integrals on each side are finite by the bounds from $`|F|`$ and $`|\Theta|`$. Multiplication by $`w(m)>0`$ commutes with taking these parts, so subtraction and combination of the real and imaginary identities give the formula with $`c=v/b`$.

If $`b=\infty`$, the finite right-hand side of (1) for $`H=|F|`$ forces $`\int_G |F|\,d(\beta_\Gamma\mu)=0`$. In $`[0,\infty]`$ one has $`\infty\cdot 0=0`$, so (1) and $`v>0`$ also give $`\int_{M\times K}|\Theta|\,d(\alpha\otimes\kappa)=0`$. Thus $`F`$ is zero $`\beta_\Gamma\mu`$-almost everywhere and is integrable, and $`\Theta`$ is zero $`(\alpha\otimes\kappa)`$-almost everywhere. Both complex integrals are zero, giving the identity with $`c=1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/QuotientMeasure/IwasawaIntegration.lean#L53-L82)

```lean
/-- In Iwasawa coordinates G = N i(M) K, let Γ be discrete, contain all i(δ_d), lie in ⋃N·i(δ_d)⁻¹,
with Γ∩N cocompact in N. For F invariant under N, Γ: ∫F over the quotient is c∫w(m)F(i(m)k), if
convergent, m over a measure unfolding ν along δ; c ≠ 0. -/
lemma integral_orbitMeasure_iwasawa (j : ∀ a, i a ∈ N → a = 1) {D} [Countable D] {δ : D → M} (hd :
  Injective δ) α [SFinite α] (hα : ∀ f, Measurable f → ∫⁻ m, f m ∂ν = ∫⁻ m, ∑' d, f (δ d * m) ∂α)
  (hΔ : ∀ d, i (δ d) ∈ Γ) (hΓ : ∀ g ∈ Γ, ∃ d, g * i (δ d) ∈ N) [DiscreteTopology Γ]
  (hv : (Γ.subgroupOf N).Cocpt) : ∃ c ≠ (0 : ℝ), ∀ F : G → ℂ, Measurable F → N.FixesLeft F →
  Γ.FixesLeft F → let Θ (p : M × K) := w p.1 * F (i p.1 * p.2)
  Integrable Θ (α.prod κ) → Integrable F (Γ.qms μ) ∧ (Γ.qms μ)[F] = c * integral (α.prod κ) Θ := by
  set S := Γ.subgroupOf N
  obtain ⟨v, m⟩ := isFiniteMeasure_quotMeasure_of_cocompact lam hv,
    hw.fst' (Y := K).measurable.ennreal_ofReal
  have ⟨c, I⟩ := have :=
      isMulRightInvariant_of_finite_covolume v; lintegral_iwasawa w μ ν κ i hN h₀ hi H L
  use update id 0 1 (c⁻¹ * S.qms lam ⊤).toReal, by grind, fun F hF F1 _ _ ↦
    have h := (identDistrib_orbitMeasure_of_unfold (μ := c • μ) (.id (@count Γ _)) ⟨by fun_prop,
      ext_of_lintegral _ fun f _ ↦ ?_⟩ ?_ ?_ (by bound)).trans (.trans (.of_ae_eq ?_ (.of_forall
      (F1 _ ·.2.2 _))) (.comp (u := fun p ↦ F (i p.1 * p.2)) (HasLaw.identDistrib ⟨?_, map_fst_prod⟩
      .id) ?_)); fun a e t ↦ by by_cases c = ∞ <;> simp_all [Integrable, -withDensity_apply,
      HasFiniteIntegral, lt_top_iff_ne_top, mul_eq_top, le_of_lt, mul_assoc, ne, toReal_eq_zero_iff,
      hF.aestronglyMeasurable, integral_withDensity_eq_integral_toReal_smul, left_ne_zero_of_mul (mt
      (I 1 measurable_one).trans (by simp [ne]))] (h.integrable_iff.2 (.smul_measure
    ((integrable_withDensity_iff_integrable_smul' m (by simp)).2 (by simpa [*, le_of_lt])) v.1.ne))
    h.symm.integral_eq (enorm_integral_le_lintegral_enorm (μ := Γ.qms μ) F)
  simp (disch := fun_prop) [lintegral_prod, lintegral_map, ← I]
  rw [lintegral_withDensity_eq_lintegral_mul, lintegral_prod_symm, funext fun _ ↦ hα ..]
  congr! with k m; any_goals fun_prop
  simp (disch := fun_prop) [fun a ↦ by simpa [mul_assoc] using L m (f <| a * · * i m * k),
    Subgroup.smul_def, mul_assoc,
    ← (Equiv.ofBijective (fun p : D × S ↦ (⟨_, hΔ p.1⟩ * ⟨_, p.2.2⟩ : Γ)) ⟨fun (_, _) (_, _) h ↦ by
    simpa [hd (inv_mul_eq_one.1 (j _ (by simpa [QuotientGroup.eq] using congr(($h : G ⧸ N)))))]
      using h, fun g ↦ (hΓ _ g⁻¹.2).elim fun d h ↦ ⟨(d, ⟨⟨_, h⟩, mul_mem g⁻¹.2 (hΔ d)⟩⁻¹),
    by simp⟩⟩).tsum_eq, lintegral_tsum, ← lintegral_orbitMeasure_lintegral (ν := @count S _)]
```
