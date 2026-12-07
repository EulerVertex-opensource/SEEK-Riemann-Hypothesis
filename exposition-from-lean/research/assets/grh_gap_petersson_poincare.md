---
type: lemma
title: "Petersson product of two Poincaré series as an amplitude sum"
status: draft
source:
  kind: note
depends_on: [grh_amplitude_abs_lt_top_and_cut_le, grh_measure_preserving_haar_u, grh_inner_eq_petersson, grh_is_box_partition_epsilon, grh_tsum_cut_bessel_class_unip, grh_exists_form_eq_tsum, grh_integral_quot_measure_tsum, lib_adelic_quotient_finite_volume_reductive, grh_exists_cutoff_class_unip, grh_is_haar_measure_haar_u, grh_adelic_cutoff_finite_volume_level]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_cm_type_2, grh_bessel_index, grh_frame_2, grh_filling_2, grh_filling_is_admissible, grh_filling_classes, grh_bessel_coord, grh_bessel_fn, grh_space_2, grh_grading_2, grh_type_kernel, grh_class_cutoff, grh_stably_unram, grh_g_res, grh_amplitude_sum, grh_filling_g_2, grh_space_gamma, grh_rat_embed, grh_rat_to_inf, grh_rat_to_fin, grh_filling_h, grh_incl_h_fin, grh_filling_g_fin, grh_basis_scale_gl, grh_lat_basis, grh_level_of_2, grh_space_is_form, grh_space_form, grh_space_petersson, grh_space_quot_measure, grh_subgroup_qms, grh_haar_u, grh_terms_over, grh_term_position, grh_amplitude, grh_amplitude_abs, grh_bessel_kernel, grh_class_unip, grh_filling_is_bessel, grh_ds_kernel, grh_int_gl_2, grh_formalization_conventions]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Filling.Fits.petersson_poincare"
  module: "New.Filling.PoincareSeries"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/PoincareSeries.lean"
  lines: "177-196"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md), let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape with [Bessel index set](../definitions/grh_bessel_index.md) $`I_{\mathrm{Bessel}}`$, let $`\varepsilon\colon I_{\mathrm{Bessel}}\to\mathbb Z^\times`$ be a sign function with a [unitary sign frame](../definitions/grh_frame_2.md), and let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) for $`E`$ and $`\mathfrak s`$ that is [admissible](../definitions/grh_filling_is_admissible.md), with classes $`\mathcal C_S`$ ([double cosets](../definitions/grh_filling_classes.md)), [Bessel coordinate tuples](../definitions/grh_bessel_coord.md) $`I_S`$, and [Bessel functions](../definitions/grh_bessel_fn.md) $`W_S`$ (full side). Let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,I_{\mathrm{Bessel}},\varepsilon)`$, let $`Y`$ be a [grading](../definitions/grh_grading_2.md) of $`V`$ with Gram parameter equal to the prime $`N`$ of $`S`$ viewed in $`E`$, let $`l,k_w`$ be families indexed by the infinite places, and let $`\eta\in G_f(E,\kappa)`$. Assume that $`V`$ fits $`S`$ with these data: the Bessel system of $`S`$ at each infinite place $`v`$ has type $`(l_v,k_{w,v})`$, the [type kernel](../definitions/grh_type_kernel.md) $`e_{l,\varepsilon}`$ is an idempotent kernel, $`Y`$ is standardly indexed, $`\eta`$ is central in $`G_f(E,\kappa)`$, and the finite part of the point of $`V`$ is a finite idele times the image of $`\eta`$ times the lattice basis of $`S`$ times a matrix $`k_1`$ in the [integral general linear group](../definitions/grh_int_gl_2.md) $`\mathrm{GL}_{I_{\mathrm{Bessel}}}(\widehat{\mathcal O}_E)`$ whose reduction is $`1`$ at every chosen place. Write $`K^{\mathrm{std}}\le G_f(E,I_{\mathrm{Bessel}})`$ for the principal congruence subgroup at the chosen places of $`S`$. For $`\varphi\in\mathbb C^{\mathcal C_S\times I_S}`$ and a subgroup $`\Delta\le\Gamma_V`$, write $`\mathcal P_\Delta(\varphi)(g)=\sum_a\varphi(a)\sum_{\gamma\in\Delta}W^{\mathrm{cut}}_a(\gamma g)`$ for the Poincaré series, where for $`a=(c,i)`$ the function $`W^{\mathrm{cut}}_a(g)`$ is $`\tau(\beta_c(y))\,W_S(y)_i`$, with $`\tau\colon[0,\infty]\to\mathbb R`$ the real conversion in item 18 of the [total-function conventions](../definitions/grh_formalization_conventions.md), $`y`$ the frame coordinates of $`g_\infty`$ and $`\beta_c`$ the [class cutoff](../definitions/grh_class_cutoff.md), when $`h_c^{-1}\eta g_f`$ lies in $`K^{\mathrm{std}}`$ after the frame identification, and $`0`$ otherwise. <!-- lean-cleanup: unsure -->

Assume moreover that $`E`$ is [stably unramified](../definitions/grh_stably_unram.md). Then $`\varphi\mapsto\mathcal P_{\Gamma_V}(\varphi)`$ is a linear map $`\mathcal P`$ from $`\mathbb C^{\mathcal C_S\times I_S}`$ into the level space of $`K^{\mathrm{std}}`$ in $`\mathcal A(V,e_{l,\varepsilon})`$ under the finite-adelic right translation $`R_{V,e}`$. Let $`a=(c,i)`$ and $`a'=(c',i')`$ be in $`\mathcal C_S\times I_S`$, let $`k\in K_0(E,I_{\mathrm{Bessel}})`$ be in the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), and let $`s\in\mathsf G_S`$ (the [residue group at the chosen places](../definitions/grh_g_res.md)) be its reduction at the chosen places, $`\mathrm{red}(k)=s`$. Then
```math
\bigl\langle R_{V,e}(k)\,\mathcal P(\delta_{a'}),\,\mathcal P(\delta_a)\bigr\rangle=\mathrm{vol}(K^{\mathrm{std}})\,A_{S,\mathrm{full},G_S(E)}(c,s,c')_{(i,i')},
```
where $`\delta_a`$ is the coordinate vector at $`a`$, the inner product is that of the level space (conjugate-linear in the first argument), $`\mathrm{vol}`$ is the Haar measure on the finite adelic unitary group, and $`A_{S,\mathrm{full},G_S(E)}(c,s,c')`$ is the [amplitude sum](../definitions/grh_amplitude_sum.md) over all of the rational [unitary group](../definitions/grh_filling_g_2.md) $`G_S(E)`$, for the full side.

## Proof

