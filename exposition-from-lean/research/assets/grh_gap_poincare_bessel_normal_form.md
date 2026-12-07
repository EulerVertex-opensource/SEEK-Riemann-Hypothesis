---
type: lemma
title: "Normal form of the Bessel Poincaré series of a column"
status: draft
source:
  kind: note
depends_on: [grh_eq_and_mem_class_unip_of_bessel_s, grh_bessel_fn_mul_of_mem_class_unip, grh_tsum_class_cutoff_eq_one, grh_exists_bessel_u_approx, grh_to_lat_basis_mem_bessel_u, grh_rat_coord_matrix_incl_x, grh_mem_unitri_group, grh_mem_unitri_group_of_mem_bessel_u, grh_bessel_fn_adelic_to_inf_mul, grh_unipotent_char_eq_of_mem_principal_level, grh_simple_root_sum_mul, lib_adele_ring_self_dual]
uses_definitions: [grh_cm_type_2, grh_bessel_index, grh_frame_2, grh_filling_2, grh_filling_is_admissible, grh_filling_classes, grh_bessel_coord, grh_bessel_fn, grh_space_2, grh_grading_2, grh_type_kernel, grh_class_cutoff, grh_weil_data, grh_unipotent, grh_rat_bessel, grh_std_add_char, grh_filling_g, grh_simple_root_sum, grh_conj_weyl_rep, grh_bessel_index_equiv, grh_to_rat_coords, grh_rat_coord_matrix, grh_adelic_to_inf, grh_adelic_to_fin, grh_basis_scale_gl, grh_rat_embed, grh_incl_h_fin, grh_to_bessel_h, grh_filling_h, grh_bessel_u, grh_class_unip, grh_rat_to_fin, grh_rat_to_inf, grh_grade_of, grh_bessel_group, grh_fi_level, grh_floor_of, grh_alg_form, grh_weyl_rep, grh_unipotent_char, grh_self_dual_char, lib_standard_additive_character_adeles, grh_to_lat_basis, grh_lat_basis, grh_filling_g_fin, grh_g_res, grh_level_of_2, grh_stably_unram, lib_unitary_group_hermitian_adelic, grh_formalization_conventions]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Filling.Fits.poincare_bessel_normal_form"
  module: "New.Seesaw.BesselGeneric"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/BesselGeneric.lean"
  lines: "58-95"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md), let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape with [Bessel index set](../definitions/grh_bessel_index.md) $`I_{\mathrm{Bessel}}`$, let $`\varepsilon\colon I_{\mathrm{Bessel}}\to\mathbb Z^\times`$ be a sign function with a [unitary sign frame](../definitions/grh_frame_2.md), and let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) for $`E`$ and $`\mathfrak s`$ that is [admissible](../definitions/grh_filling_is_admissible.md), with classes $`\mathcal C_S`$ ([double cosets](../definitions/grh_filling_classes.md)), [Bessel coordinate tuples](../definitions/grh_bessel_coord.md) $`I_S`$, and [Bessel functions](../definitions/grh_bessel_fn.md) $`W_S`$ (full side). Let $`V=(J,\xi)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,I_{\mathrm{Bessel}},\varepsilon)`$, let $`Y`$ be a [grading](../definitions/grh_grading_2.md) of $`V`$ with parameters $`(N,\kappa,2\varrho+1)`$, where $`N`$ is the split prime of $`S`$, viewed in $`E`$, let $`l,k_w`$ be families indexed by the infinite places, and let $`\eta\in G_f(E,\kappa)`$. Assume that $`V`$ fits $`S`$ with these data: the Bessel system of $`S`$ at each infinite place $`v`$ has type $`(l_v,k_{w,v})`$, the [type kernel](../definitions/grh_type_kernel.md) $`e_{l,\varepsilon}`$ is an idempotent kernel, $`Y`$ is standardly indexed, $`\eta`$ is central in $`G_f(E,\kappa)`$, and the finite part $`\xi_f`$ of the chosen point is a finite idele times the image of $`\eta`$ times the lattice basis of $`S`$ times an integral matrix congruent to $`1`$ at the chosen places. Write $`K^{\mathrm{std}}\le G_f(E,I_{\mathrm{Bessel}})`$ for the principal congruence subgroup at the chosen places of $`S`$. For $`\varphi\in\mathbb C^{\mathcal C_S\times I_S}`$ and a subgroup $`\Delta\le\Gamma_V`$, write $`\mathcal P_\Delta(\varphi)(g)=\sum_a\varphi(a)\sum_{\gamma\in\Delta}W^{\mathrm{cut}}_a(\gamma g)`$ for the Poincaré series, where for $`a=(c,i)`$ the function $`W^{\mathrm{cut}}_a(g)`$ is $`\beta_c(y)\,W_S(y)_i`$, with $`y`$ the frame coordinates of $`g_\infty`$ and $`\beta_c`$ the [class cutoff](../definitions/grh_class_cutoff.md), when $`h_c^{-1}\eta g_f`$ lies in $`K^{\mathrm{std}}`$ after the frame identification, and $`0`$ otherwise. <!-- lean-cleanup: unsure -->

