---
type: lemma
title: "Bessel integral of two consecutive theta constant terms"
status: draft
source:
  kind: note
depends_on: [grh_theta_arrow_product, grh_form_adjoint_apply, grh_integral_bessel_measure_eq_of_mean, grh_zero_term_apply, grh_space_theta_u3f1, grh_hom_heis_op_arrow_product, grh_x_inv_mul_vec_mat_to_vec, grh_k_adelic_mul_vec, grh_const_term_at_t_rat_mul, grh_grade_of_string_reversal, grh_has_degree_ge_two_of_odd, grh_has_degree_ge_neg_one_string_map, grh_is_cocompact_rat_bessel, grh_zero_term_splitting_triple_weil, grh_arrow_product_twisted_pair_weil, grh_incl_x_mul_string_map_mul_incl_x_inv, grh_theta_triple_weil_rat_mul, grh_hom_bicharacter_eq, grh_const_term_mul, grh_mem_unipotent, grh_form_adjoint_string_map_mul_string_map, grh_form_adjoint_rat_coord_matrix_mul, lib_adele_fundamental_domain_volume, grh_gap_unipotent_mul_const_term, grh_exists_is_compact_of_definite, grh_apply_vec_at_point_add, grh_data_ext, grh_adelic_cutoff_finite_volume_level, grh_zero_term_rho_k_adelic, grh_u3f1_apply]
uses_definitions: [grh_arrow_pair_2, grh_grading_is_generic, grh_const_term_at_t, grh_rank_twist, grh_bessel_measure, grh_triple_weil, grh_arrow_pair_splitting, grh_hom_heis_op, grh_stacked_t, grh_arrow_product, grh_std_space_2, grh_grading_const_term, grh_grade_of, grh_hom_zero_part, grh_vec_to_mat, grh_quot_mean, grh_rat_bessel, grh_rat_coord_matrix, grh_heis_rep, grh_heisenberg_2, grh_rat_map, grh_hom_bicharacter, grh_flip_sum, grh_flip_space, grh_grade_zero_part_hom, grh_remove_planes, grh_to_adele_2, grh_space_2, grh_grading_2, grh_space_quot_measure, grh_string_map, grh_splitting_zero_term, grh_aut_char, grh_unipotent, grh_grading_shift, grh_hyp_sum, grh_grade_zero_part_splitting, grh_incl_matrix, grh_splitting_comp]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ArrowPair.integral_constTermAtT_mul"
  module: "New.Seesaw.DoubleLiftValue"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/DoubleLiftValue.lean"
  lines: "58-118"
  statement_hash: "ec8117fc71c5"
  proof_hash: "d6533c2c2b97"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and Weil data. Let $`\iota,\iota',\iota'',X,X',X'',X_0,q`$ be finite sets. Let $`V,V',V''`$ be [Hermitian spaces with adelic frames](../definitions/grh_space_2.md) on the index sets $`\iota,\iota',\iota''`$ and with sign functions $`\varepsilon,\varepsilon',\varepsilon''`$ taking values in $`\{\pm1\}`$. Fix $`N\in E`$ and $`s,s',s''\in\mathbb N`$, and let $`Y,Y',Y''`$ be [gradings](../definitions/grh_grading_2.md) of $`(V,N,X,s)`$, $`(V',N,X',s')`$, and $`(V'',N,X_0,s'')`$, respectively. Fix an [arrow pair](../definitions/grh_arrow_pair_2.md) $`\mathsf A`$ for $`(Y,Y',Y'')`$ with model data $`(X'',q)`$. In particular, its string conditions are that $`s`$ is odd, $`s'=\max(s-1,0)`$, $`s''=\max(s'-1,0)`$, and $`c_{Y'}=c_Y`$.

Write $`G_V,G_{V'},G_{V''}`$ for the adelic unitary groups in the given frames. For a finite set $`A`$ write $`I_A`$ for the [standard definite space](../definitions/grh_std_space_2.md) over $`E`$, $`G_A`$ for its adelic unitary group, and $`\mu_{I_A}`$ for its [cutoff-weighted quotient measure](../definitions/grh_space_quot_measure.md) on $`G_A`$. Write $`B_Y,B_{Y'}`$ for the Bessel subgroups and $`\mu_Y,\mu_{Y'}`$ for their [Bessel measures](../definitions/grh_bessel_measure.md). These measures are on the adelic groups or subgroups themselves and use the chosen cutoffs for integration over the corresponding left rational quotients. Write $`i_Y,i_{Y'},i_{Y''}`$ for the inclusions of the definite factors, with domains $`G_X,G_{X'},G_{X_0}`$, respectively. The embedding $`e_{\mathsf A}`$ of the residual group of $`\mathsf A`$ has domain $`G_{X_0}`$ and codomain $`G_{X''}`$.