**Step 0 (notation and conventions).** We use the notation of the lemmas cited below, which spell out the objects of the statement.
- $`G=G_\infty\times G_f`$ with $`G_\infty=\prod_{v\mid\infty}U(\mathrm{diag}\varepsilon)(\mathbb C)`$ and $`G_f=G_f(E,I_{\mathrm{Bessel}})`$, with integral subgroup $`K_0`$. The measure $`\mu_G=\mu_\infty\otimes\mu_f`$ is the product of the [Cayley-chart measures](../definitions/grh_haar_u.md) $`\mu_{\mathrm{diag}\varepsilon}`$ on $`G_\infty`$ and the Haar measure $`\mu_f`$ on $`G_f`$ with $`\mu_f(K_0)=1`$. The quotient measure is $`\mu_V=\beta_{\Gamma_V}\mu_G`$, the [cutoff-weighted measure](../definitions/grh_subgroup_qms.md) of $`\mu_G`$ for $`\Gamma_V`$ ([quotient measure](../definitions/grh_space_quot_measure.md) of $`V`$). The volume in the statement is $`\mathrm{vol}(K^{\mathrm{std}})=\mu_f(K^{\mathrm{std}})`$.
- With the standard indexing, the grading pairs the hyperbolic basis vectors, gives the identity on the $`\kappa`$-block and gives the middle string vector Gram entry $`-N`$. Thus the Gram matrix $`J`$ of $`V`$ equals that of $`S`$, which is Hermitian and nondegenerate (its determinant is $`\pm N\ne0`$), and $`\rho\colon G_S(E)\to\Gamma_V`$, $`\gamma\mapsto x^{-1}\gamma x`$, is the group isomorphism given by the [rational embedding](../definitions/grh_rat_embed.md).
- $`G^S_\infty=\prod_{v\mid\infty}G_1`$, with the product $`\mu^S_\infty`$ of the Cayley-chart measures $`\mu_{J_1}`$ (the measure of the [amplitude](../definitions/grh_amplitude.md)). The map $`\gamma\mapsto\gamma_\infty`$ is the [rescaled archimedean image](../definitions/grh_rat_to_inf.md). The frame coordinates are the homeomorphism $`\Phi_\infty\colon G_\infty\to G^S_\infty`$, $`\Phi_\infty(h)_v=d_v^{-1}x_vh_vp^{-1}`$, where $`d_v`$ is the [basis scale matrix](../definitions/grh_basis_scale_gl.md) and $`p`$ the sign frame.
- Both $`\mathrm{diag}(\varepsilon)`$ and $`J_1`$ are Hermitian involutions on the finite index set $`I_{\mathrm{Bessel}}`$: $`\mathrm{diag}(\varepsilon)`$ is diagonal with entries $`\pm1`$, and $`J_1`$ is real symmetric with $`J_1^2=I`$ by its block form ([sign frame](../definitions/grh_frame_2.md)). By [the left Haar property of the Cayley-chart measure](grh_is_haar_measure_haar_u.md) applied to $`J=\mathrm{diag}(\varepsilon)`$ and $`J=J_1`$, both $`\mu_{\mathrm{diag}\varepsilon}`$ on $`U(\mathrm{diag}\varepsilon)(\mathbb C)`$ and $`\mu_{J_1}`$ on $`G_1=U(J_1)`$ are left Haar measures: they are left invariant, finite on compact sets, and strictly positive on nonempty open sets. For each such $`J`$, $`U(J)=\{g\in M_{I_{\mathrm{Bessel}}}(\mathbb C):g^*Jg=J\}`$ (invertibility being automatic since $`g^{-1}=J^{-1}g^*J`$) is a closed subset of the finite-dimensional normed space $`M_{I_{\mathrm{Bessel}}}(\mathbb C)`$, hence locally compact, second countable, Hausdorff, and $`\sigma`$-compact (covered by its intersections with closed balls of integer radius). Compact finiteness therefore implies that $`\mu_{\mathrm{diag}\varepsilon}`$ and $`\mu_{J_1}`$ are $`\sigma`$-finite. Because $`E`$ has finitely many infinite places, $`G_\infty`$ and $`G^S_\infty`$ are locally compact, second countable, Hausdorff, and $`\sigma`$-compact, and the finite product measures $`\mu_\infty=\bigotimes_{v\mid\infty}\mu_{\mathrm{diag}\varepsilon}`$ and $`\mu^S_\infty=\bigotimes_{v\mid\infty}\mu_{J_1}`$ are $`\sigma`$-finite left Haar measures (any compact subset lies in the product of its compact coordinate projections, any nonempty open subset contains a nonempty open rectangle, and left invariance follows from Tonelli's theorem). Likewise, the finite adelic unitary group $`G_f`$ is locally compact, second countable, and Hausdorff, hence $`\sigma`$-compact, so its left Haar measure $`\mu_f`$ is $`\sigma`$-finite. Consequently $`G=G_\infty\times G_f`$ is locally compact, second countable, and Hausdorff (so its Borel $`\sigma`$-algebra agrees with the product of the Borel $`\sigma`$-algebras of its factors), and $`\mu_G=\mu_\infty\otimes\mu_f`$ is a $`\sigma`$-finite left Haar measure on $`G`$.
- $`\gamma\mapsto\gamma_f\in G^{\mathrm{lat}}_f`$ is the [finite image](../definitions/grh_rat_to_fin.md), $`\iota`$ the [inclusion in lattice coordinates](../definitions/grh_incl_h_fin.md), and $`h_c`$ the [class representative image](../definitions/grh_filling_h.md). The finite frame change is the group isomorphism $`\mathfrak f\colon G_f\to G^{\mathrm{lat}}_f`$, $`\mathfrak f(k)=\iota(\eta)^{-1}(B^{\mathrm{lat}})^{-1}x_fkx_f^{-1}B^{\mathrm{lat}}\iota(\eta)`$, with $`B^{\mathrm{lat}}`$ the [lattice basis](../definitions/grh_lat_basis.md).
- $`K^{\mathrm{lat}}`$ is the lattice stabilizer and $`\mathrm{red}\colon K^{\mathrm{lat}}\to\mathsf G_S`$ its reduction at the chosen places. Write $`g_S`$ for the fixed product of the two level primes of the filling datum. The principal level is $`K(g_S)=\ker(\mathrm{red})=\{z\in K^{\mathrm{lat}}:\mathrm{red}(z)=1\}`$. On $`K_0`$, the reduction at the chosen places is $`\mathrm{red}^{\mathrm{std}}`$, with kernel $`K^{\mathrm{std}}`$, the [level](../definitions/grh_level_of_2.md) with trivial residual group; by [part 7 of cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md), $`K^{\mathrm{std}}`$ is an open subgroup of $`G_f`$ contained in $`K_0`$. The hypothesis on $`k`$ reads $`k\in K_0`$ and $`\mathrm{red}^{\mathrm{std}}(k)=s`$.
- The condition "$`h_c^{-1}\eta g_f`$ lies in $`K^{\mathrm{std}}`$ after the frame identification" in the definition of $`W^{\mathrm{cut}}_a`$ means $`\mathfrak f^{-1}(h_c^{-1}\iota(\eta))\,g_f\in K^{\mathrm{std}}`$. Write the [class cutoff](../definitions/grh_class_cutoff.md) as $`\beta_c=\chi_c\omega_c`$. Here $`\chi_c`$ is the witness supplied by the [counting-measure cutoff lemma](grh_exists_cutoff_class_unip.md) for the frame-fixing subgroup $`\mathsf U_c^0(g_S)\le\mathsf U_c(g_S)`$. For every $`y`$, the identity term of its nonnegative orbit sum gives $`\chi_c(y)\le\sum_{u\in\mathsf U_c^0(g_S)}\chi_c(u_\infty y)=1`$. Since $`S`$ is admissible and $`E`$ is stably unramified, the [box-partition selection lemma](grh_is_box_partition_epsilon.md) gives $`\omega_c(y)\le1`$. Thus $`\beta_c(y)\le1<\infty`$ for every $`y`$, so $`\tau(\beta_c(y))`$ equals the ordinary real value of the cutoff. Note $`0\le\tau(u)\le u`$ and $`\tau(uu')=\tau(u)\tau(u')`$ for all $`u,u'\in[0,\infty]`$ (with $`0\cdot\infty=0`$).
- By [the identification of the inner product on forms](grh_inner_eq_petersson.md), the inner product of $`\mathcal A(V,e)`$ is the [Petersson product](../definitions/grh_space_petersson.md); the level space carries the same inner product. Thus $`\langle F,F'\rangle=\int_G\overline{F(g)}F'(g)\,d\mu_V(g)`$, and $`R_{V,e}(k)F=F(\,\cdot\,(1,k))`$.
- $`\sum'`$ denotes the unconditional sum in item 17 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Put $`T=G_S(E)\cap\mathcal T(c,s,c')`$, the set of [terms](../definitions/grh_terms_over.md) over $`(c,s,c')`$. Write $`A=A_{S,\mathrm{full},G_S(E)}(c,s,c')\in\mathbb C^{I_S\times I_S}`$.

Throughout we use three facts about unconditional sums in $`\mathbb C`$. They are invariant under reindexing by a bijection. They commute with complex conjugation and with multiplication by a fixed complex number $`w`$: for $`w\ne0`$ multiplication is a homeomorphism, so summability is preserved both ways, and for $`w=0`$ both sides vanish. And for a family vanishing outside a subset, the sum equals the sum over that subset.

**Auxiliary claims.** We first prove seven claims used below. Write $`\mathrm{GL}(\widehat{\mathcal O}_E)`$ for the group of $`I_{\mathrm{Bessel}}\times I_{\mathrm{Bessel}}`$ matrices whose entries and inverse entries lie in $`\widehat{\mathcal O}_E`$. Then $`K_0=G_f\cap\mathrm{GL}(\widehat{\mathcal O}_E)`$ ([integral subgroup](../definitions/grh_level_of_2.md)) and $`K^{\mathrm{lat}}=G^{\mathrm{lat}}_f\cap\mathrm{GL}(\widehat{\mathcal O}_E)`$, both inside $`\mathrm{GL}_{I_{\mathrm{Bessel}}}(\mathbb A_{E,f})`$. Both $`\mathrm{red}^{\mathrm{std}}`$ and $`\mathrm{red}`$ are the family, over the chosen places $`w`$ of $`S`$, of the entrywise reductions $`\mathrm{red}_w\colon\mathrm{GL}(\widehat{\mathcal O}_E)\to\mathrm{GL}_{I_{\mathrm{Bessel}}}(\mathbf F_w)`$, where $`\mathbf F_w`$ is the residue field at $`w`$. Each reduction is a group homomorphism.

*Claim 1 (the two reductions match).* For $`k'\in G_f`$ and $`s'\in\mathsf G_S`$: $`\mathfrak f(k')\in K^{\mathrm{lat}}`$ and $`\mathrm{red}(\mathfrak f(k'))=s'`$ if and only if $`k'\in K_0`$ and $`\mathrm{red}^{\mathrm{std}}(k')=s'`$.

*Proof.* By the fit, $`x_f=u\,\eta^\sharp B^{\mathrm{lat}}k_1`$. Here $`u\in\mathbb A_{E,f}^\times`$ acts as a scalar, $`\eta^\sharp`$ is the block-diagonal image of $`\eta`$ in standard coordinates, and $`k_1\in\mathrm{GL}(\widehat{\mathcal O}_E)`$ has $`\mathrm{red}_w(k_1)=1`$ at every chosen place $`w`$. By the definition of the [inclusion in lattice coordinates](../definitions/grh_incl_h_fin.md), $`\iota(\eta)=(B^{\mathrm{lat}})^{-1}\eta^\sharp B^{\mathrm{lat}}`$, so $`(B^{\mathrm{lat}})^{-1}x_f=u\,\iota(\eta)k_1`$. Since the scalar $`u`$ is central,

```math
\mathfrak f(k')=\iota(\eta)^{-1}\,u\,\iota(\eta)k_1\,k'\,k_1^{-1}\iota(\eta)^{-1}u^{-1}\,\iota(\eta)=k_1k'k_1^{-1}
```

as matrices. Because $`k_1`$ lies in the group $`\mathrm{GL}(\widehat{\mathcal O}_E)`$, $`k'\in\mathrm{GL}(\widehat{\mathcal O}_E)`$ if and only if $`k_1k'k_1^{-1}\in\mathrm{GL}(\widehat{\mathcal O}_E)`$. As $`k'\in G_f`$ and $`\mathfrak f(k')\in G^{\mathrm{lat}}_f`$, this says $`k'\in K_0`$ if and only if $`\mathfrak f(k')\in K^{\mathrm{lat}}`$. In that case $`\mathrm{red}_w(\mathfrak f(k'))=\mathrm{red}_w(k_1)\mathrm{red}_w(k')\mathrm{red}_w(k_1)^{-1}=\mathrm{red}_w(k')`$ for every chosen $`w`$, so $`\mathrm{red}(\mathfrak f(k'))=\mathrm{red}^{\mathrm{std}}(k')`$. Hence the two conditions on $`s'`$ agree. $`\square`$

*Claim 2 (the principal levels match).* For $`k'\in G_f`$, $`k'\in K^{\mathrm{std}}`$ if and only if $`\mathfrak f(k')\in K(g_S)`$.

*Proof.* By the definition of the [level](../definitions/grh_level_of_2.md) with trivial residual group, $`k'\in K^{\mathrm{std}}`$ if and only if $`k'\in K_0`$ and $`\mathrm{red}^{\mathrm{std}}(k')=1`$. By definition, $`z\in K(g_S)`$ if and only if $`z\in K^{\mathrm{lat}}`$ and $`\mathrm{red}(z)=1`$. Apply Claim 1 with $`s'=1`$. $`\square`$

*Claim 3 (the cut-off Bessel function at a rational translate).* Let $`b=(c'',i'')\in\mathcal C_S\times I_S`$, $`g\in G`$ and $`\gamma\in G_S(E)`$, and put $`Y=\gamma_\infty\Phi_\infty(g_\infty)`$. Then $`W^{\mathrm{cut}}_b(\rho(\gamma)g)=\tau(\beta_{c''}(Y))\,W_S(Y)_{i''}`$ if $`h_{c''}^{-1}\gamma_f\iota(\eta)\mathfrak f(g_f)\in K(g_S)`$, and $`W^{\mathrm{cut}}_b(\rho(\gamma)g)=0`$ otherwise.

*Proof.* Write $`\gamma_v`$ for the image of $`\gamma`$ under the embedding at $`v`$. By the [rational embedding](../definitions/grh_rat_embed.md), $`\rho(\gamma)_v=x_v^{-1}\gamma_vx_v`$ and $`\rho(\gamma)_f=x_f^{-1}\gamma x_f`$, with $`\gamma`$ embedded diagonally in the finite adeles. At infinity, the [rescaled archimedean image](../definitions/grh_rat_to_inf.md) has components $`(\gamma_\infty)_v=d_v^{-1}\gamma_vd_v`$, so

```math
\Phi_\infty\bigl((\rho(\gamma)g)_\infty\bigr)_v=d_v^{-1}x_v\,x_v^{-1}\gamma_vx_v\,g_vp^{-1}=(d_v^{-1}\gamma_vd_v)(d_v^{-1}x_vg_vp^{-1})=(\gamma_\infty)_v\,\Phi_\infty(g_\infty)_v .
```

Thus $`\Phi_\infty((\rho(\gamma)g)_\infty)=Y`$. At the finite places, the [finite image](../definitions/grh_rat_to_fin.md) is $`\gamma_f=(B^{\mathrm{lat}})^{-1}\gamma B^{\mathrm{lat}}`$, so $`\mathfrak f(\rho(\gamma)_f)=\iota(\eta)^{-1}(B^{\mathrm{lat}})^{-1}\gamma B^{\mathrm{lat}}\iota(\eta)=\iota(\eta)^{-1}\gamma_f\iota(\eta)`$. Since $`\mathfrak f`$ is a homomorphism,

```math
\mathfrak f\Bigl(\mathfrak f^{-1}\bigl(h_{c''}^{-1}\iota(\eta)\bigr)\,\rho(\gamma)_f\,g_f\Bigr)=h_{c''}^{-1}\iota(\eta)\,\iota(\eta)^{-1}\gamma_f\iota(\eta)\,\mathfrak f(g_f)=h_{c''}^{-1}\gamma_f\iota(\eta)\mathfrak f(g_f).
```

By Claim 2, the condition defining $`W^{\mathrm{cut}}_b`$ at $`\rho(\gamma)g`$ holds if and only if this element lies in $`K(g_S)`$. The claim follows from the definition of $`W^{\mathrm{cut}}_b`$. $`\square`$

*Claim 4 (measurability).* For $`b=(c'',i'')`$, the function $`\beta_{c''}`$ is measurable and $`W^{\mathrm{cut}}_b`$ is Borel measurable on $`G`$.

*Proof.* By the [class cutoff](../definitions/grh_class_cutoff.md) definition, $`\beta_{c''}=\chi_{c''}\omega_{c''}`$ with $`\chi_{c''}`$ measurable and $`\omega_{c''}`$ the box partition chosen by Hilbert's $`\varepsilon`$-operator. That $`\omega_{c''}`$ is measurable follows from [the box-partition selection lemma](grh_is_box_partition_epsilon.md). Its hypotheses hold: $`E`$ contains a primitive $`5040`$th root of unity, which is what [stably unramified](../definitions/grh_stably_unram.md) means, and $`S`$ is admissible. Put $`t_b=\mathfrak f^{-1}(h_{c''}^{-1}\iota(\eta))`$. Then $`W^{\mathrm{cut}}_b(g)=\mathbf 1_{K^{\mathrm{std}}}(t_bg_f)\,\tau(\beta_{c''}(\Phi_\infty(g_\infty)))\,W_S(\Phi_\infty(g_\infty))_{i''}`$. Here $`K^{\mathrm{std}}`$ is open, hence Borel, $`g\mapsto t_bg_f`$ and $`\Phi_\infty`$ are continuous, $`\tau`$ is measurable, and $`W_S`$ is continuous because the local Bessel maps are ([Bessel functions](../definitions/grh_bessel_fn.md)). So $`W^{\mathrm{cut}}_b`$ is a product of measurable functions. $`\square`$

*Claim 5 (uniform bound).* For $`b=(c'',i'')`$ there is $`M_b<\infty`$ such that $`\sum_{\delta\in\Gamma_V}|W^{\mathrm{cut}}_b(\delta g)|\le M_b`$ for all $`g\in G`$, the sum taken in $`[0,\infty]`$.

*Proof.* Apply [the absolute convergence of amplitudes](grh_amplitude_abs_lt_top_and_cut_le.md) with $`T=G_S(E)`$, the class $`c''`$, the residue $`1`$, the side $`\mathrm{full}`$, and $`c'=c''`$. Its hypotheses hold as in Claim 4. Here $`X_{c''}=\{\gamma\in G_S(E):h_{c''}^{-1}\gamma_fh_{c''}\in K^{\mathrm{lat}},\ \mathrm{red}(h_{c''}^{-1}\gamma_fh_{c''})=1\}=\{\gamma:h_{c''}^{-1}\gamma_fh_{c''}\in K(g_S)\}`$. Its first assertion gives $`M_b<\infty`$ with

```math
\sum_{\gamma\in X_{c''}}\beta_{c''}(\gamma_\infty^{-1}Y')\prod_v\bigl\|W_{v,\mathrm{full}}\bigl((\gamma_\infty^{-1}Y')_v\bigr)\bigr\|\le M_b\qquad(Y'\in G^S_\infty).
```

Fix $`g`$. Since $`\rho`$ is bijective, every $`\delta\in\Gamma_V`$ is $`\rho(\gamma)`$ for a unique $`\gamma`$. Suppose first that no $`\gamma_0\in G_S(E)`$ has $`h_{c''}^{-1}(\gamma_0)_f\iota(\eta)\mathfrak f(g_f)\in K(g_S)`$. Then every term vanishes by Claim 3, and the sum is $`0\le M_b`$. Otherwise fix such a $`\gamma_0`$ and put $`m_0=h_{c''}^{-1}(\gamma_0)_f\iota(\eta)\mathfrak f(g_f)\in K(g_S)`$ and $`Y_0=(\gamma_0)_\infty\Phi_\infty(g_\infty)`$. The map $`\gamma\mapsto\rho(\gamma^{-1}\gamma_0)`$ is a bijection $`G_S(E)\to\Gamma_V`$, so the sum equals $`\sum_{\gamma}|W^{\mathrm{cut}}_b(\rho(\gamma^{-1}\gamma_0)g)|`$. Since $`\gamma\mapsto\gamma_f`$ and $`\gamma\mapsto\gamma_\infty`$ are homomorphisms, Claim 3 shows that the $`\gamma`$-term vanishes unless $`h_{c''}^{-1}\gamma_f^{-1}(\gamma_0)_f\iota(\eta)\mathfrak f(g_f)=(h_{c''}^{-1}\gamma_f^{-1}h_{c''})\,m_0`$ lies in $`K(g_S)`$. As $`K(g_S)`$ is a subgroup containing $`m_0`$, this holds if and only if $`h_{c''}^{-1}\gamma_f^{-1}h_{c''}\in K(g_S)`$, that is, if and only if its inverse $`h_{c''}^{-1}\gamma_fh_{c''}`$ lies in $`K(g_S)`$, that is, $`\gamma\in X_{c''}`$. For $`\gamma\in X_{c''}`$ put $`z=\gamma_\infty^{-1}Y_0`$. Using $`\tau(u)\le u`$ and the fact that a coordinate is bounded by the Euclidean norm, the term is

```math
\tau(\beta_{c''}(z))\,|W_S(z)_{i''}|\le\beta_{c''}(z)\prod_v|W_{v,\mathrm{full}}(z_v)_{i''_v}|\le\beta_{c''}(z)\prod_v\|W_{v,\mathrm{full}}(z_v)\|.
```

Summing over $`X_{c''}`$ and using the bound at $`Y'=Y_0`$ gives the claim. $`\square`$

*Claim 6 (the Poincaré map).* There is a $`\mathbb C`$-linear map $`\mathcal P\colon\mathbb C^{\mathcal C_S\times I_S}\to\mathcal A(V,e_{l,\varepsilon})^{K^{\mathrm{std}}}`$ whose value at $`\varphi`$ has underlying function $`\mathcal P_{\Gamma_V}(\varphi)`$.

*Proof.* Write $`e=e_{l,\varepsilon}`$. Fix $`b=(c'',i'')`$ and let $`U=\mathsf U_{c''}(g_S)\le G_S(E)`$ be the [class unipotent group](../definitions/grh_class_unip.md). Choose a representative $`\tilde q`$ of each left coset $`q=\tilde qU\in G_S(E)/U`$. Every $`\gamma\in G_S(E)`$ can be written uniquely as $`n\tilde q^{-1}`$ with $`q\in G_S(E)/U`$ and $`n\in U`$: necessarily $`q=\gamma^{-1}U`$, and then $`n=\gamma\tilde q`$. So $`(q,n)\mapsto\rho(n\tilde q^{-1})`$ is a bijection $`(G_S(E)/U)\times U\to\Gamma_V`$. Fix $`g`$ and put $`g^q=\rho(\tilde q^{-1})g`$. By Claim 5 the family $`(W^{\mathrm{cut}}_b(\delta g))_{\delta\in\Gamma_V}`$ is absolutely summable. Reindex it by this bijection, noting $`\rho(n\tilde q^{-1})g=\rho(n)g^q`$. Since a summable family in $`\mathbb C`$ may be summed iteratively over a product index set,

```math
\sum_{\delta\in\Gamma_V}{}'\,W^{\mathrm{cut}}_b(\delta g)=\sum_{q}{}'\,W_q(g),\qquad W_q(g):=\sum_{n\in U}{}'\,W^{\mathrm{cut}}_b(\rho(n)g^q),\qquad\text{(6.1)}
```

and, by the triangle inequality for unconditional sums,

```math
\sum_q|W_q(g)|\le\sum_q\sum_{n\in U}|W^{\mathrm{cut}}_b(\rho(n)g^q)|=\sum_{\delta\in\Gamma_V}|W^{\mathrm{cut}}_b(\delta g)|\le M_b.\qquad\text{(6.2)}
```

[The summation over the class unipotent group](grh_tsum_cut_bessel_class_unip.md) applies, since $`E`$ is stably unramified, $`S`$ is admissible and $`V`$ fits $`S`$. At the point $`g^q`$ it gives

```math
W_q(g)=\mathbf 1\bigl[h_{c''}^{-1}\iota(\eta)\mathfrak f(g^q_f)\in K(g_S)\bigr]\;W_S\bigl(\Phi_\infty(g^q_\infty)\bigr)_{i''}.\qquad\text{(6.3)}
```

Now apply [the Poincaré series at fixed level](grh_exists_form_eq_tsum.md) with the idempotent kernel $`e`$ (the fit), the open subgroup $`K^{\mathrm{std}}`$, the countable index set $`G_S(E)/U`$ ($`G_S(E)`$ is countable since $`E`$ is), the functions $`W_q`$, $`c=W^{\mathrm{cut}}_b`$ and $`M=M_b`$. Its hypotheses hold.
- Each $`W_q`$ is measurable. Indeed, $`\mathfrak f(t_b\,\rho(\tilde q^{-1})_fg_f)=h_{c''}^{-1}\iota(\eta)\mathfrak f(g^q_f)`$, with $`t_b`$ as in Claim 4. So by (6.3) and Claim 2, $`W_q(g)=\mathbf 1_{K^{\mathrm{std}}}(t_b\,\rho(\tilde q^{-1})_fg_f)\,W_S(\Phi_\infty(\rho(\tilde q^{-1})_\infty g_\infty))_{i''}`$. This is the indicator of an open set composed with a continuous map, times a continuous function.
- $`W^{\mathrm{cut}}_b`$ has level $`K^{\mathrm{std}}`$. For $`\kappa'\in K^{\mathrm{std}}`$, $`g(1,\kappa')`$ has archimedean part $`g_\infty`$ and finite part $`g_f\kappa'`$. Also $`t_bg_f\kappa'\in K^{\mathrm{std}}`$ if and only if $`t_bg_f\in K^{\mathrm{std}}`$, because $`K^{\mathrm{std}}`$ is a subgroup.
- The identity (6.1) and the bound (6.2) hold for every $`g`$, with $`M_b<\infty`$.

This gives $`y_b\in\mathcal A(V,e)^{K^{\mathrm{std}}}`$ with $`y_b(g)=\sum'_q(R_\infty(e)W_q)(g)`$.

We show $`R_\infty(e)W_q=W_q`$. Fix $`g`$ and $`q`$, and put $`Y=\Phi_\infty(g^q_\infty)`$ and $`\chi=\mathbf 1[h_{c''}^{-1}\iota(\eta)\mathfrak f(g^q_f)\in K(g_S)]`$. For $`h\in G_\infty`$ we have $`\rho(\tilde q^{-1})g(h,1)=g^q(h,1)`$, with finite part $`g^q_f`$ and archimedean part $`g^q_\infty h`$. Moreover $`\Phi_\infty(g^q_\infty h)_v=d_v^{-1}x_vg^q_vh_vp^{-1}=Y_v\,(ph_vp^{-1})`$. By (6.3), $`W_q(g(h,1))=\chi\prod_vW_{v,\mathrm{full}}(Y_vph_vp^{-1})_{i''_v}`$. The [type kernel](../definitions/grh_type_kernel.md) is $`e(h)=\prod_ve_{\lambda_v}(h_v)`$ with $`l(v)=2\lambda_v`$ and $`e_{\lambda_v}`$ the [discrete-series kernel](../definitions/grh_ds_kernel.md). Also $`\mu_\infty=\bigotimes_v\mu_{\mathrm{diag}\varepsilon}`$. Hence

```math
(R_\infty(e)W_q)(g)=\chi\int_{G_\infty}\prod_vf_v(h_v)\,d\mu_\infty(h),\qquad f_v(h')=e_{\lambda_v}(h')\,W_{v,\mathrm{full}}(Y_vph'p^{-1})_{i''_v}.
```

We use the product formula $`\int_{X\times X'}f(x)f'(x')\,d(\nu\otimes\nu')=\int f\,d\nu\int f'\,d\nu'`$. It holds for $`\sigma`$-finite $`\nu,\nu'`$ and arbitrary $`f,f'`$, by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md) for Bochner integrals.
- If $`f,f'`$ are integrable, this is Fubini's theorem.
- Suppose $`f`$ is not integrable (the other case is symmetric). If $`f'=0`$ $`\nu'`$-a.e., then $`f(x)f'(x')=0`$ a.e. and both sides vanish. Otherwise the product is not integrable. Indeed, if it were, Fubini's theorem would make $`x\mapsto f(x)f'(x')`$ integrable for all $`x'`$ off a $`\nu'`$-null set. Since $`\{f'\ne0\}`$ is not $`\nu'`$-null, some such $`x'`$ has $`f'(x')\ne0`$, and then $`f`$ would be integrable. So again both sides vanish.

Write $`\mu_w`$ for the copy of $`\mu_{\mathrm{diag}\varepsilon}`$ at each infinite place $`w`$. By induction on the number of infinite places, using $`\bigotimes_{v\in L\cup\{w\}}\mu_{\mathrm{diag}\varepsilon}=(\bigotimes_{v\in L}\mu_{\mathrm{diag}\varepsilon})\otimes\mu_w`$ for a set $`L`$ of infinite places and an infinite place $`w\notin L`$ and the $`\sigma`$-finiteness of the Cayley-chart Haar measure $`\mu_{\mathrm{diag}\varepsilon}`$ (Step 0), $`(R_\infty(e)W_q)(g)=\chi\prod_v\int f_v\,d\mu_{\mathrm{diag}\varepsilon}`$. By the fit, the Bessel system at $`v`$ has type $`(l_v,k_{w,v})`$. The third condition of [that notion](../definitions/grh_filling_is_bessel.md) says $`\int f_v\,d\mu_{\mathrm{diag}\varepsilon}=W_{v,\mathrm{full}}(Y_v)_{i''_v}`$. Hence $`(R_\infty(e)W_q)(g)=\chi\,W_S(Y)_{i''}=W_q(g)`$ by (6.3). By (6.1), $`y_b(g)=\sum'_qW_q(g)=\sum'_{\delta\in\Gamma_V}W^{\mathrm{cut}}_b(\delta g)`$.

Finally put $`\mathcal P(\varphi)=\sum_b\varphi(b)\,y_b`$, a finite linear combination in the subspace $`\mathcal A(V,e)^{K^{\mathrm{std}}}`$. This map is $`\mathbb C`$-linear. Its value at $`\varphi`$ has underlying function $`g\mapsto\sum_b\varphi(b)\sum'_\delta W^{\mathrm{cut}}_b(\delta g)=\mathcal P_{\Gamma_V}(\varphi)(g)`$. $`\square`$