Assume moreover that $`E`$ carries a [Weil datum](../definitions/grh_weil_data.md). Let $`\psi`$ be a column of level $`K_c`$, that is, an element of the level space of the column level $`K_c`$ of $`S`$ for the right translation $`R_{k_w,0}`$ on algebraic forms of weight $`(k_w,0)`$ on $`G_f(E,\kappa)`$. Let $`A`$ be the linear isomorphism from Weyl coordinates of type $`k_w`$ to Bessel coordinates with $`Av\cdot W_S(h y)=A(\mathrm S_{k_w}(h^{\mathsf T})v)\cdot W_S(y)`$ for $`h`$ in the product of the unitary groups of $`X_0`$ ($`\mathrm S_{k_w}`$ the Schur matrix), and let $`c(\psi)\in\mathbb C^{\mathcal C_S\times I_S}`$ be the column coordinates of $`\psi`$: its values at the class representatives, in the coordinates given by $`A`$. <!-- lean-cleanup: unsure --> Let $`n\in N_Y`$ be in the [unipotent subgroup](../definitions/grh_unipotent.md) of $`Y`$, let $`a=(a_\infty,a_f)\in G(E,1_\kappa)`$, and let $`x\in G(E,\varepsilon)`$ with $`x_f\in K^{\mathrm{std}}`$. Then
```math
\mathcal P_{B_Y(E)}\bigl(c(\psi)\bigr)\bigl(n\,i_Y(a)\,x\bigr)=\psi_E\bigl(-(g\varpi)^{-1}\sigma(n)\bigr)\;A\Bigl(\overline\rho_{k_w,0}(a_\infty^{-1})\,\psi(a_f\eta)\Bigr)\cdot W_S(y_x),
```
where $`B_Y(E)`$ is the [rational Bessel subgroup](../definitions/grh_rat_bessel.md), $`i_Y`$ the inclusion of the definite factor, $`\psi_E`$ the [standard additive character](../definitions/grh_std_add_char.md) of $`\mathbb A_E`$, $`g=g_0g_1`$ the [product of the level primes](../definitions/grh_filling_g.md) and $`\varpi`$ the different generator of $`S`$ (so $`-(g\varpi)^{-1}\in E`$ is embedded diagonally), $`\sigma(n)`$ the [sum of the superdiagonal frame entries](../definitions/grh_simple_root_sum.md) of $`n`$ viewed in $`G_S(\mathbb A_E)`$, $`\overline\rho_{k_w,0}`$ the [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md), $`y_x`$ the frame coordinates of $`x_\infty`$, and the dot denotes the bilinear dot product without conjugation.

## Proof

**Notation and conventions.** For the filling Poincaré series, the inner sum runs over the chosen subgroup $`\Delta`$, here $`B_Y(E)`$, and is interpreted by item 17 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Two standard facts about such sums are used: reindexing along a bijection does not change the sum, and if $`F`$ is a family on a set $`B`$ whose support lies in the image of an injective map $`j\colon A\to B`$, then $`\sum_{b\in B}F(b)=\sum_{a\in A}F(j(a))`$. In both cases summability transfers together with the value.

The grading gives $`J=J_{e_Y,N}`$, and standard indexing gives $`e_Y=\Phi_{\mathfrak s}`$, the [Bessel index bijection](../definitions/grh_bessel_index_equiv.md). Under this bijection the middle string vector is $`z`$, so its diagonal entry is $`-N`$. The $`\kappa`$ block is the identity, and each remaining string vector pairs with its reverse, giving the identity pairings between $`e_a`$ and $`e_a^*`$. All other entries vanish. Thus $`J`$ equals the split Gram matrix $`J_N`$ of the filling form. Write
```math
\mathfrak a\colon G=G(E,\varepsilon)\to G_S(\mathbb A_E),\qquad \mathfrak a(q)=\xi\,q\,\xi^{-1}=M_V(q)
```
for the [change to rational coordinates](../definitions/grh_to_rat_coords.md), which is the [matrix in rational coordinates](../definitions/grh_rat_coord_matrix.md). It is a group isomorphism onto $`U(J_{\mathbb A})(\mathbb A_E)=G_S(\mathbb A_E)`$, and "$`n`$ viewed in $`G_S(\mathbb A_E)`$" in the statement means $`\mathfrak a(n)`$. For $`M\in G_S(\mathbb A_E)`$ write $`M_\infty`$ for its [normalized archimedean image](../definitions/grh_adelic_to_inf.md), $`(M_\infty)_v=d_v^{-1}M_vd_v`$ with $`d_v=\mathrm{diag}(\lambda_v)`$ the [basis scale matrix](../definitions/grh_basis_scale_gl.md). Write $`M_f=(B^{\mathrm{lat}})^{-1}M_{\mathrm{fin}}B^{\mathrm{lat}}`$ for its [finite image in the lattice basis](../definitions/grh_adelic_to_fin.md), where $`M_{\mathrm{fin}}`$ is the finite component. Both are group homomorphisms. The fit makes $`J`$ the Gram matrix of $`S`$, and $`\rho\colon G_S(E)\to\Gamma_V`$, $`\sigma\mapsto \xi^{-1}\iota(\sigma)\xi`$ is the [rational embedding](../definitions/grh_rat_embed.md), a group isomorphism onto $`\Gamma_V`$. Here $`\iota(\sigma)`$ applies the diagonal embedding $`\iota\colon E\to\mathbb A_E`$ entrywise. With $`p`$ the given sign frame, the frame coordinates are $`\Phi_\infty(h)_v=d_v^{-1}\xi_vh_vp^{-1}`$. In particular, $`y_x=\Phi_\infty(x_\infty)`$ has component $`(y_x)_v=d_v^{-1}\xi_v x_v p^{-1}`$. The finite frame change is $`\mathfrak f(k)=\iota_\kappa(\eta)^{-1}(B^{\mathrm{lat}})^{-1}\xi_f k \xi_f^{-1}B^{\mathrm{lat}}\iota_\kappa(\eta)`$. Here $`\iota_\kappa\colon G_f(E,\kappa)\to G^{\mathrm{lat}}_f`$ is the [inclusion in lattice coordinates](../definitions/grh_incl_h_fin.md), $`h\mapsto(B^{\mathrm{lat}})^{-1}D(h)B^{\mathrm{lat}}`$, and $`D(h)=\mathrm{diag}(I_\varrho,h,1,I_\varrho)`$ is the [block-diagonal embedding](../definitions/grh_to_bessel_h.md). For a family $`h=(h_v)_v`$ of unitary $`\kappa\times\kappa`$ matrices write $`D(h)=(D(h_v))_v\in\prod_vG_1`$. In the hypothesis on $`A`$, "$`hy`$" means $`D(h)y`$. In the statement, "$`h_c^{-1}\eta q_f\in K^{\mathrm{std}}`$ after the frame identification" means $`\mathfrak f^{-1}(h_c^{-1}\iota_\kappa(\eta))q_f\in K^{\mathrm{std}}`$. Here $`\mathfrak f\colon G_f\to G^{\mathrm{lat}}_f`$ is a group isomorphism: it is conjugation by $`\xi_f`$, which carries $`G_f`$ onto the finite adelic unitary group of the filling form, followed by the [change to the lattice basis](../definitions/grh_to_lat_basis.md) and conjugation by $`\iota_\kappa(\eta)^{-1}`$. The factor $`\beta_c(y)\in[0,\infty]`$ in $`W^{\mathrm{cut}}`$ is converted to a real number by item 18 of the [total-function conventions](../definitions/grh_formalization_conventions.md). For a class $`c`$ let $`r_c`$ be its chosen representative. Then $`h_c=\iota_\kappa(r_c)`$ by the [definition](../definitions/grh_filling_h.md) of $`h_c`$, and by definition of the column coordinates, $`c(\psi)_{(c,i)}=[A(\psi(r_c))]_i`$. Let $`K(g)\le G^{\mathrm{lat}}_f`$ be the principal level, $`\mathsf U(R)`$ the [Bessel unipotent subgroup](../definitions/grh_bessel_u.md) of $`G_S(R)`$, and $`\mathsf S(R)=Q_{\varrho+1}(R)`$ the Bessel subgroup for $`R=E,\mathbb A_E,\mathbb A_{E,f}`$. Let $`\mathsf U_f\le G^{\mathrm{lat}}_f`$ be the Bessel unipotent subgroup in lattice coordinates, and $`\mathsf U_c(g)`$ the [class unipotent group](../definitions/grh_class_unip.md).

