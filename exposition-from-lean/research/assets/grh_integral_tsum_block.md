---
type: lemma
title: "Unfolding integrals over the saturation of a block"
status: draft
source:
  kind: note
depends_on: [lib_quotient_integral_in_stages, grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_subgroup_qms, grh_has_cutoff, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "integral_tsum_block"
  module: "Lib.Adelic.QuotientMeasure.CocompactIntegrable"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/QuotientMeasure/CocompactIntegrable.lean"
  lines: "106-126"
  statement_hash: "1e45960964f5"
  proof_hash: "50abaa2ebb74"
---

## Statement

Let $`\Lambda`$ be a group and $`G`$ a locally compact, second-countable Hausdorff topological group equipped with its Borel $`\sigma`$-algebra. Let $`Y`$ be a countable set with a left $`\Lambda`$-action, and let $`i\colon\Lambda\to G`$ be an injective group homomorphism. Let $`\Gamma,S\le G`$ with $`\Gamma`$ discrete in the subspace topology, $`i(\Lambda)=\Gamma`$, and $`S\le\Gamma`$. Let $`\mu`$ be a left Haar measure on $`G`$.

For $`H=\Gamma,S`$, write $`\beta_H\mu`$ for the [cutoff-weighted measure](../definitions/grh_subgroup_qms.md) on $`G`$ obtained by weighting $`\mu`$ by the density $`\beta_H\colon G\to[0,\infty]`$ chosen for the left action of $`H`$ with counting measure.

Let $`C,D\subseteq Y`$. Assume that for every $`\gamma\in\Lambda`$ and every $`y\in C`$, one has $`\gamma\cdot y\in C`$ if and only if $`i(\gamma)\in S`$. Assume also that for every $`y\in Y`$, one has $`y\in D`$ if and only if there exists $`\gamma\in\Lambda`$ with $`\gamma\cdot y\in C`$. Let $`k\colon Y\times G\to\mathbb C`$ satisfy that $`k(y,\cdot)`$ is measurable for every $`y\in Y`$ and that $`k(\gamma\cdot y,i(\gamma)x)=k(y,x)`$ for every $`\gamma\in\Lambda`$, $`y\in Y`$, and $`x\in G`$.

Suppose at least one of the following two nonnegative integrals is finite:

```math
\int_G \sum_{y\in D}|k(y,x)|\,d(\beta_\Gamma\mu)(x),\qquad
\int_G \sum_{y\in C}|k(y,x)|\,d(\beta_S\mu)(x).
```

Then $`x\mapsto\sum_{y\in C} k(y,x)`$ is integrable with respect to $`\beta_S\mu`$, and both equalities hold:

```math
\begin{aligned}
\int_G \sum_{y\in D}k(y,x)\,d(\beta_\Gamma\mu)(x)
&=\int_G \sum_{y\in C}k(y,x)\,d(\beta_S\mu)(x),\\
\sum_{y\in D}\int_G k(y,x)\,d(\beta_\Gamma\mu)(x)
&=\int_G \sum_{y\in C}k(y,x)\,d(\beta_S\mu)(x).
\end{aligned}
```

All complex sums are unordered sums, with value zero for a nonsummable family.

## Proof

By analogy with [integration in stages](../library/bourbaki_integration/assets/lib_quotient_integral_in_stages.md) for $`S\subseteq\Gamma`$ (which additionally requires the modular-function condition $`\Delta_G|_\Gamma=\Delta_\Gamma=1`$), we prove the stated identities directly by a cutoff calculation that uses only the left invariance of $`\mu`$.

**Existence and normalization of the cutoffs.** The group $`G`$ is locally compact, second-countable, and Hausdorff with its Borel $`\sigma`$-algebra, and $`\Gamma\le G`$ is discrete in the subspace topology. Since $`S\le\Gamma`$, we have $`S=\Gamma\cap S`$, so $`S`$ inherits the discrete subspace topology from $`\Gamma`$. Applying part 3 of [cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md) to $`H=\Gamma`$ and $`H=S`$, the left action of each subgroup $`H`$ on $`G`$ admits a measurable counting-measure [cutoff](../definitions/grh_has_cutoff.md). By item 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md), the choice operator in the definition of $`\beta_H\mu`$ therefore selects a measurable density $`\beta_H\colon G\to[0,\infty]`$ satisfying $`\sum_{h\in H}\beta_H(hx)=1`$ for every $`x\in G`$. Since $`1\in H`$, we have $`\beta_H(x)\le 1`$ for every $`x\in G`$; in particular, as $`\mu`$ is finite on compact sets and $`G`$ is $`\sigma`$-compact, $`\mu`$ and hence both $`\beta_\Gamma\mu`$ and $`\beta_S\mu`$ are $`\sigma`$-finite. Moreover, because $`i\colon\Lambda\to G`$ is injective with image $`\Gamma`$, we have $`\sum_{\gamma\in\Lambda}\beta_\Gamma(i(\gamma)x)=\sum_{h\in\Gamma}\beta_\Gamma(hx)=1`$ for every $`x\in G`$.

