---
type: lemma
title: "Integral lifts of a link basis with a squared discriminant bound"
status: draft
source:
  kind: note
depends_on: [grh_is_int_matrix_frame_pair, grh_is_int_matrix_term_position, grh_exists_frame_image_eq_of_is_normal_form, grh_star_mul_last_eq_of_frame_image_eq, grh_frame_image_mul_vec, grh_isotropic_frame_pair_mul_vec_eq_zero_iff, grh_frame_image_one_mul_vec, grh_exists_is_primitive_matrix_mul_from_blocks, grh_frame_gram_inv, grh_class_coord_gram, grh_x_rows_conj_transpose_mul_eq, grh_class_coord_mul_isotropic_frame_pair, grh_jacobi_perp_discriminant, grh_is_unimodular_lat_middle, grh_finrank_link, grh_gen_index_det_conj, grh_gen_index_algebra_map, grh_gen_index_nat_cast, grh_submodule_index_col_lattice_int_vectors, grh_class_coord_eq_from_blocks, grh_submodule_index_dvd_of_le, grh_frame_gram_term_position, grh_frame_pair_last_eq_z_form_pair_mul, grh_gram_link_matrix_mul, grh_map_split_gram_rat_middle, grh_class_coord_conj_split_gram, grh_gap_abs_norm_bordered_det, grh_is_adelic_ohat]
uses_definitions: [grh_stably_unram, grh_terms_over, grh_filling_has_level, grh_link_2, grh_term_position, grh_x_rows_index, grh_saturation_index, grh_has_integral_lifts, grh_link_disc_sq, grh_minor_norm, grh_rat_gram, grh_link_matrix, grh_frame_image, grh_class_coord, grh_filling_class_basis, grh_lat_middle, grh_rat_middle, grh_link_metric, grh_split_gram, grh_filling_classes, grh_g_res, grh_isotropic_frame_pair, grh_z_form_pair, grh_gen_index_2, grh_is_adelic, grh_formalization_conventions, grh_fin_adele_mat]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.exists_lifts_linkDiscSq_le"
  module: "New.Filling.LinkPairing"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LinkPairing.lean"
  lines: "55-122"
  statement_hash: "71f3f1e4adef"
  proof_hash: "0fe09e1e1a81"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and assume that $`E`$ contains a primitive $`5040`$th root of unity, that is, $`E`$ is [stably unramified](../definitions/grh_stably_unram.md). Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape and $`S`$ a filling datum over $`E`$ of shape $`\mathfrak s`$. Let $`N`$ be the prime of $`S`$, write $`A=\mathbb A_{E,f}`$, and let $`R=\widehat{\mathcal O}_E\subseteq A`$ be the finite adeles integral at every finite place. Put $`I=\{0,\ldots,\varrho-1\}`$, $`\mu=\kappa\sqcup\{z\}`$, and $`B=I\sqcup\mu\sqcup I`$. Denote the basis vectors in the two copies of $`I`$ by $`x_a`$ and $`x_a^\vee`$, respectively. Let $`J=J_S`$ be the [Gram matrix](../definitions/grh_rat_gram.md) over $`E`$ in the split basis, pairing those two blocks by the identity, with middle block $`T=T_{S,E}=\mathrm{diag}(1_\kappa,-N)`$, the [standard Gram matrix of the middle summand](../definitions/grh_rat_middle.md). Let $`J_A=J_{T^{\mathrm{lat}}_{S,A}}`$ be the [split Gram matrix](../definitions/grh_split_gram.md) over $`A`$ whose middle block is the [middle Gram matrix in the lattice basis](../definitions/grh_lat_middle.md). Write $`\iota`$ for the diagonal embedding $`E\to A`$, applied entrywise to matrices, and $`M^*`$ for conjugate transpose. For the frame matrix $`\mathcal F=(x_0,\ldots,x_{\varrho-1},z)`$ put $`Z_J(g)=\mathcal F^*Jg\mathcal F`$, and use $`Z_{J_A}(g)`$ for the same formula in lattice coordinates.

