---
type: lemma
title: "An integral finite theta vector from a tight frame"
status: draft
source:
  kind: note
depends_on: [grh_herm_mem_quad_int, grh_exists_entire_theta_eq, grh_multiplier_eq_canonical_multiplier, grh_monomial_section_mem, grh_norm_translate_le_naive_height_pow, grh_norm_monomial_section_le, grh_entire_theta_translate_finite_image, grh_rho_fin_vec_mem_finite_part, grh_exists_finite_image_approx, grh_space_theta_u3f1, grh_taylor_line_eq_subst_jet_series]
uses_definitions: [grh_is_tight_frame, grh_monomial_deg, grh_cm_lattice, grh_space_finite_part, grh_twisted_translate, grh_monomial_section, grh_space_theta, grh_space_u3f1, grh_fin_vec_2, grh_jet_series, grh_linear_series, grh_vacuum_expansion, grh_real_image, grh_real_coord, grh_normalized_shift, grh_canonical_multiplier, grh_parameters_2, grh_space_is_std, grh_fin_heis_op, grh_phi_theta_cube, grh_area_scale, grh_trace_one, grh_multiplier, grh_theta_shift, grh_entire_theta, grh_naive_height, grh_is_isogeny, grh_padic_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.exists_finitePart_of_isTightFrame"
  module: "New.Curve.FrameSections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/FrameSections.lean"
  lines: "89-126"
  statement_hash: "0fb294f81a78"
  proof_hash: "4bd851d48ccf"
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](../definitions/grh_parameters_2.md), so that $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ is prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Fix $`s\in\mathbb N`$. Write $`K=\mathbb Q(\mathrm i\sqrt d)`$, $`E`$ for the cyclotomic extension of $`K`$ obtained by adjoining a primitive root of order $`N_1(P,s)`$ (the [order parameter](../definitions/grh_parameters_n1.md)), and $`\Sigma`$ for the set of infinite places of $`E`$. Use the prescribed embeddings $`\Phi_\tau:E\to\mathbb C`$ over $`K`$ and the prescribed Weil data, with finite idele $`\alpha`$. Write $`\mathbb A_{E,f}`$ for the finite adeles and $`\widehat{\mathcal O}_E`$ for those integral at every finite place. For a vector $`\gamma`$ over $`E`$, let $`c_f(\gamma)=\alpha^{-1}\gamma`$ be its finite adelic image, using the diagonal embedding in the finite adeles. For a finite adelic vector $`u`$, let $`\lambda_f(u)`$ be the [adelic vector](../definitions/grh_fin_vec_2.md) with archimedean part zero and finite part $`\alpha u`$.

Let $`n`$ be a finite index set, let $`\varepsilon:n\to\mathbb Z^\times`$, and let $`V`$ be a [standard](../definitions/grh_space_is_std.md) Hermitian space with an adelic point for $`(E,n,\varepsilon)`$. Thus every sign is $`1`$ and the distinguished adelic point is the identity. Write $`\mathcal S(V)`$ for its adelic Weil model, $`v_0`$ for its vacuum, $`\varrho_V`$ for its [Heisenberg operators](../definitions/grh_space_u3f1.md), $`\theta_V`$ for its [theta functional](../definitions/grh_space_theta.md), and $`T_{V,c}`$ for its [scaled formal jet](../definitions/grh_jet_series.md) in the variables indexed by $`\Sigma\times n`$. The [finite part](../definitions/grh_space_finite_part.md) $`\mathcal W_f(V)`$ is the complex span of the finite Heisenberg translates of $`v_0`$ under the [finite Heisenberg operators](../definitions/grh_fin_heis_op.md) $`\varrho_f`$.