Put $`T=\mathsf T_{Y,Y'}`$ and $`T'=\mathsf T_{Y',Y''}`$, the [string maps](../definitions/grh_string_map.md), and let $`S=\binom{T^*}{T'}`$ be the [stacked string map](../definitions/grh_stacked_t.md) $`\mathbf T_{Y,Y',Y''}`$, where $`*`$ is the adjoint for the rational Gram matrices. Put $`W=\mathrm{Hom}(V',V^-\oplus V'')`$ and $`W_1=\mathrm{Hom}(I_{X'},I_X^-\oplus I_{X''})`$, using the [opposite spaces](../definitions/grh_flip_space.md) with their frames. Denote the [zero-term map](../definitions/grh_splitting_zero_term.md) of the [splitting attached](../definitions/grh_arrow_pair_splitting.md) to $`\mathsf A`$ $`\Sigma_{\mathsf A}`$ by $`Z_{\Sigma_{\mathsf A}}\colon\mathcal S(W)\to\mathcal S(W_1)`$. For a splitting with adelic embedding $`i_{\mathbb A}`$ and isotropic frame $`k_{\mathbb A}`$ indexed by a finite set $`J`$, the zero term at $`y`$ is the Haar probability mean of $`h(i_{\mathbb A}y+k_{\mathbb A}v)`$ over $`v\in\mathbb A_E^J/E^J`$. Write $`R(w)=\varrho_{U\to U'}(w)`$ for the [Heisenberg operator of the homomorphism](../definitions/grh_hom_heis_op.md) $`w`$ on the Hom space appropriate to the matrix $`w`$, and write $`f\star f'`$ for the [arrow product](../definitions/grh_arrow_product.md), the bounded bilinear map that combines the two data after the scaled adjoint change of coordinates on the first. Here $`\mathcal S`$ is the Banach space of Weil data.

For a character $`a`$ and a finite index set $`A`$ put $`a_A=a\upsilon_{U(1)}^{\lfloor |A|/2\rfloor}`$, the [rank twist](../definitions/grh_rank_twist.md), where $`\upsilon_{U(1)}`$ is the restriction of the splitting character to the norm-one adeles. Write $`C^a_{Y,Y'}(f;g,r)`$ for the positive-degree [constant term at the string map](../definitions/grh_const_term_at_t.md) $`T`$ of the pair Weil translate of $`f`$ by $`(g,r)`$ with scalar twist $`a_\iota(\det r)a_{\iota'}(\det g)^{-1}`$. Use $`C^b_{Y',Y''}`$ for the corresponding constant term at $`T'`$, with the indices of $`V'`$ and $`V''`$. Positive degree means that the target grade exceeds the source grade. The constant term at a matrix $`w`$ is the rational-quotient mean of $`R(w)`$ applied to the datum, evaluated at the positive-degree matrix in the Hom adelic frame. Write $`\omega^{(3)}_{a,b}(x,y,l)`$ for the [triple Weil operator](../definitions/grh_triple_weil.md) on $`W_1`$ for the three spaces $`I_X,I_{X'},I_{X''}`$, and $`\theta_{W_1}`$ for its theta functional.

There exists $`z\in\mathbb C`$ such that for every pair $`a,b\in\widehat{[U(1)]}`$ of [continuous circle-valued characters of the norm-one adeles trivial on rational points](../definitions/grh_aut_char.md), every $`f\in\mathcal S(\mathrm{Hom}(V,V'))`$ and $`f'\in\mathcal S(\mathrm{Hom}(V',V''))`$, every $`k\in G_{X_0}`$, every $`P\colon G_V\to\mathbb C`$, and every $`t\in G_V`$, the following holds if $`P`$ is [generic](../definitions/grh_grading_is_generic.md) for $`Y`$. Here generic means that $`P`$ is continuous, is left invariant under the [rational Bessel subgroup](../definitions/grh_rat_bessel.md) $`B_Y(E)`$, and for every $`g\in G_V`$ and every $`u`$ in the [unipotent subgroup](../definitions/grh_unipotent.md) $`N_Y`$ for which $`M_V(u)-1`$ raises grades by at least two, satisfies $`P(ug)=\psi_E((j/2)\mathrm{tr}(\mathsf L_Y\,M_V(u)))P(g)`$, with $`\mathsf L_Y`$ the [shift matrix](../definitions/grh_grading_shift.md) of $`Y`$ and $`M_V(u)`$ the [matrix in rational coordinates](../definitions/grh_rat_coord_matrix.md) and $`\psi_E`$ the standard adelic additive character. Set
```math
 F(g,r)=P(gt)C^a_{Y,Y'}(f;g,r)C^b_{Y',Y''}(f';r,i_{Y''}(k)).
```
Then
```math
\int_{B_{Y'}}\!\int_{B_Y}F(g,r)\,d\mu_Y(g)\,d\mu_{Y'}(r)
=\int_{G_X}P(i_Y(x)t)\left(z\int_{G_{X'}}\theta_{W_1}\!\left(\omega^{(3)}_{a,b}(x,y,e_{\mathsf A}(k))\,Z_{\Sigma_{\mathsf A}}\bigl(R(S)(f\star f')\bigr)\right)\,d\mu_{I_{X'}}(y)\right)d\mu_{I_X}(x).
```

