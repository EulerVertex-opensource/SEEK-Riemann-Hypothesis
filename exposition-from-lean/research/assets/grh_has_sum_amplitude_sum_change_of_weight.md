---
type: lemma
title: "Change of weight for amplitude sums"
status: draft
source:
  kind: note
depends_on: [grh_terms_over_mul, grh_bessel_fn_mul_of_mem_class_unip, grh_tsum_class_cutoff_eq_one, grh_amplitude_abs_lt_top_and_cut_le, grh_exists_cutoff_class_unip, grh_is_box_partition_epsilon]
uses_definitions: [grh_terms_over, grh_class_unip, grh_rat_to_inf, grh_bessel_kernel, grh_amplitude_sum, grh_unip_covolume, grh_filling_g_2, grh_side_2, grh_is_cutoff, grh_class_cutoff, grh_stably_unram, grh_haar_u, grh_bessel_fn, grh_bessel_coord, grh_bessel_u, grh_amplitude_abs, grh_orbit_measure, grh_amplitude, grh_num_inf_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.hasSum_amplitudeSum_change_of_weight"
  module: "New.Filling.AmplitudeSums"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/AmplitudeSums.lean"
  lines: "119-158"
  statement_hash: "f312ab5cd5d0"
  proof_hash: "c0ae094cd530"
---

## Statement

**Setting.** $`E`$ is a CM number field with a CM type that is [stably unramified](../definitions/grh_stably_unram.md), so it contains a primitive $`5040`$-th root of unity. $`S`$ is an admissible filling datum of shape $`\mathfrak s`$, with scale $`b`$. The side $`\sigma\in\{\mathrm{full},\mathrm{cut}\}`$ is fixed. Let $`G_S(E)`$ be the countable rational unitary group. Let $`G_\infty=\prod_{v\in V_E^\infty}G_1`$, with the product Haar measure $`dy`$ built from the [Cayley-chart measure](../definitions/grh_haar_u.md) $`d\mu_{J_1}`$ on $`G_1`$. For $`\gamma\in G_S(E)`$ write $`\gamma_\infty`$ for its [rescaled archimedean image](../definitions/grh_rat_to_inf.md). Let $`W_{S,\sigma}(y)\in\mathbb C^{I_S}`$ be the [product of local Bessel coordinates](../definitions/grh_bessel_fn.md), where $`I_S`$ is the set of [Bessel coordinate tuples](../definitions/grh_bessel_coord.md). Let

```math
\mathcal K_{S,\sigma}(\gamma,y)=W_{S,\sigma}(y)\otimes\overline{W_{S,\sigma}(\gamma_\infty^{-1}y)}\in\mathbb C^{I_S\times I_S}
```

be the [Bessel kernel](../definitions/grh_bessel_kernel.md), with the Euclidean norm. Let $`\beta_c`$ be the [class cutoff](../definitions/grh_class_cutoff.md), $`\mathsf U_c(g)`$ the [class unipotent group](../definitions/grh_class_unip.md), and $`\mathcal T(c,s,c')`$ the set of [terms](../definitions/grh_terms_over.md) over $`(c,s,c')`$. The [amplitude sum](../definitions/grh_amplitude_sum.md) is

```math
A_{S,\sigma,T}(c,s,c')={\sum_{\gamma\in T\cap\mathcal T(c,s,c')}}^{\prime}\int\beta_c(y)\,\beta_{c'}(\gamma_\infty^{-1}y)\,\mathcal K_{S,\sigma}(\gamma,y)\,dy .
```

Here and below, a value in $`[0,\infty]`$ multiplying a vector is first converted to a real number, with $`\infty\mapsto 0`$, and $`\sum'`$ is the unconditional sum, equal to $`0`$ for a nonsummable family. Let $`d_{\mathrm{unip}}(S)`$ be the [unipotent covolume](../definitions/grh_unip_covolume.md), $`k=|\kappa|`$, and $`f=\#\mathrm{Inf}(E)`$, the number of infinite places of $`E`$.

**Theorem.** Let $`T\subseteq G_S(E)`$ be stable: for all $`u,u'`$ in the [Bessel unipotent subgroup](../definitions/grh_bessel_u.md) $`\mathsf U(E)`$ and all $`\gamma`$, $`u^{-1}\gamma u'\in T\iff\gamma\in T`$. Let $`c,c'`$ be classes, let $`s\in\mathsf G_S`$, and put $`X=T\cap\mathcal T(c,s,c')`$. Let $`\varphi\colon G_S(E)\times G_\infty\to[0,\infty]`$ satisfy two conditions:

(a) for every $`\gamma`$, the map $`y\mapsto\varphi(\gamma,y)`$ is measurable;

(b) for every $`\gamma\in X`$ and every $`y\in G_\infty`$, $`\sum_{(u_1,u_2)\in\mathsf U_c(g)\times\mathsf U_{c'}(g)}\varphi(u_1\gamma u_2^{-1},(u_1)_\infty y)=1`$.

Then:

(i) the family $`\gamma\mapsto\int\varphi(\gamma,y)\,\mathcal K_{S,\sigma}(\gamma,y)\,dy`$, indexed by $`\gamma\in X`$, is unconditionally summable in norm, with sum $`A_{S,\sigma,T}(c,s,c')`$;

(ii) for each $`\gamma\in X`$, the function $`y\mapsto\varphi(\gamma,y)\,\mathcal K_{S,\sigma}(\gamma,y)`$ is Bochner integrable on $`G_\infty`$;

(iii) $`{\sum'_{\gamma\in X}}\int^-\varphi(\gamma,y)\,\|\mathcal K_{S,\sigma}(\gamma,y)-\mathcal K_{S,\mathrm{cut}}(\gamma,y)\|\,dy\le\max\bigl(d_{\mathrm{unip}}(S)\,(b^{k^3f})^{-1}/2,\,0\bigr)`$, in $`[0,\infty]`$.

## Proof

Cited results, used as stated:

(L1) [Invariance of the Bessel function under the class unipotent subgroup](grh_bessel_fn_mul_of_mem_class_unip.md): $`W_{S,\sigma}(u_\infty y)=W_{S,\sigma}(y)`$ for $`u\in\mathsf U_c(g)`$, for any class $`c`$.

(L2) [The class cutoff sums to one over the rational unipotent subgroup](grh_tsum_class_cutoff_eq_one.md): $`\sum_{u\in\mathsf U_c(g)}\beta_c(u_\infty y)=1`$.

(L3) [Multiplication of terms over matching classes](grh_terms_over_mul.md): $`\gamma\in\mathcal T(c,s,c')`$ and $`\delta\in\mathcal T(c',t,c'')`$ imply $`\gamma\delta\in\mathcal T(c,st,c'')`$.

(L4) [Absolute convergence of amplitudes and integrated cutoff error](grh_amplitude_abs_lt_top_and_cut_le.md) for $`T,c,s`$, which has two parts. (a) For every $`c'`$, $`\sum_{\gamma\in T\cap\mathcal T(c,s,c')}A^{\mathrm{abs}}_{S,\sigma}(c,c',\gamma)<\infty`$, where $`A^{\mathrm{abs}}_{S,\sigma}(c,c',\gamma)=\int^-\beta_c(y)\beta_{c'}(\gamma_\infty^{-1}y)\|\mathcal K_{S,\sigma}(\gamma,y)\|\,dy`$ is the [absolute Bessel amplitude](../definitions/grh_amplitude_abs.md). (b) $`\sum_d\sum_{\gamma\in T\cap\mathcal T(c,s,d)}\int^-\beta_c(y)\beta_d(\gamma_\infty^{-1}y)\|\mathcal K_{S,\sigma}-\mathcal K_{S,\mathrm{cut}}\|\,dy\le\max(d_{\mathrm{unip}}(S)\,b^{-k^3f}/2,0)`$.

(L5) Let $`\nu`$ be counting measure on $`\Delta=\mathsf U_c(g)\times\mathsf U_{c'}(g)`$, and let $`\rho`$ be the product of counting measure on $`X`$ and $`dy`$. The [orbit measure](../definitions/grh_orbit_measure.md) $`\beta_\nu\rho`$ is $`\rho`$ with density the [cutoff](../definitions/grh_is_cutoff.md) $`\beta_\nu`$ chosen once and for all (whenever a cutoff exists). Steps 5 and 7($`\alpha`$) prove cutoff independence and the resulting vector-valued integral identity.

(L6) Integrability of scalar multiplication by the real conversion of a nonnegative weight.

**Step 1 (the group and its action).** Let $`\Delta=\mathsf U_c(g)\times\mathsf U_{c'}(g)`$. It is a countable group, given the discrete $`\sigma`$-algebra (inherited from the discrete $`\sigma`$-algebra on $`G_S(E)`$) and counting measure. Counting measure is $`\sigma`$-finite and invariant under inversion.

- Action on $`X`$: $`(u_1,u_2)\cdot\gamma=u_1\gamma u_2^{-1}`$. This lands in $`T`$ because $`T`$ is stable and $`u_1^{-1},u_2^{-1}\in\mathsf U(E)`$ (since $`\mathsf U_c(g)\le\mathsf U(E)`$). It lands in $`\mathcal T(c,s,c')`$ because $`u_1\in\mathsf U_c(g)`$ means $`h_c^{-1}(u_1)_fh_c\in K(g)=\ker(\mathrm{red})`$, that is, $`u_1\in\mathcal T(c,1,c)`$, and likewise $`u_2^{-1}\in\mathcal T(c',1,c')`$. Two uses of (L3) give $`u_1\gamma u_2^{-1}\in\mathcal T(c,1\cdot s\cdot1,c')=\mathcal T(c,s,c')`$. The action axioms are immediate.
- Action on $`Y=G_\infty`$: $`(u_1,u_2)\cdot y=(u_1)_\infty y`$. This is an action because $`\gamma\mapsto\gamma_\infty`$ is a homomorphism.
- $`\Delta`$ then acts diagonally on $`X\times Y`$.

**Step 2 (invariant measure).** Let $`\rho=\#_X\otimes dy`$, with $`\#_X`$ counting measure on $`X`$. It is s-finite: $`X`$ is countable, and Haar measure on $`G_1`$ is $`\sigma`$-finite, so the finite product is too. Each $`u\in\Delta`$ acts on $`X\times Y`$ as (a permutation of $`X`$) $`\times`$ (left translation by $`(u_1)_\infty`$). This map preserves $`\rho`$, because bijections preserve counting measure and product Haar measure is left invariant. So $`\rho`$ is $`\Delta`$-invariant. Since $`\Delta`$ is countable and discrete and each section $`p\mapsto u\cdot p`$ is measurable, the joint map $`(u,p)\mapsto u\cdot p`$ is measurable.

**Step 3 (the kernel is invariant).** We have $`((u_1\gamma u_2^{-1})_\infty)^{-1}(u_1)_\infty y=(u_2)_\infty\gamma_\infty^{-1}y`$. Hence $`\mathcal K_{S,\sigma}(u\cdot(\gamma,y))=W_{S,\sigma}((u_1)_\infty y)\otimes\overline{W_{S,\sigma}((u_2)_\infty\gamma_\infty^{-1}y)}`$. By (L1), applied to $`c`$ and to $`c'`$, this equals $`\mathcal K_{S,\sigma}(\gamma,y)`$. The same holds for $`\mathcal K_{S,\mathrm{cut}}`$. Both kernels are measurable on $`X\times Y`$: $`X`$ is discrete and countable, and each $`y`$-section is continuous, since $`W_{S,\sigma}`$ is continuous.

**Step 4 (the reference cutoff).** Define $`\beta^0(\gamma,y)=\beta_c(y)\,\beta_{c'}(\gamma_\infty^{-1}y)`$. For $`d=c,c'`$, write the class cutoff as $`\beta_d=\chi_d\,\omega_d`$. The [counting-measure cutoff theorem](grh_exists_cutoff_class_unip.md) applied to the frame-fixing subgroup $`\mathsf U^0_d(g)\leq\mathsf U_d(g)`$ gives the measurability of the chosen witness $`\chi_d`$. Since $`S`$ is admissible and stable unramifiedness supplies a primitive $`5040`$th root of unity in $`E`$, the [box-partition theorem](grh_is_box_partition_epsilon.md) gives the measurability of the chosen weight $`\omega_d`$. Their product $`\beta_d`$ is therefore measurable. For fixed $`\gamma\in X`$, left translation $`y\mapsto\gamma_\infty^{-1}y`$ is continuous on the Borel group $`Y`$, so the translated cutoff and its product with $`\beta_c(y)`$ are measurable in $`y`$. Since $`X`$ is countable and carries the discrete $`\sigma`$-algebra, these measurable sections give joint measurability of $`\beta^0`$ on $`X\times Y`$. Applying (L2) to each factor gives the normalization for every $`(\gamma,y)`$,

```math
\sum_{u\in\Delta}\beta^0(u\cdot(\gamma,y))=\sum_{u_1,u_2}\beta_c((u_1)_\infty y)\,\beta_{c'}((u_2)_\infty\gamma_\infty^{-1}y)=\Bigl(\sum_{u_1}\beta_c((u_1)_\infty y)\Bigr)\Bigl(\sum_{u_2}\beta_{c'}((u_2)_\infty\gamma_\infty^{-1}y)\Bigr)=1\cdot1.
```

The factorisation is valid because sums in $`[0,\infty]`$ always converge. So $`\beta^0`$ is a cutoff for counting measure.

**Step 5 (comparison inequality).** Let $`\theta`$ and $`\theta'`$ be any two cutoffs for counting measure $`\nu`$ on $`\Delta`$ and let $`F\colon X\times Y\to[0,\infty]`$ be measurable and $`\Delta`$-invariant. Inserting $`1=\sum_{u\in\Delta}\theta'(u\cdot p)`$, applying Tonelli's theorem (as $`\Delta`$ is countable), substituting $`p\mapsto u^{-1}\cdot p`$ using the $`\Delta`$-invariance of $`\rho`$ and $`F`$, and using $`\sum_{u\in\Delta}\theta(u^{-1}\cdot p)=1`$ (as $`u\mapsto u^{-1}`$ permutes $`\Delta`$) gives

```math
\int^-\theta F\,d\rho=\sum_{u\in\Delta}\int^-\theta(p)\theta'(u\cdot p)F(p)\,d\rho(p)=\sum_{u\in\Delta}\int^-\theta(u^{-1}\cdot p)\theta'(p)F(p)\,d\rho(p)=\int^-\theta' F\,d\rho.
```

Taking $`\theta'=\beta^0`$ and applying Tonelli's theorem to $`\rho=\#_X\otimes dy`$ (together with the fact that integration against counting measure is the unconditional sum) gives

```math
\int^-\theta F\,d\rho=\int^-\beta^0 F\,d\rho=\sum_{\gamma\in X}\int^-\beta^0(\gamma,y)F(\gamma,y)\,dy.
```

**Step 6 (integrability).** Take $`F=\|\mathcal K_{S,\sigma}\|`$. The right-hand side of Step 5 is $`\sum_{\gamma\in X}A^{\mathrm{abs}}_{S,\sigma}(c,c',\gamma)`$, which is finite by (L4a). So $`\int^-\theta\|\mathcal K_{S,\sigma}\|\,d\rho<\infty`$, and by (L6) the function $`\theta\,\mathcal K_{S,\sigma}`$ is $`\rho`$-integrable.

**Step 7 (three consequences for any cutoff $`\theta`$).**

($`\alpha`$) Summability. Step 4 exhibits a cutoff $`\beta^0`$ for counting measure $`\nu`$ on $`\Delta`$, so by the choice rule in the [orbit measure](../definitions/grh_orbit_measure.md) definition the selected density $`\beta_\nu`$ is itself a cutoff for $`\nu`$. For every Borel set $`B\subseteq\mathbb C^{I_S\times I_S}`$, the indicator $`\mathbf 1_{\mathcal K_{S,\sigma}^{-1}(B)}`$ is measurable and $`\Delta`$-invariant by Step 3. Applying the unfolding equality of Step 5 to this indicator—first with $`(\theta,\beta^0)`$ and then with $`(\beta_\nu,\beta^0)`$—gives $`(\theta\rho)(\mathcal K_{S,\sigma}^{-1}(B))=(\beta^0\rho)(\mathcal K_{S,\sigma}^{-1}(B))=(\beta_\nu\rho)(\mathcal K_{S,\sigma}^{-1}(B))`$. Thus the pushforward measures of $`\mathcal K_{S,\sigma}`$ under $`\theta\rho`$, $`\beta^0\rho`$, and $`\beta_\nu\rho`$ coincide. By Step 6, $`\int^-\theta\|\mathcal K_{S,\sigma}\|\,d\rho=\int^-\beta_\nu\|\mathcal K_{S,\sigma}\|\,d\rho<\infty`$, so $`\mathcal K_{S,\sigma}`$ is Bochner integrable against both $`\theta\rho`$ and $`\beta_\nu\rho`$ (and $`\theta`$ is finite $`\rho`$-a.e. where $`\mathcal K_{S,\sigma}\ne 0`$). By the pushforward and density formulas for Bochner integration, $`\int\mathcal K_{S,\sigma}\,d(\beta_\nu\rho)=\int\mathcal K_{S,\sigma}\,d(\theta\rho)=\int\theta\,\mathcal K_{S,\sigma}\,d\rho`$. By Fubini this equals $`\int_X\bigl(\int_Y\theta(\gamma,y)\,\mathcal K_{S,\sigma}(\gamma,y)\,dy\bigr)\,d\#_X(\gamma)`$. The inner integral is integrable for counting measure, and counting measure is a sum of Dirac masses, so the family $`\gamma\mapsto\int\theta(\gamma,y)\,\mathcal K_{S,\sigma}(\gamma,y)\,dy`$ has sum $`\int\mathcal K_{S,\sigma}\,d(\beta_\nu\rho)`$.

($`\beta`$) Integrability of sections. By Fubini, the sections $`y\mapsto\theta(\gamma,y)\,\mathcal K_{S,\sigma}(\gamma,y)`$ are integrable for almost every $`\gamma`$ with respect to counting measure. Every singleton has positive counting measure, so this holds for every $`\gamma`$.

($`\gamma`$) Cut bound. Take $`F=\|\mathcal K_{S,\sigma}-\mathcal K_{S,\mathrm{cut}}\|`$, which is invariant and measurable by Step 3. Then

```math
\begin{aligned}
\sum_\gamma\int^-\theta F\,dy&=\int^-\theta F\,d\rho&&\text{(Tonelli)}\\
&\le\sum_{\gamma\in T\cap\mathcal T(c,s,c')}\int^-\beta_c(y)\,\beta_{c'}(\gamma_\infty^{-1}y)\,F&&\text{(Step 5)}\\
&\le\sum_d\sum_{\gamma\in T\cap\mathcal T(c,s,d)}(\dots)&&\text{(the term }d=c'\text{ is at most the full sum)}\\
&\le\max\bigl(d_{\mathrm{unip}}(S)\,b^{-k^3f}/2,0\bigr)&&\text{(L4b)}.
\end{aligned}
```

**Step 8 (conclusion).**

- Apply Step 7($`\alpha`$) with $`\theta=\beta^0`$. The $`\gamma`$-th term is, by definition, the [Bessel amplitude](../definitions/grh_amplitude.md) $`A_{S,\sigma}(c,c',\gamma)`$. So $`A_{S,\sigma,T}(c,s,c')=\sum'A_{S,\sigma}(c,c',\gamma)=\int\mathcal K_{S,\sigma}\,d(\beta_\nu\rho)`$.
- Now take $`\theta(\gamma,y)=\varphi(\gamma,y)`$. It is jointly measurable: $`X`$ is countable and discrete, and each $`\varphi(\gamma,\cdot)`$ is measurable. For $`p=(\gamma,y)`$ with $`\gamma\in X`$, hypothesis (b) gives $`\sum_{u\in\Delta}\varphi(u\cdot p)=1`$. So $`\varphi`$ is a cutoff.
- Step 7 applied to $`\varphi`$ yields (i), with sum $`\int\mathcal K_{S,\sigma}\,d(\beta_\nu\rho)=A_{S,\sigma,T}(c,s,c')`$; (ii) from ($`\beta`$); and (iii) from ($`\gamma`$). $`\blacksquare`$


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/AmplitudeSums.lean#L119-L158)

```lean
/-- Change of weight: for stable T and measurable φ(γ,y) ≥ 0 of sum 1 on 𝖴_c(g)×𝖴_c'(g)-orbits,
the integrals ∫φ(γ,y)W(y)⊗W(γ⁻¹y)^*dy over terms of T over (c,s,c') converge and sum to
A_T(c,s,c'), and ∑_γ∫φ‖full kernel − cut kernel‖ ≤ νb^(−k³f)/2. -/
lemma hasSum_amplitudeSum_change_of_weight c s c' (φ : _ → _ → _) (h : ∀ γ ∈ T ∩ S.termsOver c s c',
  ∀ y, ∑' u : S.classUnip c × S.classUnip c',
  φ (u.1 * γ * u.2⁻¹) (S.ratToInf u.1 * y) = 1) (hm : ∀ γ, Measurable (φ γ) := by measurability) :
  let X := T ∩ S.termsOver c s c'; HasSum (fun γ : X ↦ ∫ y, (φ γ y).toReal • S.besselKernel γ y)
    (S.amplitudeSum T c s c') ∧ (∀ γ : X, Integrable fun y ↦ (φ γ y).toReal • S.besselKernel γ
    y) ∧ ∑' γ : X, ∫⁻ y, φ γ y * ‖S.besselKernel γ y - S.besselKernel (σ := .cut) γ y‖ₑ ≤
    .ofReal (S.unipCovolume * (S.b ^ (𝔰.k ^ 3 * numInfPlaces E))⁻¹ / 2) := by
  intro X; let Δ := S.classUnip c × S.classUnip c'; let : MeasurableSpace (S.G E) := ⊤
  let : MulAction Δ X := by refine' { smul u γ := ⟨_, (hT _ u.1⁻¹.2.1 _ u.2⁻¹.2.1 _).2 γ.2.1, by
    simpa using termsOver.mul (.mul u.1.2.2 γ.2.2) u.2⁻¹.2.2⟩, .. } <;> simp [HSMul.hSMul, Δ]
  let Y := InfinitePlace E → 𝔰.G₁
  let : MulAction Δ Y := .compHom _ ((S.ratToInf.domRestrict _).comp (.fst ..)); let := this.toSMul
  let K [Side] := fun ((γ : X), y) ↦ S.besselKernel γ y; let ρ := (@count X _).prod (@volume Y _)
  have p (u : Δ) : MeasurePreserving (u • ·) ρ ρ :=
    (measurePreserving_count (MulAction.toPerm u)).prod (measurePreserving_mul_left ..)
  have := MeasurableSMul₂.mk (measurable_from_prod_countable_right (p · |>.1))
  have := (((smulInvariantMeasure_tfae Δ ρ).out 7 1).1 p :)
  have k [Side] (u : Δ) p : K (u • p) =
    K p := by simp +zetaDelta [besselKernel, HSMul.hSMul, besselFn_mul_of_mem_classUnip]
  have mK [Side] : Measurable K := by fun_prop [besselKernel]
  have b : IsCutoff (@count Δ _) fun ((γ : X), y) ↦
    S.classCutoff c y * S.classCutoff c' ((S.ratToInf γ)⁻¹ * y) :=
    ⟨by fun_prop, by simp +zetaDelta [HSMul.hSMul, tsum_classCutoff_eq_one]⟩
  have q {β} (h : IsCutoff _ β) : _ ∧ _ ∧ _ :=
    have w {F} hF (hi := by simp [k]) := lintegral_withDensity_eq_lintegral_mul ρ h.1 hF ▸
      ((identDistrib_orbitMeasure h hF hi).symm.trans (identDistrib_orbitMeasure b hF
      hi)).lintegral_eq.trans_le ((lintegral_withDensity_le_lintegral_mul _ b.1 F).trans
      ((lintegral_prod_le _).trans_eq (lintegral_count _)))
    have i := integrable_toReal_smul h.1 (by fun_prop)
      ((w mK.enorm).trans_lt ((amplitudeAbs_lt_top_and_cut_le ..).1 _).2)
    ⟨by simpa using
      ((h.integral_orbitMeasure k mK).trans (integral_prod _ i) ▸ hasSum_integral_measure
      i.integral_prod_left :), ae_count_iff.1 i.prod_right_ae, have d := (mK.sub (@mK .cut)).enorm
      by simpa [ρ, ↓lintegral_prod _ (h.1.mul d).aemeasurable] using (w d).trans (.trans
        (by exact ENNReal.le_tsum (f := fun d ↦ ∑' γ : ↑(T ∩ S.termsOver c s d), ∫⁻ y,
        S.classCutoff c y * S.classCutoff d ((S.ratToInf γ)⁻¹ * y) *
        ‖S.besselKernel γ y - S.besselKernel (σ := .cut) γ y‖ₑ) c')
        (amplitudeAbs_lt_top_and_cut_le T c s).2)⟩
  exact ((q b).1.tsum_eq ▸ @q (Function.uncurry (φ ·)) ⟨measurable_from_prod_countable_right
    (hm ·), ((lintegral_count _).trans <| h _ ·.1.2 _)⟩ :)
```
