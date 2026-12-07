---
type: lemma
title: "Local theorem with a character weight: the form modulus is bounded by the self-norm product"
status: draft
source:
  kind: note
depends_on: [grh_sq_lintegral_le_self_norm_product, grh_lintegral_upper_pairing_sq_le, grh_is_pairing_kernel_self, grh_is_pairing_kernel_translate_pairing, grh_ae_floor_measure_mem, grh_of_floor_group_mul, grh_exists_has_mat_size_of_is_near, grh_amplitude_support_and_plancherel, grh_mem_of_size_mono, grh_measure_preserving_mul_vec_orbit_point, grh_measurable_set_vecs_of_size, grh_has_fibre_bound_floor_quadric]
uses_definitions: [grh_place_2, grh_shape_n, grh_shape_form, grh_split_gram, grh_level_2, grh_bessel_u, grh_is_bessel, grh_group_measure, grh_gauge, grh_is_head, grh_form_modulus, grh_self_norm_product, grh_form_frame_gram, grh_weyl_elem, grh_weyl_ratio, grh_translate_pairing, grh_upper_pairing, grh_floor_measure, grh_bessel_index, grh_global_const, grh_orbit_point, grh_is_pairing_kernel, grh_form_integrand, grh_stack_measure, grh_weighted_square_sum, grh_floor_weight, grh_is_near, grh_vecs_of_size, grh_size_2, grh_has_fibre_bound]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Gauge.formModulus_sq_le_of_char"
  module: "New.RealPlace.LocalTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LocalTheorem.lean"
  lines: "389-416"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology and a measure-space structure, equipped with a [place structure](../definitions/grh_place_2.md) $`P`$ with modulus $`\mathrm{mod}_A`$, additive character $`\psi`$ and constant $`c`$. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape with $`n=\varrho+1`$ (the [frame length](../definitions/grh_shape_n.md)), and $`T\in\mathrm{Mat}_{\kappa\sqcup\{*\}}(A)`$ a [square matrix](../definitions/grh_shape_form.md) whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is a Hermitian unit; write $`G=U(J_T)`$. Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md) with unit $`g`$, box $`B_{\mathrm{box}}`$ and positions $`C_{\mathrm{pos}}`$, and let $`\mathsf U\le G`$ be the [block unitriangular subgroup](../definitions/grh_bessel_u.md). Assume that the [group measure](../definitions/grh_group_measure.md) $`\mathsf M`$ of $`F`$ is a Haar measure. Let $`I`$ be a finite index set and let $`W\colon G\to\mathbb C^I`$ be a cut Bessel function for $`F`$: $`W`$ is a [Bessel function of frequency](../definitions/grh_is_bessel.md) $`g^{-1}`$, and whenever $`W(x)\ne0`$ there is $`u\in\mathsf U`$ with $`ux\in B_{\mathrm{box}}`$. Let $`\Gamma`$ be a [gauge](../definitions/grh_gauge.md) for $`F`$, with size sets $`B_i`$ ($`i\in\mathbb N`$). Let $`j\le\varrho`$, let $`p,q\colon\mathbb N\to A^\times`$ with $`p`$ a [head of length](../definitions/grh_is_head.md) $`j`$ for $`\Gamma`$, and let $`x\in C_{\mathrm{pos}}`$. Let $`\xi,\eta\in A^\times`$ satisfy $`\psi(\eta z)=\psi(\xi z)`$ for every $`z\in B_{200n^2}`$. Then

```math
\mathsf F_j(x;\omega)^2\le\Bigl(\frac{c}{\mathrm{mod}_A(\xi)}\Bigr)^{|\iota|}\,\mathsf D_j(p,q,W,W;x),\qquad \omega(y)=\psi\bigl(\eta\,Z_T(y)_{jj}\bigr),
```