## Proof

Let $`L=\mathbb H_q\oplus(I_X^-\oplus I_{X''})`$ be the [sum with a hyperbolic space](../definitions/grh_hyp_sum.md) and $`W_0=\mathrm{Hom}(I_{X'},L)`$. Write $`Z_0`$ for the zero term of the [splitting over the weight-zero part](../definitions/grh_grade_zero_part_splitting.md) of the [degree-zero Hom space](../definitions/grh_hom_zero_part.md) $`\mathrm{Hom}(Y',Z_{\mathsf A})`$, from $`W`$ to $`W_0`$, and $`Z_1`$ for the zero term of the splitting induced on $`\mathrm{Hom}(I_{X'},L)`$ by removing the $`q`$ hyperbolic planes from $`L`$. Write $`i_j,k_j`$ for the residual embedding and isotropic frame of splitting $`j`$ in adelic coordinates, and $`J_j`$ for the column set of $`k_j`$. In the [composite splitting](../definitions/grh_splitting_comp.md) the intermediate adelic frame cancels, so the residual embedding is $`i_0i_1`$ and the isotropic frame has column blocks $`k_0,i_0k_1`$. For $`h\in\mathcal S(W)`$ and any residual vector $`y`$, two applications of the [pointwise zero-term formula](grh_zero_term_apply.md) give
```math
 (Z_1Z_0h)(y)=\int_{Q_1}\int_{Q_0}h(i_0i_1y+k_0v+i_0k_1b)\,dv\,db,
 \qquad Q_j=\mathbb A_E^{J_j}/E^{J_j},
```
with Haar probability measure on each quotient. A rational shift of $`v`$ or $`b`$ adds a rational vector in the adelic frame of $`W`$. Both column blocks are isotropic, orthogonal to each other and orthogonal to $`i_0i_1y`$. Thus the phase in [theta quasi-periodicity under rational translations](grh_apply_vec_at_point_add.md) is one for either shift, and the continuous integrand descends to $`Q_0\times Q_1`$. Concatenating the coordinates identifies this product with the compact additive quotient for $`J_0\sqcup J_1`$ and carries product Haar probability to Haar probability. By Fubini the iterated integral is the single mean $`(Z_{\Sigma_{\mathsf A}}h)(y)`$. Since this holds for every $`y`$ and $`h`$, [extensionality by theta evaluation](grh_data_ext.md) gives $`Z_{\Sigma_{\mathsf A}}=Z_1Z_0`$. For a matrix $`A`$ from a space $`U`$ to a space $`U'`$ write $`[A]`$ for its Hom frame vector, obtained by vectorizing $`x_{U'}^{-1}Ax_U`$, where $`x_U,x_{U'}`$ are the adelic frames. Thus $`R(A)=\rho([A])`$, where $`\rho`$ denotes the Heisenberg action. By [the adelic evaluation by the theta functional](grh_space_theta_u3f1.md), $`\theta(\rho(v)h)=h(v)`$ in every space used below.

Write $`d,d',d''`$ for the grades of $`Y,Y',Y''`$. The weight of an entry $`(p,l)`$ of a matrix in $`W`$ is $`w(p,l)=(d\sqcup d'')(p)-d'(l)`$. Write $`J_+`$ for the index set of entries of positive weight. Let $`\pi_+`$ on each of the three Hom matrix spaces set its entries of nonpositive weight to zero. The first splitting has rational isotropic frame given by the standard coordinate vectors of $`J_+`$, by the definition of that splitting. Thus its adelic isotropic frame sends an array $`v`$ on $`J_+`$ to $`[\widetilde v]`$ in $`W`$, with $`\widetilde v`$ the extension by zero. This is [the adelic action of the splitting frame on positive-weight vectors](grh_k_adelic_mul_vec.md) in Hom frame coordinates.

Choose $`\eta\ne0`$ from [the factorization of the theta functional on the arrow product](grh_theta_arrow_product.md), so that the theta functional of $`u\star u'`$ is $`\eta`$ times the product of the two theta functionals. We first establish, for arbitrary edge data $`u,u'`$ and edge matrices $`A,B`$, the identity
```math
 C_{Y,d'}(u;A)\,C_{Y',d''}(u';B)
 =\eta^{-1}\bigl[Z_0\bigl((R(A)u)\star(R(B)u')\bigr)\bigr](0).
```
Here $`C_{Y,d}`$ is the [constant term along maps of positive degree](../definitions/grh_grading_const_term.md). The [entry formula for the form adjoint](grh_form_adjoint_apply.md) uses a transpose, conjugation, reversal of each string, and multiplication by rational Gram entries. [String reversal negates the grade](./grh_grade_of_string_reversal.md), so the weight of an entry of $`C^*`$ equals the weight of its corresponding entry of $`C`$. In particular $`\pi_+(C^*)=(\pi_+C)^*`$. The additive map from the product of the two full adelic edge matrix spaces to arrays on $`J_+`$ given by restricting $`\binom{C^*}{D_2}`$ to $`J_+`$ is continuous and sends rational matrices to rational arrays. It is surjective. Extend an array by zero, separate its two row blocks, and take the adjoint of the first block to obtain a preimage, using that taking the adjoint twice recovers the matrix.

