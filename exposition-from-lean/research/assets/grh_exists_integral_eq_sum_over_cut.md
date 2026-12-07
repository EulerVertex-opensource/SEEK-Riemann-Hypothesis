---
type: lemma
title: "Unfolding a Bessel period into a finite coset sum"
status: draft
source:
  kind: note
depends_on: [grh_integral_quot_measure_stages, grh_snd_mem_bessel_fin, lib_bruhat_function_proper_action, grh_cover_multiplicity_smul, grh_is_cocompact_rat_bessel, lib_cocompact_discrete_subgroup_lattice, grh_is_mul_right_invariant_of_finite_covolume, grh_adelic_cutoff_finite_volume_level, lib_haar_measure_uniqueness, grh_mem_bessel_group_iff]
uses_definitions: [grh_weil_data, grh_grading_is_generic, grh_rat_bessel, grh_bessel_fin, grh_cover_multiplicity, grh_bessel_measure, grh_std_level_index, grh_has_cutoff, grh_bessel_group, grh_space_2, grh_grading_2, grh_subgroup_qms, grh_unipotent, grh_rat_coord_matrix, grh_grading_shift, grh_to_adele_2, grh_std_add_char, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.exists_integral_eq_sum_over_cut"
  module: "New.Seesaw.IntegralAsCosetSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IntegralAsCosetSum.lean"
  lines: "67-107"
  statement_hash: "3facc99abcee"
  proof_hash: "2dd27fba84ba"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, equipped with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ with distinguished element $`j\in E`$. Let $`n`$ and $`X`$ be finite index sets, $`s\in\mathbb N`$, $`\varepsilon:n\to\mathbb Z^\times`$, and $`N\in E`$. Fix a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) $`V`$ for $`(E,n,\varepsilon)`$ and a [grading](../definitions/grh_grading_2.md) $`Y`$ of $`V`$ with parameters $`(N,X,s)`$. Write $`G=G_\infty\times G_f`$ for the adelic unitary group with form $`\mathrm{diag}(\varepsilon)`$ at each infinite place and the identity form at the finite places, and $`\Gamma_V\subseteq G`$ for the image of the rational unitary group. Let $`B_Y`$ be the [Bessel subgroup](../definitions/grh_bessel_group.md), $`B_{Y,f}=\{p\in G_f:(1,p)\in B_Y\}`$ the [finite Bessel subgroup](../definitions/grh_bessel_fin.md), and $`R=B_Y(E)=\Gamma_V\cap B_Y`$ the [rational Bessel subgroup](../definitions/grh_rat_bessel.md). Let $`\beta_R\mu_G`$ be the [cutoff-weighted measure](../definitions/grh_subgroup_qms.md) for $`R`$ formed from the standard volume $`\mu_G`$ on $`G`$, and let $`\mu_Y=\beta_R\nu`$ be the [Bessel measure](../definitions/grh_bessel_measure.md) on $`B_Y`$, namely the [cutoff-weighted measure](../definitions/grh_subgroup_qms.md) for $`R\le B_Y`$ formed from the designated left Haar measure $`\nu`$ on $`B_Y`$ and its chosen counting-measure cutoff $`\beta_R`$. These are measures on $`G`$ and $`B_Y`$, respectively, obtained by weighting with the chosen cutoff for the left multiplication action of the rational subgroup with counting measure.

Let $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$. Fix an open subgroup $`A\le K_0`$ and a function $`a:G_\infty\to\mathbb C`$. There exists $`\kappa\in\mathbb C`$ such that the following holds for every $`P,y:G\to\mathbb C`$, every open subgroup $`J\le K_0`$, every finite subset $`T\subseteq G_f/J`$, and every $`b:G_f/J\to\mathbb C`$. The cosets in $`G_f/J`$ have the form $`vJ`$, and $`q(v)=vJ`$. For $`u\in G_f/J`$, set

```math
m(u)=\#\{r(B_{Y,f}\cap A):r\in B_{Y,f},\ r^{-1}\cdot u\in T\},
```