Take $`c,c'\in\mathcal C_S`$, $`j\in\{0,\ldots,\varrho+1\}`$, $`\gamma\in G_S(E)=U(J)(E)`$, a finite index set $`\tau`$, and $`t\in\mathsf G_S`$. Here $`\mathcal C_S`$ is the [double-coset set](../definitions/grh_filling_classes.md) for the standard unitary group on $`E^\kappa`$ with the rational subgroup on the left and the column level $`K_c`$ of $`S`$ on the right. The group $`\mathsf G_S`$ is the [product](../definitions/grh_g_res.md) of $`\mathrm{GL}_B`$ of the residue fields over $`i\in\{0,1\}`$ and the places in $`\mathcal P_i`$. Assume $`\gamma\in\mathcal T(c,t,c')`$, the [set of terms](../definitions/grh_terms_over.md) over $`(c,t,c')`$. Thus the [term position](../definitions/grh_term_position.md) $`k=\mathrm{pos}_S(c,c',\gamma)=h_c^{-1}\gamma_fh_{c'}`$ belongs to the lattice stabilizer $`K^{\mathrm{lat}}=U(J_A)\cap\mathrm{GL}_B(R)`$ and reduces to $`t`$ under $`\mathrm{red}`$. Assume also that $`\gamma`$ [has level](../definitions/grh_filling_has_level.md) $`j`$. Explicitly, there is a single $`\lambda\in E`$ with $`\lambda\bar\lambda=1`$ such that for every frame index $`a\ge j`$ there are coefficient vectors $`\alpha,\beta`$ supported in frame positions at most $`a`$, with $`\mathcal F\alpha=\gamma\mathcal F\beta`$, $`\alpha_a=\lambda`$, and $`\beta_a=1`$. If $`D_\ell`$ is the leading principal minor of order $`\ell`$ of $`Z_J(\gamma)`$, with $`D_0=1`$, the level condition further requires $`D_j\ne0`$ and
```math
j>\varrho\quad\Longleftrightarrow\quad D_{\varrho+1}\overline{D_{\varrho+1}}-N^2D_\varrho\overline{D_\varrho}\ne0.
```

For a group element $`g`$ in either coordinate system, let $`M_g=(f_X\mid gf_X)`$ be the [isotropic frame pair](../definitions/grh_isotropic_frame_pair.md), the matrix with columns $`(x_a)_{a\in I}`$ and $`(gx_a)_{a\in I}`$. Let $`L_\gamma`$ be the [link matrix](../definitions/grh_link_matrix.md), which sends a vector $`y\in E^B`$ to the pair of middle blocks of $`y`$ and $`\gamma^{-1}y`$. Then the [link](../definitions/grh_link_2.md) is $`\mathrm{link}_T(\gamma)=L_\gamma(\ker(M_\gamma^*J))\subseteq E^{\mu\sqcup\mu}`$. For every matrix $`v\in\mathrm{Mat}_{\mu\sqcup\mu,\tau}(E)`$ that has a left inverse over $`E`$ and whose column span $`\mathrm{im}v`$ is $`\mathrm{link}_T(\gamma)`$, define the following quantities. For $`g\in G^{\mathrm{lat}}_f=U(J_A)`$, let $`i_j(g)`$ be the [row-span index](../definitions/grh_x_rows_index.md), the additive index of the $`R`$-span of the adjoints of the rows of $`Z_{J_A}(g)`$ indexed by $`a\in I`$ with $`a< j`$, in the $`R`$-span of the adjoints of all rows indexed by $`I`$. Let $`\mathrm{sat}(k)`$ be the [saturation index](../definitions/grh_saturation_index.md), the additive index of the $`R`$-span of the columns of $`M_k`$ in $`R^B\cap\mathrm{im}_A M_k`$. Both indices take the value zero if infinite. Set $`w=i_j(k)i_j(k^{-1})\mathrm{sat}(k)`$, with the indices viewed as real numbers.

