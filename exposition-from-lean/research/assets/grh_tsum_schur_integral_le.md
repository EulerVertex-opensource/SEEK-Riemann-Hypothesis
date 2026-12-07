---
type: lemma
title: "Schur integral bound on a level-$`j`$ unipotent double coset"
status: draft
source:
  kind: note
depends_on: [grh_of_size_bounds, grh_det_submatrix_real_frame_gram_rat_to_inf, grh_lintegral_box_cutoff_le_of_average, grh_rat_to_inf_mem_bessel_u0, grh_terms_of_class_spec, grh_one_le_x_rows_index_and_saturation_index, grh_frame_gram_term_position, grh_exists_kernel_frame_volume_le, grh_frame_vector_sub_eq_sum, grh_pow_le_tail_scale, grh_mem_bessel_u0_iff_unipotent_of, grh_frame_x0_part_unipotent_of_inv_mul, grh_basis_scale_bessel_frame, grh_is_integral_frame_products, grh_unipotent_of_mem_bessel_u0, grh_real_frame_gram_rat_to_inf, grh_rat_to_inf_apply, grh_tsum_class_cutoff_box_le, grh_col_eq_zero_of_norm_lt_one, grh_gap_exists_frame_image_to_rows_eq_add, grh_is_box_partition_epsilon, grh_exists_cutoff_class_unip, grh_continuous_bessel_size]
uses_definitions: [grh_class_unip0, grh_schur_integral, grh_unip_covolume, grh_bessel_coord, grh_tail_scale, grh_filling_g, grh_x_rows_index, grh_term_position, grh_minor_norm, grh_frame_products, grh_basis_scale, grh_unipotent_of, grh_schur_weight, grh_g_idele, grh_frame_x0_part, grh_rat_to_inf, grh_box_cutoff, grh_filling_is_admissible, grh_filling_classes, grh_g_res, grh_terms_over, grh_rat_to_fin, grh_filling_has_level, grh_frame_volume, grh_boxed_points, grh_filling_kappa, grh_real_frame_gram, grh_frame_middle, grh_bessel_size, grh_class_cutoff, grh_frame_vector, grh_class_unip, grh_incl_matrix, grh_num_inf_places, grh_formalization_conventions, grh_bessel_fn]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.tsum_schurIntegral_le"
  module: "New.Filling.ThinClasses"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/ThinClasses.lean"
  lines: "48-123"
  statement_hash: "fd95eb84372a"
  proof_hash: "b31ce8b5f54a"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_v`$ inducing each infinite place $`v`$. Assume that $`E`$ contains a primitive $`5040`$th root of unity. Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a filling of shape $`\mathfrak s`$ over $`E`$ that is [admissible](../definitions/grh_filling_is_admissible.md). Write $`k=|\kappa|`$, $`n=\rho+1`$, and $`f=|V_E^\infty|`$ for the number of infinite places of $`E`$.

Take $`j\in\{0,\ldots,\rho+1\}`$, $`c\in\mathcal C_S`$, $`s\in\mathsf G_S`$, $`c'\in\mathcal C_S`$, and $`\gamma\in G_S(E)`$. Here $`\mathcal C_S`$ is the [double-coset class set](../definitions/grh_filling_classes.md) of the standard definite unitary group on $`X_0`$ at the column level. The [group](../definitions/grh_g_res.md) $`\mathsf G_S`$ is the product, over the two level-prime indices and their chosen finite places, of the general linear groups on the full basis over the corresponding residue fields. The group $`G_S(E)`$ is the unitary group over $`E`$ of the form with $`\rho`$ hyperbolic pairs, the identity on $`X_0`$, and value $`-N`$ on $`z`$, where $`N`$ is the prime of $`S`$.

Assume first that $`\gamma\in\mathcal T(c,s,c')`$ is a [term](../definitions/grh_terms_over.md) over $`(c,s,c')`$. Thus its [position](../definitions/grh_term_position.md) $`P=\mathrm{pos}_S(c,c',\gamma)=h_c^{-1}\gamma_fh_{c'}`$ belongs to the finite adelic lattice stabilizer $`K^{\mathrm{lat}}`$ and has reduction $`s`$, where $`\gamma\mapsto\gamma_f`$ is the [finite adelic image in the lattice basis](../definitions/grh_rat_to_fin.md). Assume also that $`\gamma`$ [has level](../definitions/grh_filling_has_level.md) $`j`$. In detail, write the frame as $`(f_0,\ldots,f_\rho)=(e_0,\ldots,e_{\rho-1},z)`$, let $`Z(\gamma)`$ be the matrix of [Hermitian products between the frame and its image](../definitions/grh_frame_products.md) under $`\gamma`$, and let $`d_a`$ be its leading principal minor of order $`a`$, with $`d_0=1`$. There is a single $`\lambda\in E`$ with $`\lambda\bar\lambda=1`$ such that for every frame index $`a\ge j`$ there are coefficients $`x_t,y_t\in E`$ for $`0\le t\le a`$ satisfying $`x_a=\lambda`$, $`y_a=1`$, and $`\sum_{t=0}^a x_tf_t=\sum_{t=0}^a y_t\gamma f_t`$. In addition, $`d_j\ne0`$, and $`\rho< j`$ if and only if $`d_n\bar d_n-N^2d_\rho\bar d_\rho\ne0`$.