in $`[0,\infty]`$, where $`\mathsf F_j(x;\omega)`$ is the [form modulus](../definitions/grh_form_modulus.md) for $`p,q,W`$, $`\mathsf D_j`$ is the [gauge-normalized self-norm product](../definitions/grh_self_norm_product.md) for $`\Gamma`$, and $`Z_T(y)`$ is the [frame Gram matrix](../definitions/grh_form_frame_gram.md) of $`y\in G`$ with $`0`$-based indices.

## Proof

Throughout, $`w=w_{T,j}(p)`$ and $`w_q=w_{T,j}(q)`$ are the [Weyl elements](../definitions/grh_weyl_elem.md) of length $`j`$, $`d=w_q^{-1}w`$ is their [ratio](../definitions/grh_weyl_ratio.md), and $`k(y,z)=\langle W(y),W(z)\rangle`$, $`k'(y,z)=\langle W(y),W(dz)\rangle`$ are the [translate pairings](../definitions/grh_translate_pairing.md) $`\langle W,W\rangle_1`$ and $`\langle W,W\rangle_d`$. Write $`K_1=\mathrm{av}_{\ge j+1}k`$ and $`K_d=\mathrm{av}_{\ge j+1}k'`$ for their [upper averages](../definitions/grh_upper_pairing.md), $`\theta_j`$ for the [floor measure](../definitions/grh_floor_measure.md), $`H_j`$ for the subgroup of $`G`$ fixing every basis vector of floor less than $`j`$, $`I`$ for the [Bessel index set](../definitions/grh_bessel_index.md), $`r=|I|`$, and $`C_\Gamma=\Lambda^{10^6n^3}`$ for the [global constant](../definitions/grh_global_const.md). For $`u,v\in A^I`$ put

```math
h(u,v)=\sum_{a\in I}\overline{u_a}\,(J_Tv)_a .
```

Let $`f_j\in A^I`$ be the standard basis vector at the frame index of $`j`$ (zero-based), so that $`\sigma^{-1}f_j`$ is the [moved frame vector](../definitions/grh_orbit_point.md). Put $`K=(c/\mathrm{mod}_A(\xi))^{|\iota|}`$. Since $`W`$ is cut, it is a Bessel function of frequency $`g^{-1}`$, so $`W'=W`$ is admissible below. By [the self-pairing lemma](grh_is_pairing_kernel_self.md), $`k`$ is a [pairing kernel](../definitions/grh_is_pairing_kernel.md) for $`(j,1_G)`$; by [the translate-pairing lemma](grh_is_pairing_kernel_translate_pairing.md) with $`W'=W`$, $`k'`$ is a pairing kernel for $`(j,d)`$.

By the definitions of the [form modulus](../definitions/grh_form_modulus.md) and the [form integrand](../definitions/grh_form_integrand.md), $`\mathsf F_j(x;\omega)=\int^-_G\phi\,d\mathsf m_j`$ with $`\phi(g)=|\mathcal Q^\circ_j(x,\omega;g)|`$ and

```math
\mathcal Q^\circ_j(x,\omega;g)=\int_G\int_G\omega(\sigma\tau^{-1})\,K_1(\sigma g,\sigma gx)\,\overline{K_d(\tau w^{-1}g,\tau w^{-1}gx)}\,d\theta_j(\tau)\,d\theta_j(\sigma),
```

iterated Bochner integrals with the zero convention, and $`\mathsf m_j`$ the [stack measure](../definitions/grh_stack_measure.md).

**Step 1: reduction to a pointwise bound.** All hypotheses of [the squared-integral bound by the self-norm product](grh_sq_lintegral_le_self_norm_product.md) hold with $`W'=W`$ ($`W`$ cut and Bessel, $`j\le\varrho`$, $`p`$ a head of length $`j`$, $`x\in C_{\mathrm{pos}}`$, $`\mathsf M`$ Haar). Applied to $`\phi`$ and $`K`$, it gives $`\mathsf F_j(x;\omega)^2\le K\,\mathsf D_j(p,q,W,W;x)`$, provided that for every $`g\in G`$ with $`\phi(g)\ne0`$,