Let $`L=\mathrm{diag}(T_{z\bullet},T_{z\bullet})`$ be the [two-row block diagonal matrix](../definitions/grh_z_form_pair.md) with the $`z`$-row of $`T`$ in each diagonal block, and let $`Q_1=\tfrac12\mathrm{diag}(T,T)+N^{-1}L^*L`$ be the [link metric](../definitions/grh_link_metric.md). Write $`\mathrm{ind}`$ for the [generalized index](../definitions/grh_gen_index_2.md), the real-valued character on $`A`$ that takes a unit to the reciprocal of its additive Haar scaling factor and a nonunit to zero. Put $`f_\infty=|V_E^\infty|`$ and
```math
\mathrm{disc}_{Q_1}(ve)^2=\bigl|\mathrm{Norm}_{E/\mathbb Q}\det(v^*Q_1v)\bigr|\,\mathrm{ind}(\det e)^2,
\qquad m_j(\gamma)=\frac{\bigl|\mathrm{Norm}_{E/\mathbb Q}(D_j)\bigr|}{N^{2\max(j-\varrho,0)f_\infty}}.
```
These are the [squared link discriminant](../definitions/grh_link_disc_sq.md) and the [normalized minor norm](../definitions/grh_minor_norm.md), respectively. Writing $`C=B_c^{-1}`$ for the [coordinate matrix](../definitions/grh_class_coord.md) of $`c`$, there exists $`e\in\mathrm{GL}_\tau(A)`$ such that there are a finite index set $`\sigma`$, a matrix $`u\in\mathrm{Mat}_{B,\sigma}(E)`$, and a matrix $`W\in\mathrm{Mat}_{\sigma,\tau}(A)`$ with
```math
M_\gamma^*Ju=0,\qquad C\iota(u)W\in\mathrm{Mat}_{B,\tau}(R),\qquad \iota(L_\gamma u)W=\iota(v)e,
```
and such that
```math
\mathrm{disc}_{Q_1}(ve)^2\,w^2\le m_j(\gamma)^2\qquad\text{and}\qquad w\ne0.
```

## Proof

Fix $`v`$ as in the statement. Partition $`I`$ as $`I_<\sqcup H`$, where $`I_<=\{a\in I:a< j\}`$ and $`H=\{a\in I:a\ge j\}`$. Let $`h=|H|`$ and let $`s_0`$ be the matrix with columns $`x_a^\vee`$ for $`a\in H`$. We first construct a rational matrix $`u=[u_H\mid u_\tau]`$ with column set $`H\sqcup\tau`$ satisfying
```math
M_\gamma^*Ju=0,\qquad L_\gamma u=[0\mid v],\qquad s_0^*Ju=[1_H\mid 0].
```
For each column in $`\tau`$, take any preimage of the corresponding column of $`v`$ in $`\ker(M_\gamma^*J)`$. Such preimages exist by the definition of the link. For each column in $`H`$, start with the zero vector. For a provisional column $`y`$, its coordinates at the $`x_a`$ for $`a\in H`$ are $`s_0^*Jy`$. The desired coordinates are the corresponding standard basis vector for a column in $`H`$ and zero for a column in $`\tau`$.

When $`H`$ is nonempty, prescribe a frame coefficient vector whose entries on $`H`$ are the desired coordinates minus the current ones, and whose last entry, at $`z`$, is zero. For each frame position $`a\ge j`$, apply $`\gamma^{-1}`$ to $`\mathcal F\alpha=\gamma\mathcal F\beta`$ and scale by $`\lambda^{-1}`$ to obtain
```math
\mathcal F(\lambda^{-1}\beta)=\gamma^{-1}\mathcal F(\lambda^{-1}\alpha).
```
Both vectors still vanish above $`a`$, and their coefficients at $`a`$ are $`\lambda^{-1}`$ and $`1`$, respectively. The same $`\lambda^{-1}=\bar\lambda`$ works at every position and has norm one. Thus [matching frame images with prescribed tail coefficients in normal form](grh_exists_frame_image_eq_of_is_normal_form.md), applied to $`\gamma^{-1}`$ in normal form from index $`j`$, gives $`\mathcal F\alpha=\gamma^{-1}\mathcal F\beta`$ with $`\beta`$ agreeing with the prescription in every position at least $`j`$, including $`z`$. Since [equality of frame images forces equality of the last coordinate norms](grh_star_mul_last_eq_of_frame_image_eq.md), $`\overline{\alpha_z}\alpha_z=\overline{\beta_z}\beta_z=0`$, so $`\alpha_z=\beta_z=0`$. Thus the correction $`\mathcal F\beta=\gamma\mathcal F\alpha`$ lies in $`X\cap\gamma X`$, where $`X=\mathrm{span}_E\{x_a:a\in I\}`$. Each of $`X`$ and $`\gamma X`$ is totally isotropic, so the correction lies in $`\ker(M_\gamma^*J)`$. Its image under $`L_\gamma`$ vanishes because the correction lies in $`X`$ and its inverse image under $`\gamma`$ lies in $`X`$. Adding the correction gives the prescribed coordinates. When $`H`$ is empty, there are no coordinates to prescribe. Collecting the columns gives the three displayed identities.