**Claim.** For every function $`\varphi\colon Y\times G\to[0,\infty]`$ with each $`\varphi(y,\cdot)`$ measurable and $`\varphi(\gamma\cdot y,i(\gamma)x)=\varphi(y,x)`$ for all $`\gamma,y,x`$,
```math
\int_G\sum_{y\in D}\varphi(y,x)\,d(\beta_\Gamma\mu)(x)=\int_G\sum_{y\in C}\varphi(y,x)\,d(\beta_S\mu)(x).
```

*Proof.* All terms are nonnegative, so sums and integrals may be interchanged freely (Tonelli; $`Y`$ and $`\Lambda`$ are countable, since $`\Gamma\cong\Lambda`$ is a discrete subgroup of a second-countable group). Insert $`1=\sum_{\gamma\in\Lambda}\beta_\Gamma(i(\gamma)x)`$ into the right side, substitute $`x\mapsto i(\gamma)^{-1}x`$ using left invariance of $`\mu`$, and use equivariance, $`\varphi(y,i(\gamma)^{-1}x)=\varphi(\gamma\cdot y,x)`$:
```math
\int_G\sum_{y\in C}\varphi(y,x)\,\beta_S(x)\,d\mu(x)=\int_G\sum_{y\in C}\sum_{\gamma\in\Lambda}\varphi(\gamma\cdot y,x)\,\beta_S\bigl(i(\gamma)^{-1}x\bigr)\,\beta_\Gamma(x)\,d\mu(x).
```
Group the pairs $`(y,\gamma)\in C\times\Lambda`$ according to $`z=\gamma\cdot y`$. Every such $`z`$ lies in $`D`$, by the hypothesis on $`D`$ (take $`\gamma^{-1}`$). Conversely, fix $`z\in D`$ and choose $`\gamma_0\in\Lambda`$ with $`y_0=\gamma_0^{-1}\cdot z\in C`$. The pairs with $`\gamma\cdot y=z`$ are $`(\gamma^{-1}\cdot z,\gamma)`$ with $`\gamma^{-1}\cdot z=(\gamma^{-1}\gamma_0)\cdot y_0\in C`$, and by the hypothesis on $`C`$ this holds exactly when $`i(\gamma^{-1}\gamma_0)\in S`$, that is, when $`i(\gamma)\in i(\gamma_0)S`$. Since $`S\le\Gamma=i(\Lambda)`$ and $`i`$ is injective, the elements $`\gamma\in\Lambda`$ with $`i(\gamma)\in i(\gamma_0)S`$ are indexed bijectively by $`s\in S`$ via $`i(\gamma)=i(\gamma_0)s`$, so the corresponding inner sum is
```math
\sum_{s\in S}\beta_S\bigl(s^{-1}i(\gamma_0)^{-1}x\bigr)=\sum_{s\in S}\beta_S\bigl(s\,i(\gamma_0)^{-1}x\bigr)=1.
```
Hence the right side equals $`\int_G\sum_{z\in D}\varphi(z,x)\,\beta_\Gamma(x)\,d\mu(x)`$.