```math
\phi(g)^2\le K\,C_\Gamma\,\frac{\mathsf b_j(k,x;g)}{\wp_j(g,gx)}\,\frac{\mathsf b_j(k',x;w^{-1}g)}{\wp_j(w^{-1}g,w^{-1}gx)},
```

with $`\mathsf b_j`$ the [weighted square sum](../definitions/grh_weighted_square_sum.md) and $`\wp_j`$ the [floor weight](../definitions/grh_floor_weight.md). Put $`\alpha(\sigma)=K_1(\sigma g,\sigma gx)`$ and $`\beta(\tau)=K_d(\tau w^{-1}g,\tau w^{-1}gx)`$. By [the floor-integral bound for the squared upper pairing](grh_lintegral_upper_pairing_sq_le.md) with $`l=j\le\varrho`$, applied to $`k`$ at $`g`$ and to $`k'`$ at $`w^{-1}g`$,

```math
\int^-_G|\alpha|^2\,d\theta_j\le\frac{\mathsf b_j(k,x;g)}{\wp_j(g,gx)},\qquad \int^-_G|\beta|^2\,d\theta_j\le\frac{\mathsf b_j(k',x;w^{-1}g)}{\wp_j(w^{-1}g,w^{-1}gx)} .
```

Multiplication on $`[0,\infty]`$ is monotone, so it suffices to prove, for every $`g`$ with $`\phi(g)\ne0`$,

```math
\phi(g)^2\le K\,C_\Gamma\Bigl(\int^-_G|\alpha|^2\,d\theta_j\Bigr)\Bigl(\int^-_G|\beta|^2\,d\theta_j\Bigr).\qquad(1)
```

Fix such a $`g`$ for the rest of the proof.

**Step 2: the weight is a form value.** Let $`e=f_j`$; its entries are $`0`$ and $`1`$, so $`\bar e=e`$. For $`\gamma\in G`$, the [frame Gram matrix](../definitions/grh_form_frame_gram.md) gives $`Z_T(\gamma)_{jj}=e^{\mathsf T}J_T\gamma e`$. For $`\sigma\in G`$, $`\sigma^*J_T\sigma=J_T`$ gives $`J_T\sigma=(\sigma^{-1})^*J_T`$. Hence for $`\sigma,\tau\in G`$,

```math
Z_T(\sigma\tau^{-1})_{jj}=e^{\mathsf T}(\sigma^{-1})^*J_T\tau^{-1}e=\overline{(\sigma^{-1}e)}^{\mathsf T}J_T(\tau^{-1}e)=h(\sigma^{-1}f_j,\tau^{-1}f_j),
```

so $`\omega(\sigma\tau^{-1})=\psi(\eta\,h(\sigma^{-1}f_j,\tau^{-1}f_j))`$. Moreover, for $`t\in G`$ and $`u,v\in A^I`$, $`h(tu,tv)=\bar u^{\mathsf T}t^*J_Ttv=h(u,v)`$.