*Claim 7 (unfolding).* Let $`H\colon G\to\mathbb C`$ be continuous, bounded and left $`\Gamma_V`$-invariant, and let $`b\in\mathcal C_S\times I_S`$. Then $`g\mapsto H(g)\sum'_{\delta\in\Gamma_V}W^{\mathrm{cut}}_b(\delta g)`$ is $`\mu_V`$-integrable, and its $`\mu_V`$-integral equals $`\int_GH\,W^{\mathrm{cut}}_b\,d\mu_G`$.

*Proof.* By Step 0, $`G`$ is a locally compact, second-countable Hausdorff topological group and $`\mu_G=\mu_\infty\otimes\mu_f`$ is a $`\sigma`$-finite left Haar measure on $`G`$. Conjugation by $`x`$ (the change to rational coordinates) is an isomorphism of topological groups from $`G`$ onto the adelic points of the unitary group of the nondegenerate Hermitian matrix $`J`$ over the CM quadratic extension $`E`$ of its maximal totally real subfield. It carries $`\Gamma_V`$ onto the rational points $`G_S(E)`$ and pushes $`\mu_G`$ forward to a left Haar measure. By [finite volume of adelic quotients of unitary groups](../library/borel_finiteness_properties/assets/lib_adelic_quotient_finite_volume_reductive.md), the rational points form a discrete subgroup of finite covolume. Hence $`\Gamma_V`$ is discrete in $`G`$, and therefore countable (since $`G`$ is second countable). By [part 3 of cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md), a cutoff for the left action of $`\Gamma_V`$ with counting measure exists, so the chosen function $`\beta`$ with $`\mu_V=\beta\,\mu_G`$ is Borel measurable and satisfies $`\sum_{\delta\in\Gamma_V}\beta(\delta g)=1`$ for all $`g\in G`$. Let $`\bar\mu`$ be the quotient measure on $`\Gamma_V\backslash G`$ induced by $`\mu_G`$ and counting measure on $`\Gamma_V`$. By Weil's quotient-integral identity $`\int_{\Gamma_V\backslash G}\sum_{\delta\in\Gamma_V}\varphi(\delta g)\,d\bar\mu(\Gamma_V g)=\int_G\varphi\,d\mu_G`$ applied to $`\varphi=\beta`$, the total mass $`\mu_V(G)=\int_G\beta\,d\mu_G`$ equals the covolume $`\bar\mu(\Gamma_V\backslash G)`$, which is finite.