The induced continuous surjection from the product of the two rational-vector quotients onto the array quotient pushes product Haar probability to Haar probability. Fubini therefore computes the array mean as the iterated mean of the pullback. Apply this to the function on arrays given by evaluating $`(R(A)u)\star(R(B)u')`$ on the first splitting's isotropic frame. This function is continuous and rational-periodic along the isotropic frame at the residual vector zero. The rational-vector quotients are compact, since [the rational vectors form a lattice of covolume one](../library/tate_fourier_analysis/assets/lib_adele_fundamental_domain_volume.md). The pulled-back evaluation at $`(C,D_2)`$ is the theta functional after Heisenberg translation by the stack $`\binom{(\pi_+ C)^*}{\pi_+D_2}`$. By [the Heisenberg equivariance of the arrow product](grh_hom_heis_op_arrow_product.md), this is theta applied to the arrow product of $`R(\pi_+C)R(A)u`$ and $`R(\pi_+D_2)R(B)u'`$. By the choice of $`\eta`$ and the theta evaluation formula, it equals $`\eta`$ times the product of the two evaluations used in the edge constant terms. On each edge Hom space, the Gram matrix is the tensor product of the target Gram matrix with the transposed inverse source Gram matrix; since each grading's Gram matrix pairs only opposite grades, two entries of the Hom space pair nontrivially only when their degrees sum to zero. The image of $`\pi_+`$ is therefore isotropic, so the rational-translation phase is $`1`$ on each edge and each continuous edge evaluation descends to its compact rational-vector quotient and is integrable there. Pulling the outer factor out of the inner integral (which holds both by integrability on each compact quotient and unconditionally by scalar linearity of the Bochner integral) factors the iterated probability mean into the product of the two edge constant terms, giving the claimed identity by [the pointwise formula for the zero term](grh_zero_term_apply.md).

Let $`\kappa_1`$ and $`\kappa_2`$ be the constants from [the reduction of a Bessel integral to a periodic mean](grh_integral_bessel_measure_eq_of_mean.md) for $`Y`$ with the identity embedding of its grade-one index set and for $`Y'`$ with the grade-one injection $`\gamma_{\mathsf A}`$ of $`\mathsf A`$, respectively. Each constant precedes the choice of test function in that lemma. Fix $`a,b,f,f',k,P,t`$ as in the statement. The two-variable function $`F`$ is continuous. Indeed the product identity above expresses the product of the constants as one evaluation of a bounded zero-term operator applied to a bounded bilinear product. The two pair Weil translates depend continuously on their group variables, and $`P`$ is continuous. The function $`F`$ is separately left invariant under the rational Bessel subgroups of $`Y`$ and $`Y'`$. For the first variable use the rational invariance of $`P`$ and [the invariance of the constant term at the string map under rational Bessel translations](grh_const_term_at_t_rat_mul.md) on the first edge. For the second use that lemma on the target of the first edge and on the source of the second edge. The two string-length equalities in $`\mathsf A`$ give the length hypotheses of the lemma.

For every $`u\in N_Y`$, the oddness of $`s`$ gives $`M_V(u)-1`$ degree at least two by [the grade-raising property for odd strings](grh_has_degree_ge_two_of_odd.md). The matrix $`T`$ has degree at least $`-1`$ by [the degree bound for the string map](grh_has_degree_ge_neg_one_string_map.md), so $`T(M_V(u)-1)`$ has degree at least one by the degree bound for products. The target grade changes sign under string reversal. Hence [the transformation of the constant term of a generic function under unipotent translation](grh_gap_unipotent_mul_const_term.md) applies with the translating matrix equal to $`T`$ and the argument of $`P`$ equal to $`i_Y(x)t`$. Its quotient of bicharacter values is one because the numerator and denominator are both the value at $`(TM_V(u),T)`$, and bicharacter values have modulus one. The second edge is independent of $`g`$. It follows that $`F(ui_Y(x),r)=F(i_Y(x),r)`$ for every $`x\in G_X`$ and $`r\in B_{Y'}`$. For each $`r`$ the first Bessel mean formula applies with constant function of the additive row variable and mean $`F(i_Y(x),r)`$. This mean is continuous and rationally left invariant in $`x`$, since the inclusion of the definite factor sends rational points into $`B_Y(E)`$. The probability mean of a constant is that constant. We obtain
```math
 \int_{B_Y}F(g,r)\,d\mu_Y(g)=\kappa_1\int_{G_X}F(i_Y(x),r)\,d\mu_{I_X}(x).
```