For a class $`a`$, let $`H_a=\mathsf U^0_a(g)`$ be the [frame-fixing class unipotent group](../definitions/grh_class_unip0.md). This is the group of rational Bessel unipotent elements that fix every frame vector and whose finite adelic image, conjugated by $`h_a^{-1}`$, belongs to the principal congruence subgroup $`K(g)`$. Let $`b`$ be the scale of $`S`$, $`g=q_0q_1`$ the product of its level primes, $`\tau=\tau_S=b^{kf/4}`$ the [tail scale](../definitions/grh_tail_scale.md), with real exponent, and $`\nu=d_{\mathrm{unip}}(S)`$ the [unipotent covolume](../definitions/grh_unip_covolume.md). Let $`B=|I_S|`$ be the number of [tuples](../definitions/grh_bessel_coord.md) choosing one Bessel-system coordinate at each infinite place. Put $`m=\min(\rho,j)`$ and

```math
D=m_j(\gamma)=\frac{|\mathrm{Norm}_{E/\mathbb Q}(d_j)|}{N^{2\max(j-\rho,0)f}},\qquad i=i_j(P),
```

the [normalized minor norm](../definitions/grh_minor_norm.md) and the [row-span index](../definitions/grh_x_rows_index.md). The index $`i`$ is the additive index of the $`\widehat{\mathcal O}_E`$-span of the conjugates of the first $`m`$ rows of the frame Gram matrix of $`P`$ in the corresponding span of its first $`\rho`$ rows, with value zero for infinite index. Then, in $`[0,\infty]`$, the [Schur integrals](../definitions/grh_schur_integral.md) satisfy

```math
\sum_{\delta\in H_c\gamma H_{c'}} I^{\mathrm{Sch}}_{c,c'}(\delta)
\le \max\!\left(\nu B\,\tau^2\bigl((b^4g)^{-1}\bigr)^{mkf}\left(\frac{i}{\sqrt D}\right)^{k+1},0\right).
```

The sum is the extended nonnegative sum indexed by the elements of the double coset, and the right side is viewed in $`[0,\infty]`$.

## Proof

Write $`\delta_\infty=(\delta_v)_v`$ for the [rescaled archimedean image](../definitions/grh_rat_to_inf.md) of $`\delta`$. Let $`A=H_c\gamma H_{c'}`$, let $`\Delta=\Delta_{\mathrm{fr}}`$ be the [frame volume](../definitions/grh_frame_volume.md), and write $`\beta_a^0`$ for the [class cutoff restricted](../definitions/grh_box_cutoff.md) to the [boxed points](../definitions/grh_boxed_points.md) $`G_\infty^{\mathrm{box}}`$ and extended by zero. For $`\delta\in A`$ set

```math
w_\delta(y)=\beta_{c'}^0(\delta_\infty^{-1}y)\prod_v\max\!\left(\left(\frac{\Delta(y_v)}{\Delta(\delta_v^{-1}y_v)}\right)^{k+n},0\right),\qquad F(y)=\sum_{\delta\in A}w_\delta(y).
```

These are the [Schur weights](../definitions/grh_schur_weight.md) $`w_\delta=\mathsf w^{\mathrm{Sch}}_{c',\delta}`$, using item 2 of the [total-function conventions](../definitions/grh_formalization_conventions.md) for the volume ratio. Admissibility and the primitive $`5040`$th root hypothesis give a [measurable chosen box partition](grh_is_box_partition_epsilon.md) for each of $`c`$ and $`c'`$. For each class $`a\in\{c,c'\}`$, the chosen [counting cutoff](grh_exists_cutoff_class_unip.md) is measurable because $`H_a`$ is a subgroup of the [class unipotent group](../definitions/grh_class_unip.md) $`\mathsf U_a(g)`$. Their product $`\beta_a`$ is measurable. The boxed set is closed because its defining bounds are closed sublevel conditions on the inverse-frame norms and the Bessel size, which are continuous by [parts 1 and 3 of the continuity lemma](grh_continuous_bessel_size.md). Thus both boxed cutoffs, obtained by multiplying by the indicator of this Borel set, are measurable.