**Step 0: routine facts.**

(a) *Rational elements.* For $`\sigma\in G_S(E)`$, $`\mathfrak a(\rho(\sigma))=\xi \xi^{-1}\iota(\sigma)\xi \xi^{-1}=\iota(\sigma)`$. Hence $`\mathfrak a(\rho(\sigma))_f=\sigma_f`$ and $`\mathfrak a(\rho(\sigma))_\infty=\sigma_\infty`$, by the definitions of the [finite image](../definitions/grh_rat_to_fin.md) and the [archimedean image](../definitions/grh_rat_to_inf.md).

(b) *Frame coordinates of a product.* For $`q,h\in G`$ and each $`v`$, the $`v`$-component of $`\mathfrak a(q)`$ is $`\xi_vq_v\xi_v^{-1}`$, because evaluation at $`v`$ is a ring homomorphism applied entrywise. Hence
```math
\Phi_\infty((qh)_\infty)_v=d_v^{-1}\xi_vq_vh_vp^{-1}=\bigl(d_v^{-1}\xi_vq_v\xi_v^{-1}d_v\bigr)\bigl(d_v^{-1}\xi_vh_vp^{-1}\bigr)=(\mathfrak a(q)_\infty)_v\,\Phi_\infty(h_\infty)_v,
```
that is, $`\Phi_\infty((qh)_\infty)=\mathfrak a(q)_\infty\Phi_\infty(h_\infty)`$.

(c) *Finite frame change.* Likewise $`(\mathfrak a(q))_{\mathrm{fin}}=\xi_fq_f\xi_f^{-1}`$, so $`\mathfrak f(q_f)=\iota_\kappa(\eta)^{-1}\mathfrak a(q)_f\,\iota_\kappa(\eta)`$, i.e. $`\iota_\kappa(\eta)\mathfrak f(q_f)=\mathfrak a(q)_f\,\iota_\kappa(\eta)`$.

