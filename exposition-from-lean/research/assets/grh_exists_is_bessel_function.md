---
type: lemma
title: "Existence of a Bessel function with a controlled peak"
status: draft
source:
  kind: note
depends_on: [grh_is_proper_map_fst_bessel_pair_hom, grh_lintegral_decay_le, grh_norm_ds_coeff_le_pow, grh_simple_root_sum_mul, grh_simple_root_sum_inv, grh_simple_root_sum_eq_zero_of_mem_bessel_h, grh_is_idempotent_kernel_psi_in_frame, grh_to_bessel_h_mem, grh_bessel_graph_measure_is_mul_right_invariant, grh_bessel_graph_closed_and_haar, grh_ds_coeff_one, grh_mem_bessel_s, grh_is_haar_measure_haar_u, grh_measure_preserving_haar_u, lib_haar_measure_uniqueness]
uses_definitions: [grh_frame_2, grh_bessel_value_rep, grh_bessel_graph_measure, grh_sub_one_pair, grh_bessel_pair_hom, grh_simple_root_sum, grh_has_peak_at, grh_shape_r, grh_bessel_graph, grh_wave, grh_frame_equiv_2, grh_gap_threshold, grh_psi_in_frame, grh_laplace_integrand, grh_bessel_graph_chart, grh_bessel_haar, grh_ds_coeff, grh_formal_degree, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_isBesselFunction"
  module: "New.DiscreteSeries.BesselExistence"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/DiscreteSeries/BesselExistence.lean"
  lines: "185-225"
  statement_hash: "49335e1e51ee"
  proof_hash: "183ec5c66e71"
---

## Statement

Fix a shape $`\mathfrak s`$ consisting of $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and a distinguished index in $`\kappa`$. Let $`J`$ be the full basis index set, with $`\varrho`$ hyperbolic pairs, the indices $`\kappa`$ of $`X_0`$, and one index for $`z`$. Put $`r=|J|`$ and $`N=8r^2+1`$. For a Hermitian matrix $`Q`$, write $`U(Q)=\{g\in\mathrm{GL}(\mathbb C):g^*Qg=Q\}`$ in the corresponding matrix size. Let $`G=U(J_1)`$, where $`J_1`$ pairs the two vectors in each hyperbolic pair with Gram entry $`1`$, is the identity on $`X_0`$, and has entry $`-1`$ on $`z`$. Let $`K=U(1_\kappa)`$, and let $`\iota\colon K\to G`$ act on $`X_0`$ by the given matrix and fix the remaining basis vectors.

Let $`\mathsf U`$ be the subgroup of $`G`$ that is block upper unitriangular for the basis levels $`i`$ on the first hyperbolic block, $`\varrho`$ on the middle block, and $`2\varrho-i`$ on the last hyperbolic block, with $`0\le i<\varrho`$. Write

```math
\mathrm{Gr}_{\mathfrak s}=\{(g,k)\in G\times K:\iota(k)^{-1}g\in \mathsf U\}
```

for the Bessel graph. Equip $`\mathrm{Gr}_{\mathfrak s}`$ with the fixed measure $`\nu_{\mathfrak s}`$ (Definition 8.15 of the paper), the pushforward of the product of the measure $`du_{\mathfrak s}`$ on $`\mathsf U`$ and the compact-dual Haar measure on $`K`$ under $`(q,k)\mapsto(\iota(k)q,k)`$. Let $`\mu_G`$ be the compact-dual Haar measure on $`G`$ used in convolution. For $`g\in G`$, let $`\sigma(g)`$ be the sum of the entries immediately above the diagonal in its submatrix indexed, in order, by $`(e_1,\ldots,e_\varrho,z)`$. This sum is zero when $`\varrho=0`$. Put $`\chi(g)=\exp(\sigma(g)-\overline{\sigma(g)})`$ ([Definition A.54](../definitions/grh_wave.md)).

Let $`I`$ be a finite set and $`E=\mathbb C^I`$ with its Euclidean inner product, linear in the second argument. Fix signs $`\varepsilon\colon J\to\{\pm1\}`$ and a unitary frame matrix $`p`$ satisfying $`p^*J_1p=\mathrm{diag}(\varepsilon)`$ (Definition 8.13 of the paper). Write $`\Phi(g)=p^{-1}gp`$. Take $`x\in G`$, $`v\in E`$, $`A\in\mathbb N`$, $`b\in\mathbb R`$, $`l\colon J\to\mathbb Z`$ as a parameter for $`\varepsilon`$, $`u\colon\kappa\to\mathbb Z`$ as a parameter for the all-positive signature, $`n\in\mathbb N`$, and a continuous unitary representation $`R\colon K\to U(E)`$. Write $`\psi_{l/2}`$ and $`\psi_{u/2}`$ for the normalized Flensted–Jensen coefficients ([Definition A.594](../definitions/grh_ds_coeff.md)) of $`l`$ and $`u`$. The framed coefficient is $`\psi_l^p(g)=\psi_{l/2}(\Phi(g))`$. Write $`\deg_{l/2}`$ for the formal degree (Definition 8.26 of the paper), the inverse (totalized at zero) of the integral of $`|\psi_{l/2}|^2`$ over $`U(\mathrm{diag}(\varepsilon))`$ with its compact-dual Haar measure.

Assume $`\langle v,R(k)v\rangle=\psi_{u/2}(k)`$ for every $`k\in K`$. Assume $`l`$ is injective, $`l_i+r-1`$ is even for every $`i\in J`$, and $`|l_i-l_j|\ge 2(500r^3+A)`$ whenever $`\varepsilon_i\ne\varepsilon_j`$ ([Definition A.572](../definitions/grh_gap_threshold.md)). Assume $`b\ge16`$. For $`s=(g,k)\in \mathrm{Gr}_{\mathfrak s}`$ define

```math
B_x=\{(g,k)\in \mathrm{Gr}_{\mathfrak s}:\|\Phi(x^{-1}gx)-1\|_{\mathrm{op}}\le1\},\qquad
\Theta_x(s)=\psi_{l/2}(\Phi(x^{-1}gx))\,\overline{\psi_{u/2}(k)}\,\exp\bigl(-\sigma(g)+\overline{\sigma(g)}\bigr).
```

Thus $`\Theta_x`$ is the Laplace integrand for the homomorphism $`j_x`$ (Definition 8.21 of the paper) and the function $`\sigma-\bar\sigma`$. Assume

```math
\nu_{\mathfrak s,\mathbb R}(B_x)\le b^n\left|\int_{\mathrm{Gr}_{\mathfrak s}}\Theta_x(s)\,d\nu_{\mathfrak s}(s)\right|,
```

where $`\nu_{\mathfrak s,\mathbb R}(B_x)`$ is the real-valued mass of $`B_x`$ (sending infinite mass to zero), and Bochner integrals take value zero on nonintegrable functions. The measure of $`B_x`$ is finite.

Then there exists a strongly measurable, uniformly bounded function $`W\colon G\to E`$ satisfying, for every $`y\in G`$, $`q\in \mathsf U`$, and $`k\in K`$,

```math
W(qy)=\chi(q)W(y),\qquad W(\iota(k)y)=R(k)W(y).
```

It satisfies $`W*(\deg_{l/2}\psi_l^p)=W`$, where $`(W*e)(y)=\int_G e(a^{-1})W(ya)\,d\mu_G(a)`$, and $`W(x)\ne0`$. For every $`y\in G`$ it also satisfies

```math
\|W(y)\|\le\int_{\mathrm{Gr}_{\mathfrak s}}^+|\psi_l^p(x^{-1}gy)|\,d\nu_{\mathfrak s}(g,k),
```

```math
\int_{\mathrm{Gr}_{\mathfrak s}}^+\left(\frac{2}{\|\Phi(x^{-1}gy)\|_{\mathrm{op}}}\right)^N\,d\nu_{\mathfrak s}(g,k)
\le b^{N+n}\|W(x)\|.
```

The last two inequalities are in the extended nonnegative reals (Definition 8.26 of the paper). The matrix in the denominator is invertible and $`r\ge1`$, so its operator norm is positive.

## Proof

Put $`e=\deg_{l/2}\psi_l^p`$. Apply the framed-kernel lemma ([Idempotence of the framed discrete-series kernel](grh_is_idempotent_kernel_psi_in_frame.md)) with index set $`J`$ of cardinality $`r`$ and Hermitian form $`J_1`$. The index for $`z`$ ensures that $`J`$ is nonempty. The Gram matrix exchanges the vectors in each hyperbolic pair and acts by $`1`$ on $`X_0`$ and by $`-1`$ on $`z`$, so $`J_1^*=J_1`$ and $`J_1^2=1`$. The frame congruence, injectivity of $`l`$, parity $`l_i+r-1\in 2\mathbb Z`$, and gap $`|l_i-l_j|\ge 2(500r^3+A)`$ for opposite signs give the lemma's hypotheses. Its kernel uses the same compact-dual Haar measures and formal degree. Thus $`e`$ is continuous and integrable, $`e(a^{-1})=\overline{e(a)}`$, and $`e(1)\ne0`$. Normalization at the identity ([The Flensted–Jensen coefficient takes the value one at the identity](grh_ds_coeff_one.md)) gives $`\psi_l^p(1)=\psi_{l/2}(1)=1`$, so $`e(1)=\deg_{l/2}`$ and $`\psi_l^p=e/e(1)`$ is continuous. The same normalization for the arbitrary integer parameter $`u`$, together with the coefficient identity at $`1\in K`$, gives $`\|v\|^2=1`$.

For $`y\in G`$ and $`s=(g,k)\in\mathrm{Gr}_{\mathfrak s}`$, set

```math
f_y(s)=\psi_l^p(x^{-1}gy)\,\chi(g)^{-1}R(k^{-1})v.
```

The framed coefficient, the matrix-entry sum and exponential defining $`\chi`$, the group operations, the representation, and its action are continuous, so $`(y,s)\mapsto f_y(s)`$ is jointly continuous. The spaces have second-countable matrix topologies, so this map is measurable for the product Borel $`\sigma`$-algebra. Since $`E`$ is finite dimensional, it is strongly measurable. Unitarity and $`|\chi(g)|=1`$ give $`\|f_y(s)\|=|\psi_l^p(x^{-1}gy)|`$.

The first component $`j(g,k)=\Phi(x^{-1}gx)`$ of $`j_x`$ (Definition 8.21 of the paper) is a proper homomorphism by Lemma 8.22 of the paper. By Proposition 8.16 of the paper, the graph is a closed subgroup and its prescribed measure $`\nu_{\mathfrak s}`$ is right invariant, finite on compact sets, and positive on nonempty relatively open sets. The closed operator-norm ball of radius $`1`$ about the identity in $`U(\mathrm{diag}(\varepsilon))`$ is compact because the matrix equation defining the group is closed and forces invertibility, and the ball is bounded in a finite-dimensional matrix space. Its preimage $`B_x`$ under $`j`$ is therefore compact and Borel. The strict sublevel set $`\{s:\|j(s)-1\|_{\mathrm{op}}<1\}`$ is relatively open and contains the graph identity. Thus $`0<\nu_{\mathfrak s}(B_x)<\infty`$, and $`M=\nu_{\mathfrak s,\mathbb R}(B_x)>0`$ represents the same mass in inequalities of extended nonnegative reals.

For each $`y\in G`$, put $`D_y(g,k)=(2/\|\Phi(x^{-1}gy)\|_{\mathrm{op}})^N`$. Since $`j(g,k)\Phi(x^{-1}y)=\Phi(x^{-1}gy)`$ and $`N>8r^2`$, the integral decay bound ([Upper bound for the nonnegative integral of matrix norm decay](grh_lintegral_decay_le.md)) gives

```math
\int_{\mathrm{Gr}_{\mathfrak s}}^+D_y(s)\,d\nu_{\mathfrak s}(s)\le 16^N M.
```

Also $`N\le 9r^2\le 500r^3+A`$ since $`r\ge1`$. The coefficient decay bound ([Operator-norm decay of the normalized Flensted–Jensen coefficient](grh_norm_ds_coeff_le_pow.md)) with exponent $`N`$ and gap parameter $`500r^3+A`$ gives $`\|f_y(s)\|\le D_y(s)`$. Each $`f_y`$ is therefore Bochner integrable. Define

```math
W(y)=\int_{\mathrm{Gr}_{\mathfrak s}} f_y(s)\,d\nu_{\mathfrak s}(s).
```

The graph is locally compact and second countable, so it has a countable cover by relatively compact open sets. Compact finiteness makes $`\nu_{\mathfrak s}`$ $`\sigma`$-finite. Joint measurability and measurability of each coordinate integral as a function of $`y`$ give strong measurability of $`W`$. The norm inequality for the Bochner integral gives

```math
\|W(y)\|\le \int_{\mathrm{Gr}_{\mathfrak s}}^+|\psi_l^p(x^{-1}gy)|\,d\nu_{\mathfrak s}(g,k)
\le 16^N M
```

uniformly in $`y`$.

Fix $`s_0=(g_0,h_0)\in\mathrm{Gr}_{\mathfrak s}`$. By right invariance, $`W(g_0y)`$ is the integral of $`f_{g_0y}(ss_0^{-1})`$ over $`s=(g,k)`$. Applying the graph condition to $`s^{-1}`$ and inverting gives $`g\iota(k)^{-1}\in\mathsf U`$. The middle embedding maps $`K`$ into the subgroup $`\mathsf H`$ fixing every $`e_j`$, $`e_j^*`$, and $`z`$ ([The middle unitary group maps into the Bessel subgroup](grh_to_bessel_h_mem.md)). The factorization $`\mathsf S=\mathsf U\mathsf H`$ ([Factorization of the Bessel subgroup as unipotent times middle subgroup](grh_mem_bessel_s.md)) applies because $`J_1`$ is Hermitian and invertible and $`1/2`$ has trace one under complex conjugation. Thus $`g=(g\iota(k)^{-1})\iota(k)`$ lies in $`\mathsf S`$, and the same argument puts $`g_0`$ in $`\mathsf S`$. Additivity and negation under inversion of the simple-root sum on $`\mathsf S`$ ([Additivity of the simple-root sum on the Bessel subgroup](grh_simple_root_sum_mul.md) and [Negation of the simple-root sum under inversion](grh_simple_root_sum_inv.md)) give $`\sigma(gg_0^{-1})=\sigma(g)-\sigma(g_0)`$ and $`\chi(gg_0^{-1})^{-1}=\chi(g_0)\chi(g)^{-1}`$. Since $`(kh_0^{-1})^{-1}=h_0k^{-1}`$ and $`x^{-1}gg_0^{-1}g_0y=x^{-1}gy`$, we obtain

```math
f_{g_0y}(ss_0^{-1})=\chi(g_0)R(h_0)f_y(s).
```

Pulling the bounded linear operator through the integral gives $`W(g_0y)=\chi(g_0)R(h_0)W(y)`$. Taking $`s_0=(q,1)`$ gives the unipotent law. Taking $`s_0=(\iota(k),k)`$ gives the $`K`$ law because $`\iota(k)\in\mathsf H`$ and the simple-root sum vanishes on $`\mathsf H`$ ([The simple-root sum vanishes on the middle subgroup](grh_simple_root_sum_eq_zero_of_mem_bessel_h.md)), so $`\chi(\iota(k))=1`$.

At $`y=x`$, unitarity and conjugate symmetry give

```math
\langle v,R(k^{-1})v\rangle=\langle R(k)v,v\rangle=\overline{\psi_{u/2}(k)}.
```

Because the inner product is linear in its second argument, $`\langle v,f_x(s)\rangle=\Theta_x(s)`$. This scalar function is integrable since $`f_x`$ is integrable. Commuting the bounded linear functional $`w\mapsto\langle v,w\rangle`$ with the integral and using $`\|v\|=1`$ gives

```math
\left|\int_{\mathrm{Gr}_{\mathfrak s}}\Theta_x(s)\,d\nu_{\mathfrak s}(s)\right|
=|\langle v,W(x)\rangle|\le\|W(x)\|.
```

The assumed inequality implies $`0<M\le b^n\|W(x)\|`$, hence $`W(x)\ne0`$. Using $`b\ge16`$, for every $`y`$ we get

```math
\int_{\mathrm{Gr}_{\mathfrak s}}^+D_y(s)\,d\nu_{\mathfrak s}(s)
\le16^NM\le b^{N+n}\|W(x)\|.
```

For the convolution identity, the Cayley-chart measure $`\mu_G`$ is left Haar since $`J_1`$ is a Hermitian involution ([The Cayley-chart measure is a left Haar measure on the unitary group of a Hermitian involution](grh_is_haar_measure_haar_u.md)). It is $`\sigma`$-finite by compact finiteness and local compactness with second countability. Right translation by $`a\in G`$ also preserves $`\mu_G`$ by the Cayley measure change-of-frame lemma ([Haar measure preservation under two-sided matrix multiplication](grh_measure_preserving_haar_u.md)), with left multiplier $`1`$, right multiplier $`a`$, and scale $`1`$, since $`a^*J_1a=J_1`$. Inversion therefore sends $`\mu_G`$ to a left Haar measure. Haar uniqueness [Deitmar and Echterhoff, *Principles of Harmonic Analysis*, §1.3, Theorem 1.3.5, p. 8] makes the image a positive multiple of $`\mu_G`$, and applying inversion twice forces the multiple to be $`1`$.

For fixed $`y`$, the integrand $`(a,s)\mapsto e(a^{-1})f_{ya}(s)`$ is jointly strongly measurable. By Tonelli and the uniform bound on $`\int_{\mathrm{Gr}_{\mathfrak s}}\|f_{ya}(s)\|\,d\nu_{\mathfrak s}(s)`$, its norm has product integral at most $`16^NM\int_G|e(a^{-1})|\,d\mu_G(a)`$. This is finite by $`e(a^{-1})=\overline{e(a)}`$ and integrability of $`e`$. The convolution exists as a Bochner integral, and Bochner Fubini gives

```math
(W*e)(y)=\int_{\mathrm{Gr}_{\mathfrak s}}
 \left(\int_G e(a^{-1})f_{ya}(s)\,d\mu_G(a)\right)d\nu_{\mathfrak s}(s).
```

For $`s=(g,k)`$ put $`t=x^{-1}gy`$. The factors $`\chi(g)^{-1}`$ and $`R(k^{-1})v`$ are independent of $`a`$. Substituting $`a=c^{-1}`$ in the scalar integral and applying the framed-kernel reproducing identity ([Idempotence of the framed discrete-series kernel](grh_is_idempotent_kernel_psi_in_frame.md)) with arguments $`t^{-1}`$ and $`1`$ yields

```math
\begin{aligned}
\int_G e(a^{-1})\psi_l^p(ta)\,d\mu_G(a)
&=\frac{1}{e(1)}\int_G e(c)e((ct^{-1})^{-1})\,d\mu_G(c)\\
&=\frac{1}{e(1)}\frac{e(t)}{e(1)}e(1)\\
&=\psi_l^p(t).
\end{aligned}
```

Here $`tc^{-1}=(ct^{-1})^{-1}`$. The inner vector integral is thus $`f_y(s)`$. Integrating over the graph gives $`(W*e)(y)=W(y)`$ for every $`y\in G`$.


*Results from the literature on which this result depends:* Existence and uniqueness of Haar measure [Deitmar and Echterhoff, *Principles of Harmonic Analysis*, §1.3, Theorem 1.3.5, p. 8].

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/DiscreteSeries/BesselExistence.lean#L185-L225)

```lean
/-- For continuous rep with ⟨v, rep(·)v⟩ = ψ_u, l `HCParam.HasLargeGap`, b ≥ 16, phase σ − σ̄ at x,
ν right Haar on `Shape.besselGraph`, ν(‖p⁻¹x⁻¹sxp − 1‖ ≤ 1) ≤ bⁿ|∫θ dν|: some Bessel W = W∗(deg·ψ)
has W(x) ≠ 0, ‖W(y)‖ ≤ ∫|ψ(x⁻¹sy)|dν, ∫(2/‖p⁻¹x⁻¹syp‖)^N dν ≤ b^{N+n}‖W(x)‖ for all y, N =
8·rank²+1; θ = `HCParam.laplaceIntegrand`, σ = `simpleRootSum`. -/
lemma exists_isBesselFunction {𝔰 I ε} [Fintype I] [Frame 𝔰 ε] {x v A b l u n} {rep :
  _ →* unitaryGroup I ℂ} (c : Continuous rep) (hc : ∀ k, ⟪v, (besselValueRep rep k).1 v⟫_ℂ =
  u.dsCoeff k) (hG : l.HasLargeGap A) (b0 : 16 ≤ b)
  (La : 𝔰.besselGraphMeasure.real {s | ‖(subOnePair (besselPairHom x) s).1‖ ≤ 1} ≤ b ^ n * ‖∫ s,
  l.laplaceIntegrand u (besselPairHom x) (fun s ↦ simpleRootSum s.1.1 - conj (simpleRootSum s.1.1))
  s ∂𝔰.besselGraphMeasure‖) : ∃ W, HasPeakAt l rep W x (b ^ (8 * 𝔰.r ^ 2 + 1 + n)) := by
  have hj := isProperMap_fst_besselPairHom x
  let f y (s : 𝔰.besselGraph) := l.psiInFrame (x⁻¹ * (s.1.1 * y)) • wave (-simpleRootSum s.1.1) •
    (besselValueRep rep s.1.2⁻¹).1 v
  obtain ⟨C0, mf : Continuous f.uncurry, v1 : ‖v‖ = 1⟩ :=
    measure_ball_ne_top_of_isProperMap 𝔰.besselGraphMeasure hj 1, show Continuous fun _ ↦ _ • _ •
    WithLp.toLp 2 (_ *ᵥ _) by fun_prop [simpleRootSum, wave], by simpa using congr(√‖$(hc 1)‖)
  have nf y s := show ‖f y s‖ₑ = ‖(_ : ℂ)‖ₑ by
    simp [f, ← ofReal_norm, norm_smul, v1, Unitary.norm_map]; rfl
  have hd y := (lintegral_decay_le 𝔰.besselGraphMeasure hj .refl (frameEquiv (x⁻¹ * y))).trans_eq'
    (by simp [besselPairHom, ← map_mul, mul_assoc, -Fintype.card_sum]; rfl)
  have hb y := (hd y).trans' (lintegral_mono fun _ ↦ by grw [← norm_dsCoeff_le_pow hG
    (by simp [gapThreshold]; norm_cast; lia), ofReal_norm, ← psiInFrame, ← nf])
  have iF y : Integrable _ _ := ⟨by fun_prop, (hb y).trans_lt (by finiteness)⟩
  have E s y := (integral_mul_right_eq_self (f (s.1.1 * y)) s⁻¹).symm.trans (.trans
    (by simp [f, wave, simpleRootSum_mul, Filling.simpleRootSum_inv, mul_assoc, smul_smul,
    ← exp_add]; congr! 5; ring) ((wave _ • (besselValueRep rep s.1.2).1).integral_comp_comm (iF y)))
  erw [← le_ofReal_iff_toReal_le C0 (by bound), (congrArg _ (by simp [← hc, besselPairHom,
    laplaceIntegrand, f, wave, inner_smul_right, ← Unitary.star_eq_inv, star, adjoint_inner_right,
    neg_add_eq_sub, mul_assoc, mul_comm (cexp _), psiInFrame])).trans (integral_inner (iF x) v),
    ofReal_mul' (norm_nonneg _)] at La
  grw [norm_inner_le_norm, v1, one_mul, ofReal_norm] at La
  exact ⟨_, ⟨⟨mf.stronglyMeasurable.integral_prod_right, _, (toReal_mono (by finiteness) <|
    (enorm_integral_le_lintegral_enorm _).trans <| hb ·)⟩,
    (by simpa using E <| 𝔰.besselGraphChart ⟨⟨·, ·⟩, 1⟩), (by
    simpa [simpleRootSum_eq_zero_of_mem_besselH, wave] using! E <| 𝔰.besselGraphChart ⟨1, ·⟩)⟩, by
    ext1; simp [convolve, ← integral_smul]
    rw [integral_integral_swap ⟨⟨_, by fun_prop, .rfl⟩, (lintegral_prod_le _).trans_lt _⟩]
    simp [f, smul_smul, ← mul_assoc, integral_smul_const, (by
      simpa [psiInFrame.eq_1 l 1, ne_of_gt, ← mul_assoc, mul_right_comm _ (ofReal _)] using
        (isIdempotentKernel_psiInFrame hG).integral_inv_mul_translate · 1)]
    simp [enorm_smul, lintegral_const_mul', -enorm_mul]
    grw [hb, lintegral_mul_const'] <;> finiteness [(isIdempotentKernel_psiInFrame hG).2.comp_inv.2],
    measure_sublevel_ne_zero _ ∘
    _root_.le_zero_iff.1 ∘ (La.trans_eq <| by simp [·]), by simp [enorm_integral_le_lintegral_enorm,
    ← nf], fun y ↦ by grw [hd, La, pow_add, ENNReal.ofReal_mul (by bound), b0, mul_assoc]⟩
```