**Step 3: $`g`$ and $`w^{-1}g`$ are near at $`j`$.** By [almost-everywhere membership in the floor subgroup](grh_ae_floor_measure_mem.md), $`\theta_j`$-almost every element of $`G`$ lies in $`H_j`$. Suppose $`\alpha(\sigma)\overline{\beta(\tau)}=0`$ for all $`\sigma,\tau\in H_j`$. Then for each $`\sigma\in H_j`$ the inner integrand of $`\mathcal Q^\circ_j(x,\omega;g)`$ vanishes for $`\theta_j`$-almost every $`\tau`$, so the inner integral is $`0`$; hence the outer integrand vanishes $`\theta_j`$-almost everywhere and $`\mathcal Q^\circ_j(x,\omega;g)=0`$, contradicting $`\phi(g)\ne0`$. So there are $`\sigma_0,\tau_0\in H_j`$ with $`\alpha(\sigma_0)\ne0`$ and $`\beta(\tau_0)\ne0`$. By condition 5 of a pairing kernel at $`\ell=j+1`$, $`\alpha(\sigma_0)=(\mathrm{av}_{\ge j+1}k)(\sigma_0g,\sigma_0gx)\ne0`$ gives that $`\sigma_0g`$ is [near at](../definitions/grh_is_near.md) $`j+1`$, and likewise $`\tau_0w^{-1}g`$ is near at $`j+1`$. Since $`\sigma_0,\tau_0\in H_j`$ and $`j\le j+1`$, [removing a left floor-group factor](grh_of_floor_group_mul.md) shows that $`g`$ and $`w^{-1}g`$ are near at $`j`$.

**Step 4: a small representative.** By [the floor-group element making a near element small](grh_exists_has_mat_size_of_is_near.md) ($`j\le\varrho`$, $`p`$ a head of length $`j`$ for $`\Gamma`$), there is $`t\in H_j`$ such that $`tg`$ has size $`60n^2`$ and $`tw^{-1}g`$ has size $`99n^2`$. Put $`u(\sigma)=t\sigma^{-1}f_j`$ for $`\sigma\in G`$.

**Step 5: support of the amplitudes.** Apply [the amplitude support and Plancherel lemma](grh_amplitude_support_and_plancherel.md) with $`b=j`$, the kernel $`k`$ for $`(j,1_G)`$, $`q=t`$ (so $`t^{-1}q=1_G\in\mathcal N_{< j}`$), $`x`$ replaced by $`g`$ (as $`tg`$ has size $`60n^2`$), and $`y=gx`$; its function is $`\alpha`$. Part 1 gives: for $`\theta_j`$-almost every $`\sigma`$,

```math
\alpha(\sigma)\ne0\ \Longrightarrow\ u(\sigma)\in B^I_{60n^2+6}.\qquad(2)
```

Apply the same lemma with $`b=j`$, the kernel $`k'`$ for $`(j,d)`$, $`q=t`$, $`x`$ replaced by $`w^{-1}g`$ (as $`tw^{-1}g`$ has size $`99n^2`$), and $`y=w^{-1}gx`$; its function is $`\beta`$. Part 1 gives: for $`\theta_j`$-almost every $`\tau`$,

```math
\beta(\tau)\ne0\ \Longrightarrow\ u(\tau)\in B^I_{99n^2+6}.\qquad(3)
```

**Step 6: size of the form value.** Let $`u\in B^I_{60n^2+6}`$ and $`u'\in B^I_{99n^2+6}`$ ([vectors of size](../definitions/grh_vecs_of_size.md)). The entries of $`J_T`$ lie in $`B_1`$ ([size](../definitions/grh_size_2.md) axiom), so each term $`(J_T)_{ae}u'_e`$ lies in $`B_{99n^2+7}`$, and the sum of the $`r\le r+1`$ terms gives $`(J_Tu')_a\in B_{99n^2+8}`$. By invariance under the involution, $`\overline{u_a}\in B_{60n^2+6}`$, so $`\overline{u_a}(J_Tu')_a\in B_{159n^2+14}`$, and summing over $`a\in I`$ gives $`h(u,u')\in B_{159n^2+15}`$. As $`n\ge1`$, $`159n^2+15\le200n^2`$, so $`h(u,u')\in B_{200n^2}`$ by [monotonicity of size sets](grh_mem_of_size_mono.md).

**Step 7: the pointwise identity.** Let $`\sigma`$ satisfy the implication (2) and $`\tau`$ the implication (3). We claim

```math
\omega(\sigma\tau^{-1})\,\alpha(\sigma)\,\overline{\beta(\tau)}=\alpha(\sigma)\,\overline{\psi\bigl(-\xi\,h(u(\sigma),u(\tau))\bigr)\,\beta(\tau)}.\qquad(4)
```