the [cover multiplicity](../definitions/grh_cover_multiplicity.md) $`\mathrm{mult}_{B_{Y,f},A}(T,u)`$, where the cardinality is recorded as zero if the set is infinite. Assume that $`P`$ is [generic](../definitions/grh_grading_is_generic.md) for $`Y`$, that $`y`$ is automorphic for $`V`$, and that their pointwise product $`f=Py`$ is integrable for $`\beta_R\mu_G`$. Genericity means that $`P`$ is continuous and left $`R`$-invariant and that for every $`g\in G`$ and $`h\in N_Y`$, the [unipotent subgroup](../definitions/grh_unipotent.md), for which $`M_V(h)-1`$ raises grades by at least two,

```math
P(hg)=\psi_E\!\left(\iota(j/2)\,\mathrm{tr}(\mathsf L_Y\,M_V(h))\right)P(g),
```

where $`M_V(h)`$ is the [matrix](../definitions/grh_rat_coord_matrix.md) of $`h`$ in rational coordinates, $`\mathsf L_Y`$ is the [shift matrix](../definitions/grh_grading_shift.md) of $`Y`$, $`\iota`$ is the [diagonal embedding](../definitions/grh_to_adele_2.md) $`E\hookrightarrow\mathbb A_E`$, and the value of the [standard additive character](../definitions/grh_std_add_char.md) $`\psi_E`$ is viewed in $`\mathbb C`$. Automorphy means that $`y`$ is continuous, left $`\Gamma_V`$-invariant, and right invariant under $`\{1\}\times K`$ for some open subgroup $`K\le G_f`$.

Assume also that $`u\in T`$ if and only if $`p\cdot u\in T`$ for every $`p\in B_{Y,f}\cap A`$ and $`u\in G_f/J`$, and that $`m(q(g_f))\ne0`$ whenever $`f(g)\ne0`$. Finally, assume that for every $`t=(t_\infty,t_f)\in G`$ with $`q(t_f)\in T`$,

```math
\int_{B_Y} f(rt)\,d\mu_Y(r)=[K_0:J]\,a(t_\infty)b(q(t_f)).
```

Then

```math
\int_G f(g)\,d(\beta_R\mu_G)(g)=\kappa\sum_{u\in T}m(u)^{-1}b(u).
```

The indices and multiplicities in complex expressions are viewed in $`\mathbb C`$. Inverses, natural-number cardinalities and Bochner integrals use items 1, 13 and 16, respectively, of the [total-function conventions](../definitions/grh_formalization_conventions.md).

## Proof

Write $`\mu_G=\mu_\infty\otimes\mu_f`$ for the standard product volume, so that $`\mu_f(K_0)=1`$, and let $`\nu`$ be the Haar measure on $`B_Y`$ used to define $`\mu_Y`$. The group $`B_Y`$ is closed in $`G`$. Its left action on $`G`$ is proper because $`(r,g)\mapsto(rg,g)`$ identifies $`B_Y\times G`$ with the closed subset of $`G\times G`$ consisting of pairs $`(h,g)`$ with $`hg^{-1}\in B_Y`$. The group $`G`$ is locally compact, Hausdorff and second countable, hence $`\sigma`$-compact. As a closed subgroup of $`G`$, $`B_Y`$ is also locally compact, Hausdorff and second countable, hence $`\sigma`$-compact. The subgroup $`R=\Gamma_V\cap B_Y`$ is discrete in $`B_Y`$ because $`\Gamma_V`$ is discrete in $`G`$, and hence $`R`$ is countable. By [part 3 of the cutoff theorem](grh_adelic_cutoff_finite_volume_level.md) applied to the discrete subgroup $`R`$ of the locally compact, second-countable Hausdorff group $`B_Y`$ with its Borel measurable structure, a cutoff exists for counting measure on $`R`$ acting by left multiplication on $`B_Y`$. The cutoff in $`\beta_R\mu_G`$ is chosen for the action on $`G`$. For the action on $`B_Y`$, the density $`\theta\colon B_Y\to[0,\infty]`$ chosen in the [cutoff-weighted measure](../definitions/grh_subgroup_qms.md) construction of the [Bessel measure](../definitions/grh_bessel_measure.md) $`\mu_Y=\beta_R\nu`$ is Borel measurable and satisfies $`\sum_{\gamma\in R}\theta(\gamma r)=1`$ for every $`r\in B_Y`$. For the given grading $`Y`$, the [matrix-entry criterion for Bessel membership](grh_mem_bessel_group_iff.md) says that $`g\in G`$ lies in $`B_Y`$ if and only if $`M_V(g)_{ik}=\delta_{ik}`$ whenever the grade of $`i`$ is at most that of $`k`$ and at least one of $`i,k`$ is a string index. Intersecting this characterization with $`\Gamma_V`$ gives exactly $`R`$. Hence [cocompactness of the rational Bessel subgroup](grh_is_cocompact_rat_bessel.md) gives a compact (hence closed and Borel measurable) set $`K\subseteq B_Y`$ meeting every coset $`Rr`$. By the cutoff identity for $`\theta`$, Tonelli's theorem for the countable sum over $`R`$, left invariance of $`\nu`$ (substituting $`\gamma^{-1}r`$ for $`r`$), and reindexing $`\gamma\mapsto\gamma^{-1}`$,