If $`\ell v=1_\tau`$, then the matrix obtained by stacking $`s_0^*J`$ above $`\ell L_\gamma`$ is a left inverse of $`u`$. Its adelic image followed on the right by $`C^{-1}`$ is a left inverse of $`C\iota(u)`$. Since $`E`$ is a CM number field containing a primitive $`5040`$th root of unity, the [adelicity of the integral finite adeles](grh_is_adelic_ohat.md) applies to $`R\subseteq A`$ with its restricted-product topology and CM involution. It supplies all the [adelic subring axioms](../definitions/grh_is_adelic.md), including an element $`d\in R`$ with $`\bar d d=-1`$, as required by [making a left-invertible matrix primitive by an upper block triangular change of columns](grh_exists_is_primitive_matrix_mul_from_blocks.md). Apply that theorem over $`R\subset A`$ to obtain $`a\in\mathrm{GL}_H(A)`$, $`e\in\mathrm{GL}_\tau(A)`$ and a block $`b`$ such that
```math
D=\begin{pmatrix}a&b\\0&e\end{pmatrix},\qquad Y=C\iota(u)D
```
is primitive over $`R`$. In particular, $`Y`$ and a left inverse of $`Y`$ have entries in $`R`$. Taking $`W`$ to be the block column with entries $`b,e`$ gives $`C\iota(u)W=Y_\tau`$ and $`\iota(L_\gamma u)W=\iota(v)e`$. Together with $`M_\gamma^*Ju=0`$, this proves the required integral lifting property.

Let $`F_0`$ be the matrix consisting of all columns $`x_a`$ and the columns $`\gamma x_a`$ for $`a\in I_<`$, and let $`F`$ consist of the corresponding columns of $`M_k`$. By the [class coordinates of the isotropic frame pair](grh_class_coord_mul_isotropic_frame_pair.md), $`C\iota(M_\gamma)=M_k`$, so $`F=C\iota(F_0)`$. Both $`M_k`$ and $`F`$ have entries in $`R`$ by the [entrywise integrality of the term position](grh_is_int_matrix_term_position.md) and the [integrality of the frame pair](grh_is_int_matrix_frame_pair.md). The [Gram pairing in finite adelic class coordinates](grh_class_coord_gram.md) gives $`M_k^*J_A Y=\iota(M_\gamma^*Ju)D=0`$. In particular, $`F^*J_A Y=0`$.

Put $`p=(z,\gamma z)`$, $`P=[F_0\mid s_0\mid p]`$, and $`p_A=C\iota([s_0\mid p])`$. Let $`M`$ be $`P^*JP`$ with $`N`$ times the identity added on the last diagonal block, indexed by the columns of $`[s_0\mid p]`$. By the Gram pairing in class coordinates, the matrix $`\iota(M)`$ is the Gram matrix of $`[F\mid p_A]`$ for $`J_A`$ with the same addition on its last diagonal block. The [bordered determinant identity for an element of level](grh_gap_abs_norm_bordered_det.md) $`j`$ gives
```math
\mathrm{ind}(\det\iota(M))=(N^{2f_\infty}m_j(\gamma))^2>0,
```
where strict positivity follows because $`D_j\ne0`$ at level $`j`$, so its field norm has positive absolute value, and $`N>0`$.