(d) *Grades and levels.* Let $`\mathrm{gr}=\mathrm{gr}_Y`$ be the [integer grade](../definitions/grh_grade_of.md), $`t`$ the indicator of the $`X`$-indices as in the [Bessel subgroup](../definitions/grh_bessel_group.md) of $`Y`$, $`\ell`$ the [level](../definitions/grh_fi_level.md) and $`\mathrm{fl}`$ the [floor](../definitions/grh_floor_of.md). With $`e_Y=\Phi_{\mathfrak s}`$: $`\mathrm{gr}(k_{\mathrm{mid}})=0`$ for $`k\in\kappa`$; $`\mathrm{gr}(e_j)=2\varrho-2j`$; $`\mathrm{gr}(z)=0`$; $`\mathrm{gr}(e_i^*)=2\varrho-2(2\varrho-i)=2i-2\varrho`$. Since $`\ell(e_j)=j`$, $`\ell=\varrho`$ on the middle block and $`\ell(e_i^*)=2\varrho-i`$, we get $`\mathrm{gr}=2\varrho-2\ell`$ on all of $`I_{\mathrm{Bessel}}`$. So $`\mathrm{gr}(i)\le\mathrm{gr}(j)\iff\ell(i)\ge\ell(j)`$. Comparing with the definitions of the [unipotent subgroup](../definitions/grh_unipotent.md) $`N_Y`$ and of $`\mathsf U(\mathbb A_E)`$ gives
```math
q\in N_Y\iff\mathfrak a(q)\in\mathsf U(\mathbb A_E).
```
Next, $`t(k)\le\mathrm{gr}(k)`$ fails for $`k\in\kappa_{\mathrm{mid}}`$ (there $`t=1>0`$). For a string index it means $`\mathrm{gr}(k)\ge0`$, which holds exactly for $`k\in\{e_0,\dots,e_{\varrho-1},z\}`$ (as $`2i-2\varrho<0`$ for $`i<\varrho`$). On the other side, by [the membership criterion](grh_mem_unitri_group.md) for $`Q_l`$ with $`l=\varrho+1`$, $`M\in\mathsf S`$ iff $`M_{ij}=\delta_{ij}`$ whenever $`\ell(j)\le\ell(i)`$ and $`\max\{\mathrm{fl}(j),\ell(j)\}<\varrho+1`$ (the alternative $`\varrho+1<\varrho+1`$ is false). The latter holds exactly for $`j\in\{e_0,\dots,e_{\varrho-1},z\}`$: $`\mathrm{fl}=\varrho+1`$ on $`\kappa`$, and $`\ell(e_i^*)=2\varrho-i\ge\varrho+1`$. Hence both conditions say "$`M_{ik}=\delta_{ik}`$ for every frame index $`k`$ and every $`i`$ with $`\ell(i)\ge\ell(k)`$", and
```math
q\in B_Y\iff\mathfrak a(q)\in\mathsf S(\mathbb A_E).
```
Finally $`N_Y\subseteq B_Y`$, since the condition defining $`N_Y`$ is imposed for all pairs with $`\mathrm{gr}(i)\le\mathrm{gr}(k)`$.

(e) *Unitriangularity under entrywise maps.* A ring homomorphism applied entrywise maps a matrix with $`M_{ab}=\delta_{ab}`$ for $`\ell(a)\ge\ell(b)`$ to one with the same property. Hence $`u\in\mathsf U(E)`$ gives $`\iota(u)\in\mathsf U(\mathbb A_E)`$, and so $`\rho(u)\in N_Y`$ by (a) and (d). Moreover $`M\in\mathsf U(\mathbb A_E)`$ gives $`M_{\mathrm{fin}}\in\mathsf U(\mathbb A_{E,f})`$, hence $`M_f\in\mathsf U_f`$ by [the lattice basis change preserves the Bessel unipotent subgroup](grh_to_lat_basis_mem_bessel_u.md). In particular $`\mathfrak a(q)_f\in\mathsf U_f`$ for every $`q\in N_Y`$.

(f) *The definite factor.* For $`b\in G(E,1_\kappa)`$, [the rational-coordinate matrix](grh_rat_coord_matrix_incl_x.md) of $`i_Y(b)`$ is $`b\oplus_{e_Y,e_Y}I_{2\varrho+1}`$. Since $`\Phi_{\mathfrak s}`$ sends $`k\in\kappa`$ to $`k_{\mathrm{mid}}`$ and the string summand onto $`\{e_j\}\cup\{z\}\cup\{e_j^*\}`$, this matrix is $`D(b)`$, so $`\mathfrak a(i_Y(b))=D(b)`$. As $`d_v`$ is diagonal with entries $`1`$ on $`\kappa`$, and $`D(b_v)`$ differs from the identity only in the $`\kappa\times\kappa`$ block, $`d_v^{-1}D(b_v)d_v=D(b_v)`$. So $`\mathfrak a(i_Y(b))_\infty=D(b_\infty)`$. Also $`\mathfrak a(i_Y(b))_f=(B^{\mathrm{lat}})^{-1}D(b_f)B^{\mathrm{lat}}=\iota_\kappa(b_f)`$.

(g) *Rational definite elements.* Let $`\gamma\in U(I_\kappa)(E)`$ and let $`\gamma_{\mathbb A}=(\iota_\infty(\gamma),\iota_f(\gamma))\in G(E,1_\kappa)`$ be its diagonal image. By the [block-diagonal embedding](../definitions/grh_to_bessel_h.md) over $`E`$, $`D(\gamma)\in U(J_N)(E)=G_S(E)`$. By (f), $`i_Y(\gamma_{\mathbb A})=\xi^{-1}\iota(D(\gamma))\xi=\rho(D(\gamma))\in\Gamma_V`$. Also $`\mathfrak a(i_Y(\gamma_{\mathbb A}))=D(\iota(\gamma))`$ is the identity on every column outside $`\kappa_{\mathrm{mid}}`$, in particular on the frame columns, so it lies in $`\mathsf S(\mathbb A_E)`$ and $`i_Y(\gamma_{\mathbb A})\in B_Y`$ by (d). Hence $`i_Y(\gamma_{\mathbb A})\in B_Y(E)=\Gamma_V\cap B_Y`$ ([rational Bessel subgroup](../definitions/grh_rat_bessel.md)).

(h) *Left invariance.* For a subgroup $`\Delta`$, $`\gamma\in\Delta`$ and $`q\in G`$: $`\mathcal P_\Delta(\varphi)(\gamma q)=\sum_a\varphi(a)\sum_{\delta\in\Delta}W^{\mathrm{cut}}_a(\delta\gamma q)=\mathcal P_\Delta(\varphi)(q)`$, by reindexing each inner sum along the bijection $`\delta\mapsto\delta\gamma`$ of $`\Delta`$.

(i) *The character on $`E`$.* Since $`E`$ is totally complex, $`\psi_E`$ is the [standard character of the adele ring](../library/tate_fourier_analysis/definitions/lib_standard_additive_character_adeles.md) (definition of the [standard additive character](../definitions/grh_std_add_char.md)). It is trivial on the diagonal image of $`E`$ by item 1 of [self-duality of the adele ring](../library/tate_fourier_analysis/assets/lib_adele_ring_self_dual.md). So $`\psi_E(\iota(c))=1`$ for $`c\in E`$.