If $`\alpha(\sigma)=0`$ or $`\beta(\tau)=0`$, both sides vanish. Otherwise $`u(\sigma)\in B^I_{60n^2+6}`$ and $`u(\tau)\in B^I_{99n^2+6}`$, so $`z=h(u(\sigma),u(\tau))\in B_{200n^2}`$ by Step 6. By Step 2, $`z=h(\sigma^{-1}f_j,\tau^{-1}f_j)`$ and $`\omega(\sigma\tau^{-1})=\psi(\eta z)`$, which equals $`\psi(\xi z)`$ by hypothesis. Since $`\psi`$ is an additive character of modulus one, $`\psi(-a)=\psi(a)^{-1}=\overline{\psi(a)}`$, so $`\psi(\xi z)=\overline{\psi(-\xi z)}`$, which gives (4).

**Step 8: rewriting the form integrand.** For $`v\in A^I`$ put

```math
\Phi(v)=\int_G\psi\bigl(-\xi\,h(v,u(\tau))\bigr)\,\beta(\tau)\,d\theta_j(\tau).
```

Fix $`\sigma`$ satisfying (2). By (3) and (4), the inner integrand of $`\mathcal Q^\circ_j(x,\omega;g)`$ agrees $`\theta_j`$-almost everywhere with $`\tau\mapsto\alpha(\sigma)\overline{\psi(-\xi h(u(\sigma),u(\tau)))\beta(\tau)}`$. Bochner integrals of almost-everywhere equal functions coincide, and the Bochner integral commutes with multiplication by a constant and with complex conjugation without any integrability assumption (for a nonzero complex scalar $`\lambda`$, $`\lambda\varphi`$ is integrable exactly when $`\varphi`$ is, and conjugation preserves integrability in both directions). So the inner integral equals $`\alpha(\sigma)\overline{\Phi(u(\sigma))}`$. As (2) holds almost everywhere,

```math
\mathcal Q^\circ_j(x,\omega;g)=\int_G\alpha(\sigma)\,\overline{\Phi(u(\sigma))}\,d\theta_j(\sigma).
```

Let $`B=B^I_{60n^2+6}`$ and $`S=\{\sigma\in G:u(\sigma)\in B\}`$. By (2), $`\alpha=0`$ almost everywhere off $`S`$, so the integral may be taken over $`S`$.

The functions involved are measurable. The map $`u`$ is measurable by [measure preservation of the translated floor orbit map](grh_measure_preserving_mul_vec_orbit_point.md) (with $`s=t\in H_j`$ and $`b=j`$), and $`B`$ is measurable by [measurability of the vectors of a given size](grh_measurable_set_vecs_of_size.md), so $`S`$ is measurable. The kernels $`k,k'`$ are jointly measurable (condition 1 of a pairing kernel) and group multiplication is continuous, while the floor and upper measures are s-finite: each is a Dirac mass, an s-finite measure of the level, or a convolution of pushforwards of such measures and of Haar measures. So $`\alpha`$ and $`\beta`$, being parametric Bochner integrals of jointly measurable integrands against s-finite measures, are measurable. For the same reason $`\Phi`$ is measurable: $`(v,\tau)\mapsto\psi(-\xi h(v,u(\tau)))\beta(\tau)`$ is jointly measurable, because $`\psi`$ is continuous and $`h`$ is polynomial in the coordinates.

**Step 9: Cauchy–Schwarz.** The modulus of a Bochner integral is at most the lower integral of the modulus of the integrand (trivially so when the integral is $`0`$ by convention). With Cauchy–Schwarz for the nonnegative measurable functions $`|\alpha|`$ and $`|\Phi\circ u|`$ on $`S`$, this gives