The function $`(r,x)\mapsto F(i_Y(x),r)`$ is continuous and invariant under the product of the rational Bessel subgroup in $`B_{Y'}`$ and the rational subgroup of $`I_X`$ in $`G_X`$. These subgroups are cocompact by [the cocompactness of the rational Bessel subgroup](grh_is_cocompact_rat_bessel.md) and [the cocompactness of the rational unitary subgroup for definite signs](grh_exists_is_compact_of_definite.md), since $`I_X`$ has constant sign $`+1`$. For $`B_{Y'}`$, take a compact set $`C`$ meeting every left orbit of $`\Gamma=B_{Y'}(E)`$, and write $`d\mu_{Y'}=\chi_{\mathrm{cut}}\,dm`$ for its cutoff times left Haar measure. Every orbit meets $`C`$, so $`\sum_{\gamma\in\Gamma}\mathbf 1_C(\gamma g)\ge1`$. Tonelli, left invariance of $`m`$, and the [counting cutoff identity, part 3](grh_adelic_cutoff_finite_volume_level.md), for this discrete rational subgroup give
```math
 \mu_{Y'}(B_{Y'})\le\int_{B_{Y'}}\chi_{\mathrm{cut}}(g)\sum_{\gamma\in\Gamma}\mathbf 1_C(\gamma g)\,dm(g)
 =\int_C\sum_{\gamma\in\Gamma}\chi_{\mathrm{cut}}(\gamma^{-1}u)\,dm(u)=m(C)<\infty.
```
For the framed Hermitian space $`I_X`$, [finite mass of the unitary quotient measure, part 5](grh_adelic_cutoff_finite_volume_level.md), gives $`\mu_{I_X}(G_X)<\infty`$. The product of the two compact sets meeting the rational orbits meets every product orbit. Continuity bounds $`|F(i_Y(x),r)|`$ on this compact set, and rational invariance gives the same bound everywhere. The product measure is finite, so the function is integrable and Fubini permits integration first in $`r`$ and then in $`x`$.

Fix $`x\in G_X`$. For $`y\in G_{X'}`$ let $`u_{x,y}`$ and $`u'_{y,k}`$ be the pair Weil translates of $`f`$ at $`(i_Y(x),i_{Y'}(y))`$ and of $`f'`$ at $`(i_{Y'}(y),i_{Y''}(k))`$, with their respective rank twists. Set $`Q_{x,y}=u_{x,y}\star u'_{y,k}`$. For $`n\in N_{Y'}`$ write $`m=M_{V'}(n)`$ in rational coordinates. Applying [the transformation of the constant term under grade-raising elements](grh_const_term_mul.md) to the two edges changes the arguments from $`T,T'`$ to $`m^{-1}T,T'm`$, respectively, while the Weil data become $`u_{x,y},u'_{y,k}`$. Here $`m^{-1}T`$ refers to the matrix of the inverse group element times $`T`$. The application uses the unipotent case of that lemma, with the identity at the other end of each edge. Membership in the unipotent subgroup supplies the degree-one condition through [the description of the unipotent subgroup in rational coordinates](grh_mem_unipotent.md), and the grade on each target changes sign under reversal. The first matrix has adjoint $`T^*m`$, by [the form adjoint of a matrix multiplied by a unitary element](grh_form_adjoint_rat_coord_matrix_mul.md). The product identity and the [Heisenberg equivariance of the arrow product](./grh_hom_heis_op_arrow_product.md) therefore give
```math
 F(i_Y(x),ni_{Y'}(y))=\eta^{-1}P(i_Y(x)t)\bigl[Z_0 R(Sm)Q_{x,y}\bigr](0).
```

We now identify the row variable for the second Bessel mean formula. Put $`\Delta=S(m-1)`$. The adjoint preserves the degree bound on $`T`$, and $`T'`$ has degree at least $`-1`$, so $`S`$ has degree at least $`-1`$. Since $`m-1`$ has degree at least one, $`\Delta`$ has weight at least zero. Every target grade $`d\sqcup d''`$ is even. This follows from the odd lengths of the nonempty strings in $`Y`$ and $`Y''`$, with the case $`s'=0`$ giving $`s''=0`$ and an empty last string. The string grades of $`Y'`$ are odd because $`s'`$ is even. Thus a weight-zero entry of $`\Delta`$ has its column in the $`X'`$ block and its row of grade zero. For $`v\in X'`$ let $`e'(v)=e_{Y'}(v)`$ be its image under the grading bijection of $`Y'`$, and let $`\lambda(j_0)=\gamma_{\mathsf A}(j_0)`$ be the basis index selected by the grade-one injection for $`j_0\in q`$. Define the row array
```math
 b(n)_{j_0,v}=c_{Y'}(m-1)_{\lambda(j_0),e'(v)},\qquad (j_0,v)\in q\times X'.
```
This is the row in the reduction of the Bessel integral for the second application. Let $`Z_{\mathsf A}=(j_Z,A_Z)`$ be the weight-zero identification of $`\mathsf A`$, with index map $`j_Z`$ and inclusion matrix $`A_Z`$. At a grade-zero row $`p=j_Z(a_0)`$, the entry formula for the stacked map, followed by multiplication by $`m-1`$, gives
```math
 \Delta_{p,e'(v)}=\sum_{j_0\in q}(A_Z)_{p,(2,j_0)}\,b(n)_{j_0,v},
```
where $`(2,j_0)`$ denotes the column of $`j_0`$ in the second copy of $`q`$. The rational coefficients are viewed diagonally in the adeles. The isotropic frame of the [tautological splitting](../definitions/grh_remove_planes.md) selects the second copy of $`q`$ in the hyperbolic space. The induced frame on the Hom space tensors this inclusion with the transpose of the Gram matrix of $`I_{X'}`$, which is the identity. Likewise the definition of the [weight-zero part of the Hom space](../definitions/grh_grade_zero_part_hom.md) gives the first splitting's rational embedding as $`A_Z`$ tensored with the coordinate inclusion of $`X'`$. The displayed entry formula therefore identifies the weight-zero component with the composite of that embedding and the second isotropic frame applied to $`b(n)`$. This composite vanishes off the weight-zero entries by the support of $`A_Z`$. Conversion to the adelic frame cancels the intermediate frame of $`W_0`$. Writing $`i_{0,\mathbb A}`$ for the first splitting's adelic embedding and $`k_{j,\mathbb A}`$ for the two adelic isotropic frames, we obtain
```math
 [\Delta]=k_{0,\mathbb A}(\Delta|_{J_+})+i_{0,\mathbb A}k_{1,\mathbb A}b(n).