Let $`M,N\in\mathbb N`$, let $`I`$ be a finite index set, let $`w:I\to E`$ and $`m:I\to\mathbb N`$, and take $`\delta\in\mathcal O_K`$. Assume $`N\ne 0`$ and $`\delta\overline\delta=N`$ in $`\mathbb C`$. Assume that $`(w,m)`$ is a [tight frame](../definitions/grh_is_tight_frame.md) of length $`M`$, meaning that $`\alpha^{-1}w_j\in\widehat{\mathcal O}_E`$ for each $`j\in I`$, and that for every $`\sigma,\tau\in\Sigma`$,
```math
\sum_{j\in I}m_j\Phi_\sigma(w_j)\overline{\Phi_\tau(w_j)}
=M\mathbf 1_{\sigma=\tau}.
```
Take $`x:I\times n\to\mathbb N\times(\mathbb N\times\mathbb N)`$ such that, writing $`x(j,k)=(u_{jk},v_{jk},q_{jk})`$, one has $`u_{jk}+2v_{jk}+3q_{jk}=m_j`$ for every $`(j,k)`$; this is the [weighted degree](../definitions/grh_monomial_deg.md) of $`x(j,k)`$. For any [CM lattice](../definitions/grh_cm_lattice.md) $`C`$ for $`d`$ and $`a\in\Lambda=\Lambda_C`$, its period lattice, assume that the area $`A_C=\mathrm{area}(C)`$ satisfies
```math
A_C=\frac{|a|^2}{N}\,M\,\frac{\sqrt d}{2}.
```
For $`i=(j,k)\in I\times n`$, let $`f_i=M_{u_{jk},v_{jk},q_{jk}}=\theta_C^{u_{jk}}\sigma_C^{2v_{jk}}G_C^{q_{jk}}`$ be the [monomial section](../definitions/grh_monomial_section.md), where $`\theta_C`$ and $`\sigma_C`$ are the theta and sigma functions of $`C`$ and $`G_C`$ is its [phi–theta cube](../definitions/grh_phi_theta_cube.md). Set $`r=\sqrt{2\pi/\sqrt d}`$, the [area scale](../definitions/grh_area_scale.md). There exists a single $`F\in\mathcal W_f(V)`$ with the following properties.

For every $`\gamma:n\to E`$, set
```math
y_i(\gamma)=-\frac{a}{\overline\delta}\sum_{\tau\in\Sigma}\Phi_\tau(\gamma_k)\overline{\Phi_\tau(w_j)},\qquad
G_i(z)=\exp\!\left(-\frac{m_j\pi}{A_C}\left(z\overline{y_i(\gamma)}+\frac{|y_i(\gamma)|^2}{2}\right)\right)f_i(z+y_i(\gamma)).
```
Then
```math
\theta_V\!\left(\varrho_V(\lambda_f(c_f(\gamma)))F\right)=\prod_{i\in I\times n}G_i(0).
```
For this same $`\gamma`$ and every $`c\in\mathbb C`$, put $`L_{c,i}(Z)=\frac{a}{\overline\delta\,r}\,c\sum_{\tau\in\Sigma}\overline{\Phi_\tau(w_j)}Z_{\tau,k}`$, a [linear form](../definitions/grh_linear_series.md). With $`\mathrm{Tay}_0G_i`$ the formal Taylor series at zero and brackets denoting formal substitution,
```math
T_{V,c}\!\left(\varrho_V(\lambda_f(c_f(\gamma)))F\right)
=\prod_{i\in I\times n}(\mathrm{Tay}_0G_i)[L_{c,i}(Z)].
```
For every natural prime $`p`$, every $`p`$-adic place $`\iota_p:\mathbb C\to\mathbb C_p`$, and every $`u:n\to\mathbb A_{E,f}`$, one has $`\|\iota_p(F(\lambda_f(u)))\|\le 1`$, where $`F(\lambda_f(u))=\theta_V\!\left(\varrho_V(\lambda_f(u))F\right)`$ by [adelic evaluation by the theta functional](grh_space_theta_u3f1.md).

Finally, writing $`D`$ for the image of $`\delta`$ under $`K\to E`$, there exists a [vacuum expansion](../definitions/grh_vacuum_expansion.md) of $`F`$ at $`(D,N)`$. Its data consist of a nonempty finite index set $`J`$, shifts $`u_h:n\to\mathbb A_{E,f}`$ for $`h\in J`$, and a multiplier $`b_0\in\mathbb N`$. They satisfy $`D u_h(k)\in\widehat{\mathcal O}_E`$ for every $`h,k`$, $`|J|=N^{2|\Sigma\times n|}`$, and, for every complex-linear form $`\ell:\mathcal S(V)\to\mathbb C`$,
```math
\sum_{h\in J}\bigl(b_0\,\ell(\varrho_V(\lambda_f(u_h))v_0)\bigr)\,\varrho_V(\lambda_f(-u_h))F
=\bigl(|J|\,\ell(F)\bigr)v_0.
```