Left translation by $`\delta_\infty^{-1}`$ is continuous. The frame volume is continuous by its determinant formula, and the ratio with the totalized division above is Borel. Hence each $`w_\delta`$ is measurable, as is $`F`$, since $`A`$ is a subset of a countable rational matrix group. The [cut Bessel maps](../definitions/grh_bessel_fn.md) are continuous, so each Schur integrand is measurable and its lower integral equals its nonnegative Lebesgue integral. Tonelli's theorem for the countable sum then gives

```math
\int \beta_c^0(y)\prod_v\|W_v^{\mathrm{cut}}(y_v)\|^2 F(y)\,dy
```

with the specified product of archimedean measures. For $`t\in H_c`$, the map $`\delta\mapsto t\delta`$ permutes $`A`$. The homomorphism $`\delta\mapsto\delta_\infty`$ sends $`t`$ into the frame-fixing unipotent subgroup at every place, since [archimedean specialization preserves the frame-fixing Bessel subgroup](grh_rat_to_inf_mem_bessel_u0.md). Left translation by an element of that subgroup leaves the inverse-translated frame vectors unchanged, so the determinant formula for the frame volume gives $`\Delta(t_vy_v)=\Delta(y_v)`$, and $`(t\delta)_\infty^{-1}t_\infty y=\delta_\infty^{-1}y`$. It follows that $`w_{t\delta}(t_\infty y)=w_\delta(y)`$ and $`F(t_\infty y)=F(y)`$.

Let $`I=\{0,\ldots,m-1\}`$ and let $`E_j`$ and $`E_\rho`$ be the inclusion matrices from $`I`$ into the first $`j`$ frame indices and into the $`\rho`$ isotropic indices, respectively. Let $`\kappa_v`$ be the [real scalar](../definitions/grh_filling_kappa.md) at $`v`$ and write $`\sigma_{v,a}=\lambda_v(f_a)=\kappa_v^{\rho-a}/\sqrt N`$ for the [normalized basis scale](../definitions/grh_basis_scale.md). Put $`\theta=b^{6n+2}`$, let $`Z_v=Z_{\mathfrak s}(\gamma_v)`$ be the [Gram matrix of the frame and its translate](../definitions/grh_real_frame_gram.md), and write $`Z_{v,j}`$ for its leading $`j\times j`$ block. By the [determinant scaling for frame Gram submatrices at an infinite place](grh_det_submatrix_real_frame_gram_rat_to_inf.md),

```math
\det Z_{v,j}=\left(\prod_{a< j}\sigma_{v,a}^2\right)\Phi_v(d_j)\ne0.
```

Here $`d_j\ne0`$ by the level hypothesis, $`N>0`$, and $`|\kappa_v|\ge1`$ by admissibility. On the product of the spaces $`\mathrm{Mat}_{\kappa,I}(\mathbb C)`$ over the infinite places, use entrywise product Lebesgue measure. Let $`X`$ be the open unit ball for the maximum of the entry moduli. Define

```math
R_v=\mathrm{diag}_{a\in I}\left(\frac{\pi g}{b\sigma_{v,a}}\right),\qquad t(x)_v=u\bigl(E_\rho(x_vR_v)^*,0\bigr),
```

where $`*`$ denotes conjugate transpose and $`u(\cdot,\cdot)`$ is the [unipotent isometry with the given matrix coordinates](../definitions/grh_unipotent_of.md). The [size bounds for a filling datum](grh_of_size_bounds.md) give $`b,g>0`$, so each $`R_v`$ is invertible. The map $`t`$ is measurable by continuity of $`(a,b')\mapsto u(a,b')`$, and [the parameterized unipotent isometry belongs to the Bessel frame stabilizer](grh_unipotent_of_mem_bessel_u0.md), which places the values of $`t`$ in the product of the frame-fixing unipotent subgroups. The ball $`X`$ is a product of $`kmf`$ complex unit disks and has volume $`\pi^{kmf}\ge1`$. If $`m=0`$, the space is a singleton of mass one, and the empty determinants equal one. The ambient Lebesgue measure is s-finite, and the invariance and measurability just proved allow us to apply the [averaging bound for the box-cutoff Bessel integral](grh_lintegral_box_cutoff_le_of_average.md). It suffices to bound

```math
\int_X F(\omega t(x)y)
\,dx
```

uniformly for tuples $`\omega`$ in the product of the frame-fixing unipotent subgroups and for $`y\in G_\infty^{\mathrm{box}}`$. The averaging bound multiplies this uniform bound by $`\nu B`$, since the size bounds give $`\nu>0`$.