**Integrability.** The Claim applied to $`\varphi=|k|`$ shows that the two nonnegative integrals in the hypothesis are equal, so both are finite. In particular $`\sum_{y\in C}|k(y,x)|<\infty`$ for $`\beta_S\mu`$-almost every $`x`$, and $`x\mapsto\sum_{y\in C}k(y,x)`$ is measurable ($`C`$ is countable) and dominated by $`\sum_{y\in C}|k(y,x)|`$, hence $`\beta_S\mu`$-integrable. Likewise $`\sum_{y\in D}k(y,x)`$ is $`\beta_\Gamma\mu`$-integrable.

**The first equality.** Repeat the computation in the proof of the Claim with $`k`$ in place of $`\varphi`$. Every interchange of sums and integrals is now justified by Fubini's theorem, because the same expressions with $`|k|`$ have the finite total just obtained. This gives $`\int_G\sum_{y\in D}k(y,x)\,d(\beta_\Gamma\mu)=\int_G\sum_{y\in C}k(y,x)\,d(\beta_S\mu)`$.

**The second equality.** Since $`\int_G\sum_{y\in D}|k(y,x)|\,d(\beta_\Gamma\mu)<\infty`$, Fubini's theorem for the countable sum over $`D`$ shows that the integrals $`\int_Gk(y,x)\,d(\beta_\Gamma\mu)`$, $`y\in D`$, are absolutely summable with sum $`\int_G\sum_{y\in D}k(y,x)\,d(\beta_\Gamma\mu)`$. Combined with the first equality, this gives the second.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/QuotientMeasure/CocompactIntegrable.lean#L106-L126)

```lean
/-- Unfolding over translates D of a block C: Λ ≅ Γ discrete, k measurable, equivariant, and for
y ∈ C, γy ∈ C iff γ ∈ S. If ∑_D|k_y| on Γ\G or ∑_C|k_y| on S\G has finite integral, ∑_C k_y
is integrable and ∫_{Γ\G}∑_D k_y = ∫_{S\G}∑_C k_y, also termwise. -/
lemma integral_tsum_block (h : ∫⁻ x, ∑' y : D, ‖k y x‖ₑ ∂Γ.qms μ < ∞ ∨ ∫⁻ x, ∑' y : C, ‖k y x‖ₑ
    ∂S.qms μ < ∞) : Integrable (∑' y : C, k y ·) (S.qms μ) ∧ ∫ x, ∑' y : D, k y x ∂Γ.qms μ = ∫ x, ∑'
    y : C, k y x ∂S.qms μ ∧ ∑' y : D, ∫ x, k y x ∂Γ.qms μ = ∫ x, ∑' y : C, k y x ∂S.qms μ := by
  let : MeasurableSpace Y := ⊤
  have := measurable_from_prod_countable_right (f := delta% k.uncurry) hm
  have I : IdentDistrib (fun (x, (y : D)) ↦ k y x) (fun (x, (y : C)) ↦ k y x) ((Γ.qms μ).prod
      count) ((S.qms μ).prod count) := ⟨by fun_prop, by fun_prop, ext_of_lintegral _ fun f _ ↦ by
    obtain ⟨⟨⟩, ⟨⟩⟩ := epsilon_spec (inf_of_le_right hS ▸ hasCutoff_count (_ ⊓ _)).1, hΓ
    simp (disch := fun_prop) [← lintegral_orbitMeasure_lintegral (ν := @count i.range _) (μ := μ)]
    simp_all [(tsum_subtype · fun y ↦ f <| k y ·), ← ENNReal.tsum_mul_left, i.ofInjective_apply,
      ← ENNReal.tsum_comm.trans (tsum_congr (toPerm · |>.tsum_eq _)), ← (i.ofInjective hi).tsum_eq]
    congr!
    split
    cases ‹_›
    rw [← ((i.ofInjective hi).symm.1.trans (.mulRight ‹_›)).tsum_eq,
      ← (S.inclusion_injective hS).tsum_eq]
    repeat aesop⟩
  have ⟨J, K⟩ := (inf_eq_sup.2 I.integrable_iff.eq).ge (by simpa (disch := fun_prop) [Integrable,
    HasFiniteIntegral, Measurable.aestronglyMeasurable])
  simpa [← integral_count_eq_tsum, ← integral_prod_symm _ J, integral_prod, *,
    K.integral_prod_left] using I.integral_eq
```