(j) *Transposes and the conjugate Weyl representation.* If $`h=(h_v)_v`$ is a family of unitary matrices, then $`h_v^{-1}=h_v^*=\overline{h_v}^{\mathsf T}`$, so $`\overline{h_v^{-1}}=h_v^{\mathsf T}`$. By the definitions of the [conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md) and the [Weyl representation](../definitions/grh_weyl_rep.md) with $`e=0`$ (the determinant factor is $`1`$), the matrix of $`\overline\rho_{k_w,0}(h^{-1})`$ is $`S_{k_w}((\overline{h_v^{-1}})_v)=S_{k_w}(h^{\mathsf T})`$. As $`\overline\rho_{k_w,0}`$ is a representation, $`S_{k_w}(h^{\mathsf T})S_{k_w}(h'^{\mathsf T})`$ is the matrix of $`\overline\rho_{k_w,0}(h^{-1}h'^{-1})`$.

**Step 0': three claims on the cut-off functions.** Recall the levels involved. $`K_0=G_f\cap\mathrm{GL}_{I_{\mathrm{Bessel}}}(\widehat{\mathcal O}_E)`$ is the integral subgroup of the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) $`G_f`$, and $`K^{\mathrm{std}}`$ is the [level](../definitions/grh_level_of_2.md) at the chosen places of $`S`$ with trivial residual group: the set of $`k\in K_0`$ whose reduction at every chosen place $`w`$ is $`1`$ in the [residue group](../definitions/grh_g_res.md). In the [finite adelic unitary group in lattice coordinates](../definitions/grh_filling_g_fin.md), the lattice stabilizer is $`K^{\mathrm{lat}}=G^{\mathrm{lat}}_f\cap\mathrm{GL}_{I_{\mathrm{Bessel}}}(\widehat{\mathcal O}_E)`$, and $`K(g)`$ is the set of $`M\in K^{\mathrm{lat}}`$ whose reduction at every chosen place $`w`$ is $`1`$. Here, for an invertible integral matrix $`M`$, its reduction $`\mathrm{red}_w(M)`$ applies the residue map $`\widehat{\mathcal O}_E\to \mathbf{k}_w`$ entrywise, where $`\mathbf{k}_w`$ is the residue field at $`w`$. Since that map is a ring homomorphism, $`\mathrm{red}_w`$ is a group homomorphism on $`\mathrm{GL}_{I_{\mathrm{Bessel}}}(\widehat{\mathcal O}_E)`$.

*Claim A (the finite frame change on the levels).* For every $`k\in G_f`$, $`k\in K^{\mathrm{std}}\iff\mathfrak f(k)\in K(g)`$.

*Proof of Claim A.* By the fit, $`\xi_f=u\,D(\eta)\,B^{\mathrm{lat}}\,k_1`$, where $`u\in\mathbb A_{E,f}^\times`$ acts as a scalar, $`B^{\mathrm{lat}}`$ is the [lattice basis](../definitions/grh_lat_basis.md), and $`k_1\in\mathrm{GL}_{I_{\mathrm{Bessel}}}(\widehat{\mathcal O}_E)`$ has $`\mathrm{red}_w(k_1)=1`$ at every chosen place $`w`$. Since $`\iota_\kappa(\eta)=(B^{\mathrm{lat}})^{-1}D(\eta)B^{\mathrm{lat}}`$, we get $`(B^{\mathrm{lat}})^{-1}\xi_f=u\,\iota_\kappa(\eta)\,k_1`$. As the scalar $`u`$ commutes with every matrix,
```math
\mathfrak f(k)=\iota_\kappa(\eta)^{-1}\bigl(u\,\iota_\kappa(\eta)k_1\bigr)\,k\,\bigl(u\,\iota_\kappa(\eta)k_1\bigr)^{-1}\iota_\kappa(\eta)=k_1\,k\,k_1^{-1}.
```
Now $`k\in G_f`$ and $`\mathfrak f(k)\in G^{\mathrm{lat}}_f`$ hold automatically. Since $`k_1`$ and $`k_1^{-1}`$ are integral, $`k`$ is an invertible integral matrix if and only if $`k_1kk_1^{-1}`$ is. So $`k\in K_0\iff\mathfrak f(k)\in K^{\mathrm{lat}}`$. For such $`k`$ and every chosen place $`w`$, $`\mathrm{red}_w(k_1kk_1^{-1})=\mathrm{red}_w(k_1)\mathrm{red}_w(k)\mathrm{red}_w(k_1)^{-1}=\mathrm{red}_w(k)`$. Hence the reduction conditions defining $`K^{\mathrm{std}}`$ and $`K(g)`$, which run over the same chosen places, agree. $`\square`$

*Claim B (the cut-off function at a rational translate).* Let $`(c,i)\in\mathcal C_S\times I_S`$, $`q\in G`$ and $`\sigma\in G_S(E)`$, and put $`y=\sigma_\infty\Phi_\infty(q_\infty)`$. Then $`W^{\mathrm{cut}}_{(c,i)}(\rho(\sigma)q)=\beta_c(y)\,W_S(y)_i`$ if $`h_c^{-1}\sigma_f\iota_\kappa(\eta)\mathfrak f(q_f)\in K(g)`$, and $`W^{\mathrm{cut}}_{(c,i)}(\rho(\sigma)q)=0`$ otherwise.

