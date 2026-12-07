---
type: lemma
title: "A bound for the cut Bessel amplitude sum by near double-coset representatives"
status: draft
source:
  kind: note
depends_on: [grh_eq_one_of_mem_bessel_u_of_fix, grh_frame_image_mul, grh_frame_image_mul_of_mem_bessel_u0, grh_has_level_last, grh_unip_covolume_pos, grh_is_integral_frame_products, grh_gram_disc_real_real_frame_gram_rat_to_inf, grh_is_l2_contraction_pi, grh_in_cut_of_bessel_kernel_ne_zero, grh_frame_vector_mul, grh_exists_class_unip_mul_mem_boxed_points, grh_gap_le_class_size_and_cell_mass_le, grh_gap_open_cell, grh_is_box_partition_epsilon, grh_has_sum_amplitude_sum_change_of_weight, grh_rat_to_inf_mem_bessel_u0, grh_mul_mem_boxed_points_iff]
uses_definitions: [grh_filling_is_stable, grh_term_disc, grh_amplitude_sum, grh_terms_over, grh_is_near_rep, grh_unip_covolume, grh_class_size, grh_term_disc_norm, grh_class_unip, grh_class_unip0, grh_rat_to_inf, grh_frame_image, grh_frame_products, grh_bessel_kernel, grh_bessel_fn, grh_frame_box, grh_boxed_points, grh_filling_2, grh_filling_is_admissible, grh_filling_classes, grh_g_res, grh_is_box_partition, grh_box_size, grh_bessel_system, grh_bessel_size, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.enorm_amplitudeSum_le_classSize_top"
  module: "New.Filling.BlockBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BlockBound.lean"
  lines: "304-363"
  statement_hash: "157ce410f4c0"
  proof_hash: "89e363fa1b4a"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_v`$ inducing each infinite place $`v`$. Assume that $`E`$ contains a primitive root of unity of order $`5040`$. Fix a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is finite, and $`k_0\in\kappa`$. Let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$ that is [admissible](../definitions/grh_filling_is_admissible.md). Write $`G_S(E)`$ for its rational unitary group and $`\mathsf U(E)`$ for the rational Bessel unipotent subgroup. Let $`T\subseteq G_S(E)`$ be [stable](../definitions/grh_filling_is_stable.md): $`u^{-1}\gamma u'\in T\iff\gamma\in T`$ for all $`u,u'\in \mathsf U(E)`$ and $`\gamma\in G_S(E)`$. Assume that the [term discriminant](../definitions/grh_term_disc.md) satisfies $`\mathfrak d_S(\gamma)\ne0`$ for every $`\gamma\in T`$.

For every $`c\in \mathcal C_S`$, $`s\in \mathsf G_S`$, and $`c'\in \mathcal C_S`$, let $`X=T\cap \mathcal T(c,s,c')`$, where $`\mathcal T(c,s,c')`$ is the set of [terms](../definitions/grh_terms_over.md) over $`(c,s,c')`$. Here $`\mathcal C_S`$ is the [double-coset space](../definitions/grh_filling_classes.md) for the standard definite unitary group with column level $`K_c`$, and $`\mathsf G_S`$ is the [residue group](../definitions/grh_g_res.md), the product, over $`i\in\{0,1\}`$ and the chosen places $`w\in \mathcal P_i`$, of the general linear groups on the whole-space basis over the residue fields at $`w`$. A rational element is a term over $`(c,s,c')`$ if its finite adelic position $`h_c^{-1}\gamma_f h_{c'}`$ belongs to the lattice stabilizer and reduces to $`s`$.

Write $`A_{S,\mathrm{cut},T}(c,s,c')`$ for the [amplitude sum](../definitions/grh_amplitude_sum.md) of $`T`$ over $`(c,s,c')`$ formed with the cut Bessel functions, put $`\nu=d_{\mathrm{unip}}(S)`$, the [unipotent covolume](../definitions/grh_unip_covolume.md), and put

```math
\mathfrak d_S(\gamma)=D_{\varrho+1}\overline{D_{\varrho+1}}-N^2D_\varrho\overline{D_\varrho},\qquad x_\gamma=\prod_{v\mid\infty}|\mathfrak d_S(\gamma)|_v=\prod_{v\mid\infty}|\Phi_v(\mathfrak d_S(\gamma))|,
```

where $`D_j`$ is the leading principal minor of order $`j`$ of the [matrix of frame products](../definitions/grh_frame_products.md) $`Z(\gamma)`$ and $`N`$ is the prime of $`S`$; $`x_\gamma`$ is the [product of the archimedean absolute values of the term discriminant](../definitions/grh_term_disc_norm.md). Let $`j_{\max}=\varrho+1`$, the largest element of $`\{0,\ldots,\varrho+1\}`$. Write $`\mathsf U^0_c(g)`$ for the [frame-fixing subgroup](../definitions/grh_class_unip0.md) of the [class unipotent group](../definitions/grh_class_unip.md) $`\mathsf U_c(g)`$, fixing every vector of the frame $`(e_1,\ldots,e_\varrho,z)`$. A rational element is near if there is an archimedean point $`y`$ such that $`y`$ and $`\gamma_\infty^{-1}y`$ both belong to the set $`G_\infty^{\mathrm{box}}`$ of [boxed points](../definitions/grh_boxed_points.md), where $`\gamma_\infty`$ is the [rescaled archimedean image](../definitions/grh_rat_to_inf.md) of $`\gamma`$. We say that $`\gamma`$ is a [near representative](../definitions/grh_is_near_rep.md) for $`(c,c')`$ if $`\gamma`$ is near and is the designated representative of $`\mathsf U^0_c(g)\,\gamma\,\mathsf U^0_{c'}(g)`$.

Then

```math
\bigl\|A_{S,\mathrm{cut},T}(c,s,c')\bigr\|_{\mathrm e}\le\sum_{\gamma\in X}'\begin{cases}\max\!\left(\nu\,\mathrm{size}_{j_{\max}}(x_\gamma),0\right),&\text{if }{\gamma}\text{ is a near representative for }{(c,c')},\\ 0,&\text{otherwise},\end{cases}
```

with $`\mathrm{size}_j`$ the [class size](../definitions/grh_class_size.md). The norm and the sum on the right take values in $`[0,\infty]`$. The map $`x\mapsto\max(x,0)`$ sends a real number to its nonnegative part in $`[0,\infty]`$, and the right-hand sum is the supremum of its finite partial sums. The amplitude sum itself is an unconditional vector-valued sum, which is zero for a nonsummable family.

## Proof

Fix $`c,s,c'`$ and write $`G_\infty=\prod_{v\mid\infty}G_1`$, with the product of the local Haar measures. Write $`\mathsf U_c=\mathsf U_c(g)`$ and $`\mathsf U^0_c=\mathsf U^0_c(g)`$, and use the analogous notation for $`c'`$. Let $`P(\gamma)`$ abbreviate the statement that $`\gamma`$ is a near representative for $`(c,c')`$. In each double coset in $`\mathsf U_c\backslash G_S(E)/\mathsf U_{c'}^0`$, choose a representative $`r`$ satisfying $`P`$ whenever the coset contains such an element, and choose any representative otherwise. Denote the representative of the coset of $`\gamma`$ by $`r[\gamma]`$.

Take the [box partition](../definitions/grh_is_box_partition.md) $`\omega`$ for $`c'`$ supplied by [the selection of a box-partition weight by Hilbert's epsilon](grh_is_box_partition_epsilon.md). Its values lie in $`[0,1]`$, so we can use the same notation for its real-valued version. Put $`\eta(\gamma,y)=\mathbf 1_{\{r[\gamma]=\gamma\}}\,\omega(\gamma_\infty^{-1}y)`$. This is measurable in $`y`$ for each $`\gamma`$. We verify the normalization required by [the change of weight for amplitude sums](grh_has_sum_amplitude_sum_change_of_weight.md). For $`\gamma\in X`$ and $`y\in G_\infty`$, the sum to be normalized is

```math
\sum_{a\in \mathsf U_c,\ d\in \mathsf U_{c'}}'\mathbf 1_{\{r[a\gamma d^{-1}]=a\gamma d^{-1}\}}\,\omega(d_\infty\gamma_\infty^{-1}y).
```

The argument of $`\omega`$ follows from $`(a\gamma d^{-1})_\infty^{-1}a_\infty=d_\infty\gamma_\infty^{-1}`$. Because the summands are nonnegative, we can sum first over $`a`$ and apply the box-partition identity once we show that the indicator sums to one over $`a\in \mathsf U_c`$ and $`d=qx`$ with $`q\in \mathsf U_{c'}^0`$, for each fixed $`x\in \mathsf U_{c'}`$. Put $`\delta=\gamma x^{-1}`$ and write $`r[\delta]=u\delta v`$ with $`u\in \mathsf U_c`$ and $`v\in \mathsf U_{c'}^0`$. Every $`a\delta q^{-1}`$ has this same representative. The pair $`(a,q)=(u,v^{-1})`$ contributes one.

For uniqueness, write any other contributing $`a`$ as $`u\ell`$ with $`\ell\in \mathsf U_c`$. The equality $`a\delta q^{-1}=u\delta v`$ gives $`\ell\delta=\delta vq`$. The product $`vq`$ belongs to the rational frame-fixing Bessel unipotent subgroup, since $`v,q\in\mathsf U_{c'}^0`$. By [invariance of the frame image under right multiplication by that subgroup](grh_frame_image_mul_of_mem_bessel_u0.md), $`\delta vq`$ has the same [frame image](../definitions/grh_frame_image.md) $`M(\delta)=\delta[\ast,f]`$ as $`\delta`$. By [the frame image formula for a product](grh_frame_image_mul.md), the frame image of $`\ell\delta`$ is $`\ell M(\delta)`$. Thus $`\ell`$ fixes every column of $`M(\delta)`$. Since $`x^{-1}\in \mathsf U(E)`$, stability gives $`\delta\in T`$. Thus $`\mathfrak d_S(\delta)\ne0`$, and [the fact that a nonzero terminal discriminant implies the last level](grh_has_level_last.md) gives invertibility of $`Z(\delta)`$ through its nonzero full leading minor. The rows of $`M(\delta)`$ indexed by the dual hyperbolic vectors $`e_i^*`$ are exactly the first $`\varrho`$ rows of $`Z(\delta)`$, since the split Gram matrix pairs $`e_i`$ with $`e_i^*`$ by the identity. Hence the first $`\varrho`$ columns of $`M(\delta)Z(\delta)^{-1}`$ have the identity in those dual rows. They are fixed by $`\ell`$, which belongs to $`\mathsf U(E)`$. Applying [the fact that a Bessel unipotent element fixing a normalized frame is the identity](grh_eq_one_of_mem_bessel_u_of_fix.md) to these columns gives $`\ell=1`$. The equation then gives $`q=v^{-1}`$, proving uniqueness. The box-partition identity for $`c'`$ now makes the displayed sum equal to one.

Let $`\mathcal K_{S,\sigma}(\gamma,y)`$ be the [Bessel kernel](../definitions/grh_bessel_kernel.md) for $`\sigma\in\{\mathrm{full},\mathrm{cut}\}`$, with coordinates $`W_{\sigma,i}(y)\overline{W_{\sigma,j}(\gamma_\infty^{-1}y)}`$. Each $`W_{\sigma,i}`$ here is the [product of the corresponding local Bessel coordinates](../definitions/grh_bessel_fn.md). Set $`J_\sigma(\gamma)=\int_{G_\infty}\eta(\gamma,y)\mathcal K_{S,\sigma}(\gamma,y)\,dy`$. The change-of-weight theorem gives Bochner integrability for both weighted kernels at every $`\gamma\in X`$ and shows that the family $`(J_{\mathrm{cut}}(\gamma))_{\gamma\in X}`$ has sum $`A_{S,\mathrm{cut},T}(c,s,c')`$. Its full-to-cut estimate, using nonnegativity to bound a single term by the sum, gives for every $`\gamma\in X`$

```math
\int_{G_\infty}\eta(\gamma,y)\,\|\mathcal K_{S,\mathrm{full}}(\gamma,y)-\mathcal K_{S,\mathrm{cut}}(\gamma,y)\|\,dy\le \tfrac12\nu b^{-k^3 f},
```

where $`b`$ is the scale of $`S`$, $`k=|\kappa|`$, and $`f`$ is the number of infinite places. We write this bound in real notation since the upper bound is finite. The unconditional sum uses item 17 of the [total-function conventions](../definitions/grh_formalization_conventions.md), and the change of weight supplies summability here. By the triangle inequality for the extended norm of that sum, it suffices to bound the norm of each $`J_{\mathrm{cut}}(\gamma)`$ by the summand in the statement.

If $`r[\gamma]\ne\gamma`$, then $`J_{\mathrm{cut}}(\gamma)=0`$. Suppose that $`r[\gamma]=\gamma`$ and that the cut weighted integrand is nonzero at $`y`$. The [support result for the cut Bessel kernel](grh_in_cut_of_bessel_kernel_ne_zero.md) puts both $`y_v`$ and $`(\gamma_\infty^{-1}y)_v`$ in the cut range at every $`v`$. Since $`\omega(\gamma_\infty^{-1}y)>0`$ and each component of $`\gamma_\infty^{-1}y`$ lies in the cut range, the box-partition property gives the frame bounds at every place. The cut bounds and the frame bounds together make $`\gamma_\infty^{-1}y`$ a boxed point. By [the existence of a class-unipotent translate in the boxed points](grh_exists_class_unip_mul_mem_boxed_points.md), some $`u\in \mathsf U_c`$ makes $`u_\infty y`$ a boxed point. The two boxed points witness that $`u\gamma`$ is near, because $`(u\gamma)_\infty^{-1}u_\infty y=\gamma_\infty^{-1}y`$. Put $`d=u\gamma`$ and $`y_0=u_\infty y`$. Write the designated representative of $`\mathsf U_c^0 d\mathsf U_{c'}^0`$ as $`\widetilde d=a d a'`$ with $`a\in\mathsf U_c^0`$ and $`a'\in\mathsf U_{c'}^0`$. Its witness is $`a_\infty y_0`$, with second point $`\widetilde d_\infty^{-1}a_\infty y_0=(a'_\infty)^{-1}d_\infty^{-1}y_0`$. Both $`a`$ and $`(a')^{-1}`$ belong to the rational frame-fixing Bessel unipotent subgroup, so [archimedean specialization](grh_rat_to_inf_mem_bessel_u0.md) puts their images in the local frame-fixing subgroups at every infinite place. By [invariance of boxed points under these left translations](grh_mul_mem_boxed_points_iff.md), the two translated points remain boxed. This invariance preserves the inverse-frame vectors and preserves the Bessel-size infimum by right multiplication of its indexing subgroup by the local translating element. Thus $`\widetilde d`$ is near. It therefore satisfies $`P`$ and lies in the same $`\mathsf U_c`$–$`\mathsf U_{c'}^0`$ double coset as $`\gamma`$. The choice of $`r[\gamma]=\gamma`$ then implies $`P(\gamma)`$. Consequently, when $`P(\gamma)`$ fails, the cut weighted integrand vanishes everywhere and its integral is zero.

Now assume $`r[\gamma]=\gamma`$ and $`P(\gamma)`$. The entries of $`Z(\gamma)`$ are integral over $`\mathbb Z`$ by [the integrality of the Bessel frame pairings](grh_is_integral_frame_products.md), since $`\gamma`$ is a term over $`(c,s,c')`$. Its leading minors are therefore integral. Conjugation preserves integrality over $`\mathbb Z`$, so the formula for $`\mathfrak d_S(\gamma)`$ makes it integral as well. Since $`\mathfrak d_S(\gamma)`$ is a nonzero algebraic integer, its field norm is a nonzero integer. Each infinite place of the CM field accounts for a conjugate pair of embeddings, so the absolute value of this field norm is $`x_\gamma^2`$. Thus $`x_\gamma^2\ge1`$ and $`x_\gamma\ge1`$. Put $`R=b^{2n^2}=b^{2(\varrho+1)^2}`$, the [box size](../definitions/grh_box_size.md), and $`L=\nu\,\mathrm{size}_{j_{\max}}(x_\gamma)`$. The [bound for near elements in terms of the class size and the cell mass](grh_gap_le_class_size_and_cell_mass_le.md), together with $`\nu>0`$ ([positivity of the unipotent covolume](grh_unip_covolume_pos.md)), gives

```math
\nu b^{-k^3 f}\le L,\qquad \prod_{v\mid\infty}m_{\mathrm{cell}}\bigl((\gamma_\infty)_v;R,|I_v|\bigr)\le (L/2)^2,
```

where $`I_v`$ and $`\deg_v`$ are the coordinate set and degree of the local Bessel system, and the cell mass $`m_{\mathrm{cell}}`$ at $`v`$ is formed with the degree $`\deg_v`$.

At every $`v`$, [the scaling of the frame Gram discriminant at an infinite place](grh_gram_disc_real_real_frame_gram_rat_to_inf.md) expresses the real discriminant of the local frame Gram matrix as $`|\Phi_v(\mathfrak d_S(\gamma))|`$ times the square of a product of positive frame-scale factors. Thus the real discriminant is positive. Nearness supplies a point whose two local placements lie in the [frame box](../definitions/grh_frame_box.md) $`\mathrm{Box}(R)`$, and $`b\le R`$ follows from $`b\ge1`$. For each $`v`$, apply the [open-cell property](grh_gap_open_cell.md) of the local [Bessel system](../definitions/grh_bessel_system.md) to obtain a compact set $`B_v\subseteq G_1`$, a probability measure $`m_v`$, a finite measure $`n_v`$ on $`G_1`$, and a measurable map $`t_v`$ on the parameter space of $`m_v`$. Write $`\gamma_v=(\gamma_\infty)_v`$. With integration in the group variable against Haar measure restricted to $`B_v`$, the full local kernel at parameter $`p_v`$ has coordinates

```math
W_{v,\mathrm{full},i_v}(\gamma_v t_v(p_v)z_v)\,\overline{W_{v,\mathrm{full},j_v}(t_v(p_v)z_v)}.
```

The open-cell property gives an $`L^2`$ contraction with output measure $`m_v`$ and input norm measured by $`n_v`$. It bounds $`n_v(G_1)`$ by the local cell mass above. For $`m_v`$-almost every $`p_v`$, it also gives $`t_v(p_v)\in \mathsf U_v^0\vee \mathsf H_v`$, the subgroup generated by the local frame-fixing unipotent group and the local Bessel middle subgroup $`\mathsf H_v`$. At such parameters, $`z_v`$ belongs to $`B_v`$ whenever it lies in $`\mathrm{Box}(R)`$ and the [Bessel size](../definitions/grh_bessel_size.md) satisfies $`\lVert\gamma_v t_v(p_v)z_v\rVert_{\mathsf S}\le R`$.

Set $`B=\prod_v B_v`$ and $`t(p)=(t_v(p_v))_v`$. The local kernels are jointly measurable because the maps $`t_v`$ are measurable and the Bessel functions are continuous. For fixed parameter their sections are continuous and integrable against Haar measure restricted to the compact sets $`B_v`$. The parameter and input measures are finite, and the restricted Haar measures are finite on these compacts. Thus [the result on finite products of integral-kernel](grh_is_l2_contraction_pi.md) $`L^2`$ contractions applies to the product kernels. With test function $`\omega`$, the contraction bounds the average under the product probability measure $`\prod_v m_v`$ of

```math
\left\|\int_B \omega(z)\mathcal K_{S,\mathrm{full}}(\gamma,\gamma_\infty t(p)z)\,dz\right\|^2
```

by $`\int\omega^2\,d(\prod_v n_v)\le\prod_v n_v(G_1)\le (L/2)^2`$. Here the formula for the squared extended norm in complex Euclidean space identifies the squared Euclidean norm with the sum of the squared coordinate norms, and a pair of global coordinate tuples is exactly a tuple of local coordinate pairs. The open-cell support properties hold on a set of full product probability. There is a parameter $`p`$ in that set at which the displayed quantity is at most $`(L/2)^2`$. Otherwise its excess over $`(L/2)^2`$ would be strictly positive almost everywhere and would have strictly positive integral. Fix this $`p`$ and put $`t=t(p)`$.

Use left invariance of Haar measure to substitute $`y=\gamma_\infty t z`$ in $`J_{\mathrm{cut}}(\gamma)`$. Since $`r[\gamma]=\gamma`$, the translated weight is $`\omega(tz)`$, which equals $`\omega(z)`$ by the invariance in the box partition. If the translated cut integrand is nonzero, then $`\omega(tz)>0`$ and both $`t_vz_v`$ and $`\gamma_v t_vz_v`$ are in the cut range at every $`v`$. The box property puts $`t_vz_v`$ in $`\mathrm{Box}(R)`$. By [the invariance of the inverse-translated Bessel frame under left multiplication](grh_frame_vector_mul.md), left multiplication by $`t_v\in \mathsf U_v^0\vee \mathsf H_v`$ preserves all the frame vectors used to define this box, so $`z_v`$ is in the same box. Also

```math
\lVert\gamma_v t_vz_v\rVert_{\mathsf S}\le b^{6(\varrho+1)+2}\le b^{2(\varrho+1)^2}=R.
```

The second inequality uses $`b\ge1`$ and $`\varrho\ge10^5`$. The open-cell support property now puts $`z_v`$ in $`B_v`$ for every $`v`$. We may therefore restrict the translated cut integral to $`B`$.

On $`B`$, add and subtract the translated full kernel with the same weight. Its integral has norm at most $`L/2`$ by the choice of $`p`$. The norm of the integral of the weighted difference is bounded by the integral of its norm. Since $`\omega(z)=\omega(tz)`$, extending this nonnegative integral to $`G_\infty`$ and translating back bounds it by the full-to-cut estimate, at most $`\nu b^{-k^3f}/2\le L/2`$. Both restricted vector integrals are integrable by the change-of-weight theorem and left translation, so the triangle inequality yields $`\|J_{\mathrm{cut}}(\gamma)\|\le L`$. Taking extended norms and summing the termwise bounds proves the claim.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BlockBound.lean#L304-L363)

```lean
/-- For the cut Bessel functions and stable T with 𝗀 ≠ 0 on T, ‖A_T(c,s,c')‖ is at most the sum of
ν·`classSize` ⊤ (∏_v|𝗀(γ)|_v) over the near terms γ of T over (c,s,c') that are the chosen
representatives of 𝖴⁰_c(g)γ𝖴⁰_c'(g); ν = `Filling.unipCovolume`, 𝗀 = `Filling.termDisc`. -/
lemma enorm_amplitudeSum_le_classSize_top (hT : S.IsStable T) (h : ∀ γ ∈ T,
  S.termDisc γ ≠ 0) c s c' : ‖S.amplitudeSum T c s c'‖ₑ ≤ ∑' γ : ↥(T ∩ S.termsOver c s c'),
  ite (S.IsNearRep c c' γ) (.ofReal (S.unipCovolume * S.classSize ⊤ (S.termDiscNorm γ))) 0 := by
  choose ω _ ωs ωt ω1 ωS using Exists.intro _ (isBoxPartition_epsilon c')
  choose ρ R using (exists_maximalFor_of_wellFoundedGT _ (S.IsNearRep c c') <|
    @Quot.exists_rep _ (setoid (S.classUnip c) (S.classUnip₀ c')) ·)
  choose G F C using (hasSum_amplitudeSum_change_of_weight (σ := ·) hT c s c'
    (fun γ y ↦ ite (ρ ⟦γ⟧ = γ) 1 0 * ω ((S.ratToInf γ)⁻¹ * y)) fun γ o y ↦ by
    simp [mul_assoc, -ite_mul, ENNReal.tsum_comm]
    apply ωt; intro x
    let g := γ * x⁻¹
    choose u k v m e using (eq (a := g)).1 (R ⟦g⟧).1.symm
    refine ENNReal.tsum_prod ▸ .trans (tsum_congr fun (b, a) ↦ if_congr
      (((congrArg ρ ((eq (b := g)).2 ⟨_,
      one_mem _, _, b.2, by simp [g, mul_assoc]⟩)).trans e).congr_left.trans ⟨fun f ↦ ?_,
      by simp_all [g, mul_assoc]⟩) rfl rfl) (tsum_ite_eq ⟨⟨⟨v, m.1⟩, m⟩⁻¹, u, k⟩ 1)
    obtain ⟨⟨w, l⟩, ⟨⟩⟩ := mul_left_surjective ⟨u, k⟩ a
    have e' := by simpa [mul_assoc] using congr($f * b)
    cases eq_one_of_mem_besselU_of_fix (B := frameImage g.1.1 * (S.frameProducts g)⁻¹.submatrix id
      _) l.1 (by erw [← Matrix.mul_assoc, ← frameImage_mul, ← e', frameImage_mul_of_mem_besselU0
      (mul_mem m b.2).2]) (by simpa [frameGram, splitGram, entrywise] using congr($(mul_nonsing_inv
                                _ (hasLevel_last (h g (by
      simpa using! (hT 1 (by simp) _ x⁻¹.2.1 _).2 o.1))).2.1.isUnit).submatrix .castSucc .castSucc))
    clear * - e'; simp_all [g, Subtype.ext_iff, mul_eq_one_iff_eq_inv'])
  grw [← (G _).tsum_eq, enorm_tsum_le_tsum_enorm]; gcongr with γ
  split_ifs with e n <;> simp <;> try
    refine Not.imp_symm exists_ne_zero_of_integral_ne_zero fun ⟨a, z⟩ ↦ ?_
  obtain ⟨_, C, ⟨_, p, q⟩, N⟩ := S.unipCovolume_pos, C .full, n.1,
    n.1.le_classSize_and_cellMass_le (one_le_prod_norm_Φ (by
    apply_rules [IsIntegral.det, fun _ _ ↦ isIntegral_frameProducts γ.2.2 .., IsIntegral.pow,
      isIntegral_natCast, map_isIntegral_int, IsIntegral.mul, IsIntegral.sub]) (h _ γ.2.1))
  choose B l m τ hB _ H _ _ hl ht using fun v ↦
    (S.besselSys v).open_cell (by simp [gramDiscReal_realFrameGram_ratToInf, Finset.prod_pos,
    γ.2.1, *]) (p v).1 (q v).1 (le_self_pow₀ S.one_le_b nofun)
  choose x ht T using (exists_notMem_null_le_lintegral (Measurable.aemeasurable (by fun_prop))
    (Measure.ae_pi_le_pi (Filter.eventually_pi ht))).imp fun _ ↦ And.imp of_not_not
    (IsL2Contraction.pi (by fun_prop) (fun _ _ _ ↦ ContinuousOn.integrableOn_compact (hB _)
    (by fun_prop)) H (ω · |>.toReal) 1 (by fun_prop) (by simp [toReal_le_of_le_ofReal, *])).trans'
  have I σ := ((F σ γ).comp_mul_left (S.ratToInf γ * fun v ↦ τ v (x v))).restrict (s := univ.pi B)
  grw [← ENNReal.le_tsum γ, N.1, ← lintegral_mul_left_eq_self, ← enorm_toReal_smul_le,
    ← setLIntegral_le_lintegral, ← enorm_integral_le_lintegral_enorm] at C
  simp [e, smul_sub] at C I
  grw [← integral_mul_left_eq_self, ← setIntegral_eq_integral_of_forall_compl_eq_zero
    fun y ↦ Not.imp_symm fun z ↦ ?_, ← sub_eq_iff_comm.1 (integral_sub (I _) (I _)).symm,
    ← add_halves (S.unipCovolume * _), enorm_sub_le, C, ofReal_add, ENNReal.add_le_add_iff_right,
    ← ENNReal.pow_le_pow_left_iff two_ne_zero, ← ofReal_pow, ← N.2, ← hl,
    euclidean_enorm_sq_eq_sum, ← (Equiv.arrowProdEquivProdArrow ..).sum_comp]
  simp [↓eval_integral_piLp (I _).eval_piLp, volume_pi, Measure.restrict_pi_pi, besselKernel,
    besselFn, mul_assoc, ωS, ht _, ← ofReal_norm] at T ⊢
  grw [T, ofReal_toReal_le, ω1]; simp [Measure.pi_univ, ofReal_prod_of_nonneg]
  any_goals rw [classSize]; finiteness
  all_goals simp [toReal_eq_zero_iff] at z; let hy := inCut_of_besselKernel_ne_zero z.2
  exact fun v _ ↦
    (ht v).2 _ (by simpa [mul_assoc, frameBox, frameVector_mul, ht _] using ωs _ v z.1.1 (hy v).2)
    ((hy v).1.trans (pow_right_mono₀ S.one_le_b (by nlinarith [S.ϱ_le])))
  choose u H B using exists_classUnip_mul_mem_boxedPoints c (hy · |>.1)
  choose a A b B' o using mk_out_eq_mul (S.classUnip₀ c) _ (u * γ)
  exact n (e ▸ (R _).2 ((eq ..).2 ⟨_, mul_mem A.1 H, b, B', o.trans (by group)⟩).symm
    (fun h ↦ (n (e ▸ h)).elim) ⟨o ▸
    .mul_of_mem_besselU0 ⟨_, B, by simp [boxedPoints, *, -Pi.mul_apply]⟩ A.2 B'.2, by simp⟩)
```