```
The positive-weight component here uses the coordinate formula for $`k_{0,\mathbb A}`$ proved above.

The adjoint of the stack $`S`$ for the form with first summand negated is $`(-T,\,(T')^*)`$. By [the adjoint products of the string map](grh_form_adjoint_string_map_mul_string_map.md) on the first edge, $`TT^*=\mathsf L_{Y'}`$ because $`c_{Y'}=c_Y`$. The first identity of the same result on the second edge gives $`(T')^*T'=\mathsf L_{Y'}`$. Consequently $`S^*S=0`$, so $`\mathrm{tr}(S^*\Delta)=0`$. The [trace formula for the Hom bicharacter](grh_hom_bicharacter_eq.md) yields $`\beta([\Delta],[S])=1`$. The two summands in $`[\Delta]`$ also pair trivially for $`\beta`$, by the coordinate formula for $`\beta`$ along a splitting, since they lie in the first isotropic frame and the first residual space. By the Heisenberg multiplication law we may therefore write $`R(Sm)=\rho(k_{0,\mathbb A}\Delta|_{J_+})\rho(i_{0,\mathbb A}k_{1,\mathbb A}b(n))R(S)`$. The first factor is a translation along the isotropic frame of the first splitting, so [invariance of its zero term](grh_zero_term_rho_k_adelic.md) removes it. In the pointwise mean it shifts the integration variable by $`\Delta|_{J_+}`$, which preserves Haar probability. For the second factor put $`w=k_{1,\mathbb A}b(n)`$. At a residual vector $`\xi`$, the [pointwise Heisenberg action](grh_u3f1_apply.md) on a datum translated by $`i_{0,\mathbb A}w`$ contributes the phase
```math
 \beta_W(i_{0,\mathbb A}\xi+k_{0,\mathbb A}v,i_{0,\mathbb A}w)=\beta_{W_0}(\xi,w).