By Tonelli's theorem (counting measure on the countable $`\Gamma_V`$, $`\sigma`$-finite $`\mu_G`$, measurable integrands by Claim 4), by left invariance of $`\mu_G`$, and by reindexing with $`\delta\mapsto\delta^{-1}`$,

```math
\int_G|W^{\mathrm{cut}}_b|\,d\mu_G=\sum_\delta\int_G\beta(\delta g)|W^{\mathrm{cut}}_b(g)|\,d\mu_G=\sum_\delta\int_G\beta(g)|W^{\mathrm{cut}}_b(\delta^{-1}g)|\,d\mu_G=\int_G\sum_\delta|W^{\mathrm{cut}}_b(\delta g)|\,d\mu_V\le M_b\,\mu_V(G)<\infty,
```

using Claim 5. So $`W^{\mathrm{cut}}_b`$ is $`\mu_G`$-integrable. The function $`f=H\,W^{\mathrm{cut}}_b`$ is measurable with $`|f|\le C|W^{\mathrm{cut}}_b|`$, where $`C`$ bounds $`|H|`$, so it is $`\mu_G`$-integrable. By [unfolding against the cutoff-weighted measure](grh_integral_quot_measure_tsum.md), $`g\mapsto\sum'_\delta f(\delta g)`$ is $`\mu_V`$-integrable with integral $`\int_Gf\,d\mu_G`$. Finally $`\sum'_\delta f(\delta g)=\sum'_\delta H(g)W^{\mathrm{cut}}_b(\delta g)=H(g)\sum'_\delta W^{\mathrm{cut}}_b(\delta g)`$, by $`\Gamma_V`$-invariance of $`H`$ and the facts on unconditional sums above. $`\square`$