*Proof of Claim B.* By Step 0(b) and (a), $`\Phi_\infty((\rho(\sigma)q)_\infty)=\mathfrak a(\rho(\sigma))_\infty\Phi_\infty(q_\infty)=\sigma_\infty\Phi_\infty(q_\infty)=y`$. By Claim A, the condition $`\mathfrak f^{-1}(h_c^{-1}\iota_\kappa(\eta))\,(\rho(\sigma)q)_f\in K^{\mathrm{std}}`$ in the definition of $`W^{\mathrm{cut}}_{(c,i)}`$ is equivalent to
```math
\mathfrak f\bigl(\mathfrak f^{-1}(h_c^{-1}\iota_\kappa(\eta))\,\rho(\sigma)_f\,q_f\bigr)=h_c^{-1}\,\iota_\kappa(\eta)\mathfrak f(\rho(\sigma)_f)\,\mathfrak f(q_f)\in K(g),
```
because $`\mathfrak f`$ is a homomorphism. By Step 0(c) and (a), $`\iota_\kappa(\eta)\mathfrak f(\rho(\sigma)_f)=\mathfrak a(\rho(\sigma))_f\,\iota_\kappa(\eta)=\sigma_f\,\iota_\kappa(\eta)`$. So the condition reads $`h_c^{-1}\sigma_f\iota_\kappa(\eta)\mathfrak f(q_f)\in K(g)`$. $`\square`$

*Claim C (summation over the class unipotent group).* Let $`c\in\mathcal C_S`$, $`i\in I_S`$, and let $`q\in G`$ satisfy $`h_c^{-1}\iota_\kappa(\eta)\mathfrak f(q_f)\in K(g)`$. Then
```math
\sum_{\sigma\in\mathsf U_c(g)}W^{\mathrm{cut}}_{(c,i)}(\rho(\sigma)q)=W_S(\Phi_\infty(q_\infty))_i .
```

*Proof of Claim C.* Put $`y=\Phi_\infty(q_\infty)`$ and let $`\sigma\in\mathsf U_c(g)`$. By the definition of the [class unipotent group](../definitions/grh_class_unip.md), $`h_c^{-1}\sigma_fh_c\in K(g)`$. Hence
```math
h_c^{-1}\sigma_f\iota_\kappa(\eta)\mathfrak f(q_f)=\bigl(h_c^{-1}\sigma_fh_c\bigr)\bigl(h_c^{-1}\iota_\kappa(\eta)\mathfrak f(q_f)\bigr)\in K(g).
```
So Claim B gives $`W^{\mathrm{cut}}_{(c,i)}(\rho(\sigma)q)=\beta_c(\sigma_\infty y)\,W_S(\sigma_\infty y)_i`$. By [invariance of the Bessel function under the class unipotent group](grh_bessel_fn_mul_of_mem_class_unip.md) (full side), $`W_S(\sigma_\infty y)=W_S(y)`$. So the family is $`\sigma\mapsto\beta_c(\sigma_\infty y)\,W_S(y)_i`$. $`E`$ is [stably unramified](../definitions/grh_stably_unram.md), since this is part of the [Weil datum](../definitions/grh_weil_data.md), and $`S`$ is admissible. So [the class cutoffs sum to one](grh_tsum_class_cutoff_eq_one.md) gives $`\sum_{\sigma\in\mathsf U_c(g)}\beta_c(\sigma_\infty y)=1`$ in $`[0,\infty]`$. Every term is then at most $`1`$, hence finite and equal to its real reading. A family of finite nonnegative terms whose sum in $`[0,\infty]`$ is finite is summable in $`\mathbb R`$ with the same sum. So the real family $`\sigma\mapsto\beta_c(\sigma_\infty y)`$ is summable with sum $`1`$. Multiplying by the constant $`W_S(y)_i`$ gives a summable family with sum $`W_S(y)_i`$. $`\square`$

**Step 1: decompositions.** Put $`m=a_f\eta\in G_f(E,\kappa)`$, and let $`d\in\mathcal C_S`$ be the double coset of $`m`$. Since $`r_d`$ represents $`d`$, $`\Gamma_fr_dK_c=\Gamma_fmK_c`$. So there are $`\gamma_0\in U(I_\kappa)(E)`$ and $`k\in K_c`$ with
```math
m=\iota_f(\gamma_0)\,r_d\,k. \qquad\text{(1.1)}
```
By Step 0(d),(e), $`\mathfrak a(n)\in\mathsf U(\mathbb A_E)`$ and $`\mathfrak a(n)_f\in\mathsf U_f`$. By [Bessel unipotent approximation](grh_exists_bessel_u_approx.md) with $`x=\mathfrak a(n)_f`$ and $`y=\iota_\kappa(m)`$, there is $`u\in\mathsf U(E)`$ with
```math
\iota_\kappa(m)^{-1}\bigl(\mathfrak a(n)_f^{-1}u_f\bigr)\iota_\kappa(m)\in K(g). \qquad\text{(1.2)}
```
Since $`\psi`$ is an [algebraic form](../definitions/grh_alg_form.md) of weight $`(k_w,0)`$ fixed by right translation under $`K_c`$, (1.1) gives
```math
\psi(m)=\psi(\iota_f(\gamma_0)r_d)=\overline\rho_{k_w,0}(\iota_\infty(\gamma_0))\,\psi(r_d). \qquad\text{(1.3)}
```

