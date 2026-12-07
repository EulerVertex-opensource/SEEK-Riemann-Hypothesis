---
type: lemma
title: "Disintegration of volume along a Hermitian quadric with a hyperbolic plane"
status: draft
source:
  kind: note
depends_on: [grh_skew_measure_le_of_sub_mem, grh_map_skew_measure_mul_unit, grh_form_flat_chart]
uses_definitions: [grh_is_disintegration, grh_quadric_measure, grh_flat_chart, grh_place_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Place.isDisintegration_quadricMeasure"
  module: "Lib.General.Measure.Place"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Measure/Place.lean"
  lines: "210-242"
  statement_hash: "93e9b3c5ea5c"
  proof_hash: "9817fe78feef"
---

## Statement

Let $`A`$ be a commutative ring with involution $`x\mapsto\bar x`$, a topology, a measure space structure, and a [place structure](../definitions/grh_place_2.md). Write $`\lambda`$ for its volume measure, $`\tau`$ for the distinguished element with $`\tau+\bar\tau=1`$, $`\delta`$ for the distinguished skew unit, and $`\mathrm{vol}_{A^-}`$ for the distinguished Haar measure on $`A^-=\{a\in A:\bar a=-a\}`$. Let $`\iota`$ be a finite index set and let $`T`$ be an $`\iota\times\iota`$ matrix over $`A`$ with $`T^*=T`$. Put $`W=A^\iota`$, $`V=A^{\{0,1\}\sqcup\iota}`$, and write $`\lambda_W`$ and $`\lambda_V`$ for the respective product volume measures. Let $`\mathsf H\oplus T`$ be the block diagonal matrix with blocks $`\left(\begin{smallmatrix}0&1\\1&0\end{smallmatrix}\right)`$ and $`T`$, and set $`Q(v)=\bar v^{\mathsf T}(\mathsf H\oplus T)v`$, so that $`Q=q_{\mathsf H\oplus T}`$.

For $`b\in A^-`$, let $`\delta_{T,b}`$ be the [quadric measure](../definitions/grh_quadric_measure.md), the pushforward of $`(\lambda\otimes\lambda_W)\otimes\mathrm{vol}_{A^-}`$ by the [flat chart](../definitions/grh_flat_chart.md)

```math
\varphi_{T,b}(t,w,a)=\bigl((\bar t)^{-1}_{\mathrm r}\tau(\delta^{-1}b-\bar w^{\mathsf T}Tw)+ta,\ t,\ w\bigr),
```

where $`x^{-1}_{\mathrm r}`$ denotes the ring inverse extended by zero (the inverse of a unit, and $`0`$ for a nonunit), so the chart is defined for every $`t\in A`$.

Then $`(\delta_{T,b})_{b\in A^-}`$ is a [disintegration](../definitions/grh_is_disintegration.md) of $`\lambda_V`$ along $`Q`$. That is, for every continuous, compactly supported $`f:V\to[0,\infty)`$, the map $`b\mapsto\int_V f(v)\,d\delta_{T,b}(v)`$ is continuous as an extended nonnegative real-valued function and is finite at every $`b\in A^-`$. For every measurable $`F:A\times V\to[0,\infty]`$, the nonnegative integrals satisfy

```math
\int_V F(Q(v),v)\,d\lambda_V(v)
=\int_{A^-}\int_V F(\delta^{-1}b,v)\,d\delta_{T,b}(v)\,d\mathrm{vol}_{A^-}(b).
```

## Proof

Write $`q(w)=\bar w^{\mathsf T}Tw`$ and $`\mathrm{mod}_A`$ for the modulus of the place. Hermitian symmetry gives $`\overline{q(w)}=q(w)`$. Also $`\overline{\delta^{-1}b}=\delta^{-1}b`$ for $`b\in A^-`$, since $`\delta`$ and $`b`$ are skew. By the axiom of the [place structure](../definitions/grh_place_2.md) that almost every element is a unit, $`t`$ is a unit for $`(\lambda\otimes\lambda_W)`$-almost every $`(t,w)`$. On this set the ring inverse extended by zero agrees with the unit inverse. To verify Borel measurability of the ring inverse $`x\mapsto x^{-1}_{\mathrm r}`$ extended by zero, equip the unit group $`A^\times`$ with the subspace topology inherited from the embedding $`u\mapsto(u,u^{-1})\in A\times A`$. Its image $`\{(x,y)\in A\times A:xy=1\}`$ is closed in the Polish space $`A\times A`$ (since multiplication is continuous and $`A`$ is Hausdorff), so $`A^\times`$ is Polish with its Borel $`\sigma`$-algebra. Because $`A^\times`$ and $`A`$ are Polish spaces, the continuous injection $`j\colon A^\times\hookrightarrow A`$ is a measurable embedding by the Lusin–Suslin theorem: it maps every Borel subset of $`A^\times`$ to a Borel subset of $`A`$, and in particular the unit locus $`j(A^\times)\subseteq A`$ is Borel. Inversion $`u\mapsto u^{-1}\in A`$ is continuous (hence Borel measurable) on $`A^\times`$, and $`x\mapsto x^{-1}_{\mathrm r}`$ extends it by $`0`$ outside $`j(A^\times)`$; thus for every Borel set $`B\subseteq A`$, the preimage of $`B`$ is $`j(\{u\in A^\times:u^{-1}\in B\})`$ if $`0\notin B`$, and $`j(\{u\in A^\times:u^{-1}\in B\})\cup(A\setminus j(A^\times))`$ if $`0\in B`$, which is Borel in either case. Since $`A`$ and $`A^-`$ are second-countable, the Borel $`\sigma`$-algebra on finite products agrees with the product $`\sigma`$-algebra; combining Borel measurability of $`x\mapsto x^{-1}_{\mathrm r}`$ with the continuity of the involution, ring operations, matrix–vector multiplication, inclusion $`A^-\hookrightarrow A`$, and coordinate concatenation $`A^{\{0,1\}}\times A^\iota\to A^{\{0,1\}\sqcup\iota}`$ (which is a volume-preserving homeomorphism) shows that $`(b,((t,w),a))\mapsto\varphi_{T,b}(t,w,a)`$ is jointly Borel measurable, and in particular Borel measurable in $`((t,w),a)`$ for each fixed $`b\in A^-`$. Since $`\lambda`$, $`\lambda_W`$, and $`\mathrm{vol}_{A^-}`$ are Haar measures on locally compact Polish spaces, they are $`\sigma`$-finite, so Tonelli's theorem gives the Borel measurability of all parameter integrals formed from the flat chart below.

Fix a continuous compactly supported $`f:V\to[0,\infty)`$, let $`K`$ be its closed support, and choose a finite bound $`M\ge 0`$ for $`f`$. Write $`K_1=\{v_1:v\in K\}`$ and $`K_W=\{v_W:v\in K\}`$ for the compact coordinate projections. For a unit $`t`$ and a fixed $`w`$, the function $`(b,a)\mapsto f(\varphi_{T,b}(t,w,a))`$ is jointly continuous on $`A^-\times A^-`$. It has a common compact support in the $`a`$ variable as $`b`$ varies. In fact, with $`y=\bar\tau t^{-1}\varphi_{T,b}(t,w,a)_0`$, the chart formula gives the skew part

```math
y-\bar y=a.
```

The term $`\bar\tau\tau(t\bar t)^{-1}(\delta^{-1}b-q(w))`$ is fixed by the involution, while the skew part of $`\bar\tau a`$ is $`\bar\tau a-\overline{\bar\tau a}=(\bar\tau+\tau)a=a`$. Thus whenever the chart lies in $`K`$, the parameter $`a`$ lies in the compact image of $`K`$ under the map sending $`v`$ to the skew part of $`\bar\tau t^{-1}v_0`$. Since $`\mathrm{vol}_{A^-}`$ is finite on compact sets, continuity and finiteness of parameterized nonnegative integrals with common compact support give continuity and finiteness of

```math
h_b(t,w)=\int_{A^-}f(\varphi_{T,b}(t,w,a))\,d\mathrm{vol}_{A^-}(a)
```

as a function of $`b`$ for each unit $`t`$ and each $`w`$.

To pass through the outer integral, form the compact subset of $`A`$

```math
C=\{\tau\delta^{-1}(v_0-v'_0)+(z_0-z'_0):v,v',z,z'\in K\}.
```

Choose a positive integer $`r>\lambda(C)`$, which is possible since $`\lambda`$ is Haar and $`C`$ is compact. By the [place structure](../definitions/grh_place_2.md), there is a locally integrable real function $`g`$ on $`A`$ such that $`\mathrm{mod}_A(t)^{-1}\le |g(t)|^2`$ for every unit $`t`$. For fixed $`b,t,w`$ with $`t`$ a unit, put $`E=\{a\in A^-:\varphi_{T,b}(t,w,a)\in K\}`$. If $`a_1,a_2,a'_1,a'_2\in E`$, then

```math
t\bigl(\tau\delta^{-1}(a_1-a'_1)+(a_2-a'_2)\bigr)\in C.
```

Indeed, taking differences of first coordinates for the two pairs of chart points gives $`t(a_1-a'_1)`$ and $`t(a_2-a'_2)`$. Also $`\mathrm{mod}_A(t)^{-1}\lambda(C)\le r|g(t)|^2`$. These are the two hypotheses of the [bound on skew Haar measure from pairwise differences](grh_skew_measure_le_of_sub_mem.md), which gives $`\mathrm{vol}_{A^-}(E)\le\sqrt r\,|g(t)|`$. The chart has second coordinate $`t`$ and last coordinates $`w`$, so $`E`$ is empty outside $`K_1\times K_W`$. Consequently, for every $`b`$ and almost every $`(t,w)`$,

```math
0\le h_b(t,w)\le M\sqrt r\,|g(t)|\,\mathbf 1_{K_1\times K_W}(t,w).
```

The right-hand side is integrable for $`\lambda\otimes\lambda_W`$. Local integrability gives $`\int_{K_1}|g|\,d\lambda<\infty`$, and product volume is finite on the compact set $`K_W`$. The pushforward formula and Tonelli identify $`\int_V f\,d\delta_{T,b}`$ with the integral of $`h_b`$ against $`\lambda\otimes\lambda_W`$, so it is finite at every $`b`$. For every sequence $`b_n\to b`$ in $`A^-`$, the continuity of the inner integral gives $`h_{b_n}(t,w)\to h_b(t,w)`$ on the common full-measure set where $`t`$ is a unit. Dominated convergence yields convergence of the outer integrals. The topology on $`A^-`$ is metrizable as a subspace of the Polish space $`A`$, so this proves continuity.

Now let $`F:A\times V\to[0,\infty]`$ be measurable. Since adjoining two coordinates preserves product measure, the integral of $`F(Q(v),v)`$ can be written in the coordinates $`v=(x,t,w)`$. Tonelli lets us integrate first in $`x`$ and discard the null set of $`(t,w)`$ for which $`t`$ is a nonunit. Fix a unit $`t`$ and $`w\in W`$, and write $`G(x)=F(Q(x,t,w),(x,t,w))`$ and $`d=\bar t^{-1}\tau q(w)`$. Translation invariance of $`\lambda`$, followed by the formula for Haar volume under multiplication by a unit, gives

```math
\int_A G(x)\,d\lambda(x)=\mathrm{mod}_A(t)\int_A G(tz-d)\,d\lambda(z).
```

Here multiplication by $`t`$ pushes $`\lambda`$ forward to $`\mathrm{mod}_A(t)^{-1}\lambda`$, and $`0<\mathrm{mod}_A(t)<\infty`$ since the modulus of a unit is nonzero and finite. Apply the measure-preserving splitting required of the [place structure](../definitions/grh_place_2.md), which sends $`(b',a)`$ to $`\tau\delta^{-1}b'+a`$ and pushes $`\mathrm{vol}_{A^-}\otimes\mathrm{vol}_{A^-}`$ forward to $`\lambda`$. The last expression becomes

```math
\mathrm{mod}_A(t)\int_{A^-}\int_{A^-} G(t\tau\delta^{-1}b'+ta-d)\,d\mathrm{vol}_{A^-}(a)\,d\mathrm{vol}_{A^-}(b').
```

Put $`u=(t\bar t)^{-1}`$. This is a unit fixed by the involution, and $`\mathrm{mod}_A(u)=\mathrm{mod}_A(t)^{-2}`$ by multiplicativity and the invariance $`\mathrm{mod}_A(\bar x)=\mathrm{mod}_A(x)`$, $`\mathrm{mod}_A(-x)=\mathrm{mod}_A(x)`$ required of the place structure. For $`b\in A^-`$, the skew part of $`\tau ub`$ is $`ub`$ because $`\tau+\bar\tau=1`$. Thus the [scaling of skew Haar measure under multiplication by a self-adjoint unit](grh_map_skew_measure_mul_unit.md) says that $`b\mapsto ub`$ pushes $`\mathrm{vol}_{A^-}`$ forward to $`\mathrm{mod}_A(u)^{-1/2}\mathrm{vol}_{A^-}=\mathrm{mod}_A(t)\mathrm{vol}_{A^-}`$. We can therefore replace the outer integration in $`b'`$, together with its factor $`\mathrm{mod}_A(t)`$, by integration in $`b`$ with $`b'=ub`$. The first coordinate in the resulting integrand is

```math
t\tau\delta^{-1}ub+ta-d=\bar t^{-1}\tau(\delta^{-1}b-q(w))+ta.
```

The resulting vector is exactly $`\varphi_{T,b}(t,w,a)`$. By the [value of the Hermitian form on the flat chart](grh_form_flat_chart.md), its $`Q`$-value is $`\delta^{-1}b`$. Equivalently, in $`Q(x,t,w)=\bar x t+\bar t x+q(w)`$ the terms involving $`a`$ cancel and the remaining two chart terms sum to $`(\bar\tau+\tau)(\delta^{-1}b-q(w))`$. It follows that

```math
\int_A G(x)\,d\lambda(x)=\int_{A^-}\int_{A^-} F(\delta^{-1}b,\varphi_{T,b}(t,w,a))\,d\mathrm{vol}_{A^-}(a)\,d\mathrm{vol}_{A^-}(b).
```

Integrate this equality in $`(t,w)`$. The chart is jointly measurable and the volume and skew Haar measures are $`\sigma`$-finite, so Tonelli permits moving the $`b`$ integral outside. For each $`b`$, the remaining integral in $`((t,w),a)`$ is $`\int_V F(\delta^{-1}b,v)\,d\delta_{T,b}(v)`$ by the definition of $`\delta_{T,b}`$. This proves the integral identity for every measurable $`F`$, establishing both conditions in the definition of a disintegration.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Measure/Place.lean#L210-L242)

```lean
/-- For T hermitian, the flat chart measures δ_Γ form a disintegration of the volume along h(v,
v), for the form made of a hyperbolic pair and T. -/
lemma isDisintegration_quadricMeasure (hT : Tᴴ = T) :
  IsDisintegration volume (planeSumGram T) (quadricMeasure T) := by
  obtain ⟨⟨g, i, e⟩, u : ∀ᵐ p : A × (ι → A), _⟩ := P.exists_locallyIntegrable_bound,
    quasiMeasurePreserving_fst.ae ae_isUnit
  constructor <;> intro f c <;> simp (disch := fun_prop) [lintegral_map, lintegral_prod]
  intro s
  have ⟨r, d⟩ := ENNReal.exists_nat_gt (P.lt_top_of_isCompact (((s.prod s).prod
    (s.prod s)).image_auto fun (x, y) ↦ ((P.τ * skewUnit⁻¹.1) • (x - y).1 + (x - y).2) (inl 0))).ne
  refine have B Γ := u.mono fun p h ↦ ?_; have N := ((lintegral_const_mul' ↑(iSup f) _
    coe_ne_top).trans_lt (mul_lt_top coe_lt_top ((lintegral_indicator_le ..).trans_lt
    (((i.integrableOn_isCompact (s.image_auto (· (inl 1)))).mul_prod ((locallyIntegrable_const
    √r).integrableOn_isCompact (s.image_auto (· ∘ inr)))).mono_measure (prod_restrict
        ..).ge).2))); ⟨.of_at fun _ ↦ tendsto_lintegral_filter_of_dominated_convergence _
        (.of_forall (by fun_prop)) (.of_forall B) N.ne (u.mono fun p h ↦
        (continuous_lintegral_and_lt_top (s.image_auto (skewPart <| star τ * p.1⁻¹ʳ * · (inl 0)))
    (c.comp (continuous_pi (by simp; continuity))) fun _ _ n ↦ ⟨_, subset_closure n, by
    simp [skewPart, flatChart, inverse_star]; grind⟩).1.tendsto _), fun _ _ ↦ N.trans_le'
    (lintegral_mono_ae (B _))⟩
  grw [← setLIntegral_eq_of_support_subset (s := (flatChart T Γ ⟨p, ·⟩) ⁻¹' tsupport f) fun _ h ↦
    subset_closure (by tauto), le_ciSup (s.isCompact_range c).bddAbove, setLIntegral_const]
  exact mul_right_mono (le_indicator_apply (fun _ ↦ skewMeasure_le_of_sub_mem h.unit (fun _ h _ k ↦
    .intro ((_, _), _, _) ⟨⟨h, k⟩, by simp; ring⟩) ((mul_le_mul' (e _) d.le).trans (by
    simp [← enorm_pow, mul_pow]))) fun n ↦ (skewMeasure.mono_null (by aesop) skewMeasure.empty).le)
  erw [lintegral_lintegral_swap, ← measurePreserving_pair_sumElim.lintegral_comp,
    lintegral_prod_symm, lintegral_congr_of_ae_imp u] <;> try fun_prop
  rintro ⟨_, w⟩ ⟨t, rfl⟩
  erw [← lintegral_sub_right_eq_self _ (star t⁻¹ * τ * star w ⬝ᵥ T *ᵥ w),
    lintegral_eq_mul_lintegral_map (map_mul_volume t), lintegral_map,
    ← measurePreserving_split.lintegral_comp, lintegral_prod, lintegral_eq_mul_lintegral_map
    (map_skewMeasure_mul_unit (t⁻¹ * star t⁻¹) (star_mul_star ..)), lintegral_map] <;> first
    | fun_prop | simp [← sq, ← rpow_natCast_mul, ENNReal.mul_inv_cancel_left]
  congr! 5
  grind [form_flatChart, flatChart, inverse_unit]
```