**Step 1 (the linear map).** By Claim 6, there is a $`\mathbb C`$-linear map $`\mathcal P\colon\mathbb C^{\mathcal C_S\times I_S}\to\mathcal A(V,e_{l,\varepsilon})^{K^{\mathrm{std}}}`$ whose value at $`\varphi`$ has underlying function $`\mathcal P_{\Gamma_V}(\varphi)`$. This proves the first assertion. For $`b\in\mathcal C_S\times I_S`$ let $`F_b`$ be the function underlying $`\mathcal P(\delta_b)`$. Since $`\delta_b(b'')`$ is $`1`$ for $`b''=b`$ and $`0`$ otherwise,

```math
F_b(g)=\sum_{\delta\in\Gamma_V}{}'\,W^{\mathrm{cut}}_b(\delta g)\qquad(g\in G).
```

**Step 2 (the Petersson integral).** By Step 0,

```math
\bigl\langle R_{V,e}(k)\mathcal P(\delta_{a'}),\mathcal P(\delta_a)\bigr\rangle=\int_G y(g)\,F_a(g)\,d\mu_V(g),\qquad y(g):=\overline{F_{a'}(g(1,k))}.
```

**Step 3 ($`y`$ is a form).** We claim that $`y`$ is a [bounded automorphic form](../definitions/grh_space_is_form.md) on $`V`$ of type $`\bar e`$, where $`\bar e(h)=\overline{e_{l,\varepsilon}(h)}`$. Put $`F=F_{a'}`$; it lies in $`\mathcal A(V,e)`$ with $`e=e_{l,\varepsilon}`$. Put $`F'(g)=F(g(1,k))`$ and check the five conditions for $`F'`$ with type $`e`$.
1. $`F'`$ is continuous, since right multiplication by $`(1,k)`$ is continuous.
2. $`F'(\gamma g)=F(\gamma g(1,k))=F(g(1,k))=F'(g)`$ for $`\gamma\in\Gamma_V`$.
3. If $`F`$ is right invariant under the open subgroup $`K\le G_f`$, then $`F'`$ is right invariant under the open subgroup $`kKk^{-1}`$. Indeed, for $`\kappa'\in kKk^{-1}`$ we have $`(1,\kappa')(1,k)=(1,k)(1,k^{-1}\kappa'k)`$ with $`k^{-1}\kappa'k\in K`$.
4. $`F'`$ has the same bound as $`F`$.
5. If $`e`$ is integrable, then $`(h,1)(1,k)=(h,k)=(1,k)(h,1)`$ gives $`\int e(h)F'(g(h,1))\,dh=(R_\infty(e)F)(g(1,k))=F(g(1,k))=F'(g)`$.