We apply the [Jacobi discriminant identity for an orthogonal complement](grh_jacobi_perp_discriminant.md) with ambient form $`J_A`$, matrices $`F,Y`$, border $`p_A`$ and scalar the principal idele $`N_f`$ of $`N`$, which is a unit because $`N\ne0`$. Here $`A`$ is locally compact because $`R`$ is compact and open. Its restricted-product topology gives a countable neighborhood base at zero, and the diagonal image of the countable field $`E`$ is dense. The locally compact additive group is complete for its group uniformity, so $`A`$ is Polish. The same [adelicity result](grh_is_adelic_ohat.md) supplies the adelic subring hypotheses. The form is unimodular by the [unimodularity of the middle lattice Gram matrix](grh_is_unimodular_lat_middle.md), since the added hyperbolic block is integral and its inverse is itself. Integrality, primitivity, and orthogonality were established above. The number of columns of $`F`$ is $`\varrho+|I_<|`$ and that of $`Y`$ is $`h+|\tau|`$. By the dimension of the column span of a matrix with a left inverse and the [dimension of the link](grh_finrank_link.md), $`|\tau|=|\mu|`$, so these column counts sum to $`|B|`$. The positive generalized index of the bordered determinant gives the required nonvanishing alternative in the Jacobi theorem. Define
```math
\mathcal P_F=\{q\in A^{I\sqcup I_<}:Fq\in R^B\},\qquad d_F=[\mathcal P_F:R^{I\sqcup I_<}],
```
with the zero convention for infinite index. The inclusion of the denominator follows from integrality of $`F`$. Since $`J_A`$ is Hermitian, $`F^*J_A Y=0`$ gives $`\mathrm{im}_A F\subseteq\ker(Y^*J_A)`$. The Jacobi theorem gives the reverse inclusion and the identity
```math
\mathrm{ind}\!\left(\det\!\left(Y^*(J_A+N^{-1}J_Ap_Ap_A^*J_A)Y\right)\right)
 d_F^2\,\mathrm{ind}(N)^{h+2}=(N^{2f_\infty}m_j(\gamma))^2.
```
The positive right-hand side forces $`d_F\ne0`$, so $`\mathcal P_F/R^{I\sqcup I_<}`$ is finite by item 13 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

To evaluate the determinant, set $`Q=[s_0\mid p]^*Ju`$. The class-coordinate Gram identities, compatibility of $`\iota`$ with conjugate transpose, and matrix multiplication give
```math
Y^*(J_A+N^{-1}J_Ap_Ap_A^*J_A)Y
=D^*\iota\bigl(u^*Ju+N^{-1}Q^*Q\bigr)D.
```
Indeed the $`J_A`$ term uses $`C^*J_A C=\iota(J)`$, and the border term is $`N^{-1}(p_A^*J_A Y)^*(p_A^*J_A Y)`$ with $`p_A^*J_A Y=\iota(Q)D`$. By the [Gram rows of the last columns in the paired Bessel frame](grh_frame_pair_last_eq_z_form_pair_mul.md), $`p^*J=LL_\gamma`$. It follows that $`Q`$ has diagonal blocks $`1_H,Lv`$ and zero off-diagonal blocks. Also the [Gram pairing of link matrices under isotropic frame orthogonality](grh_gram_link_matrix_mul.md), applied to $`u`$ in both arguments with scalars $`1/2,-1/2`$, gives
```math
u^*Ju=(L_\gamma u)^*\bigl(\tfrac12\mathrm{diag}(T,T)\bigr)(L_\gamma u).
```
In that lemma, both orthogonality hypotheses are $`M_\gamma^*Ju=0`$, and the two terms on its right are each $`\tfrac12 u^*Ju`$ because $`\gamma\gamma^{-1}=1`$. Thus $`u^*Ju+N^{-1}Q^*Q=\mathrm{diag}(N^{-1}1_H,v^*Q_1v)`$. By the [generalized index of the determinant under conjugate-transpose congruence](grh_gen_index_det_conj.md), the displayed conjugation by $`D`$ contributes the factor $`\mathrm{ind}(\det D)^2=\mathrm{ind}(\det a)^2\mathrm{ind}(\det e)^2`$. The generalized index of the determinant of the embedded block diagonal matrix is $`\mathrm{ind}(N)^{-h}|\mathrm{Norm}_{E/\mathbb Q}\det(v^*Q_1v)|`$ by the [generalized index of a diagonal finite adele](grh_gen_index_algebra_map.md) and multiplicativity. Since $`\mathrm{ind}(N)=N^{2f_\infty}>0`$ by the [generalized index of a natural number](grh_gen_index_nat_cast.md), substitution into the Jacobi identity and cancellation of $`\mathrm{ind}(N)^2`$ yield
```math
\mathrm{disc}_{Q_1}(ve)^2\,\mathrm{ind}(\det a)^2d_F^2=m_j(\gamma)^2.
```