```math
\phi(g)^2\le\Bigl(\int^-_S|\alpha|\,|\Phi\circ u|\,d\theta_j\Bigr)^2\le\Bigl(\int^-_S|\alpha|^2\,d\theta_j\Bigr)\Bigl(\int^-_S|\Phi\circ u|^2\,d\theta_j\Bigr)\le\Bigl(\int^-_G|\alpha|^2\,d\theta_j\Bigr)\Bigl(\int^-_S|\Phi\circ u|^2\,d\theta_j\Bigr).
```

**Step 10: change of variables and the Plancherel bound.** By [measure preservation of the translated floor orbit map](grh_measure_preserving_mul_vec_orbit_point.md), $`u`$ pushes $`\theta_j`$ forward to the floor quadric measure $`\mathsf q_j`$. Since $`S=u^{-1}(B)`$ with $`B`$ measurable and $`\Phi`$ measurable,

```math
\int^-_S|\Phi(u(\sigma))|^2\,d\theta_j(\sigma)=\int^-_B|\Phi(v)|^2\,d\mathsf q_j(v).
```

By [the fibre bound for the floor quadric measure](grh_has_fibre_bound_floor_quadric.md) at $`b=j`$ and size $`60n^2+6`$, $`\mathsf q_j`$ has a [fibre bound](../definitions/grh_has_fibre_bound.md) $`\Lambda^{99n(60n^2+12)}`$ at floor $`j`$ and size $`60n^2+6`$. Apply part 2 of [the amplitude lemma](grh_amplitude_support_and_plancherel.md) in its second application of Step 5 (function $`\beta`$, size $`99n^2`$), with the unit $`-\xi`$, $`y'=0`$, $`\nu=\mathsf q_j`$ and $`i=60n^2+6`$. Its integrand is $`\psi\bigl((-\xi)\sum_a\overline{v_a}(J_Tt\tau^{-1}f_j)_a\bigr)\beta(\tau)=\psi(-\xi h(v,u(\tau)))\beta(\tau)`$, so

```math
\int^-_B|\Phi|^2\,d\mathsf q_j\le\Lambda^{99n(60n^2+12)}\,\Lambda^{99n(99n^2+12)}\Bigl(\frac{c}{\mathrm{mod}_A(-\xi)}\Bigr)^{|\iota|}\int^-_G|\beta|^2\,d\theta_j .
```

The [place structure](../definitions/grh_place_2.md) requires $`\mathrm{mod}_A(-\xi)=\mathrm{mod}_A(\xi)`$, so the factor is $`K`$.

**Step 11: the constant.** The total exponent is $`99n(60n^2+12)+99n(99n^2+12)=15741n^3+2376n\le18117n^3\le10^6n^3`$ for $`n\ge1`$. A [gauge](../definitions/grh_gauge.md) has $`2\le\Lambda<\infty`$, so $`\Lambda^{15741n^3+2376n}\le\Lambda^{10^6n^3}=C_\Gamma`$. Combining Steps 9 and 10,

```math
\phi(g)^2\le\Bigl(\int^-_G|\alpha|^2\,d\theta_j\Bigr)\,C_\Gamma\,K\int^-_G|\beta|^2\,d\theta_j,
```

which is (1). By Step 1, $`\mathsf F_j(x;\omega)^2\le(c/\mathrm{mod}_A(\xi))^{|\iota|}\,\mathsf D_j(p,q,W,W;x)`$. $`\blacksquare`$

## Formalization

```lean
lemma Gauge.formModulus_sq_le_of_char {η} (hφ : ∀ z ∈ Γ.ofSize (200 * 𝔰.n ^ 2), ψ (η * z) =
  ψ (ξ * z)) : F.formModulus j p q W x (fun x ↦ ψ (η * (T.frameGram x).diag ⟨j, by lia⟩)) ^ 2 ≤
  (P.c / P.md ξ) ^ card ι * Γ.selfNormProduct j p q W W x :=
```