Now $`y=\overline{F'}`$. Conditions 1 to 4 pass to $`\overline{F'}`$ because conjugation is a continuous isometry of $`\mathbb C`$. For condition 5, if $`\bar e`$ is integrable then so is $`e`$ (same modulus). Conjugation is a continuous $`\mathbb R`$-linear map and so commutes with the Bochner integral, hence $`\int\bar e(h)\overline{F'(g(h,1))}\,dh=\overline{\int e(h)F'(g(h,1))\,dh}=\overline{F'(g)}`$.

**Step 4 (unfolding).** By Step 3 (conditions 1, 2 and 4), $`y`$ is continuous, bounded and left $`\Gamma_V`$-invariant. Apply Claim 7 with $`H=y`$ and $`b=a`$. Then $`y\,F_a`$ is $`\mu_V`$-integrable. With Step 2,

```math
\bigl\langle R_{V,e}(k)\mathcal P(\delta_{a'}),\mathcal P(\delta_a)\bigr\rangle=\int_G y(g)\,W^{\mathrm{cut}}_a(g)\,d\mu_G(g).\qquad\text{(A)}
```

**Step 5 (expanding $`y`$).** Fix $`g\in G`$ and put $`y_g=\Phi_\infty(g_\infty)`$ and $`z_\gamma=\gamma_\infty^{-1}y_g`$ for $`\gamma\in G_S(E)`$. The map $`\gamma\mapsto\rho(\gamma^{-1})`$ is a bijection $`G_S(E)\to\Gamma_V`$, so $`F_{a'}(g(1,k))=\sum'_{\gamma\in G_S(E)}W^{\mathrm{cut}}_{a'}(\rho(\gamma^{-1})\,g(1,k))`$. Apply Claim 3 with $`b=a'`$ to $`\gamma^{-1}`$ and the point $`g(1,k)`$. Here $`(g(1,k))_\infty=g_\infty`$ and $`(g(1,k))_f=g_fk`$, with $`\mathfrak f(g_fk)=\mathfrak f(g_f)\mathfrak f(k)`$. Also $`(\gamma^{-1})_\infty=\gamma_\infty^{-1}`$ and $`(\gamma^{-1})_f=\gamma_f^{-1}`$, since both maps are homomorphisms. Then conjugate, noting that $`\tau(\beta_{c'})`$ is real:

```math
y(g)=\sum_{\gamma\in G_S(E)}{}'\,\chi_\gamma(g)\,\tau(\beta_{c'}(z_\gamma))\,\overline{W_S(z_\gamma)_{i'}},\qquad \chi_\gamma(g)=\begin{cases}1,&h_{c'}^{-1}\gamma_f^{-1}\iota(\eta)\mathfrak f(g_f)\mathfrak f(k)\in K(g_S),\\0,&\text{otherwise.}\end{cases}\qquad\text{(B)}
```

**Step 6 (the amplitude as an integral).** For $`\gamma\in T`$ and $`u\in G^S_\infty`$ put $`\Theta_\gamma(u)=\tau\bigl(\beta_c(u)\beta_{c'}(\gamma_\infty^{-1}u)\bigr)\,\mathcal K_{S,\mathrm{full}}(\gamma,u)\in\mathbb C^{I_S\times I_S}`$, with $`\mathcal K`$ the [Bessel kernel](../definitions/grh_bessel_kernel.md). Put $`\psi_\gamma(u)=\Theta_\gamma(u)_{(i,i')}`$ and

```math
\Psi(u)=\sum_{\gamma\in T}{}'\,\psi_\gamma(u)=\sum_{\gamma\in T}{}'\,\tau\bigl(\beta_c(u)\beta_{c'}(\gamma_\infty^{-1}u)\bigr)\,W_S(u)_i\,\overline{W_S(\gamma_\infty^{-1}u)_{i'}}.
```

By the definitions of the [amplitude](../definitions/grh_amplitude.md) and the [amplitude sum](../definitions/grh_amplitude_sum.md), $`A=\sum'_{\gamma\in T}\int \Theta_\gamma\,d\mu^S_\infty`$. We claim that $`\Psi`$ is $`\mu^S_\infty`$-integrable and

```math
\int_{G^S_\infty}\Psi\,d\mu^S_\infty=A_{(i,i')}.\qquad\text{(C)}
```