Fix $`\omega`$ and $`y`$ as above, and write $`P_p=\mathrm{pos}_S(c,c',p)`$ for $`p\in A`$. In the finite adelic frame-coordinate module, let $`M_m\subseteq M_\rho`$ be the column lattices generated by the conjugate transposes of the first $`m`$ and first $`\rho`$ rows, respectively, of the frame Gram matrix of $`P`$. By [level, frame products, and reduction in a frame-fixing unipotent double coset](grh_terms_of_class_spec.md), every $`p\in A`$ has level $`j`$, satisfies $`Z(p)=Z(\gamma)`$, and belongs to $`\mathcal T(c,s,c')`$. Let $`\mathbf f`$ be the matrix whose columns are the standard coordinate vectors indexed by the frame, in frame order. The same result places each column of $`((P_p\mathbf f)_{\mathrm{mid}}-(P\mathbf f)_{\mathrm{mid}})^*`$ in $`gM_\rho`$, where $`(\cdot\mathbf f)_{\mathrm{mid}}`$ denotes the [middle coordinates of the frame image](../definitions/grh_frame_middle.md). There are $`k+1`$ columns, one for each middle basis index. Multiplication by the finite idele $`g`$ identifies $`M_\rho/M_m`$ with $`gM_\rho/gM_m`$. This quotient has $`i`$ elements, since the [positivity of the row index](grh_one_le_x_rows_index_and_saturation_index.md) gives $`i\ge1`$ and the index uses natural-number cardinality by item 13 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Apply the bound on the total weight from colouring by quotient classes to the tuple of column classes modulo $`gM_m`$, with weights $`\int_X w_p(\omega t(x)y)\,dx`$. For fixed $`\omega,y`$, the map $`x\mapsto\omega t(x)y`$ is measurable, so Tonelli expresses the average as the sum of these weights. There are at most $`i^{k+1}`$ tuples of column classes. Summing over the occupied tuples bounds the average by $`i^{k+1}`$ times any uniform bound on the sum of the weights over a nonempty class $`C`$ whose corresponding columns agree modulo $`gM_m`$.

Fix $`p_0\in C`$ and let $`\xi`$ be the first $`m`$ rows of $`Z(\gamma)`$, retaining all $`n`$ columns. Every column of $`((P_p\mathbf f)_{\mathrm{mid}}-(P_{p_0}\mathbf f)_{\mathrm{mid}})^*`$ lies in $`gM_m`$ for $`p\in C`$. By the [frame Gram matrix of a term position](grh_frame_gram_term_position.md), $`M_m`$ is the column lattice of the conjugate transpose of the finite adelic image of $`\xi`$. Apply the [lattice-translate lemma for terms with equal frame products](grh_gap_exists_frame_image_to_rows_eq_add.md) with base point $`p_0`$ and the inclusion of $`I`$ into the isotropic indices. The primitive $`5040`$th root hypothesis applies, both terms have level $`j`$ and frame product matrix $`Z(\gamma)`$, and $`I`$ contains every isotropic index below $`j`$. The column condition puts each difference in the first summand $`gM_m`$ of the required lattice sum, so it belongs to the sum by taking zero in the second summand. The lemma gives a matrix $`\ell_p\in\mathrm{Mat}_{\kappa,I}(E)`$ such that $`B_c^{-1}|_{X_0}`$, the class coordinates restricted to $`X_0`$, times the finite adelic image of $`\ell_p`$ has integral entries. In the frame images of $`p`$ and $`p_0`$, the difference of the $`X_0`$ blocks is $`g\ell_p\xi`$, and the differences of the $`z`$ and dual isotropic blocks are zero.

Set $`L(p)_v=(b/\pi)\Phi_v(\ell_p)`$ entrywise, and let $`V_v`$ be the first $`j`$ columns of $`(\omega_v^{-1}(p_0)_v\mathbf f)_{X_0}`$, the $`X_0`$-part of the frame image of $`\omega_v^{-1}(p_0)_v`$. Define $`\eta_{p,v}(x)=t(x)_v^{-1}\omega_v^{-1}p_v`$. Left multiplication by an isometry fixing every frame vector preserves the frame Gram matrix, because the isometry can be moved to the first factor of the Hermitian pairing as its inverse. By the [frame Gram entries under archimedean rescaling](grh_real_frame_gram_rat_to_inf.md) and $`Z(p)=Z(\gamma)`$, the frame Gram matrix of $`\eta_{p,v}(x)`$ is $`Z_v`$. For normal form, apply $`\Phi_v`$ to each frame relation for $`p`$ at index $`a\ge j`$, and multiply each resulting coefficient at index $`d`$ on either side by $`\sigma_{v,a}/\sigma_{v,d}`$, using the same archimedean change of basis as for the frame Gram entries. This preserves the leading coefficients $`\Phi_v(\lambda)`$ and $`1`$. Left multiplication by $`t(x)_v^{-1}\omega_v^{-1}`$ fixes the vectors on the untransformed side of the relations, so $`\eta_{p,v}(x)`$ has normal form from index $`j`$.

The first $`j`$ columns of its $`X_0`$ block satisfy

```math
\bigl((\eta_{p,v}(x)\mathbf f)_{X_0}\bigr)_{[:,< j]}
=V_v+(x_v+L(p)_v)R_v E_j^*Z_{v,j}.
```

