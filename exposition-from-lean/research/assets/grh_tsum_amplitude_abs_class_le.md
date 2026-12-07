---
type: lemma
title: "Sum of absolute cut Bessel amplitudes over a double coset"
status: draft
source:
  kind: note
depends_on: [grh_of_size_bounds, grh_pow_le_tail_scale, grh_amplitude_abs_sq_le, grh_tsum_schur_integral_le, grh_tail_scale_pow_four, grh_terms_over_inv, grh_frame_gram_inv]
uses_definitions: [grh_term_disc_norm, grh_minor_norm, grh_class_unip0, grh_amplitude_abs, grh_unip_covolume, grh_class_size, grh_class_gauge, grh_filling_g_2, grh_tail_scale, grh_bessel_energy, grh_filling_is_admissible, grh_term_position, grh_column_dim, grh_filling_classes, grh_g_res, grh_terms_over, grh_filling_has_level, grh_is_normal_form, grh_rat_to_inf, grh_x_rows_index, grh_count_weight, grh_main_energy, grh_bessel_coord, grh_schur_integral, grh_num_inf_places, grh_term_disc, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.tsum_amplitudeAbs_class_le"
  module: "New.Filling.ThinClasses"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/ThinClasses.lean"
  lines: "131-149"
  statement_hash: "08e64ba484d5"
  proof_hash: "018904770ff0"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding $`\Phi_v`$ inducing each infinite place $`v`$, and suppose $`E`$ contains a primitive $`5040`$th root of unity. Let $`\mathfrak s`$ be a shape with $`\rho`$ hyperbolic planes and finite index set $`\kappa`$, and let $`S`$ be a filling of shape $`\mathfrak s`$ over $`E`$ that is [admissible](../definitions/grh_filling_is_admissible.md). Write $`f`$ for the number of infinite places of $`E`$, $`k=|\kappa|`$, and $`N`$ for the prime of $`S`$.

Take $`j\in\{0,\ldots,\rho+1\}`$, $`c\in\mathcal C_S`$, $`s\in\mathsf G_S`$, $`c'\in\mathcal C_S`$, and $`\gamma\in G_S(E)`$, where $`\mathcal C_S`$ is the set of [classes](../definitions/grh_filling_classes.md) and $`\mathsf G_S`$ the [residue group](../definitions/grh_g_res.md). Suppose that $`\gamma\in\mathcal T(c,s,c')`$ is a [term](../definitions/grh_terms_over.md) over $`(c,s,c')`$, meaning that its finite adelic [position](../definitions/grh_term_position.md) $`t=\mathrm{pos}_S(c,c',\gamma)=h_c^{-1}\gamma_fh_{c'}`$ lies in the lattice stabilizer and reduces to $`s`$. Suppose that $`\gamma`$ [has level](../definitions/grh_filling_has_level.md) $`j`$, meaning that it is in [normal form from index](../definitions/grh_is_normal_form.md) $`j`$, its $`j`$th leading principal minor $`D_j(\gamma)`$ of the frame-product matrix is nonzero, and $`\rho< j`$ if and only if $`\mathfrak d_S(\gamma)\ne0`$. Assume

```math
\prod_{v\mid\infty}|\mathfrak d_S(\gamma)|_v\le N^f u,
\qquad u=m_j(\gamma).
```

Here the [discriminant norm](../definitions/grh_term_disc_norm.md) is $`\prod_{v\mid\infty}|\mathfrak d_S(\gamma)|_v=\prod_v|\Phi_v(\mathfrak d_S(\gamma))|`$, and $`u=m_j(\gamma)=|\mathrm N_{E/\mathbb Q}(D_j(\gamma))|/N^{2\max(j-\rho,0)f}`$ is the [normalized minor norm](../definitions/grh_minor_norm.md), with the empty leading minor equal to $`1`$.

Let $`\mathsf U^0_c(g)`$ be the [frame-fixing class unipotent subgroup](../definitions/grh_class_unip0.md), consisting of the rational Bessel-unipotent elements whose finite adelic position at $`(c,c)`$ lies in the principal congruence subgroup and which fix every vector of the Bessel frame. Write $`A_{c,c'}(\delta)=A^{\mathrm{abs}}_{S,\mathrm{cut}}(c,c',\delta)`$ for the [absolute amplitude](../definitions/grh_amplitude_abs.md) with the cut Bessel functions. This is the nonnegative integral on the archimedean group of the product of the cutoffs at $`y`$ and $`(\delta_\infty)^{-1}y`$, times the norm of the cut Bessel kernel at $`(\delta,y)`$, where $`\delta\mapsto\delta_\infty`$ is the [rescaled archimedean image](../definitions/grh_rat_to_inf.md). Set $`\nu=d_{\mathrm{unip}}(S)`$, the [unipotent covolume](../definitions/grh_unip_covolume.md), and let $`x=\mathfrak d^*_j(c,c',\gamma)`$ be the [class gauge](../definitions/grh_class_gauge.md). Then

```math
\sum_{\delta\in \mathsf U^0_c(g)\gamma \mathsf U^0_{c'}(g)} A_{c,c'}(\delta)
\le \max\!\left(\nu\,\mathrm{size}_j(x),0\right).
```

The sum is in $`[0,\infty]`$, indexed by the individual elements of the double coset, and the right side is viewed in $`[0,\infty]`$. More explicitly, with $`I(a)=i_j(a)`$ the [row-span index](../definitions/grh_x_rows_index.md), $`\tau=\tau_S`$ the [tail scale](../definitions/grh_tail_scale.md), $`m=\min(\rho,j)`$, $`g`$ the product of the level primes of $`S`$, and $`M_0`$ the [counting weight](../definitions/grh_count_weight.md), the gauge and the [class size](../definitions/grh_class_size.md) are

```math
x=\frac{\max\{\prod_{v\mid\infty}|\mathfrak d_S(\gamma)|_v,N^fu\}}{I(t)I(t^{-1})},
\qquad
\mathrm{size}_j(x)=\tau^2\sqrt{\frac{D}{M_0 g^{2mkf}x^{k+1}}},
```

where $`D=d_{\mathrm{main}}`$, the [main energy](../definitions/grh_main_energy.md), for $`j>\rho`$ and $`D=\tau^{13}d_1/(\tau^{32})^j`$ for $`j\le\rho`$, with $`d_1`$ the [Bessel energy](../definitions/grh_bessel_energy.md). The index $`I(a)`$ is the additive index of the integral finite-adelic span of the first $`m`$ conjugated frame-product rows in the span of the first $`\rho`$ such rows, in the lattice basis, with infinite index recorded as zero. Real division by zero is defined to be zero, and the real square root is zero on negative arguments.

## Proof

Put $`p=k+1`$, $`B=d_1`$, $`C=|I_S|`$, and $`H=\mathsf U^0_c(g)\gamma \mathsf U^0_{c'}(g)`$. The set $`I_S`$ of [Bessel coordinate tuples](../definitions/grh_bessel_coord.md) counted by $`C`$ consists of tuples choosing one Bessel coordinate at each infinite place. The standing bounds, [discharged for a filling datum](grh_of_size_bounds.md), give $`g\ge2`$, $`\tau\ge2`$, $`b\ge1000`$ for the scale $`b`$ of $`S`$, $`B\ge0`$, $`d_{\mathrm{main}}\ge0`$, and $`\nu,N>0`$. Also $`u>0`$ because $`\gamma`$ has level $`j`$. If $`R`$ is the cardinality of the reduced Bessel subgroup and $`L=|\mathcal C_S|`$, then $`R,L>0`$ by the standing bounds and nonemptiness of the class set. The definitions of the Bessel energy $`d_1`$, the [column dimension](../definitions/grh_column_dim.md) $`\dim_{\mathrm{col}}S`$, and the counting weight give $`B=RLC`$ and $`M_0=RL/N^{kf}>0`$.

Write $`Q_{a,a'}(\delta)=I^{\mathrm{Sch}}_{a,a'}(\delta)`$ for the [Schur integral](../definitions/grh_schur_integral.md). By the [Schur bound for the squared cut Bessel amplitude](grh_amplitude_abs_sq_le.md), each summand satisfies $`A_{c,c'}(\delta)^2\le Q_{c,c'}(\delta)Q_{c',c}(\delta^{-1})`$. With counting measure on $`H`$ and all subsets measurable, the Cauchy–Schwarz inequality for lower integrals gives

```math
\left(\sum_{\delta\in H} A_{c,c'}(\delta)\right)^2
\le
\left(\sum_{\delta\in H} Q_{c,c'}(\delta)\right)
\left(\sum_{\eta\in H^{-1}} Q_{c',c}(\eta)\right).
```

Here the integrals against counting measure are the nonnegative sums, and inversion reindexes the second sum bijectively. Indeed, for $`u_L\in\mathsf U^0_c(g)`$ and $`u_R\in\mathsf U^0_{c'}(g)`$, $`(u_L\gamma u_R)^{-1}=u_R^{-1}\gamma^{-1}u_L^{-1}`$ and inversion preserves each subgroup, so $`H^{-1}=\mathsf U^0_{c'}(g)\gamma^{-1}\mathsf U^0_c(g)`$.

By the [inversion of terms with prescribed reduction](grh_terms_over_inv.md), $`\gamma^{-1}`$ lies over $`(c',s^{-1},c)`$. Its finite adelic position is $`t^{-1}`$, since $`\eta\mapsto\eta_f`$ is a homomorphism and the class representatives exchange roles.

To check the level, let $`F`$ be the matrix of Bessel frame columns and choose the common scalar $`\lambda`$ in the normal form of $`\gamma`$, so $`\lambda\bar\lambda=1`$. For each frame index $`a\ge j`$, choose witnesses $`\xi,y`$ supported in indices at most $`a`$ with $`F\xi=\gamma Fy`$, $`\xi_a=\lambda`$, and $`y_a=1`$. Applying $`\gamma^{-1}`$ and scaling gives $`F(\bar\lambda y)=\gamma^{-1}F(\bar\lambda\xi)`$. The new witnesses have the same support restriction and coefficients $`\bar\lambda,1`$ at $`a`$. Thus $`\bar\lambda`$ works for every $`a`$ and satisfies $`\bar\lambda\lambda=1`$. At $`j=\rho+1`$ there are no such frame indices.

The rational Gram matrix is Hermitian and invertible, since its middle block is $`\mathrm{diag}(I_k,-N)`$ with $`N\ne0`$ and its outer blocks pair the two isotropic summands by the identity. Hence [the frame Gram matrix of an inverse](grh_frame_gram_inv.md) identifies the frame-product matrix of $`\gamma^{-1}`$ with the conjugate transpose of that of $`\gamma`$. Each leading principal submatrix is therefore conjugate transposed, so $`D_\ell(\gamma^{-1})=\overline{D_\ell(\gamma)}`$ for every $`\ell`$. In particular, $`D_j(\gamma^{-1})\ne0`$. In the [term discriminant](../definitions/grh_term_disc.md), the products $`D_\ell\overline{D_\ell}`$ for $`\ell=\rho+1,\rho`$ are both unchanged, so $`\mathfrak d_S(\gamma^{-1})=\mathfrak d_S(\gamma)`$. This preserves the equivalence $`\rho< j\iff\mathfrak d_S(\gamma^{-1})\ne0`$ and proves that $`\gamma^{-1}`$ has level $`j`$. Finally, the complex embeddings carry CM conjugation to complex conjugation, so the product of squared complex moduli giving the absolute field norm of $`D_j`$ is unchanged. The same normalization by a power of $`N`$ then gives $`m_j(\gamma^{-1})=u`$.

Apply the [Schur integral bound](grh_tsum_schur_integral_le.md) on a level-$`j`$ unipotent double coset to $`\gamma`$ and to $`\gamma^{-1}`$. The two Schur sums are bounded by the respective real numbers, viewed in $`[0,\infty]`$,

```math
L_+=\nu C\tau^2(b^4g)^{-mkf}\left(\frac{I(t)}{\sqrt u}\right)^p,
\qquad
L_-=\nu C\tau^2(b^4g)^{-mkf}\left(\frac{I(t^{-1})}{\sqrt u}\right)^p.
```

Both numbers are nonnegative. Set $`J=I(t)I(t^{-1})`$. Using $`(\sqrt u)^2=u`$, their product is

```math
L_+L_-=\nu^2\tau^4 g^{-2mkf}\left(\frac{J}{u}\right)^p\frac{C^2}{b^{8mkf}}.
```

The discriminant hypothesis makes $`x=N^fu/J`$. Since $`N^fu>0`$, the reciprocal of $`x`$ is $`J/(N^fu)`$. When $`J=0`$, division gives $`x=0`$ and hence $`x^{-1}=0=J/(N^fu)`$ by items 1–2 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The size formula therefore gives

```math
\left(\nu\,\mathrm{size}_j(x)\right)^2
=\nu^2\tau^4 g^{-2mkf}\left(\frac{J}{u}\right)^p\frac{D}{M_0 N^{fp}}.
```

The square-root argument here is nonnegative, including the zero-denominator case, so its square recovers the stated radicand.

To compare the real coefficients, condition 6 of admissibility gives $`N^f\le b^{60nf}`$ with $`n=\rho+1`$. Since $`n\ge1`$, $`60nf\le10^5n^9f`$, so the [bound on powers of the filling parameter by the tail scale](grh_pow_le_tail_scale.md) implies $`N^f\le\tau`$. It follows that

```math
\frac{N^f\tau^8 B}{(\tau^{32})^m}\le D.
```

For $`j\le\rho`$, use $`m=j`$ and $`N^f\tau^8\le\tau^9\le\tau^{13}`$. For $`j>\rho`$, the denominator is at least $`1`$, and the numerator is at most $`\tau^9 B\le\tau^{44}B\le d_{\mathrm{main}}`$ by condition 8 of admissibility. The [fourth power of the tail scale](grh_tail_scale_pow_four.md) is $`\tau^4=b^{kf}`$, so condition 11 of admissibility, $`|I_S|\le b^{2kf}`$, gives $`C\le\tau^8`$, and $`b^{8mkf}=(\tau^{32})^m`$. Since $`p=k+1`$, $`M_0N^{fp}=RLN^f`$. Consequently

```math
\frac{C^2}{b^{8mkf}}
\le \frac{\tau^8 C}{(\tau^{32})^m}
=\frac{N^f\tau^8 B/(\tau^{32})^m}{M_0 N^{fp}}
\le \frac{D}{M_0 N^{fp}}.
```

Multiplication by the common nonnegative factor proves $`L_+L_-\le(\nu\,\mathrm{size}_j(x))^2`$, also when $`J=0`$. Combining this with the counting-measure inequality and the Schur bounds yields the squared conclusion in $`[0,\infty]`$, since $`a\mapsto\max(a,0)\in[0,\infty]`$ preserves products and squares of nonnegative reals. Squaring reflects order on $`[0,\infty]`$, which gives the claimed inequality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/ThinClasses.lean#L131-L149)

```lean
/-- Let γ have level j, lie over (c, s, c') and satisfy ∏_v|𝗀(γ)|_v ≤ N^f·`Filling.minorNorm` j γ.
Then the absolute amplitudes, for cut Bessel functions, over the double coset
𝖴⁰_c(g)γ𝖴⁰_c'(g) sum to at most ν·`Filling.classSize` j (𝗀*), 𝗀* = `Filling.classGauge` j c c' γ,
ν = `Filling.unipCovolume`. -/
lemma Filling.tsum_amplitudeAbs_class_le (k : S.termDiscNorm γ ≤ S.N ^ numInfPlaces E * S.minorNorm
  j γ) : ∑' δ : doubleCoset γ (S.classUnip₀ c) (S.classUnip₀ c'), S.amplitudeAbs c c' δ ≤
  .ofReal (S.unipCovolume * S.classSize j (S.classGauge j c c' γ)) := of_size_bounds (by
  intros; let : MeasurableSpace (S.G E) := ⊤; have := h.minorNorm_pos
  grw [classSize, classGauge, max_eq_right k, ← show S.N ^ numInfPlaces E * S.tailScale ^ 8 /
    (S.tailScale ^ 32) ^ min 𝔰.ϱ j * S.besselEnergy ≤ ite .. by
    grw [N_le, ← pow_mul, pow_le_tailScale (by lia), ← pow_succ']; split
    grw [← IsAdmissible.besselEnergy_le, div_le_self]
    any_goals gcongr
    repeat bound, ← ENNReal.pow_le_pow_left_iff, ← lintegral_count, sq_lintegral_le .of_discrete
    .of_discrete fun δ ↦ amplitudeAbs_sq_le, lintegral_count, lintegral_count,
    tsum_schurIntegral_le hk h, ← tsum_image _ (by simp),
    (tsum_schurIntegral_le (.inv hk) h.inv).trans' (tsum_mono_subtype _ (by simp [doubleCoset,
    mul_assoc, -Set.mul_singleton, -Set.singleton_mul])), show S.termPosition _ _ γ⁻¹ =
    (S.termPosition c c' γ)⁻¹ by simp [termPosition, mul_assoc], show S.minorNorm j γ⁻¹ =
    S.minorNorm j γ by simp [abs_norm_eq_prod_norm_sq, leadingMinor, ← conjTranspose_submatrix],
    ← ofReal_mul, ← ofReal_pow, mul_pow, mul_pow, sq_sqrt, ← sq_sqrt this.le, sqrt_sq, pow_mul
    _ 4 2, pow_mul _ 4 8, tailScale_pow_four, IsAdmissible.card_besselCoord_le] <;> try positivity
  congr! 1; push_cast [besselEnergy, columnDim, div_pow, inv_pow]; field)
```