```math
\nu(K)
=\int_K\sum_{\gamma\in R}\theta(\gamma r)\,d\nu(r)
=\sum_{\gamma\in R}\int_{B_Y}\mathbf 1_K(r)\,\theta(\gamma r)\,d\nu(r)
=\sum_{\gamma\in R}\int_{B_Y}\mathbf 1_K(\gamma^{-1}r)\,\theta(r)\,d\nu(r)
=\int_{B_Y}\theta(r)\sum_{\gamma\in R}\mathbf 1_K(\gamma r)\,d\nu(r).
```

Since $`K`$ meets every coset $`Rr`$, we have $`\sum_{\gamma\in R}\mathbf 1_K(\gamma r)\ge 1`$ for every $`r\in B_Y`$, so $`(\beta_R\nu)(B_Y)=\mu_Y(B_Y)=\int_{B_Y}\theta(r)\,d\nu(r)\le\nu(K)<\infty`$, as $`K`$ is compact and $`\nu`$ is a Haar measure. This directly establishes the finite-covolume hypothesis for the subgroup orbit measure $`\beta_R\nu`$ on $`B_Y`$, so applying [unimodularity from finite covolume](grh_is_mul_right_invariant_of_finite_covolume.md) to the discrete subgroup $`R\le B_Y`$ and the left Haar measure $`\nu`$ gives right invariance of $`\nu`$. This Haar measure is nonzero, finite on compact sets and $`\sigma`$-finite (hence $`s`$-finite) on the $`\sigma`$-compact group $`B_Y`$, and the continuous proper left action of $`B_Y`$ on the Hausdorff $`\sigma`$-compact group $`G`$ is jointly Borel measurable by second countability. By [part 1 of the cutoff theorem](grh_adelic_cutoff_finite_volume_level.md), the continuous proper action [admits a cutoff](../definitions/grh_has_cutoff.md) with respect to $`\nu`$, by [the existence of Bruhat functions for proper actions](../library/bourbaki_integration/assets/lib_bruhat_function_proper_action.md). Choose the resulting measurable function $`\beta:G\to[0,\infty]`$, so that for every $`g\in G`$,

```math
\int_{B_Y}\beta(rg)\,d\nu(r)=1.
```

All integrals of nonnegative extended-real weights below are nonnegative integrals. The subgroup $`C=B_{Y,f}\cap A`$ is compact and open in $`B_{Y,f}`$, since $`B_{Y,f}`$ is closed and $`A`$ is compact and open in $`G_f`$. Let $`\eta`$ be left Haar measure on $`B_{Y,f}`$ normalized by $`\eta(C)=1`$. Define