Indeed, the [matrix parametrization of the frame-fixing Bessel unipotent subgroup](grh_mem_bessel_u0_iff_unipotent_of.md) and the $`X_0`$-coordinates [of the frame under inverse unipotent translation](grh_frame_x0_part_unipotent_of_inv_mul.md) show that $`\omega_v^{-1}`$ adds the same correction to the $`X_0`$ blocks of $`p_v`$ and $`(p_0)_v`$, since their frame Gram matrices agree. The same formula for $`t(x)_v^{-1}`$ adds $`x_vR_v E_j^* Z_{v,j}`$ on the first $`j`$ columns. By the [matrix entries of the rational-to-archimedean unitary map](grh_rat_to_inf_apply.md), the $`X_0`$ row scales are one, so the contribution from $`g\ell_p\xi`$ in column $`d< j`$ is $`g\Phi_v((\ell_p\xi)_{[:,d]})\sigma_{v,d}`$. The entry of $`Z_v`$ in row $`a`$ and column $`d`$ is $`\sigma_{v,a}\sigma_{v,d}\Phi_v(Z(\gamma)_{a,d})`$. Column $`a`$ of $`L(p)_vR_v`$ is $`g\Phi_v((\ell_p)_{[:,a]})/\sigma_{v,a}`$, so $`L(p)_vR_v E_j^*Z_{v,j}`$ has exactly the required entries.

Because $`y`$ is boxed, the [Bessel size](../definitions/grh_bessel_size.md) satisfies $`\lVert y_v\rVert_{\mathsf S}\le\theta`$ for every $`v`$. Apply the [measurable kernel majorant for frame-volume ratios](grh_exists_kernel_frame_volume_le.md) with $`E_j,R_v,Z_v,V_v`$ at each $`v`$. It gives a measurable nonnegative kernel $`K_v`$ such that $`K_v(x_v+L(p)_v)`$ bounds

```math
\max\!\left(\left(\frac{\Delta(y_v)}{\Delta(\eta_{p,v}(x)^{-1}y_v)}\right)^{k+n},0\right)
```

for all $`p\in C`$ and $`x`$. The integral of $`K_v`$ is at most $`\max(C_v,0)`$, where

```math
C_v=\left(\frac{(2\theta^2)^j}{|\det Z_{v,j}|}\right)^{k+n}
\left(\frac{\pi^m}{m!\,\theta^{2m}|\det R_v|^2}\right)^k.
```

The numerator in the Schur weight at $`\omega t(x)y`$ agrees with $`\Delta(y_v)`$ by left invariance of the frame volume, and the denominator is $`\Delta(\eta_{p,v}(x)^{-1}y_v)`$. Thus the product of the kernels bounds the frame-volume factor of that weight.

In each integral over $`X`$ translate by $`a=x+L(p)`$, using translation invariance of Lebesgue measure. The ball $`X`$ is open and hence Borel, so the translated integral is the integral on the full matrix space with the measurable integrand

```math
W_p(a)=\mathbf 1_X(a-L(p))\,w_p\bigl(\omega t(a-L(p))y\bigr).
```

Fix $`a`$. If $`W_p(a)`$ and $`W_q(a)`$ are nonzero, then $`a-L(p)`$ and $`a-L(q)`$ belong to $`X`$, so each entry of $`L(p)_v-L(q)_v`$ has modulus less than $`2`$. Each column of $`\Phi_v(\ell_p-\ell_q)`$ then has squared Euclidean norm at most $`k(2\pi/b)^2\le64/b<1`$, using $`k\le b`$, $`\pi\le4`$, and $`b\ge1000`$. The integral-matrix conditions for $`\ell_p,\ell_q`$ imply the condition for their difference by subtraction. The [vanishing criterion for a column with integral class coordinates](grh_col_eq_zero_of_norm_lt_one.md) therefore applies to each column of $`\ell_p-\ell_q`$ and gives $`\ell_p=\ell_q`$. When $`I`$ is empty this equality holds for the empty matrices. If the support is empty the sum of the weights is zero. Otherwise choose $`q`$ in the support and set $`y'=\omega t(a-L(q))y`$. Every supported $`p`$ has the same $`L(p)=L(q)`$ and satisfies

```math
W_p(a)\le \beta_{c'}(p_\infty^{-1}y')\prod_v K_v(a_v),
```

where $`\beta_{c'}`$ is the [archimedean class cutoff](../definitions/grh_class_cutoff.md). Also $`p_\infty^{-1}y'`$ is boxed because the boxed cutoff is nonzero at this point.

The equality of the $`\ell_p`$ matrices on the support gives equality of the middle and dual blocks of the supported frame images. By the [difference of transported frame vectors under equality on the complementary rows](grh_frame_vector_sub_eq_sum.md), pairwise differences of the tuples of [moved frame vectors](../definitions/grh_frame_vector.md) $`\bigl((p_v^{-1}y'_v)^{-1}f_d\bigr)_{v,d< n}`$ lie in the real vector subspace $`\mathcal V`$ that is the image of the map