## Proof

Put $`\beta=a/\overline\delta`$ and let $`\omega_d=(1+\mathrm i\sqrt d)/2`$ be the complex quadratic generator. The norm identity with $`N\ne0`$ gives $`\delta\ne0`$ and $`|\beta|^2=|a|^2/N`$. By the positivity of the area of a period pair, $`A_C>0`$. The area hypothesis therefore gives $`a\ne0`$, $`M>0`$, and
```math
\frac{\pi|\beta|^2}{A_C r^2}=\frac1M.
```
Let $`X=\mathbb C^{\Sigma\times n}`$ and let $`H(u,v)=(\pi/A_C)\overline u v`$ be the Hermitian form of $`C`$. For $`i=(j,k)`$ define the complex-linear map $`A_i:X\to\mathbb C`$ by
```math
A_i(z)=\frac{\beta}{r}\sum_{\tau\in\Sigma}\overline{\Phi_\tau(w_j)}z_{\tau,k}.
```
Write $`B_i=m_jH`$ and $`B=\sum_i A_i^*B_i`$, where the pullback evaluates $`B_i`$ at $`(A_i u,A_i v)`$. Expanding both linear forms gives
```math
B(u,v)=\frac{\pi|\beta|^2}{A_C r^2}
\sum_{k\in n}\sum_{\tau,\sigma\in\Sigma}
\overline{u_{\tau,k}}v_{\sigma,k}
\sum_{j\in I}m_j\Phi_\tau(w_j)\overline{\Phi_\sigma(w_j)}
=\sum_{k\in n}\sum_{\tau\in\Sigma}\overline{u_{\tau,k}}v_{\tau,k}.
```
The last equality uses the tight-frame identity and the area computation. The function $`S(z)=\prod_i f_i(A_i z)`$ is entire, since monomial sections are entire and holomorphic functions are closed under composition and finite products.

For $`v\in E`$ define $`h_j(v)=\sum_\tau\Phi_\tau(v)\overline{\Phi_\tau(w_j)}`$. If $`\alpha^{-1}v\in\widehat{\mathcal O}_E`$, then the [integrality of the Hermitian pairing on the lattice defined by the finite idele](grh_herm_mem_quad_int.md), applied to $`v`$ and $`w_j`$, gives $`h_j(v)\in\mathcal O_K`$ in the fixed complex embedding. In particular, $`a h_j(v)\in\Lambda`$, since the period lattice is an $`\mathcal O_K`$-module. Also, the Weil datum has $`\jmath=-1/(\mathrm i\sqrt d)`$ under every $`\Phi_\tau`$. Thus $`\Phi_\tau(\tau_{\mathcal W})=\omega_d`$ for the [trace-one element](../definitions/grh_trace_one.md) $`\tau_{\mathcal W}`$, and the archimedean coordinate factor $`\sqrt{2\pi\mathrm{Im}\Phi_\tau(\jmath)}`$ is $`r`$. The definitions of the [archimedean image](../definitions/grh_real_image.md) $`c_\infty`$ and of the [archimedean Fock coordinates](../definitions/grh_real_coord.md) therefore give
```math
(c_\infty(\gamma))_{\tau,k}=r\Phi_\tau(\gamma_k),\qquad
A_i(c_\infty(\gamma))=\beta h_j(\gamma_k).
```