We next show that $`i_j(k)`$ divides $`\mathrm{ind}(\det a)`$ viewed as an integer index. Write $`R_<(g)`$ and $`R_H(g)`$ for the matrices of adjoints of the rows of $`Z_{J_A}(g)`$ indexed by $`I_<`$ and $`H`$. Let $`U_<`$ be the block of $`\iota(u_H)`$ at the first hyperbolic coordinates indexed by $`I_<`$. The block at the first hyperbolic coordinates indexed by $`H`$ is $`1_H`$. The columns of $`u_H`$ have zero middle block by $`L_\gamma u_H=0`$ and zero last hyperbolic block by orthogonality to $`X`$. Apply the [middle-coordinate pairing identity for two orthogonal frames](grh_x_rows_conj_transpose_mul_eq.md) to $`u_H`$. Its hypotheses follow from $`M_\gamma^*Ju_H=0`$ and $`LL_\gamma u_H=0`$. Since the middle block of $`u_H`$ vanishes, the adjoints of the rows of $`Z_J(\gamma)`$ in $`I`$ annihilate the first hyperbolic coordinates of $`u_H`$. Using the [frame Gram matrix of a term position](grh_frame_gram_term_position.md) to transport this equation gives
```math
R_<(k)U_<+R_H(k)=0.
```

By the [block decomposition of the class coordinate matrix](grh_class_coord_eq_from_blocks.md), $`C`$ leaves the first hyperbolic coordinates unchanged. Hence the blocks of the integral matrix $`Y_H=C\iota(u_H)a`$ in those coordinates are $`U_< a`$ and $`a`$. Both are integral. Set $`d_a=[R^H:aR^H]`$. By the [index of the column lattice of an integral invertible matrix](grh_submodule_index_col_lattice_int_vectors.md) and positivity of the generalized index on units, $`d_a=\mathrm{ind}(\det a)>0`$. The map $`q\mapsto R_H(k)q`$ from $`R^H`$ onto the quotient of the full row lattice by the row lattice for $`I_<`$ is surjective because the rows in $`H`$ supply the remaining generators. It kills $`aR^H`$ by the displayed relation and integrality of $`U_< a`$. Thus $`i_j(k)\mid d_a`$.

For the inverse row index and the saturation index, let $`\mathcal L_F`$ and $`\mathcal L_M`$ be the $`R`$-column spans of $`F`$ and $`M_k`$, and let $`\mathcal L_{\mathrm{sat}}=R^B\cap\mathrm{im}_A M_k`$. We have $`\mathcal L_F\subseteq\mathcal L_M\subseteq\mathcal L_{\mathrm{sat}}`$. Orthogonality gives $`\mathrm{im}_A M_k\subseteq\ker(Y^*J_A)`$, and the Jacobi conclusion identifies that kernel with $`\mathrm{im}_A F`$. Consequently every vector in $`\mathcal L_{\mathrm{sat}}`$ equals $`Fq`$ for some $`q\in\mathcal P_F`$. The map $`q\mapsto Fq`$ induces a surjection from $`\mathcal P_F/R^{I\sqcup I_<}`$ onto $`\mathcal L_{\mathrm{sat}}/\mathcal L_F`$. The latter quotient is therefore finite and its order divides $`d_F`$.

The map pairing a vector with the lattice-coordinate frame, $`y\mapsto\mathcal F^*J_Ay`$, sends the columns $`x_a`$ to zero. Its values on the columns $`kx_a`$ are the columns of $`Z_{J_A}(k)`$ indexed by $`I`$. Since [the frame Gram matrix of an inverse is the conjugate transpose](grh_frame_gram_inv.md), these are the adjoints of the rows of $`Z_{J_A}(k^{-1})`$ indexed by $`I`$. Thus the map sends $`\mathcal L_M`$ onto the full row lattice for $`k^{-1}`$ and $`\mathcal L_F`$ onto its row lattice for $`I_<`$, and induces a surjection of the corresponding quotients. It follows that $`i_j(k^{-1})`$ divides $`[\mathcal L_M:\mathcal L_F]`$. Multiplicativity of finite additive indices now gives
```math
i_j(k^{-1})\mathrm{sat}(k)\mid [\mathcal L_M:\mathcal L_F][\mathcal L_{\mathrm{sat}}:\mathcal L_M]
=[\mathcal L_{\mathrm{sat}}:\mathcal L_F]\mid d_F.
```

A natural-number divisor of a nonzero natural number is positive and at most that number. Applying this to $`i_j(k)\mid d_a`$ and $`i_j(k^{-1})\mathrm{sat}(k)\mid d_F`$ yields $`0< w\le d_a d_F`$. Since $`\mathrm{disc}_{Q_1}(ve)^2\ge0`$, the determinant identity proves $`\mathrm{disc}_{Q_1}(ve)^2w^2\le\mathrm{disc}_{Q_1}(ve)^2d_a^2d_F^2=m_j(\gamma)^2`$. The same $`e`$ gives the integral lifts constructed above.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LinkPairing.lean#L55-L122)