```math
(\lambda_{v,h,d})_{v,h<\rho,d< n}\longmapsto
\left(\sum_{h<\rho}\lambda_{v,h,d}\,{y'_v}^{-1}f_h\right)_{v,d< n},
\qquad \lambda_{v,h,d}\in\mathbb C.
```

The source has real dimension $`2f\rho n`$, so $`\dim_{\mathbb R}\mathcal V\le 2f\rho n`$. Apply the [dimension-dependent bound for class-cutoff weights in a frame box](grh_tsum_class_cutoff_box_le.md) with both archimedean arguments equal to $`y'`$, constant target class $`c'`$, both rational-element maps equal to $`p\mapsto p`$, and the weight bound given above. The pair of target class and rational element is injective on $`C`$, and $`p^{-1}p=1`$ belongs to the [class unipotent group](../definitions/grh_class_unip.md) $`\mathsf U_{c'}(g)`$. The required term membership and boxed condition hold on the support. Consequently,

```math
\sum_{p\in C}W_p(a)
\le b^{6n^2\dim_{\mathbb R}\mathcal V}\prod_v K_v(a_v)
\le \tau\prod_v K_v(a_v).
```

For the last inequality, $`6n^2\dim_{\mathbb R}\mathcal V\le12f\rho n^3\le10^5n^9f`$, so the [bound on powers of the filling parameter by the tail scale](grh_pow_le_tail_scale.md) applies. The same final bound holds when the support is empty. Integrating and using Tonelli and Tonelli's formula for a finite product of coordinate functions gives $`\max(\tau\prod_v C_v,0)`$ as a bound on the sum of the original integrals over $`C`$. Including the colouring and averaging factors bounds the left-hand side of the theorem by $`\max(\nu B i^{k+1}\tau\prod_v C_v,0)`$.

To estimate the real product, put $`h=j-m=\max(j-\rho,0)`$, $`A_0=\prod_v|\Phi_v(d_j)|`$, $`Q=A_0/N^{hf}`$, and $`J=\prod_v\prod_{a< m}|\kappa_v|^{2(\rho-a)}`$. By the [integrality of the Bessel frame pairings](grh_is_integral_frame_products.md), the entries of $`Z(\gamma)`$ are integral, and the determinant formula makes $`d_j`$ integral. As $`d_j\ne0`$, the lower bound for the product of archimedean norms of a nonzero algebraic integer gives $`A_0\ge1`$. We have $`J\ge1`$ by admissibility, and the absolute field norm as a product of squared complex moduli gives $`Q=\sqrt D>0`$. The determinant identities are

```math
\prod_v|\det Z_{v,j}|=\frac{JA_0}{N^{jf}}=\frac{JQ}{N^{mf}},\qquad
\prod_v|\det R_v|^2=\left(\frac{\pi g}{b}\right)^{2mf}\frac{N^{mf}}{J}.
```

The first identity uses the frame-scale formula, including the scale squared $`1/N`$ of the extra index $`a=\rho`$ when $`j=\rho+1`$. The second follows by multiplying the squared moduli of the diagonal entries of the $`R_v`$. Substituting into the definition of $`C_v`$ and collecting the $`k`$th powers gives

```math
\prod_v C_v
=Q^{-(k+1)}\frac{(2\theta^2)^{jfn}N^{mfn}}{J^n Q^{n-1}}
\left[\frac{2^{jf}\theta^{2hf}}{\pi^{mf}(m!)^f}\left(\frac{b^2}{g^2}\right)^{mf}\right]^k.
```

The middle factor is at most $`(2\theta^2)^{jfn}N^{jfn}`$. Indeed, replace $`Q`$ by $`A_0/N^{hf}`$, use $`J,A_0\ge1`$, and use $`mfn+hf(n-1)\le jfn`$ with $`N\ge1`$. Since $`2\theta^2\le b^{12n+5}`$, $`N\le b^{60n}`$ by admissibility, and $`j\le n`$, this factor is bounded by $`b^{(72n+5)n^2f}`$. The exponent is at most $`10^5n^9f`$, so the bound on powers by the tail scale bounds the factor by $`\tau`$.

Using $`\pi\ge2`$ and $`m!\ge1`$, the bracket is at most $`\bigl((2\theta^2)^h(b^2/g^2)^m\bigr)^f`$. If $`h=0`$, then $`(2\theta^2)^h\le(g/b^6)^m`$ follows from $`g\ge b^{19}`$ and $`b\ge1`$. If $`h=1`$, then $`m=\rho`$ and $`12n+5=12\rho+17\le13\rho`$ since $`\rho\ge10^5`$. Hence $`2\theta^2\le b^{13\rho}\le(g/b^6)^\rho`$, which gives the same inequality. In both cases the bracket is at most $`\bigl((b^4g)^{-1}\bigr)^{mf}`$. Therefore