```
Here $`k_{0,\mathbb A}`$ is orthogonal to the residual space and $`i_{0,\mathbb A}`$ is an isometry. The phase is independent of $`v`$, and the remaining mean evaluates the zero term at $`\xi+w`$. Hence $`Z_0\rho(i_{0,\mathbb A}w)=\rho_{W_0}(w)Z_0`$. Evaluation at zero and the theta evaluation formula now give
```math
 F(i_Y(x),ni_{Y'}(y))=\eta^{-1}P(i_Y(x)t)\bigl[Z_0 R(S)Q_{x,y}\bigr](k_{1,\mathbb A}b(n)).
```

For fixed $`x,y`$, the expression on the right with $`b(n)`$ replaced by a free array $`\mathbf b`$ is continuous and periodic modulo the rational arrays on $`q\times X'`$, by the periodicity along the isotropic frame for the second splitting at zero. Its mean is $`\eta^{-1}P(i_Y(x)t)\theta_{W_1}(Z_{\Sigma_{\mathsf A}} R(S)Q_{x,y})`$ by the pointwise formula for the zero term, composition of zero terms, and evaluation at zero.

To identify this mean, [the invariance of the string map under the definite factors](grh_incl_x_mul_string_map_mul_incl_x_inv.md) shows that the definite group elements at the ends of each edge fix its string map under the matrix action $`A\mapsto hAg^{-1}`$ in rational coordinates. Hence the Heisenberg covariance of the dual-pair Weil representation commutes the corresponding pair Weil translates with $`R(T)`$ and $`R(T')`$. Together the [Heisenberg equivariance of the arrow product](./grh_hom_heis_op_arrow_product.md) and [the equivariance of the arrow product for rank-twisted Weil operators](grh_arrow_product_twisted_pair_weil.md) express $`R(S)Q_{x,y}`$ as the full-space triple Weil translate of $`R(S)(f\star f')`$ by $`(i_Y(x),i_{Y'}(y),i_{Y''}(k))`$. Finally [the intertwining of the triple Weil actions by the constant term](grh_zero_term_splitting_triple_weil.md) carries that translate through $`Z_{\Sigma_{\mathsf A}}`$. Thus the mean in the row variable is
```math
 M_x(y)=\eta^{-1}P(i_Y(x)t)\theta_{W_1}\!\left(\omega^{(3)}_{a,b}(x,y,e_{\mathsf A}(k))\,Z_{\Sigma_{\mathsf A}} R(S)(f\star f')\right).
```
This is continuous in $`y`$. In the definition of $`\omega^{(3)}_{a,b}`$, the determinant characters are continuous, the block-sum and sign-change maps are continuous in matrix coordinates, the Hom action is continuous, and the Weil action and theta evaluation are continuous. It is rationally left invariant in $`y`$ by [the rational left invariance of the triple Weil theta function](grh_theta_triple_weil_rat_mul.md), taking the rational multiplier of the first variable to be the identity.

The function $`r\mapsto F(i_Y(x),r)`$ is continuous and rationally left invariant as proved above. Its unipotent restriction is the required function of the row $`b(n)`$, whose periodicity, mean, continuity of the mean and rational invariance have now been verified. The second Bessel mean formula yields $`\int_{B_{Y'}}F(i_Y(x),r)\,d\mu_{Y'}(r)=\kappa_2\int_{G_{X'}}M_x(y)\,d\mu_{I_{X'}}(y)`$. Combining the two formulas in the order justified by Fubini gives the asserted equality with $`z=\kappa_1\kappa_2\eta^{-1}`$. The choices of the three constants precede all the universally quantified inputs.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/DoubleLiftValue.lean#L58-L118)

```lean
/-- For a pair D there is one constant z such that, for generic P on U(V), the integral over
[B] × [B'] of P(gt) times the two constant terms at T, T' equals z∫_{[U(X)]} P(gt) ∫_{[U(X')]}
θ(Ω(g, r, D.embX k) ev ϱ(T*, T')(f ⊗ f')), ev the zero term along `ArrowPair.splitting`. -/
lemma ArrowPair.integral_constTermAtT_mul (D : ArrowPair X'' q Y Y' Y'') : ∃ z, ∀ a b f f' k P t,
  Y.IsGeneric P → let F g r := P (g * t) * Y.constTermAtT Y' (rankTwist a) f g r *
    Y'.constTermAtT Y'' (rankTwist b) f' r (Y''.inclX k)
  ∫ r, ∫ g, F g r ∂Y.besselMeasure ∂Y'.besselMeasure = ∫ g, P (Y.inclX g * t) * (z * ∫ r,
    θ _ (tripleWeil a b (g, r, D.embX k) (D.splitting.zeroTerm (homHeisOp (stackedT Y Y' Y'')
    (arrowProduct f f')))) ∂(stdSpace E _).quotMeasure) ∂(stdSpace E X).quotMeasure := by
  obtain ⟨⟨z, h, M⟩, B, ⟨κ, K⟩, O, ⟨⟩, ⟨⟩, c⟩ := theta_arrowProduct V V' V'',
    Y.formAdjoint_apply Y', Y.integral_besselMeasure_eq_of_mean (.refl _), D.string_spec
  have hz f f' w w' : Y.constTerm Y'.gradeOf f w * Y'.constTerm Y''.gradeOf f' w' =
    z⁻¹ * D.homZeroPart.splitting.zeroTerm (arrowProduct (homHeisOp w f) (homHeisOp w' f')) 0 := by
    rw [eq_inv_mul_iff_mul_eq₀ h, Splitting.zeroTerm_apply,
      ← quotMean_quotMean (_root_.ratVectors ..) _ (_root_.ratVectors ..) (.mk' (fun a ↦
      matToVec ((V.formAdjoint V' (vecToMat a.1)).fromRows (vecToMat a.2)) ∘ val) (id _)) _ _
      (val_injective.surjective_comp_right.forall.2 fun b ↦ ⟨(matToVec (V'.formAdjoint V
      (vecToMat b).toRows₁), matToVec (vecToMat b).toRows₂), by simp [-vecToMat]⟩)]
    any_goals rintro _ ⟨a, ⟨⟩⟩ _ ⟨b, ⟨⟩⟩
    any_goals simp [↓isContPeriodic_along_k, continuous_pi_iff, mem_ratVectors, B, ← map_mul,
      ratAdeles, -continuous_prodMk, funext_iff, add_mul, mul_add] <;> constructor <;> fun_prop
    simp_rw [constTerm, quotMean, ← integral_mul_const, ← integral_const_mul, ← θ_ϱ, ← M,
      ← homHeisOp_arrowProduct, homHeisOp, ← x_inv_mulVec_matToVec, mulVec_zero, zero_add]; congr!
    apply (kAdelic_mulVec _ rfl _).symm.trans (congrArg ..) <;> simp +contextual [funext_iff, B]
  refine (Y'.integral_besselMeasure_eq_of_mean D.gradeOne).imp' (κ * · * z⁻¹) ?_; introv H Q F
  have C : Continuous ↿F := Q.rec (by simp [F, *]; fun_prop)
  have L r : Y.ratBessel.FixesLeft (F · r) := fun _ o ↦
    (by simp [F, Q.2 _ o, ← constTermAtT_rat_mul ⟨_, o⟩ 1 ·])
  have R g : Y'.ratBessel.FixesLeft (F g) := fun δ l r ↦ by
    simp [F, ← constTermAtT_rat_mul 1 ⟨_, l⟩ g r, ← constTermAtT_rat_mul ⟨_, l⟩ 1 r]
  simp_rw [fun r ↦
    K (L r) C.along_fst (fun n l ↦ by simp [F, mul_assoc n, -mul_assoc, Q.unipotent_mul_constTerm
    Y'.gradeOf_stringReversal l (Y.hasDegreeGe_two_of_odd O l) (Y.hasDegreeGe_neg_one_stringMap.mul
    (Y.hasDegreeGe_two_of_odd O l))]) (fun a ↦ ⟨⟨continuous_const, by simp⟩, quotMean_const
    (F (Y.inclX a) r)⟩) (by fun_prop) (by simp +contextual [L, ↓inclX_mem_ratBessel]), mul_assoc,
    ← integral_const_mul z⁻¹, mul_left_comm (P _), ← integral_const_mul (P _), integral_const_mul κ]
  rw [integral_integral_swap (integrable_of_cocompact
    (cocompact_prod Y'.isCocompact_ratBessel (stdSpace ..).exists_isCompact_of_definite)
    (by fun_prop) (by simp +contextual [*, ↓inclX_mem_ratBessel]))]; congr with x
  refine H (R _) C.along_snd (fun n o g ↦ ?_) (fun _ ↦ ⟨isContPeriodic_along_k .., by
    simp_rw [← Splitting.zeroTerm_apply, ← D.zeroTerm_splitting_tripleWeil, stackedT,
      homHeisOp_arrowProduct, ← arrowProduct_twistedPairWeil, pairWeil_homHeisOp,
      inclX_mul_stringMap_mul_inclX_inv, ← homHeisOp_arrowProduct, ← smul_eq_mul, ← map_smul,
      splitting, zeroTerm_comp]; rfl⟩) (by simp [tripleWeil, -circleChar_inv_apply]; fun_prop)
    (one_mul x ▸ by simp +contextual [↓theta_tripleWeil_rat_mul])
  rw [← θ_ϱ, ← zeroTerm_rho_iAdelic, ← zeroTerm_rho_kAdelic
    ((matToVec (stackedT Y Y' Y'' * (V'.ratCoordMatrix n - 1)) - _) ∘ val), (heisRep _).2,
    (by simp [D.homZeroPart.splitting.beta_eq_coords] : Heisenberg.β .. = 1), kAdelic_mulVec _ rfl,
    iAdelic, Space.ratMap, Matrix.mul_assoc, ← mulVec_mulVec, ← mulVec_add, sub_add_cancel,
    x_inv_mulVec_matToVec, (heisRep _).2, ← homBicharacter, homBicharacter_eq, ← Matrix.mul_assoc]
  · simp [F, one_mul (Y.inclX x) ▸ Y.constTerm_mul Y'.gradeOf_stringReversal (.inr ⟨_,
      Y'.mem_unipotent.1 o⟩) _, one_mul (Y''.inclX k) ▸ Y'.constTerm_mul Y''.gradeOf_stringReversal
      (.inr ⟨o, Y''.mem_unipotent.1 _⟩) _ _, stackedT, ↓show ∀ A B, V'.formAdjoint (flipSum V V'')
      (A.fromRows B) = (-V'.formAdjoint V A).fromCols (V'.formAdjoint V'' B) by simp [formAdjoint,
      flipSpace], formAdjoint_stringMap_mul_stringMap, c, Matrix.mul_sub]
    simp [hz, ← homHeisOp_arrowProduct, formAdjoint_ratCoordMatrix_mul]
  intro p r; obtain h | ⟨⟨⟩, ⟨⟩⟩ := not_or_of_imp (D.homZeroPart.mem_range_index p).2
  · simp [D.homZeroPart.incl_eq_zero,
      h, ↓HasDegreeGe.mul (w'' := Y.gradeOf ⊕ᵥ Y''.gradeOf) (x := stackedT Y Y' Y'') (Sum.rec (by
      simp +contextual [stackedT, B, Y.hasDegreeGe_neg_one_stringMap _, add_comm])
      Y'.hasDegreeGe_neg_one_stringMap) (Y'.mem_unipotent.1 o) le_rfl p.1 p.2 (by omega)]
  simp [homZeroPart, GradeZeroPart.hom, D.stackedT_apply, homTarget, removePlanes, inclMatrix,
    Fintype.sum_prod_type, apply_ite toAdele, Finset.sum_mul,
    Finset.sum_comm, kAdelic, Matrix.mul_assoc]
```