We verify the normalized translation hypothesis of the [realization of entire theta functions with vacuum orthogonality data](grh_exists_entire_theta_eq.md) with endomorphism $`b=\overline{\omega_d}\,\mathrm{id}_X`$. This endomorphism is coordinatewise multiplication by $`\overline{\Phi_\tau(\tau_{\mathcal W})}`$ as required. For $`\gamma:n\to E`$ with $`c_f(\gamma)\in\widehat{\mathcal O}_E^{\,n}`$, set $`t_\gamma=-c_\infty(\overline D\gamma)`$. The embeddings fix $`K`$ and commute with CM conjugation, so
```math
A_i(t_\gamma)=-\beta\overline\delta\, h_j(\gamma_k)=-a h_j(\gamma_k)\in\Lambda.
```
Write $`\lambda_i=A_i(t_\gamma)`$ and $`\chi=\chi_C`$ for the [multiplier](../definitions/grh_multiplier.md) of $`C`$. Since [the theta monomial is a section of degree](grh_monomial_section_mem.md) $`u+2v+3q`$ and by the degree equality, $`f_i`$ is a theta section for $`B_i`$ with multiplier $`\chi^{m_j}`$. Consequently the transformation law of theta sections under lattice translations gives $`\mathrm{sh}^{B_i}_{\lambda_i}f_i=\chi(\lambda_i)^{m_j}f_i`$, where $`\mathrm{sh}`$ is the [twisted translation](../definitions/grh_theta_shift.md). The product rule for twisted translations then gives
```math
\mathrm{sh}^B_{t_\gamma}S=\left(\prod_i\chi(\lambda_i)^{m_j}\right)S.
```
For a form $`Q`$, write $`\mathcal E_Q(u,v)=\mathrm{Im}(Q(u,v)-Q(v,u))/(2\pi)`$ for its Riemann form. Since $`A_i(b t_\gamma)=\overline{\omega_d}\lambda_i`$, additivity and the fact that Riemann forms commute with pullback give
```math
\mathcal E_B(b t_\gamma,t_\gamma)=\sum_i m_j\mathcal E_H(\overline{\omega_d}\lambda_i,\lambda_i).
```
Here $`d`$ is prime and congruent to $`7`$ modulo $`8`$ by the parameter conditions. Hence the [identification of the CM lattice multiplier with the canonical multiplier](grh_multiplier_eq_canonical_multiplier.md) identifies $`\chi(\lambda_i)`$ with $`\exp(\pi\mathrm i\mathcal E_H(\overline{\omega_d}\lambda_i,\lambda_i))`$. Exponentiating the last sum shows that the scalar in the product rule is the [canonical multiplier](../definitions/grh_canonical_multiplier.md) $`m_{B,b}(t_\gamma)`$. Dividing by that nonzero scalar proves $`\widetilde{\mathrm{sh}}^{B,b}_{t_\gamma}S=S`$ for the [normalized twisted translation](../definitions/grh_normalized_shift.md).

The element $`D`$ is an algebraic integer, so its diagonal finite adele is integral. The relation $`D\overline D=N`$ holds in $`E`$ because any $`\Phi_\tau`$ is injective, preserves conjugation, and sends the relation to $`\delta\overline\delta=N`$. With $`N\ne0`$, standardness of $`V`$, the computation of $`B`$, and the normalized translation identity just proved, the realization theorem gives $`F\in\mathcal W_f(V)`$ whose [entire theta function](../definitions/grh_entire_theta.md) is $`\theta^{\mathrm{ent}}_F=S`$, together with a vacuum expansion of $`F`$ at $`(D,N)`$ with nonempty index set.

Now take an arbitrary $`\gamma:n\to E`$ and put $`F_\gamma=\varrho_V(\lambda_f(c_f(\gamma)))F`$. This vector belongs to the finite part because [Heisenberg operators at finite adelic vectors preserve the finite part](grh_rho_fin_vec_mem_finite_part.md). By the [finite adelic translation of the entire theta function](grh_entire_theta_translate_finite_image.md), its entire theta function is $`\mathrm{sh}^B_{-c_\infty(\gamma)}S`$. Apply the product rule with this shift. The $`i`$-th translated factor has shift $`-A_i(c_\infty(\gamma))=y_i(\gamma)`$, so the product identity becomes
```math
\theta^{\mathrm{ent}}_{F_\gamma}(z)=\prod_i G_i(A_i z).
```
Each $`G_i`$ is entire, being a translate of an entire function multiplied by an exponential. At $`z=0`$ the Gaussian vacuum is $`1`$ and the Heisenberg operator is the identity, so the product identity gives $`\theta_V(F_\gamma)=\theta^{\mathrm{ent}}_{F_\gamma}(0)=\prod_i G_i(0)`$.