```math
\prod_v C_v\le \tau\bigl((b^4g)^{-1}\bigr)^{mkf}Q^{-(k+1)}.
```

All real factors in these bounds are nonnegative, so their products agree with the products of their images in $`[0,\infty]`$. Combining the last inequality with the factor $`\nu B i^{k+1}\tau`$ and using $`Q=\sqrt D`$ proves the result.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/ThinClasses.lean#L48-L123)

```lean
/-- Under `Filling.IsAdmissible`, if γ has level j and h_c⁻¹γh_c' ∈ K, the sum of
`Filling.schurIntegral` over 𝖴⁰_c(g)γ𝖴⁰_c'(g) is at most
ν·#`Filling.BesselCoord`·τ²·(b⁴g)^(−min(ϱ,j)kf)·(i/√D)^(k+1), τ = `Filling.tailScale`, i the index
`Filling.xRowsIndex` of h_c⁻¹γh_c', D = `Filling.minorNorm` j γ, ν = `Filling.unipCovolume`,
f the number of infinite places. -/
lemma Filling.tsum_schurIntegral_le : ∑' δ : doubleCoset γ (S.classUnip₀ c) (S.classUnip₀ c'),
  S.schurIntegral c c' δ ≤ .ofReal (S.unipCovolume * (card S.BesselCoord * S.tailScale ^ 2 *
  (S.b ^ 4 * S.g)⁻¹ ^ (min 𝔰.ϱ j * 𝔰.k * numInfPlaces E) * (S.xRowsIndex j (S.termPosition c c'
  γ) / √(S.minorNorm j γ)) ^ (𝔰.k + 1))) := S.of_size_bounds fun g τ b t _ _ N ν o _ _ ↦ by
  have D v : _ = _ * Φ v (leadingMinor (S.frameProducts γ) j) :=
    det_submatrix_realFrameGram_ratToInf ..
  let e : IndexBelow j ↪ Fin j := ⟨fun i ↦ ⟨i, i.2⟩, id fun _ ↦ by grind⟩
  let R v := diagonal fun i : IndexBelow j ↦ π * S.g / (S.b * S.basisScale v (.inl i))
  let s (x : _ → Matrix _ (IndexBelow j) ℂ) v :=
    unipotentOf (inclMatrix ℂ (·.1 : IndexBelow j → _) * (x v * R v)ᴴ, 0)
  have := (by fun_prop : Continuous s).measurable
  simp (disch := fun_prop) [schurIntegral, ← lintegral_tsum]
  grw [lintegral_boxCutoff_le_of_average c volume this (by simp [s]) _ (fun u hu y ↦ by
    conv_lhs => rw [doubleCoset, ← smul_coe_set hu, smul_mul_assoc, smul_mul_assoc,
      ← Set.image_smul, tsum_image (S.schurWeight c' · _) (by simp)]
    simp [schurWeight, ratToInf_mem_besselU0 hu.2, doubleCoset]) (ball 0 1) (by
    repeat refine (Measure.pi_ball _ _ one_pos).ge.trans' (one_le_prod'' fun _ ↦ ?_)
    simpa using! one_le_two.trans two_le_pi) fun u hu y hy ↦ ?_]; rotate_right
  set X := @ball _ (_) _ 1
  choose G _ O T using terms_of_class_spec hk h
  grw [lintegral_tsum (by clear_value s; fun_prop), tsum_le_of_colouring _ ((relIndex_pointwise_smul
    S.gIdele ..).trans_gt (one_le_xRowsIndex_and_saturationIndex hk h).1).ne' T (∫⁻ x in X,
    S.schurWeight c' · (u * s x * y)) _ fun B (hB : ∀ ⦃_⦄, _) p₀ i r ↦ ?_]
  choose! l _ M using fun p h ↦ (G _ (hB i)).exists_frameImage_toRows₂_eq_add (.subtype (·.1 < ↑j))
    (by simp) (G _ (hB h)) (by simp [*])
    (Submodule.mem_sup_left <| by simpa [*, frameGram_termPosition, Pi.sub_def] using! r p h _ i ·)
  let L (l : type_of% (l p₀)) v := l.map (Φ v · * (S.b / π))
  choose K _ iK hK using fun v ↦ exists_kernel_frameVolume_le (hy v).2 e (R v) (by simp [R, o.ne'])
    ((D v).trans_ne (by simp [h.2]))
    (frameX₀Part ((u v)⁻¹ * S.ratToInf p₀ v) * inclMatrix ℂ (castLE j.is_le))
  apply (mul_le_mul_right ((lintegral_pi_prod ..).trans_le (prod_mono' iK)) _).trans'
  have := IsOpen.measurableSet (s := X) isOpen_ball
  grw [← volume_pi, ← lintegral_const_mul, ← tsum_congr fun p ↦
    (lintegral_sub_right_eq_self _ (L _)).trans (lintegral_indicator ‹_› _), ← lintegral_tsum]
  any_goals fun_prop
  gcongr
  set w := fun _ : B ↦ _
  choose q W using (w.support.pairwise_eq_iff_exists_eq (l ·)).1 fun _ hp _ h _ ↦ sub_eq_zero.1
    (ext fun a _ ↦
    col_eq_zero_of_norm_lt_one (c := c) (by simp [Matrix.map_sub, IsIntMatrix.sub, *]) a fun v ↦ by
    simp [w] at h hp
    have e := X.sub_mem_sub h.1 hp.1
    simp [X, L, pi_norm_lt_iff, norm_lt_iff, ← sub_mul,
      ← lt_div_iff₀ (by positivity : 0 < |S.b| / π)] at e ⊢
    grw [e, pi_le_four] <;> simp [field, Nonempty.intro a]; nlinarith [S.k_le_b])
  grw [tsum_classCutoff_box_le (V := (piMap fun v ↦ ((Fintype.linearCombination ℂ _).restrictScalars
    ℝ).compLeft _).range) (fun _ ↦ Subtype.ext) (fun p hp ↦ ⟨O _ (hB p.2), by simp, by
    exact (by simpa [schurWeight, boxCutoff, W p hp] using hp :).2.1.1, ?_⟩) fun p a r b ↦
    ⟨_, funext₂ fun v _ ↦ (frameVector_sub_eq_sum (by simp [M, W _ a, W _ b]) ..).symm⟩,
    pow_le_tailScale (by grw [finrank_range_le]; simp; lia)]
  swap; grw [X.indicator_le_self .., schurWeight, boxCutoff, Set.indicator_le_self .., W p hp]
  gcongr
  cases mem_besselU0_iff_unipotentOf.1 (hu v)
  grw [← hK v _ _ _ (((G p _).1.ratToInf v).besselU_mul (inv_mem (mul_mem (hu v)
    (unipotentOf_mem_besselU0 _ : s (a - L q) v ∈ _))).1)] <;> simp [mul_assoc, s, *,
    frameX₀Part_unipotentOf_inv_mul, ← ext_iff]
  simpa [↓mul_inclMatrix, ↓basisScale_besselFrame, L, W p hp, by simpa using congrFun₂ (M _ p.2),
    mul_apply, mul_sum, R, *, add_left_comm (_ * _), add_mul, add_sub, e, ← castSucc_mk, sum_mul,
    inclMatrix, frameX₀Part, diagonal_apply, add_assoc, sub_eq_iff_eq_add'] using fun _ _ ↦
    sum_congr _ _ (by have := o.ne'; simp [*, field, ← Complex.ofReal_pow])
  have := (one_le_prod_norm_Φ · h.2.1) (.det fun _ _ ↦ isIntegral_frameProducts hk ..)
  simp (disch := intros; positivity) only [abs_norm_eq_prod_norm_sq, prod_pow, pow_mul', D,
    xRowsIndex, relIndex_pointwise_smul, sqrt_sq, ← div_pow, ← ofReal_prod_of_nonneg, ← ofReal_mul,
    pow_add _ 𝔰.k, ← ofReal_natCast, ofReal_le_ofReal_iff, prod_mul_distrib]
  have C (x : ℝ) : x ^ j.1 = x ^ (j - 𝔰.ϱ) * x ^ min 𝔰.ϱ j := by simp [← pow_add, min_comm 𝔰.ϱ]
  apply le_of_le_of_eq
    (by grw [show _ ^ 𝔰.n ≤ S.tailScale / ((∏ v, ‖Φ v _‖) / (S.N ^ numInfPlaces E) ^ (j - 𝔰.ϱ)) by
    simp
    grw [t, ← one_le_abs_kappa, N_le, le_self_pow₀ this, ← N.nat_succ_le]
    simp [field, ← pow_mul, ← pow_add]; grw [j.is_le, pow_le_tailScale]
    repeat lia, C, show _ ^ (_ - _) ≤ (S.g / S.b ^ 6) ^ min 𝔰.ϱ j by
    grw [← le_g, t]; simp [field, ← pow_mul, ← pow_add]
    gcongr; grind [S.ϱ_le], two_le_pi, ← Nat.factorial_le bot_le])
  simp [R, C, Fintype.card_subtype, card_filter_val_lt, pow_right_comm _ _ 2, prod_pow_eq_pow_sum,
    e, ← sum_of_injective e e.2 _ (𝔰.ϱ - ·) (by simp [Fin.forall_iff]; lia) fun _ ↦ rfl]
  field
```