**Step 2: the normal form at well-placed points.** *Claim:* if $`q\in G`$ satisfies $`h_d^{-1}\iota_\kappa(\eta)\mathfrak f(q_f)\in K(g)`$, then
```math
\mathcal P_{B_Y(E)}(c(\psi))(q)=A(\psi(r_d))\cdot W_S(\Phi_\infty(q_\infty)).
```
First we show the following. Let $`\gamma\in B_Y(E)`$ and $`(c,i)`$ satisfy $`W^{\mathrm{cut}}_{(c,i)}(\gamma q)\ne0`$. Then $`c=d`$ and $`\gamma=\rho(\sigma)`$ for some $`\sigma\in\mathsf U_d(g)`$. Indeed, $`\gamma\in\Gamma_V`$, so $`\gamma=\rho(\sigma)`$ with $`\sigma\in G_S(E)`$. By Claim B the nonvanishing forces $`h_c^{-1}\sigma_f\iota_\kappa(\eta)\mathfrak f(q_f)\in K(g)`$. Multiplying on the right by the inverse of the hypothesis element gives
```math
h_c^{-1}\sigma_f\iota_\kappa(\eta)\mathfrak f(q_f)\bigl(h_d^{-1}\iota_\kappa(\eta)\mathfrak f(q_f)\bigr)^{-1}=h_c^{-1}\sigma_fh_d\in K(g).
```
As $`\gamma\in B_Y`$, Step 0(d) and (a) give $`\iota(\sigma)=\mathfrak a(\gamma)\in\mathsf S(\mathbb A_E)`$. The diagonal embedding $`\iota`$ is injective, so the defining entry conditions hold for $`\sigma`$ itself, and $`\sigma\in\mathsf S(E)`$. Then [the Bessel-subgroup criterion](grh_eq_and_mem_class_unip_of_bessel_s.md), which uses that $`S`$ is admissible, gives $`c=d`$ and $`\sigma\in\mathsf U_d(g)`$.

Now compute. For $`c\ne d`$, every term of $`\gamma\mapsto W^{\mathrm{cut}}_{(c,i)}(\gamma q)`$ on $`B_Y(E)`$ vanishes, so the inner sum is $`0`$. For $`c=d`$, the map $`j\colon\mathsf U_d(g)\to B_Y(E)`$, $`\sigma\mapsto\rho(\sigma)`$ is well defined: $`\rho(\sigma)\in\Gamma_V`$, and $`\rho(\sigma)\in N_Y\subseteq B_Y`$ by Step 0(e),(d) since $`\mathsf U_d(g)\subseteq\mathsf U(E)`$. It is injective because $`\rho`$ is, and the support of the family lies in its image. Hence
```math
\sum_{\gamma\in B_Y(E)}W^{\mathrm{cut}}_{(d,i)}(\gamma q)=\sum_{\sigma\in\mathsf U_d(g)}W^{\mathrm{cut}}_{(d,i)}(\rho(\sigma)q)=W_S(\Phi_\infty(q_\infty))_i,
```
the last equality by Claim C with $`c=d`$, which applies because of the hypothesis on $`q`$. Therefore
```math
\mathcal P_{B_Y(E)}(c(\psi))(q)=\sum_{i\in I_S}c(\psi)_{(d,i)}W_S(\Phi_\infty(q_\infty))_i=\sum_i[A(\psi(r_d))]_iW_S(\Phi_\infty(q_\infty))_i=A(\psi(r_d))\cdot W_S(\Phi_\infty(q_\infty)).
```

**Step 3: translating the point.** By Step 0(e), $`\rho(u^{-1})\in N_Y\subseteq B_Y`$, and $`\rho(u^{-1})\in\Gamma_V`$, so $`\rho(u^{-1})\in B_Y(E)`$. Let $`\theta=i_Y((\gamma_0^{-1})_{\mathbb A})`$, which lies in $`B_Y(E)`$ by Step 0(g). Applying Step 0(h) twice,
```math
\mathcal P_{B_Y(E)}(c(\psi))(n\,i_Y(a)\,x)=\mathcal P_{B_Y(E)}(c(\psi))(g'),\qquad g'=\theta\,\rho(u^{-1})\,n\,i_Y(a)\,x.
```
Put $`\zeta=\mathfrak a(\rho(u^{-1})n)=\iota(u^{-1})\,\mathfrak a(n)`$, using Step 0(a). By Step 0(e) and closure of $`N_Y`$ under products, $`\rho(u^{-1})n\in N_Y`$. Hence $`\zeta\in\mathsf U(\mathbb A_E)`$ and $`\zeta_f=u_f^{-1}\mathfrak a(n)_f\in\mathsf U_f`$.

**Step 4: $`g'`$ satisfies the hypothesis of Step 2.** By Step 0(c), (a) and (f), and since $`\mathfrak a`$ and $`M\mapsto M_f`$ are homomorphisms,
```math
\iota_\kappa(\eta)\mathfrak f(g'_f)=\mathfrak a(g')_f\,\iota_\kappa(\eta)=\iota_\kappa(\iota_f(\gamma_0)^{-1})\,u_f^{-1}\,\mathfrak a(n)_f\,\iota_\kappa(a_f)\,\mathfrak a(x)_f\,\iota_\kappa(\eta),
```
and $`\mathfrak a(x)_f\iota_\kappa(\eta)=\iota_\kappa(\eta)\mathfrak f(x_f)`$, again by Step 0(c). From (1.1), $`r_d^{-1}\iota_f(\gamma_0)^{-1}=(\iota_f(\gamma_0)r_d)^{-1}=(mk^{-1})^{-1}=k\,m^{-1}`$. Since $`h_d=\iota_\kappa(r_d)`$ and $`\iota_\kappa`$ is a homomorphism,
```math
h_d^{-1}\iota_\kappa(\eta)\mathfrak f(g'_f)=\iota_\kappa(k)\cdot\Bigl(\iota_\kappa(m)^{-1}u_f^{-1}\mathfrak a(n)_f\iota_\kappa(m)\Bigr)\cdot\mathfrak f(x_f).
```
The three factors lie in $`K(g)`$. The first: $`k\in K_c`$, and admissibility (condition 1 of the [definition](../definitions/grh_filling_is_admissible.md)) gives $`K_c=\iota_\kappa^{-1}(K(g))`$. The second is the inverse of the element in (1.2). The third: $`x_f\in K^{\mathrm{std}}`$, so Claim A gives $`\mathfrak f(x_f)\in K(g)`$. Hence the product lies in $`K(g)`$, and Step 2 gives
```math
\mathcal P_{B_Y(E)}(c(\psi))(g')=A(\psi(r_d))\cdot W_S(\Phi_\infty(g'_\infty)).\qquad\text{(4.1)}
```