Fix $`c\in\mathbb C`$ and a direction $`v\in X`$. Since all signs of $`V`$ are $`1`$ and $`F_\gamma\in\mathcal W_f(V)`$, the [Taylor series of the theta function along a complex line](grh_taylor_line_eq_subst_jet_series.md) identifies the restriction of $`T_{V,c}(F_\gamma)`$ under $`Z_{\tau,k}=t v_{\tau,k}`$ with the Taylor series of $`t\mapsto\theta^{\mathrm{ent}}_{F_\gamma}(ctv)`$ at zero. In the product identity, $`A_i(ctv)=tL_{c,i}(v)`$. Taking the Taylor series of the finite product of entire functions therefore gives
```math
\left.T_{V,c}(F_\gamma)\right|_{Z=tv}
=\prod_i (\mathrm{Tay}_0 G_i)[tL_{c,i}(v)].
```
This is the restriction of the claimed formal product to the same line, since each $`L_{c,i}(Z)`$ has zero constant term and restricts to $`tL_{c,i}(v)`$. For every $`q\ge 0`$, the coefficient of $`t^q`$ on each side is its degree-$`q`$ homogeneous polynomial evaluated at $`v`$. These polynomials agree at every $`v\in X`$, so they have identical coefficients over the infinite field $`\mathbb C`$. This gives the claimed multivariate jet identity in every degree.

