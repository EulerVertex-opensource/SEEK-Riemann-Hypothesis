---
type: lemma
title: "Sum of Euclidean row norms for the projected Bessel-complement amplitude matrix"
status: draft
source:
  kind: note
depends_on: [grh_energy_compl_bessel_s_le, grh_is_stable_bessel_s, grh_exists_bessel_s_mem_terms_over, grh_eq_and_mem_class_unip_of_bessel_s, grh_terms_over_mul, grh_mem_bessel_s, grh_exists_to_bessel_h_eq, grh_amplitude_sum_move, grh_bessel_fn_rat_to_inf_mul, grh_terms_over_inv]
uses_definitions: [grh_stably_unram, grh_amplitude_sum, grh_rat_middle, grh_unip_covolume, grh_column_dim, grh_reduced_image, grh_bessel_energy, grh_unipotent_char, grh_rat_to_fin, grh_filling_is_stable, grh_energy, grh_g_res, grh_filling_classes, grh_bessel_coord, grh_class_unip, grh_bessel_kernel, grh_bessel_fn, grh_filling_is_admissible, grh_bessel_index, grh_amplitude, grh_terms_over, grh_rat_to_inf, grh_is_central_proj, grh_trace_one_2, grh_split_gram, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.sum_norm_amplitudeSum_le"
  module: "New.Filling.Moments"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Moments.lean"
  lines: "262-296"
  statement_hash: "b59c9d4bdc63"
  proof_hash: "66ee2a813e74"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`\mathfrak s`$ be a shape and let $`S`$ be a filling of shape $`\mathfrak s`$ over $`E`$ such that $`S`$ [is admissible](../definitions/grh_filling_is_admissible.md). Assume that $`E`$ contains a primitive root of unity of order $`5040`$. For $`i\in\{0,1\}`$ put

```math
G_i=\prod_{w\in \mathcal P_i}\mathrm{GL}_{I_{\mathrm{Bessel}}}(k_w),\qquad \mathsf G_S=G_0\times G_1,
```

where $`\mathcal P_i`$ is the set of chosen places of $`S`$ over the $`i`$-th level prime, $`k_w`$ is the residue field at $`w`$, and $`I_{\mathrm{Bessel}}`$ is the [Bessel basis index set](../definitions/grh_bessel_index.md), which indexes the basis of the whole Hermitian space. Let $`\phi_i:G_i\to \mathsf G_S`$ place its argument in the $`i`$-th factor and the identity in the other factor. Fix $`i\in\{0,1\}`$ and let $`x\in\mathbb C[G_i]`$ be an idempotent whose coefficient function $`x(t)`$ is constant on conjugacy classes.

Let $`\mathcal C_S`$ be the finite set of [double coset classes](../definitions/grh_filling_classes.md) $`\Gamma_f\backslash H_f/K_c`$ for the standard unitary group of $`X_0`$, with $`H_f`$ its finite adelic group, $`\Gamma_f`$ the image of its rational points, and $`K_c`$ the column level of $`S`$. Let $`I_S=\prod_{v\mid\infty} I_v`$ be the set of [Bessel coordinate tuples](../definitions/grh_bessel_coord.md), where $`I_v`$ is the coordinate set of the Bessel system $`S_v`$ at $`v`$. Set $`D=|\mathcal C_S||I_S|=\dim_{\mathrm{col}}S`$, the [column dimension](../definitions/grh_column_dim.md), let $`b`$ be the real scale of $`S`$, and let $`\nu=d_{\mathrm{unip}}(S)`$ be the [unipotent covolume](../definitions/grh_unip_covolume.md). Let $`T`$ be the complement in the rational unitary group $`G_S(E)`$ of the Bessel subgroup for the [standard middle Gram matrix](../definitions/grh_rat_middle.md) $`T_{S,E}`$. Write $`A_T(c,s,c')=A_{S,\mathrm{full},T}(c,s,c')\in\mathbb C^{I_S\times I_S}`$ for the [amplitude sum](../definitions/grh_amplitude_sum.md) on the full Bessel side. It is the sum of the [amplitudes](../definitions/grh_amplitude.md) $`A_{S,\mathrm{full}}(c,c',\gamma)`$ over $`\gamma\in T\cap \mathcal T(c,s,c')`$, the [terms over](../definitions/grh_terms_over.md) $`(c,s,c')`$ lying in $`T`$, with value zero for a nonsummable family.

Form the matrix indexed by $`\mathcal C_S\times I_S`$ on both sides with entries

```math
M_{(c,\alpha),(c',\beta)}=\sum_{t\in G_i}x(t)\,\frac{A_T(c,\phi_i(t)^{-1},c')_{\alpha,\beta}}{\nu}.
```

Division by zero has value zero. Then

```math
\sum_{(c,\alpha)\in \mathcal C_S\times I_S}
\left(\sum_{(c',\beta)\in \mathcal C_S\times I_S}|M_{(c,\alpha),(c',\beta)}|^2\right)^{1/2}
\le b^{-4}D.
```

## Proof

The amplitude sum uses item 17 of the [total-function conventions](../definitions/grh_formalization_conventions.md). If $`\nu=0`$, every summand in each matrix entry vanishes by item 2, since its denominator is $`\nu`$. The right-hand side is nonnegative since $`b\ge 1000`$ and $`D\ge 0`$. Henceforth $`\nu^2>0`$. Write $`A=A_T`$ and $`\phi=\phi_i`$. Let $`B=\overline{\mathsf S}=\mathrm{red}(\mathsf S\cap K^{\mathrm{lat}})\subseteq \mathsf G_S`$ be the [reduction](../definitions/grh_reduced_image.md) of the intersection of the finite adelic Bessel subgroup $`\mathsf S`$ in the lattice basis with the lattice stabilizer $`K^{\mathrm{lat}}`$. In particular, $`B`$ is a finite subgroup and contains $`1`$. For $`s\in \mathsf G_S`$ define

```math
F_{c,c'}(s)=\sum_{t\in G_i}x(t)A(c,\phi(t)^{-1}s,c'),\qquad
Y(s)=\frac{1}{\nu^2}\sum_{c,c'\in \mathcal C_S}\|F_{c,c'}(s)\|_2^2.
```

Fix $`\sigma\in B`$. For each $`d\in \mathcal C_S`$, [the existence of rational Bessel terms over the reduced Bessel subgroup](grh_exists_bessel_s_mem_terms_over.md) gives a class $`p(d)`$ and an element $`\delta_d`$ of the rational Bessel subgroup lying in $`\mathcal T(d,\sigma,p(d))`$. If $`p(d)=p(e)`$, [inversion](grh_terms_over_inv.md) and [multiplication](grh_terms_over_mul.md) of terms put $`\delta_d\delta_e^{-1}`$ in $`\mathcal T(d,1,e)`$. The product belongs to the rational Bessel subgroup, and its term position belongs to the principal level $`K(g)`$ because its reduction is $`1`$. The class equality in [the result that a principal-level Bessel term forces equality of the classes](grh_eq_and_mem_class_unip_of_bessel_s.md) gives $`d=e`$. Thus $`p`$ is a permutation of the finite set $`\mathcal C_S`$.

For each $`d`$, we construct a unitary map $`L_d`$ on $`\mathbb C^{I_S\times I_S}`$. Take $`\tau=1/2\in E`$ as the [trace-one element](../definitions/grh_trace_one_2.md). CM conjugation fixes $`\mathbb Q`$, so $`\tau+\bar\tau=1`$. The middle block $`T_{S,E}=\mathrm{diag}(I_\kappa,-N)`$ is Hermitian because its diagonal entries are rational, and its determinant $`-N`$ is nonzero because $`N`$ is the prime of the filling and $`E`$ has characteristic zero. Each hyperbolic pair contributes a Hermitian block that interchanges its two basis vectors and is its own inverse. Thus the full [split Gram matrix](../definitions/grh_split_gram.md) is Hermitian and invertible, with inverse obtained by replacing $`T_{S,E}`$ by $`T_{S,E}^{-1}`$. By [the decomposition](grh_mem_bessel_s.md) $`\mathsf S=\mathsf U\mathsf H`$, write $`\delta_d=u_d\eta_d`$ with $`u_d`$ in the rational Bessel unipotent subgroup $`\mathsf U`$ and $`\eta_d`$ in the rational Bessel middle subgroup $`\mathsf H`$ fixing the frame and the dual basis vectors $`e_j^*`$. Write $`\gamma_\infty`$ for the [archimedean image](../definitions/grh_rat_to_inf.md) of a rational element $`\gamma`$. At each infinite place $`v`$ the image of $`\eta_d`$ acts as some $`k_{d,v}\in U(X_0)(\mathbb C)`$ on $`X_0`$ and as the identity on the other basis vectors. This follows from the fact that the archimedean image of an element unitriangular on a set of indices is again unitriangular on it, applied to the defining entry conditions for $`\mathsf H`$, and from [the description](grh_exists_to_bessel_h_eq.md) of $`\mathsf H`$ as the image of the block-diagonal embedding, which applies because the normalized archimedean form has parameter $`1\in\mathbb C^\times`$. Let $`R_{d,v}`$ be the matrix of $`k_{d,v}`$ in the unitary representation of the local Bessel system $`S_v`$. With $`W(y)=W_{S,\mathrm{full}}(y)\in\mathbb C^{I_S}`$ the [product of the full local Bessel functions](../definitions/grh_bessel_fn.md), the transformation law of a Bessel function under $`\mathsf H`$ at each place and [the transformation of Bessel functions under rational unipotent left translation](grh_bessel_fn_rat_to_inf_mul.md) give

```math
W((\delta_d)_\infty y)=Q_d W(y),\qquad
Q_d=\lambda_d\bigotimes_{v\mid\infty}R_{d,v},\qquad
\lambda_d=\chi_S((u_d)_f)^{-1}.
```

Indeed, multiplying the local matrix-vector formulas and distributing the finite product over the coordinate sums gives the Kronecker matrix with entries $`\prod_v (R_{d,v})_{\beta_v,\alpha_v}`$. The unipotent transformation then supplies the scalar $`\lambda_d`$. Each $`R_{d,v}`$ is unitary, and $`|\lambda_d|=1`$ by the definition of the [unipotent character](../definitions/grh_unipotent_char.md) $`\chi_S`$ and the unit norm of the self-dual additive character. The multiplication identity for Kronecker products, together with the fact that the Kronecker product of identity matrices is the identity, gives unitarity of $`Q_d`$. Consequently $`L_d=I\otimes\overline{Q_d}`$, where the bar denotes entrywise complex conjugation, is unitary. By the definition of the [Bessel kernel](../definitions/grh_bessel_kernel.md),

```math
\begin{aligned}
\mathcal K_{S,\mathrm{full}}(\gamma\delta_d^{-1},y)
&=W(y)\otimes\overline{W((\delta_d)_\infty\gamma_\infty^{-1}y)}\\
&=L_d\,\mathcal K_{S,\mathrm{full}}(\gamma,y).
\end{aligned}
```

The complement $`T`$ is [stable under left and right Bessel unipotent translations](../definitions/grh_filling_is_stable.md), since the Bessel subgroup contains the unipotent subgroup. Also $`\gamma\in T`$ if and only if $`\gamma\delta_d^{-1}\in T`$, since $`\delta_d`$ is in the Bessel subgroup. The identity belongs to the Bessel subgroup and lies in $`\mathcal T(c,1,c)`$ for every $`c`$, because its term position is $`1`$. Thus [the transport of amplitude sums under Bessel translations](grh_amplitude_sum_move.md) applies with the identity on the left, $`\delta_d`$ on the right, and the kernel map $`L_d`$. For every $`s\in \mathsf G_S`$ it yields

```math
A(c,s\sigma^{-1},d)=L_d A(c,s,p(d)).
```

Substitute $`s=\phi(t)^{-1}\sigma`$, multiply by $`x(t)`$, and sum over $`t`$. This gives $`F_{c,d}(1)=L_d F_{c,p(d)}(\sigma)`$. Taking squared norms, summing over $`c,d`$, and using the permutation $`p`$ gives $`Y(\sigma)=Y(1)`$. It follows that

```math
|B|Y(1)=\sum_{s\in B}Y(s).
```

Let $`j=i+1`$ modulo $`2`$, so $`j`$ is the other factor, and put $`\Omega=\{s\in \mathsf G_S:\exists\sigma\in B,\ s_j=\sigma_j\}`$. For a fixed pair $`c,c'`$, define $`f:\mathsf G_S\to\mathbb C^{I_S\times I_S}`$ to be $`A(c,s,c')`$ on $`\Omega`$ and zero elsewhere. If $`s\in B`$, then $`(\phi(t)^{-1}s)_j=s_j`$ for every $`t`$, so $`\phi(t)^{-1}s\in\Omega`$. The convolution of $`f`$ with $`x`$ along $`\phi`$ therefore agrees with $`F_{c,c'}`$ on $`B`$. Enlarge the sum of its squared norms from $`B`$ to $`\mathsf G_S`$, and apply the $`\ell^2`$ contraction property of convolution by a central idempotent to obtain

```math
\sum_{s\in B}\|F_{c,c'}(s)\|_2^2
\le \sum_{s\in \mathsf G_S}\left\|\sum_{t\in G_i}x(t)f(\phi(t)^{-1}s)\right\|_2^2
\le \sum_{s\in\Omega}\|A(c,s,c')\|_2^2.
```

Sum over $`c,c'`$ and divide by $`\nu^2`$. The right-hand side becomes the [energy](../definitions/grh_energy.md) $`\mathcal E_S(A,\Omega)`$ of $`A`$ on $`\Omega`$. Applying [the second-moment bound for terms outside the Bessel subgroup](grh_energy_compl_bessel_s_le.md) at $`j`$ and using that the [Bessel energy](../definitions/grh_bessel_energy.md) is $`d_1(S)=|B|D`$ gives

```math
|B|Y(1)\le \mathcal E_S(A,\Omega)\le b^{-12}|B|D.
```

Since $`1\in B`$, cancellation yields $`Y(1)\le b^{-12}D`$. If $`r_{c,\alpha}`$ is the Euclidean norm of row $`(c,\alpha)`$ of $`M`$, expanding the Euclidean norms and reordering the finite sums gives $`\sum_{c,\alpha}r_{c,\alpha}^2=Y(1)`$. Cauchy–Schwarz over the $`D`$ row indices gives

```math
\left(\sum_{c,\alpha}r_{c,\alpha}\right)^2
\le D Y(1)\le b^{-12}D^2.
```

Taking nonnegative square roots bounds the sum by $`b^{-6}D\le b^{-4}D`$, since $`b\ge 1000`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Moments.lean#L262-L296)

```lean
/-- Under `Filling.IsAdmissible`, let x be a central idempotent of ℂ[𝖦_i]. The ℓ² norms of the rows
of the block matrix (∑_t x(t)ν⁻¹A_T(c, t⁻¹, c')), T the complement of 𝖲(E⁺), sum to at most
b⁻⁴D_c, D_c = `Filling.columnDim`. -/
lemma sum_norm_amplitudeSum_le [StablyUnram E] i {x} (hx : IsCentralProj x) : ∑ a :
  _ × _, ‖WithLp.toLp 2 fun b : _ × _ ↦ ∑ t, x.coeff t * (S.amplitudeSum (S.ratMiddle E).besselSᶜ
  a.1 (Pi.mulSingle i t)⁻¹ b.1 (a.2, b.2) / S.unipCovolume)‖ ≤ (S.b ^ 4)⁻¹ * S.columnDim := by
  let φ : _ →* S.GRes := .mulSingle _ i; have := S.thousand_le_b
  let Y s := ∑ c, ∑ c', ‖∑ t,
    x.coeff t • S.amplitudeSum (S.ratMiddle E).besselSᶜ c ((φ t)⁻¹ * s) c'‖ ^ 2 / S.unipCovolume ^ 2
  have h := ((card_nsmul_le_sum {s | s ∈ S.reducedImage besselS} Y (Y 1) fun σ
    h ↦ ?_).trans ?_).trans (S.energy_compl_besselS_le (i + 1))
  · simp [besselEnergy, ← card_subtype, field] at h
    grw [← sq_le_sq₀, sq_sum_le_card_mul_sum_sq, show ∑ _, _ = Y 1 by simp [Y, φ, norm_sq_eq,
      sum_prod_type, ← sum_div, div_pow, mul_div, @sum_comm S.Classes _ S.BesselCoord],
      (le_div_iff₀ _).2 h] <;> simp [columnDim, field, sum_nonneg'] <;> bound
  choose p σ₀ h₀ h₁ using (exists_besselS_mem_termsOver · (mem_filter.1 h).2)
  apply congr(∑ c, $(sum_bijective p (Finite.injective_iff_bijective.1 fun c d h ↦
    (eq_and_mem_classUnip_of_besselS (by aesop)
    (mul_inv_cancel σ ▸ termsOver.mul (h₁ c) (.inv (h ▸ h₁ d)))).1) _ _ fun d ↦ .symm ?_)).le
  obtain ⟨u, hu, η, hη, e⟩ := mem_besselS.1 (h₀ d)
  choose k hk using fun v ↦ exists_toBesselH_eq (hη.ratToInf_mem_unitriangularOn v)
  let A v := (S.besselSys v).rep (k v); let := @instDecidableEqProd
  rw [← Unitary.norm_map ⟨_, Unitary.map_mem (toEuclideanCLM (𝕜 := ℂ)) (kronecker_mem_unitary
    (one_mem _) (UnitaryGroup.map_star ⟨(S.unipotentChar (S.ratToFin u))⁻¹ • kroneckerPi (A ·), by
    erw [mem_unitaryGroup_iff, star_smul, smul_mul_smul, ← kroneckerPi_one, ← funext (A · |>.2.2),
      kroneckerPi_mul, mul_conj', norm_inv, norm_selfDualChar]
    ext; simp [mul_apply, kroneckerPi]⟩).2)⟩, map_sum]
  congr! 4; rw [map_smul, ← amplitudeSum_move (by grind [IsStable, S.isStable_besselS]) _
    (S.classUnip _).one_mem.2 _ (h₁ _)] <;> simp [h₀, mul_mem_cancel_right]
  intros; ext; simp [e, besselKernel, mul_assoc, besselFn_ratToInf_mul hu, mulVec_apply_eq_sum,
    sum_prod_type]
  simp [besselFn, hk, ((besselSys ..).tail.isBesselFunction _).3, kroneckerPi, ↓mulVec_eq_sum,
    Fintype.prod_sum, mul_sum]; ac_rfl
  simp_rw [Y, energy, ← @sum_comm S.GRes, ← sum_div]; gcongr
  refine .trans ?_ (by simpa [apply_ite, sum_ite] using
    hx.sum_norm_conv_le φ fun s ↦ ite (∃ t, _) (S.amplitudeSum ..) 0)
  grw [← subset_univ]
  congr!; aesop
```