- *Measurability.* By the [class cutoff](../definitions/grh_class_cutoff.md) definition, $`\beta_c=\chi_c\,\omega_c`$, where $`\chi_c`$ is measurable and $`\omega_c`$ is the function chosen by Hilbert's $`\varepsilon`$-operator among box partitions for $`c`$. By [the box-partition selection lemma](grh_is_box_partition_epsilon.md), whose hypotheses hold here ($`E`$ contains a primitive $`5040`$th root of unity, which is what [stably unramified](../definitions/grh_stably_unram.md) means, and $`S`$ is admissible), this chosen $`\omega_c`$ is measurable. Hence $`\beta_c=\chi_c\omega_c`$ is measurable as a product of measurable $`[0,\infty]`$-valued functions, and likewise $`\beta_{c'}`$. Moreover $`u\mapsto\gamma_\infty^{-1}u`$ is continuous, and $`\tau`$ is measurable. The local Bessel maps are continuous ([Bessel functions](../definitions/grh_bessel_fn.md)), so $`\mathcal K_{S,\mathrm{full}}(\gamma,\cdot)`$ is continuous by its coordinate formula. Hence $`\Theta_\gamma`$ and $`\psi_\gamma`$ are measurable.
- *Absolute bound.* Since $`\tau(u)\le u`$, we have $`\|\Theta_\gamma(u)\|\le\beta_c(u)\beta_{c'}(\gamma_\infty^{-1}u)\|\mathcal K_{S,\mathrm{full}}(\gamma,u)\|`$ in $`[0,\infty]`$. So $`\int\|\Theta_\gamma\|\,d\mu^S_\infty\le A^{\mathrm{abs}}_{S,\mathrm{full}}(c,c',\gamma)`$, the [absolute amplitude](../definitions/grh_amplitude_abs.md). Now apply [the absolute convergence of amplitudes](grh_amplitude_abs_lt_top_and_cut_le.md). Its hypotheses hold: $`E`$ contains a primitive $`5040`$th root of unity, which is what [stably unramified](../definitions/grh_stably_unram.md) means, and $`S`$ is admissible. Use the subset $`G_S(E)`$, the class $`c`$, the residue $`s`$, the side $`\mathrm{full}`$, and the class $`c'`$; then $`X_{c'}=T`$, and its second assertion gives $`\sum_{\gamma\in T}A^{\mathrm{abs}}_{S,\mathrm{full}}(c,c',\gamma)<\infty`$. Hence

  $`\displaystyle \sum_{\gamma\in T}\int\|\Theta_\gamma\|\,d\mu^S_\infty<\infty.\qquad(*)`$

- *Coordinates.* Each $`\Theta_\gamma`$ is integrable. The coordinate map $`\pi(w)=w_{(i,i')}`$ is continuous linear with $`|\pi(w)|\le\|w\|`$. So $`\int|\psi_\gamma|\le\int\|\Theta_\gamma\|`$ and $`\int\psi_\gamma=\pi\bigl(\int \Theta_\gamma\bigr)`$. By $`(*)`$ and $`\|\int \Theta_\gamma\|\le\int\|\Theta_\gamma\|`$, the family $`(\int \Theta_\gamma)_{\gamma\in T}`$ is absolutely summable in the finite-dimensional space $`\mathbb C^{I_S\times I_S}`$. Hence $`A_{(i,i')}=\pi\bigl(\sum'_\gamma\int \Theta_\gamma\bigr)=\sum'_{\gamma\in T}\int\psi_\gamma`$.
- *Interchange.* $`T\subseteq G_S(E)`$ is countable, because $`E`$ is countable and the matrices have finitely many entries. By Tonelli's theorem, $`\int\sum_{\gamma\in T}|\psi_\gamma|=\sum_\gamma\int|\psi_\gamma|<\infty`$, so $`N=\{u:\sum_\gamma|\psi_\gamma(u)|=\infty\}`$ is a measurable null set. Off $`N`$ the family $`(\psi_\gamma(u))`$ is absolutely summable, and $`\Psi(u)`$ is the limit of the partial sums along an enumeration of $`T`$. On $`N`$ the family is not summable, because in $`\mathbb C`$ summability is absolute summability, so $`\Psi=0`$ there. Hence $`\Psi`$ is measurable and $`|\Psi|\le\sum_\gamma|\psi_\gamma|`$ everywhere, so $`\Psi`$ is integrable. Dominated convergence applies to the partial sums, all bounded by $`\sum_\gamma|\psi_\gamma|`$, and gives $`\int\Psi=\sum'_{\gamma\in T}\int\psi_\gamma=A_{(i,i')}`$. This proves (C).

  **Step 7 (the right side as an integral over $`G`$).** Put $`t=\mathfrak f^{-1}(h_c^{-1}\iota(\eta))\in G_f`$. We claim

  $`\displaystyle \int_G\mathbf 1_{K^{\mathrm{std}}}(tg_f)\,\Psi(\Phi_\infty(g_\infty))\,d\mu_G(g)=\mu_f(K^{\mathrm{std}})\int_{G^S_\infty}\Psi\,d\mu^S_\infty.\qquad\text{(D)}`$

- *Finite part.* $`K^{\mathrm{std}}`$ is an open subgroup, hence Borel, and $`K^{\mathrm{std}}\subseteq K_0`$, so $`\mu_f(K^{\mathrm{std}})\le1`$. Since $`\mu_f`$ is a left Haar measure, $`\int_{G_f}\mathbf 1_{K^{\mathrm{std}}}(tk')\,d\mu_f(k')=\mu_f(t^{-1}K^{\mathrm{std}})=\mu_f(K^{\mathrm{std}})`$.
- *Archimedean part.* Fix $`v`$ and let $`\phi_v\colon U(\mathrm{diag}\varepsilon)\to G_1=U(J_1)`$, $`h\mapsto(d_v^{-1}x_v)\,h\,p^{-1}`$, be the $`v`$-component of $`\Phi_\infty`$; it is a bijection. Apply [measure preservation for the Cayley-chart measures](grh_measure_preserving_haar_u.md) with $`J=\mathrm{diag}(\varepsilon)`$, $`J'=J_1`$, $`a=d_v^{-1}x_v`$, $`b=p^{-1}`$ and the scalar $`1`$. Both matrices are Hermitian involutions (Step 0), and $`b^*\mathrm{diag}(\varepsilon)b=(p^{-1})^*\,p^*J_1p\,p^{-1}=J_1`$. Hence $`\phi_v`$ is measurable and carries $`\mu_{\mathrm{diag}\varepsilon}`$ to $`\mu_{J_1}`$.
- By Step 0, the local Cayley-chart measures $`\mu_{\mathrm{diag}\varepsilon}`$ and $`\mu_{J_1}`$ are $`\sigma`$-finite. A finite product of measure-preserving maps between $`\sigma`$-finite measures preserves the product measures, so $`\Phi_\infty`$ carries $`\mu_\infty`$ to $`\mu^S_\infty`$. Since $`\Phi_\infty`$ is a homeomorphism, it is a measurable equivalence. Therefore $`h\mapsto\Psi(\Phi_\infty(h))`$ is $`\mu_\infty`$-integrable, and $`\int_{G_\infty}\Psi\circ\Phi_\infty\,d\mu_\infty=\int_{G^S_\infty}\Psi\,d\mu^S_\infty`$.
- *Product.* Both $`\mu_\infty`$ and $`\mu_f`$ are $`\sigma`$-finite (Step 0). The integrand in (D) is the product of a $`\mu_\infty`$-integrable function of $`g_\infty`$ and a $`\mu_f`$-integrable function of $`g_f`$. By Fubini's theorem for $`\mu_G=\mu_\infty\otimes\mu_f`$, it is $`\mu_G`$-integrable with integral equal to the product of the two integrals. This gives (D).

**Step 8 (pointwise identity).** We claim that for every $`g\in G`$, with $`y_g=\Phi_\infty(g_\infty)`$,

```math
y(g)\,W^{\mathrm{cut}}_a(g)=\mathbf 1_{K^{\mathrm{std}}}(tg_f)\,\Psi(y_g).\qquad\text{(E)}
```

If $`tg_f\notin K^{\mathrm{std}}`$, then $`W^{\mathrm{cut}}_a(g)=0`$ by definition, and both sides vanish.

Let $`tg_f\in K^{\mathrm{std}}`$. Then $`W^{\mathrm{cut}}_a(g)=\tau(\beta_c(y_g))W_S(y_g)_i`$. Put $`m=\mathfrak f(tg_f)=h_c^{-1}\iota(\eta)\mathfrak f(g_f)`$. By Claim 2, $`m\in K(g_S)`$. Since $`k\in K_0`$ and $`\mathrm{red}^{\mathrm{std}}(k)=s`$, Claim 1 gives $`\kappa:=\mathfrak f(k)\in K^{\mathrm{lat}}`$ with $`\mathrm{red}(\kappa)=s`$. For $`\gamma\in G_S(E)`$ let $`P_\gamma=h_c^{-1}\gamma_fh_{c'}`$ be the [term position](../definitions/grh_term_position.md). Then

```math
h_{c'}^{-1}\gamma_f^{-1}\iota(\eta)\mathfrak f(g_f)\mathfrak f(k)=\bigl(h_{c'}^{-1}\gamma_f^{-1}h_c\bigr)\bigl(h_c^{-1}\iota(\eta)\mathfrak f(g_f)\bigr)\kappa=P_\gamma^{-1}m\kappa .
```

We claim that $`P_\gamma^{-1}m\kappa\in K(g_S)`$ if and only if $`\gamma\in T`$, that is, if and only if $`P_\gamma\in K^{\mathrm{lat}}`$ and $`\mathrm{red}(P_\gamma)=s`$. Recall that $`K^{\mathrm{lat}}`$ is a subgroup, $`\mathrm{red}`$ is a homomorphism, and $`m\in K(g_S)`$ means $`m\in K^{\mathrm{lat}}`$ with $`\mathrm{red}(m)=1`$.
- If $`P_\gamma\in K^{\mathrm{lat}}`$ with $`\mathrm{red}(P_\gamma)=s`$, then $`P_\gamma^{-1}m\kappa\in K^{\mathrm{lat}}`$ and $`\mathrm{red}(P_\gamma^{-1}m\kappa)=s^{-1}\cdot1\cdot s=1`$.
- Conversely, if $`z=P_\gamma^{-1}m\kappa\in K(g_S)`$, then $`P_\gamma=m\kappa z^{-1}\in K^{\mathrm{lat}}`$ and $`\mathrm{red}(P_\gamma)=1\cdot s\cdot1=s`$.

So $`\chi_\gamma(g)=\mathbf 1_T(\gamma)`$ in (B). Multiply (B) by the constant $`\tau(\beta_c(y_g))W_S(y_g)_i`$ and move it inside the sum. Then use $`\tau(\beta_c(y_g))\tau(\beta_{c'}(z_\gamma))=\tau(\beta_c(y_g)\beta_{c'}(z_\gamma))`$ and the coordinate formula $`\mathcal K_{S,\mathrm{full}}(\gamma,y_g)_{(i,i')}=W_S(y_g)_i\overline{W_S(\gamma_\infty^{-1}y_g)_{i'}}`$. This gives

```math
y(g)\,W^{\mathrm{cut}}_a(g)=\sum_{\gamma\in T}{}'\,\psi_\gamma(y_g)=\Psi(y_g),
```

which is (E), because $`\mathbf 1_{K^{\mathrm{std}}}(tg_f)=1`$.

**Step 9 (conclusion).** By (A), then (E) (equal integrands have equal integrals), then (D) and (C),

```math
\bigl\langle R_{V,e}(k)\mathcal P(\delta_{a'}),\mathcal P(\delta_a)\bigr\rangle=\int_G y\,W^{\mathrm{cut}}_a\,d\mu_G=\int_G\mathbf 1_{K^{\mathrm{std}}}(tg_f)\Psi(\Phi_\infty(g_\infty))\,d\mu_G(g)=\mu_f(K^{\mathrm{std}})\,A_{(i,i')} .
```

Since $`\mathrm{vol}(K^{\mathrm{std}})=\mu_f(K^{\mathrm{std}})`$ and $`A=A_{S,\mathrm{full},G_S(E)}(c,s,c')`$, this is the asserted identity. $`\blacksquare`$

## Formalization

```lean
lemma petersson_poincare [StablyUnram E] {k s} (hs : Kf.reduceFamily _ k = Sigma.uncurry s) :
  inner ℂ (V.formRep _ k (X.poincareMap.1 (.single a' 1)).1) (X.poincareMap.1 (.single a 1)) =
  volume.real S.stdPrincipalLevel.carrier * S.amplitudeSum .univ a.1 s a'.1 (a.2, a'.2) :=
```