```math
\alpha(x)=\int_{B_{Y,f}}\beta(x,v)\,d\eta(v),
\qquad
\kappa=\int_{G_\infty}a(x)\,d(\alpha\mu_\infty)(x),
```

where $`\alpha\mu_\infty`$ denotes the measure with density $`\alpha`$. The function $`\alpha`$ is measurable by Tonelli. This defines $`\kappa`$ before the choice of $`P,y,J,T,b`$.

Fix those choices and assume the hypotheses. Put $`\psi(u)=\mathbf 1_T(u)m(u)^{-1}`$ as a nonnegative weight, with inverse zero at zero, and put $`D=\{g:m(q(g_f))\ne0\}`$. Since $`J`$ is open, $`G_f/J`$ is discrete. Thus $`D`$ is measurable and $`\psi\circ q`$ is measurable. Let $`\lambda`$ be the measure on $`G`$ with density $`w(g)=\alpha(g_\infty)\psi(q(g_f))`$ relative to $`\mu_G`$. It is s-finite. A nonnegative measurable density is a countable sum of bounded measurable weights, and each of the resulting measures is sigma-finite over the sigma-finite Haar measure $`\mu_G`$.

We show that $`(g,r)\mapsto rg`$ sends $`\lambda\otimes\nu`$ to $`\mu_G|_D`$. By the pushforward of a weighted product measure under a group action, its image has density $`W(g)=\int_{B_Y} w(rg)\,d\nu(r)`$ relative to $`\mu_G`$. The measure in that formula is the image of $`\nu`$ under inversion. It is left Haar by right invariance of $`\nu`$, so [uniqueness of Haar measure](../library/deitmar_harmonic_analysis/assets/lib_haar_measure_uniqueness.md) makes it a positive multiple of $`\nu`$. The two measures agree on a symmetric compact neighborhood of the identity, whose Haar measure is finite and positive, so the multiple is one. Expanding $`\alpha`$ and using Tonelli gives

```math
W(g)=\int_{B_{Y,f}}\int_{B_Y} \beta(r_\infty g_\infty,v)\psi(q(r_fg_f))\,d\nu(r)\,d\eta(v).
```

For fixed $`v`$, substitute $`(1,v^{-1})r`$ for $`r`$ in the inner integral. This uses left invariance of $`\nu`$ and the definition of $`B_{Y,f}`$. The weight becomes $`\psi(q(v^{-1}r_fg_f))`$ while the argument of $`\beta`$ is unchanged. Interchange the integrals again. For fixed $`r`$, [the finite component of a Bessel group element lies in the finite Bessel subgroup](grh_snd_mem_bessel_fin.md), so $`r_f\in B_{Y,f}`$ and left invariance of $`\eta`$ permits the substitution $`v=r_fu`$. The integrand is then $`\beta(r(g_\infty,u))\psi(q(u^{-1}g_f))`$. Interchanging the integrals once more and applying the cutoff identity yields

```math
W(g)=\int_{B_{Y,f}}\psi(u^{-1}\cdot q(g_f))\,d\eta(u).
```

For $`z=q(g_f)`$, [the invariance of cover multiplicity under left translation](grh_cover_multiplicity_smul.md) gives $`m(u^{-1}\cdot z)=m(z)`$ for every $`u\in B_{Y,f}`$. If $`m(z)=0`$, the integrand vanishes everywhere, including when the coset set defining $`m(z)`$ is infinite. If $`m(z)>0`$, the set of $`u`$ with $`u^{-1}\cdot z\in T`$ is a union of exactly $`m(z)`$ cosets $`uC`$. Indeed, replacing $`u`$ by $`uc`$ for $`c\in C`$ replaces $`u^{-1}\cdot z`$ by $`c^{-1}\cdot(u^{-1}\cdot z)`$, which preserves membership in $`T`$. Each coset has $`\eta`$-measure one by left invariance, so the integral is $`m(z)^{-1}m(z)=1`$. Hence $`W=\mathbf 1_D`$, proving the pushforward identity.