```lean
/-- Let γ have level j, k = h_c⁻¹γh_c' ∈ K, and w = i(k)·i(k⁻¹)·`Filling.saturationIndex` k with i =
`Filling.xRowsIndex` j. Then w ≠ 0, and for each basis v of link γ some v·e satisfies
`Filling.HasIntegralLifts` with `Filling.linkDiscSq`(v,e)·w² ≤ (`Filling.minorNorm` j γ)². -/
lemma exists_lifts_linkDiscSq_le [StablyUnram E] [Fintype τ]
    {t} (hk : γ ∈ S.termsOver c t c') (hj : S.HasLevel j γ) {v :
  Matrix _ τ E} (hv : HasLeftInv v) (hL : colSpan v = link γ) : let k := S.termPosition c c' γ
  let w : ℝ := S.xRowsIndex j k * S.xRowsIndex j k⁻¹ * S.saturationIndex k
  ∃ e, HasIntegralLifts c γ (finAdeleMat v * e.1) ∧ S.linkDiscSq v e * w ^ 2 ≤ S.minorNorm j γ ^ 2 ∧
    w ≠ 0 := by
  intro k; obtain ⟨hD, D, _, l, _⟩ := hj.abs_norm_bordered_det, hj.minorNorm_pos.ne',
    isIntMatrix_framePair (termsOver.isIntMatrix_termPosition hk), id hv
  extract_lets r m f s p P M at hD
  obtain ⟨u, ⟨h₇, h₈⟩, h₉⟩ := by simpa [fromRows_ext_iff, -Matrix.mul_assoc] using
    (exists_mul_eq_of_col_mem_range (x := ((mᴴ * S.ratGram).fromRows (linkMatrix γ)).fromRows
    (sᴴ * S.ratGram)) (y := (fromRows 0 (fromCols 0 v)).fromRows (fromCols (diagonal 1) 0)) fun b ↦
    (mem_map.1 (hL.le ⟨_, congr($(v.mul_fromCols 0 1)ᵀ b)⟩)).elim fun t ⟨a, e⟩ ↦ by
    choose _ x _ o using exists_frameImage_eq_of_isNormalForm hj.1.inv (snoc ((fromRows 0
      (fromCols 1 0) · b) ∘ r.symm - t ∘ inl) 0); use t + frameImage 1 *ᵥ ite (j ≤ 𝔰.ϱ) x 0
    obtain ⟨⟩ := star_mul_last_eq_of_frameImage_eq o, frameImage_mulVec _ x ▸ o.symm
    rw [mulVecLin_apply, fromRows_mulVec, fromRows_mulVec, ← mulVecLin_apply,
      isotropicFramePair_mulVec_eq_zero_iff.2] <;> split
      <;> simp_all [s, r, frameImage_one_mulVec, funext_iff, -mulVec, mulVec.eq_1 (_ * _)]; omega)
  choose a e z hn using exists_isPrimitiveMatrix_mul_fromBlocks (S.classCoord c * finAdeleMat u)
    ⟨finAdeleMat ((sᴴ * S.ratGram).fromRows
    (l * linkMatrix γ)) * (classBasis c).1, by simp [classCoord, ← Matrix.map_mul, *]⟩
  use e, ⟨_, _, _, of _, h₇, (hn.1 · <| inr ·), by ext; simp [*]⟩
  obtain ⟨g : (S.latMiddle (𝔸f E)).splitGram.submatrix 𝔰.besselFrame id * isotropicFramePair k =
    fromCols 0 (xRows ((S.latMiddle _).frameGram ↑k⁻¹))ᴴ, q, o⟩ := by simp [↓frameGram_inv,
    frameGram, ← ext_iff], congr($(classCoord_gram c m u) * a.1.fromBlocks z 0 e.1),
    xRows_conjTranspose_mul_eq (n :=
    u.toCols₁) congr(toCols₁ $h₇) (by simpa using! congr(zFormPair (S.ratMiddle E) * toCols₁ $h₈))
  rw [Matrix.mul_assoc, h₇, classCoord_mul_isotropicFramePair] at q; let F :=
    (isotropicFramePair k).submatrix id f
  choose hs b using jacobi_perp_discriminant (F := F) (N :=
    finAdeleMat M) S.isUnimodular_latMiddle.splitGram (by tauto) hn (congr(submatrix $q f _).trans
    (by simp)) (by simp [← card_congr r, hL ▸ card_eq_finrank_colSpan hv, finrank_link]; lia)
    (S.classCoord c * finAdeleMat (s.fromCols p)) (principalIdele (.mk0 S.N (by simp))) (by
    unfold F; erw [← classCoord_mul_isotropicFramePair, ← mul_fromCols, ← fromCols_map,
      classCoord_gram c P P]; simp [M]) (by simp [*])
  let Q := (sᴴ * S.ratGram).fromRows (pᴴ * S.ratGram) * u
  rw [hD, gram_mul, genIndex_det_conj, (?_ : _ * _ = RingHom.mapMatrix _ (uᴴ * S.ratGram * u +
    (S.N⁻¹ : E) • Qᴴ * Q)), (?_ : _ + _ = fromBlocks ((S.N⁻¹ : E) • 1) 0 0 (vᴴ * S.linkMetric * v)),
    ← RingHom.map_det, genIndex_algebraMap] at b; simp [genIndex_natCast] at b
  simp [s, r, linkMatrix, ← ext_iff, -Subtype.forall] at h₈ h₉
  have I := submoduleIndex_colLattice_intVectors (M :=
    a) fun b d ↦ by simpa [classCoord_eq_fromBlocks, h₉] using hn.1 (inl b) (inl d)
  obtain ⟨d₁, h₄⟩ := @ne_zero_and_le_of_dvd (S.xRowsIndex j k) _ (mod_cast I ▸ (genIndex_pos
    a.det).ne') (submoduleIndex_dvd_of_le (mulVecBilin
    ℕ _ _ ∘ₗ mulVecBilin ℕ _ (-(finAdeleMat u).submatrix (inl ·.1) inl)) (colLattice_le (⟨_,
    fun _ ↦ by simpa [classCoord_eq_fromBlocks] using hn.1 (inl _) <| inl ·, rfl⟩)) (colLattice_le
    (r.surjective.forall.2 (Sum.rec (mem_sup_right <| col_mem_colLattice ·) fun b ↦ mem_sup_left ⟨_,
    single_mem_intVectors b, by simpa [k, r, *, funext_iff, frameGram_termPosition, ← r.sum_comp,
    add_eq_zero_iff_eq_neg'] using congr((finAdeleMat $o)ᵀ b)⟩)))),
    @ne_zero_and_le_of_dvd (S.xRowsIndex j k⁻¹ * S.saturationIndex k) (submoduleIndex
    (intVectors ..) (preimageLattice (Ô E) F)) (by simp [·, D] at b) (by
    grw [show xRowsIndex .. ∣ submoduleIndex (colLattice _ F) (colLattice _ (isotropicFramePair
      k)) from submoduleIndex_dvd_of_le (mulVecBilin ℕ _ _) (colLattice_le
      (congr($gᵀ _ ∈ colLattice ..).ge <| ·.rec (fun _ ↦
      zero_mem _) col_mem_colLattice)) (colLattice_le (mem_sup_left ⟨_, col_mem_colLattice <|
      inr ·, congr($gᵀ (inr _))⟩)), saturationIndex, AddSubgroup.relIndex_mul_relIndex]
    exacts [submoduleIndex_dvd_of_le _ (by tauto) fun x ⟨h, r, e⟩ ↦ mem_sup_left ((hs x (by
      simpa [← e] using congr($qᴴ *ᵥ r))).imp (by simp_all [preimageLattice])), colLattice_le
      (col_mem_colLattice <| f ·), le_inf (colLattice_le (by tauto)) LinearMap.map_le_range])
  use ?_, by simp_all
  grw [mul_assoc, linkDiscSq, d₁.2, ← Nat.cast_mul, h₄.2, I]
  exact (mul_left_cancel₀ (by simp) (.trans (by simp; field) b)).le
  simp_rw [linkMetric, Q, p,
    framePair_last_eq_zFormPair_mul]; generalize zFormPair (S.ratMiddle E) = L
  simp [*, fromBlocks_smul, ← ext_iff,
    ← by simpa [← two_smul E, *] using gram_linkMatrix_mul h₇ h₇ 2⁻¹ (-2⁻¹)]
  simp [Q, finAdeleMat_conjTranspose, map_splitGram_ratMiddle, ← classCoord_conj_splitGram c]
```