Fix $`p`$, $`\iota_p`$, and $`u:n\to\mathbb A_{E,f}`$ as in the statement. By [rational approximation preserving a finite Heisenberg translate](grh_exists_finite_image_approx.md), there is a rational vector $`\gamma:n\to E`$ whose finite translation acts on $`F`$ exactly as $`\varrho_V(\lambda_f(u))`$ does. By the [adelic evaluation by the theta functional](grh_space_theta_u3f1.md) and the theta value formula, $`F(\lambda_f(u))=\prod_i G_i(0)`$ for this $`\gamma`$. By the existence of a common denominator for a finite family of finite adeles choose a nonzero $`Q\in\mathbb N`$ such that $`Qc_f(\gamma)`$ is integral in every coordinate. Since $`\alpha^{-1}(Q\gamma_k)`$ is integral, the lattice argument for $`h_j`$ gives $`a h_j(Q\gamma_k)\in\Lambda`$. The lattice is stable under multiplication by $`\delta\in\mathcal O_K`$, and $`h_j(Q\gamma_k)=Qh_j(\gamma_k)`$. Hence
```math
NQ\,y_i(\gamma)=-\delta a h_j(Q\gamma_k)\in\Lambda.
```
The integer $`NQ`$ is nonzero. By the $`p`$-adic [norm bound for a monomial section](grh_norm_monomial_section_le.md) and the degree equality, $`\|\iota_p(f_i(z))\|\le h_{C,\iota_p}(z)^{m_j}`$ for all $`z\in\mathbb C`$, where $`h_{C,\iota_p}`$ is the [naive](../definitions/grh_naive_height.md) $`p`$-adic height. Apply [Tate's height bound for torsion translates under pullback](grh_norm_translate_le_naive_height_pow.md) with both lattices equal to $`C`$, the lattice map given by multiplication by zero, degree zero, shift $`y_i(\gamma)`$, and clearing integer $`NQ`$. Multiplication by zero is an [isogeny](../definitions/grh_is_isogeny.md) of degree zero because it maps the lattice to zero and both sides of the area identity vanish. Evaluating the resulting bound at $`z=0`$ gives $`\|\iota_p(G_i(0))\|\le h_{C,\iota_p}(0)^{m_j\cdot0}=1`$. The ring homomorphism $`\iota_p`$ and the $`p`$-adic norm are multiplicative, so the product also has norm at most $`1`$. This proves the bound at every finite adelic vector for the same $`F`$ that supplies the theta identities and vacuum expansion.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/FrameSections.lean#L89-L126)

```lean
/-- For V standard, (w, m) a tight frame of length M, δδ̄ = N ≠ 0, a ∈ Λ, area(C) =
|a|²M√d/(2N): a product of degree-m_i monomials at (a/δ̄)w_i†z_k comes from some F ∈ 𝒲_f,
compatibly with rational translations (theta values, Taylor series), integral-valued, with data
`Space.VacuumExpansion`.

Tight frames and an integral standard theta function. -/
lemma Parameters.exists_finitePart_of_isTightFrame {M N : ℕ} {I} [Fintype I] {w m} (δ : 𝓞 P.K) (h0 :
  N ≠ 0) (hN : δ * conj (δ : ℂ) = N) (hw : IsTightFrame w m M) (x : I × n → _) (hx : ∀ i,
  CMLattice.monomialDeg (x i) = m i.1) ⦃C : CMLattice P.d⦄ ⦃a⦄
  (ha : a ∈ C.Λ) (hA : C.area = ‖a‖ ^ 2 / N * M * √P.d / 2) : ∃ F ∈ V.finitePart,
  (∀ γ, let G i := C.twistedTranslate (m i.1) (a / conj ↑δ * -∑ τ,
    Φ τ (γ i.2) * conj (Φ τ (w i.1))) (C.monomialSection (x i))
  V.θ (V.ϱ (finVec (finiteImage γ)) F) = ∏ i, G i 0 ∧ ∀ c, V.jetSeries c (V.ϱ (finVec (finiteImage
    γ)) F) = ∏ i, (taylorAtZero (G i)).subst (linearSeries fun y ↦ if y.2 = i.2 then a / conj ↑δ /
    P.areaScale * c * conj (Φ y.1 (w i.1)) else 0)) ∧ (∀ p [Fact p.Prime] [PadicPlace p] x, ‖ιₚ
  (F (finVec x))‖ ≤ 1) ∧ Nonempty (V.VacuumExpansion (algebraMap P.K _ δ) N F) := by
  generalize e : a / _ = b
  obtain ⟨⟨⟩, ⟨⟩⟩ := (div_eq_iff (by grind [Nat.cast_ne_zero])).1 e, i.1
  exact have hl i {y} h := mul_comm _ (b * _) ▸ C.5 (herm_mem_quadInt y h (hw.1 i)) ha
    let A (i : I × n) : _ →L[ℂ] ℂ := ∑ τ, (b / P.areaScale * conj (Φ τ (w i.1))) • .proj (τ, i.2)
    have B u v : (∑ i, (m i.1 • C.hermitianForm).pullForm (A i)) u v = star u ⬝ᵥ v := by
      have := by simpa [*] using (area_pos C.1).ne'
      convert congr(∑ k, ∑ σ, ∑ τ, conj (u (τ, k)) * v (σ, k) / M * $(hw.2 τ σ)) <;>
        simp [A, *, mul_pow, ← mul_conj', mul_sum, sum_prod_type_right, @sum_comm I]
      congr! 4
      simp [← ofReal_pow √_, field, Real.pi_nonneg, *]
    have R γ i : A i (realImage γ) = b * ∑ τ, Φ τ (γ i.2) * conj (Φ τ (w i.1)) := by
      simp [A, mul_sum, realImage, realCoord, val_scaleIdele_fst, Real.sqrt_div_self]
      have := NeZero.ne P.d; congr; simp [field, *]
    (V.exists_entireTheta_eq (b := conj (quadGen P.d) • 1) (S := ∏ i, C.monomialSection (x i) ∘ A i)
      (by simp [traceOne, quadGen, map_ofNat]) B (by exact coe_mem_Ô (algebraMap _ _ δ)) h0 ((Φ
      1).injective (by simpa)) (by rw [prod_fn]; fun_prop) fun γ hγ ↦ by simp [R, normalizedShift,
      riemannForm_pullForm, ← mul_sum, canonicalMultiplier, multiplier_eq_canonicalMultiplier,
      by simpa using (hl · <| hγ ·), ← Complex.exp_sum, hx _ ▸ thetaShift_of_mem
      (monomialSection_mem ..), ← Complex.exp_nsmul, mul_left_comm (m _ : ℂ)]).imp fun F ⟨hF, _,
      D⟩ ↦ (fun H ↦ ⟨hF, H, fun _ _ _ x ↦ (exists_finiteImage_approx hF x).elim fun γ e ↦
      (exists_forall_mul_mem_Ô (finiteImage γ)).elim fun M h ↦ by
    grw [← θ_ϱ, ← e.2, (H γ).1, map_prod, norm_prod, Finset.prod_le_one₀ (by simp) fun i _ ↦ ?_]
    grw [← hx, ← mul_zero 0, C.norm_translate_le_naiveHeight_pow (N := 0) _ _ (N * M) _ _
      (C.norm_monomialSection_le _)] <;> simp [*]
    simpa [← hN, mul_left_comm b, ← mul_sum] using! C.latticeModule.smul_mem δ (@hl _ (M * _) (by
      simpa [finiteImage, mul_left_comm] using h.2 _)), D⟩) fun γ ↦
      jetSeries_eq_prod (rho_finVec_mem_finitePart _ hF) (by fun_prop) (by
      simp [entireTheta_translate_finiteImage _ V B, *]; simp [A, sum_prod_type, mul_sum]; grind)
```