The continuity and rational invariance in genericity and automorphy make $`f`$ measurable and left $`R`$-invariant. The support hypothesis gives $`f=0`$ off $`D`$. The cutoff defining the cutoff-weighted measure depends on the counting action and is the same when the ambient measure is restricted to $`D`$. Thus $`\beta_R(\mu_G|_D)`$ is $`(\beta_R\mu_G)|_D`$, for which $`f`$ is integrable with the same integral as for $`\beta_R\mu_G`$. The subgroup $`R`$ is discrete because $`\Gamma_V`$ is discrete. Its copy in $`B_Y`$ is discrete as well and maps onto $`R`$ under the injective inclusion $`B_Y\hookrightarrow G`$. Apply [the unfolding of a quotient integral in stages](grh_integral_quot_measure_stages.md) with this inclusion, the identity map from the space carrying $`\lambda`$ to $`G`$, and the pushforward identity just proved. It gives

```math
\int_G f\,d(\beta_R\mu_G)=\int_G\left(\int_{B_Y} f(rt)\,d\mu_Y(r)\right)d\lambda(t),
```

with an integrable outer integrand. The measure $`\lambda`$ is carried by $`q(t_f)\in T`$. The assumed period identity therefore replaces that integrand $`\lambda`$-almost everywhere by $`d\,a(t_\infty)b(q(t_f))`$, where $`d=[K_0:J]`$.

Since its density is a product of a function of $`g_\infty`$ and a function of $`g_f`$, the measure $`\lambda`$ factors as $`(\alpha\mu_\infty)\otimes((\psi\circ q)\mu_f)`$. The open subgroup $`J`$ has finite positive index $`d`$ in the compact group $`K_0`$. Partitioning $`K_0`$ into its $`d`$ cosets and using $`\mu_f(K_0)=1`$ gives $`\mu_f(J)=d^{-1}`$. Every fiber of $`q`$ is a left translate of $`J`$, so each has the same measure. The finite-factor integral is therefore

```math
\int_{G_f} b(q(v))\,d((\psi\circ q)\mu_f)(v)
=d^{-1}\sum_{u\in T}m(u)^{-1}b(u).
```

This finite-factor function is integrable because the weighted measure is supported on finitely many cosets of finite measure and the function is constant on each coset. If it is zero almost everywhere, both the outer integral and the product of the two factor integrals are zero. Otherwise, Fubini applied to the integrable outer integrand supplies a finite coordinate where $`b(q(v))\ne0`$ and the archimedean section is integrable. Since $`d>0`$, it follows that $`a`$ is integrable for $`\alpha\mu_\infty`$, and Fubini gives the product of the factor integrals. In either case the outer integral is $`d`$ times $`\kappa`$ times the displayed finite-factor integral. Cancelling $`d`$ gives the claimed sum.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IntegralAsCosetSum.lean#L67-L107)