**Step 5: the archimedean computation.** By Step 0(b) applied three times, then (a) and (f),
```math
\Phi_\infty(g'_\infty)=\mathfrak a(\theta)_\infty\,\zeta_\infty\,\mathfrak a(i_Y(a))_\infty\,y_x=D(\iota_\infty(\gamma_0)^{-1})\,\zeta_\infty\,D(a_\infty)\,y_x .
```
Apply the defining property of $`A`$ with $`h=\iota_\infty(\gamma_0)^{-1}`$. Then apply [the Bessel function under a unipotent translate](grh_bessel_fn_adelic_to_inf_mul.md) (full side) to $`\zeta\in\mathsf U(\mathbb A_E)`$, using bilinearity of the dot product. Then apply the property of $`A`$ again with $`h=a_\infty`$. This gives
```math
A(\psi(r_d))\cdot W_S(\Phi_\infty(g'_\infty))
=\frac{\psi_E\bigl(\iota(-(g\varpi)^{-1})\sigma(\zeta)\bigr)}{\chi_S(\zeta_f)}\;A\Bigl(S_{k_w}(a_\infty^{\mathsf T})\,S_{k_w}\bigl((\iota_\infty(\gamma_0)^{-1})^{\mathsf T}\bigr)\psi(r_d)\Bigr)\cdot W_S(y_x),
```
where $`\chi_S`$ is the [unipotent character](../definitions/grh_unipotent_char.md). By Step 0(j), the composite of the two Schur matrices is the matrix of $`\overline\rho_{k_w,0}(a_\infty^{-1}\,\iota_\infty(\gamma_0))`$. By (1.3), applied to $`\psi(r_d)`$ this gives $`\overline\rho_{k_w,0}(a_\infty^{-1})\psi(m)=\overline\rho_{k_w,0}(a_\infty^{-1})\psi(a_f\eta)`$.

**Step 6: the scalar.** *Denominator.* We have $`1,\zeta_f\in\mathsf U_f`$ (Step 3), and $`1^{-1}\bigl(\iota_\kappa(m)^{-1}\zeta_f\iota_\kappa(m)\bigr)=\iota_\kappa(m)^{-1}u_f^{-1}\mathfrak a(n)_f\iota_\kappa(m)\in K(g)`$ as in Step 4. So [constancy of the unipotent character on principal-level cosets](grh_unipotent_char_eq_of_mem_principal_level.md) gives $`\chi_S(\zeta_f)=\chi_S(1)`$. Since the identity matrix has zero superdiagonal frame entries, $`\chi_S(1)=\psi_S(0)=1`$ ([self-dual character](../definitions/grh_self_dual_char.md)).

*Numerator.* $`\iota(u^{-1})`$ and $`\mathfrak a(n)`$ lie in $`\mathsf U(\mathbb A_E)`$, hence in $`\mathsf S(\mathbb A_E)=Q_{\varrho+1}`$ by [unipotent elements lie](grh_mem_unitri_group_of_mem_bessel_u.md) in $`Q_l`$. By [additivity of the simple-root sum](grh_simple_root_sum_mul.md), $`\sigma(\zeta)=\sigma(\iota(u^{-1}))+\sigma(\mathfrak a(n))=\iota(\sigma(u^{-1}))+\sigma(\mathfrak a(n))`$, the last step because $`\iota`$ is additive and applied entrywise. Using the character law of $`\psi_E`$ and Step 0(i) with $`c=-(g\varpi)^{-1}\sigma(u^{-1})\in E`$,
```math
\psi_E\bigl(\iota(-(g\varpi)^{-1})\sigma(\zeta)\bigr)=\psi_E\bigl(\iota(-(g\varpi)^{-1}\sigma(u^{-1}))\bigr)\,\psi_E\bigl(\iota(-(g\varpi)^{-1})\sigma(\mathfrak a(n))\bigr)=\psi_E\bigl(-(g\varpi)^{-1}\sigma(n)\bigr).
```

**Conclusion.** Combining Step 3, (4.1), Step 5 and Step 6,
```math
\mathcal P_{B_Y(E)}\bigl(c(\psi)\bigr)\bigl(n\,i_Y(a)\,x\bigr)=\psi_E\bigl(-(g\varpi)^{-1}\sigma(n)\bigr)\;A\Bigl(\overline\rho_{k_w,0}(a_\infty^{-1})\,\psi(a_f\eta)\Bigr)\cdot W_S(y_x).
```
$`\blacksquare`$

## Formalization

```lean
lemma Filling.Fits.poincare_bessel_normal_form ψ [S.IsAdmissible] {n} (hn :
  n ∈ Y.unipotent) a {x} (hx : x.2 ∈ S.stdPrincipalLevel) :
  h.poincare (h.columnCoords ψ) Y.ratBessel (n * (Y.inclX a * x)) = stdAddChar E
  (toAdele (-(S.g * S.ϖ : E)⁻¹) * simpleRootSum (h.adelicEquiv n)) * h.weylBesselEquiv.1
  (conjWeylRep _ 0 a.1⁻¹ (ψ.1.1 (a.2 * η))) ⬝ᵥ S.besselFn (h.realHomeo x.1) :=
```