```lean
/-- For a level A and a on G_∞, one κ gives ∫_{B(E⁺)∖G} f = κ∑_{t∈T} b(t)/mult(t),
B = `Grading.besselGroup`, for all integrable f = Py (`Grading.IsGeneric` P, y automorphic), levels
J and finite (A ∩ B_f)-stable T ⊆ G_f/J, if mult ≠ 0 where f ≠ 0 and ∫_{[B]}
f(ρt)dρ = [K₀:J]a(t_∞)b(t_f) for t_f ∈ T.

Unfolded periods as finite sums with controlled denominators. -/
lemma Grading.exists_integral_eq_sum_over_cut [WeilData E]
    A [k : IsLevel A] (a : _ → ℂ) : ∃ κ, ∀ {P y J T}
  [IsLevel J] (b : _ ⧸ J → ℂ), Y.IsGeneric P → V.IsAutomorphic y → let f :=
    P * y; Integrable f Y.ratBessel.qms → (∀ p : Y.besselFin, ↑p ∈ A → ∀ t, t ∈ T ↔ p • t ∈ T) →
    (∀ g, f g ≠ 0 → coverMultiplicity Y.besselFin A T g.2 ≠ 0) →
    (∀ t, t.2 ∈ T → ∫ r, f (r * t) ∂Y.besselMeasure = stdLevelIndex J * (a t.1 * b t.2)) →
    Y.ratBessel.qms[f] = κ * ∑ t ∈ T, (↑(coverMultiplicity Y.besselFin A T t))⁻¹ * b t := by
  let η := haarMeasure (G := Y.besselFin) ⟨⟨_, k.isCompact.preimage_val⟩, 1,
    k.2.preimage_val.interior_eq.ge A.one_mem⟩
  let ⟨β, _, hβ'⟩ := hasCutoff_of_proper (ν := @haar Y.besselGroup ..) (X := G E ε)
  let α g := ∫⁻ s, β (g, s) ∂η
  use (withDensity ℙ α)[a], @fun P y J T o b p z hI hT hs hb ↦ ?_
  obtain ⟨⟨⟩, ⟨⟩⟩ := z, p, discreteTopology o.2
  let ψ := indicator T (coverMultiplicity Y.besselFin A T · : _ → NNReal)⁻¹
  have hφ := (by fun_prop : Continuous (ψ ∘ QuotientGroup.mk)).measurable
  erw [← setIntegral_eq_integral_of_forall_compl_eq_zero (not_imp_comm.1 <| hs ·),
    restrict_withDensity',
    (integral_quotMeasure_stages _ _ id ?_ (((congrArg _ (funext fun t ↦ ?_)).trans
    (withDensity_indicator_one (isOpen_ne_fun ..).measurableSet)).subst (measurePreserving_smul_prod
    (ν := haar) (β := fun g ↦ α g.1 * ψ g.2) _)) (map_subgroupOf_eq_of_le inf_le_right) _ (by
    simp +contextual [*]) ((restrict_withDensity' ..).subst hI.restrict)).2, integral_congr_ae
    ((ae_withDensity_iff _).2 (.of_forall (hb · ∘ by simp +contextual [ψ]))), integral_const_mul,
    ← prod_withDensity _ hφ.coe_nnreal_ennreal, integral_prod_mul _ (b ∘ _),
    integral_withDensity_eq_integral_smul hφ, ← integral_map (f := fun t ↦ ψ t • b t) _
    (Continuous.aestronglyMeasurable _), ← indicator_smul_left, integral_indicator T.measurableSet,
    setIntegral_finset _ (.mono_set _ (biUnion_of_singleton _).ge)]
  any_goals fun_prop
  iterate 3 simp [real_def, map_apply measurable_coe, measure_union_cosets o.2.measurableSet, field,
    -enorm_mul, ← T.mul_sum, NNReal.smul_def, zero_lt_iff,
    inter_eq_left.2 o.1 ▸ measure_inter_eq_inv_relIndex isCompact_Kf o.2]
  simp [smul_def, α, ← lintegral_mul_const', Prod.mul_def] at hβ' ⊢
  rw [lintegral_lintegral_swap, ← lintegral_congr (lintegral_mul_left_eq_self _ ⟨_, ·⁻¹.2⟩),
    lintegral_lintegral_swap, ← lintegral_congr (lintegral_mul_left_eq_self _
    ⟨_, Y.snd_mem_besselFin ·.2⟩), lintegral_lintegral_swap] <;> try fun_prop
  simp [lintegral_mul_const', indicator, *]
  let := Classical.dec; show ∫⁻ u, ψ (u⁻¹ • t.2) ∂η = _
  split_ifs with m <;> simp [ψ, indicator, coverMultiplicity_smul, apply_ite, m]
  erw [lintegral_indicator_const (measurable_inv.smul_const t.2 T.measurableSet), (congrArg _
    ((subset_preimage_image ..).antisymm fun r ⟨s, h, e⟩ ↦ (hT (s⁻¹ * r) (QuotientGroup.eq.1 e :)
    _).2 (by simpa [mul_smul]))).trans (measure_union_cosets k.2.preimage_val.measurableSet m),
    ENNReal.inv_mul_cancel_left, haarMeasure_self] <;> simp [*]
```
