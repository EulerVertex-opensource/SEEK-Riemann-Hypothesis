---
type: lemma
title: "Existence of a standard filling level on a finite product of local completions"
status: draft
source:
  kind: note
depends_on: [grh_mem_lat_stabilizer_iff, lib_finite_adele_character_annihilator_inverse_different, grh_gen_index_eq_inv_prod_norm, grh_distrib_haar_char_gl_eq_det, grh_exists_orthonormal_ud4, grh_is_unimodular_lat_middle, grh_ideal_zeta_loc_prod_le, grh_g_idele_val, grh_gap_exists_is_lattice_level, grh_exists_to_places_eq, grh_ideal_zeta_int_adeles_pow_le, grh_is_adelic_ohat, grh_exists_i_c0, grh_star_norm_neg_one_mul_self, lib_module_local_field, grh_map_split_gram_lat_middle, grh_mem_unitary_level_of_bessel_u_mul, grh_unitary_level_one, grh_adele_of_local_eval_places_mul, grh_continuous_adele_of_local, grh_continuous_psi_f, grh_forall_self_dual_char_mul_eq_one_iff, grh_is_open_int_gl, grh_is_open_integral_off, grh_loc_prod_o_eq_map_eval_places, grh_locally_integrable_sqrt_inv_norm, grh_map_restrict_haar_eq, grh_map_smul_eq_inv_distrib_haar_char_smul, grh_mem_ohat_iff, grh_set_integral_char, grh_u_continuous_map]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_weil_data, grh_integral_place, grh_is_filling_level, grh_trace_one_2, grh_char_on_places, grh_gen_index_2, grh_is_adelic, grh_bessel_index, grh_shape_2, grh_filling_2, grh_lat_middle, grh_split_gram, grh_level_2, grh_is_lattice_level, grh_g_idele, grh_self_dual_char, grh_place_2, grh_stably_unram, grh_filling_g_fin, grh_is_std_level, grh_kf, grh_loc_prod_2, grh_star_stable, grh_eval_places, grh_formalization_conventions, grh_uniformizer_2, grh_is_valuation_pair, grh_semilocal_field, grh_bessel_frame, grh_fi_level, grh_incl_matrix, grh_int_gl_2, grh_integral_off, grh_integral_place_int_units, grh_integral_place_r, grh_is_integral_off, grh_loc_int_2, grh_shape_top, grh_space_2, grh_space_quot_measure, grh_unitary_level, grh_adele_of_local, grh_gf, grh_is_star_stable, grh_u_conj]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.exists_isFillingLevel"
  module: "New.Filling.GlobalToLocal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/GlobalToLocal.lean"
  lines: "102-155"
  statement_hash: "82d7ffcff3ec"
  proof_hash: "95dea7c50461"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type. Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Fix filling data $`S`$ of shape $`\mathfrak s`$ over $`E`$ and suppose $`E`$ is equipped with Weil data $`\mathcal W_E`$. For every finite set $`T`$ of finite places of $`E`$ satisfying $`w\in T\Rightarrow\bar w\in T`$, put $`A=\prod_{w\in T}E_w`$ and $`O=\prod_{w\in T}\mathcal O_{E_w}`$. The set $`T`$ may be empty, in which case $`A`$ is the one-element ring.

Write $`k=|\kappa|`$, $`d=\max\{k-(6\rho+13),0\}`$, $`\iota=\{0,\ldots,d-1\}`$, $`n=\rho+1`$, and $`L=\rho+1+2\rho+5`$. Let $`M=T^{\mathrm{lat}}_S(A)`$ be the lattice-basis Gram matrix indexed by $`\kappa\sqcup\{z\}`$. Its diagonal entries are $`1`$ on $`\kappa\setminus\{k_0\}`$, $`0`$ at $`k_0`$, and $`-N_S`$ at $`z`$. The two entries pairing $`k_0`$ with $`z`$ are $`-1_A`$, and all other off-diagonal entries are $`0_A`$. Let $`J=J_{T^{\mathrm{lat}}_{S,A}}`$ be the Gram matrix obtained by adjoining the $`\rho`$ hyperbolic pairs of the shape.

There exists an integral place structure $`P:\mathrm{integral\,place}(A)`$ and, for this $`P`$, a level $`F\in\mathcal L(\iota,M,L)`$ that is standard relative to $`P`$, where $`\mathcal L(\iota,M,L)`$ is the set of level data for the index set $`\iota`$, Gram matrix $`M`$, and level parameter $`L`$. Thus $`F`$ satisfies the lattice-level conditions. With $`m=L-1`$, it also satisfies

```math
\zeta_O(m)^n\le 1+2^{-n},\qquad m<9n,\qquad 13n\le |\iota|,
```

where $`\zeta_O(m)`$ is the extended nonnegative sum of $`[O:I]^{-m}`$ over ideals $`I`$ of finite index in $`O`$. The unitary group $`U(J)`$ admits a left Haar measure that is also right invariant. Here $`L=3\rho+6`$ is the level parameter, so the middle-space basis of a level has $`L+1=3\rho+7`$ hyperbolic pairs and an orthonormal part indexed by $`\iota`$.

The character of $`P`$ is $`\psi_S^{\mathrm{loc}}(T)`$, the complex-valued character $`x\mapsto\psi_f(-{s^{\mathrm{loc}}}_T(x)/\varpi_S)`$, where $`\varpi_S`$ is the generator of the different in $`S`$, $`\psi_f`$ is the standard finite-adelic additive character, and $`{s^{\mathrm{loc}}}_T`$ extends by zero outside $`T`$. The modulus $`g_F`$ is the image of $`\iota^{\times}(g)`$ under the component projection $`\mathrm{eval\,places}_T`$, as an element of $`A^\times`$. Its underlying tuple is the image of the integer $`\mathbf{g}_S(0)\mathbf{g}_S(1)`$.

## Proof

Fix $`T`$ as in the statement, and write $`\widehat O_E`$ for the ring of integral finite adeles. By the Haar theorem, give each $`E_w`$ its additive Haar measure $`\lambda_w`$ with $`\lambda_w(\mathcal O_{E_w})=1`$, and give $`A`$ the product measure $`\lambda`$. The ring $`A`$ is locally compact and Polish with its Borel structure, and $`O`$ is compact open of measure one. Each $`\mathcal O_{E_w}`$ is the valuation subring of $`E_w`$ ([Definition A.105](../definitions/grh_loc_int_2.md)). Local uniformizers give a tuple in $`O\cap A^\times`$ whose powers tend to zero. For $`a,b\in A`$, choose $`e_w=0`$ if $`\mathcal O_{E_w}b_w\subseteq\mathcal O_{E_w}a_w`$, and $`e_w=1`$ otherwise. Comparability of the two principal submodules gives $`Oa+Ob=O(a-e(a-b))`$ with $`e^2=e`$. For $`T=\varnothing`$, the empty tuple is $`0=1`$, its powers are zero, and the measure is the unit point mass.

Conjugation is continuous, acting by the local isomorphisms at conjugate places and carrying each ring of integers onto the ring of integers at the conjugate place. In particular, $`O`$ is stable under conjugation. The Weil datum ([Definition A.85](../definitions/grh_weil_data.md)) supplies a primitive $`5040`$th root of unity $`\zeta\in E`$, with $`\bar\zeta=\zeta^{-1}`$. Put $`y_E=\zeta^{1260}`$ and $`\omega=\zeta^{1680}`$, of orders four and three, respectively. Then $`y_E^2=-1`$, $`\bar y_E=y_E^{-1}=-y_E`$, and $`\tau_E=-\omega`$ satisfies $`\tau_E+\bar\tau_E=-(\omega+\omega^{-1})=1`$. Both $`y_E`$ and $`\tau_E`$ are algebraic integers, so their diagonal finite adeles lie in $`\widehat O_E`$.

Using the same root of unity to meet the field hypothesis, apply the result “Orthonormalization of unimodular Hermitian matrices over the integral finite adeles” to the $`1\times1`$ matrix $`(-1)`$ over the finite adeles. It is Hermitian and is its own inverse, with both matrices integral. The orthonormalizing matrix $`(c_E)`$ has $`c_E\in\widehat O_E^\times`$ and $`-\bar c_Ec_E=1`$. Projection onto $`T`$ ([Definition A.175](../definitions/grh_eval_places.md)) is unital and commutes with conjugation. Projecting the diagonal images of $`y_E,\tau_E`$ and the adele $`c_E`$ gives $`y,\tau,c_0\in O`$ satisfying $`y^2=-1`$, $`\bar y=-y`$, $`\tau+\bar\tau=1`$, and $`\bar c_0c_0=-1`$. For empty $`T`$ these identities hold in the one-element ring by the same unital projection. Together with compactness, openness, and the valuation-pair property, these identities make $`O`$ adelic in the sense of “Adelic subring property”.

Put $`\delta=-y`$, so $`\delta^{-1}=y`$, and let $`A^-=\{b:\bar b=-b\}`$ and $`B=A^-\cap O`$. The group $`A^-`$ is closed and $`B`$ is a compact open subgroup. Normalize its additive Haar measure $`\nu`$ by $`\nu(B)=1`$. The continuous additive isomorphism $`(a,b)\mapsto\tau ya+b`$ from $`A^-\times A^-`$ to $`A`$ has inverse

```math
x\longmapsto \bigl(-y(x+\bar x),\ \bar\tau x-\tau\bar x\bigr).
```

The factors in both formulas are integral on $`B\times B`$ and on $`O`$, respectively, so the inverse image of $`O`$ is $`B\times B`$. Uniqueness of normalized Haar measure makes the isomorphism measure-preserving. The two inverse coordinates are skew by $`\bar y=-y`$. The inverse identities follow from $`\tau+\bar\tau=1`$ and $`y^2=-1`$.

Write $`e={s^{\mathrm{loc}}}_T`$ for extension by zero and $`p=\mathrm{eval\,places}_T`$ for projection. Set $`\psi(x)=\psi_f(-e(x)/\varpi_S)=\psi_S(e(x))`$. Composition with the additive extension map gives an additive character. Continuity follows from “Continuity of the standard additive character on the finite adeles”, continuity of multiplication by the fixed scalar, and “Continuity of extension by zero”. The character has unit norm by “The self-dual additive character has unit complex norm”. By “The image of the integral finite adeles under projection to finitely many places” and “Extension by zero commutes with multiplication by a finite adele”, we have $`p(\widehat O_E)=O`$ and $`e(p(r)a)=r e(a)`$. Thus $`\psi(sa)=1`$ for all $`s\in O`$ if and only if $`\psi_S(r e(a))=1`$ for all $`r\in\widehat O_E`$. By “The integral finite adeles are their own annihilator under the filling character”, this is equivalent to $`e(a)\in\widehat O_E`$, hence to $`a\in O`$, since the coordinates outside $`T`$ are zero.

Set $`\mathrm{md}(x)=(\max\{\mathrm{ind}_A(x),0\})^{-1}`$ in $`[0,\infty]`$. By “Generalized index as the reciprocal of the product of local norms”, $`\mathrm{md}(x)=\prod_w\|x_w\|_w`$ on $`A^\times`$ and $`\mathrm{md}(x)=\infty`$ on its complement. The unit locus is open and its complement absorbs multiplication. The positive finite norm product on the unit locus and the value $`\infty`$ off it make $`\mathrm{md}`$ a measurable multiplicative monoid homomorphism. Conjugation permutes the local norms, and negation preserves them. For any invertible matrix $`D`$ over $`A`$ on a finite index set of size $`r`$, “Pushforward of additive Haar measure under a group action” and “The inverse Haar character of an invertible matrix equals the generalized index of its determinant” give

```math
(x\mapsto Dx)_*(\lambda^{\otimes r})
 =\max\{\mathrm{ind}_A(\det D),0\}\,\lambda^{\otimes r}
 =\mathrm{md}(\det D)^{-1}\lambda^{\otimes r}.
```

A singleton in $`E_w`$ is null, since $`\mathcal O_{E_w}`$ contains arbitrarily many distinct points of the same singleton mass. The local measures are $`\sigma`$-finite by local compactness and second countability. The product-measure formula then makes each coordinate-zero set null, and their finite union is the complement of $`A^\times`$. For $`T=\varnothing`$ the unit locus is all of $`A`$.

For the locally integrable majorant, put $`f(x)=\prod_{w\in T}f_w(x_w)`$, where

```math
f_w(t)=1+\sqrt{\max\{\|t\|_w^{-1}-1,0\}},
```

with real inverse zero at zero. Each $`f_w`$ is locally integrable by “Local integrability of a square-root inverse-norm function at a finite place”. Taking products of neighborhoods of finite integral and applying Tonelli gives local integrability of $`f`$. The inequality $`s\le(1+\sqrt{\max\{s-1,0\}})^2`$ for $`s\ge0`$, applied coordinatewise, gives $`\mathrm{md}(u)^{-1}\le|f(u)|^2`$ on $`A^\times`$.

Take the kernel $`G_0=\mathbf 1_O`$, which is continuous, integrable, nonnegative, and equal to one at zero. By “Orthogonality of multiplicative functions on an open additive subgroup”, conjugation stability, and self-duality,

```math
\int_A G_0(v)\psi(\bar v z)\,d\lambda(v)=\mathbf 1_O(z).
```

The integral of its absolute value over $`z`$ is one, so the Plancherel constant is $`1`$. The preceding verifications, including $`\tau,\delta,\delta^{-1}\in O`$ and $`\nu(B)=1`$, supply the integral place $`P`$ of [Definition A.177](../definitions/grh_integral_place.md) with distinguished integral subring $`R=O`$ and character $`\psi=\psi_S^{\mathrm{loc}}(T)`$.

*Lattice-level hypotheses and basis.*
Let $`K=\kappa\sqcup\{z\}`$, $`I=[\rho]\sqcup(K\sqcup[\rho])`$, and $`[r]=\{0,\ldots,r-1\}`$. All disjoint unions are tagged and associate to the right. Write $`N_A=N_S1_A`$. It belongs to $`O`$ and is self-conjugate. In the order $`(\kappa\setminus\{k_0\})\sqcup(k_0,z)`$ the two-dimensional block of $`M`$ and its inverse are

```math
Q_0=\begin{pmatrix}0&-1\\-1&-N_A\end{pmatrix},
\qquad Q_0^{-1}=\begin{pmatrix}N_A&-1\\-1&0\end{pmatrix},
```

and the other block is the identity. In the order $`[\rho],K,[\rho]`$, $`J`$ has middle block $`M`$ and the outer blocks pair by identity matrices. Thus $`M`$ and $`J`$ are Hermitian and invertible over $`O`$, with $`J^{-1}=J_{M^{-1}}`$. Multiplication by $`M`$ preserves $`O^K`$. Evaluating the matrix Haar scaling formula on $`O^K`$ of mass one shows $`\mathrm{md}(\det M)^{-1}=1`$, so $`\mathrm{md}(\det M)=1`$.

Put $`g=\mathbf g_S(0)\mathbf g_S(1)`$ and $`g_T=p_*(\iota^\times(g))\in A^\times`$. The underlying tuple is $`g1_A`$ by “Underlying finite adele of the level-product idele” and the unitality of $`p`$. It lies in $`O`$ and is fixed by conjugation. The filling-data bound $`k\ge1000(2\rho+2)`$ ([Definition A.612](../definitions/grh_filling_2.md)) gives $`d=k-(6\rho+13)=k-(2L+1)`$. Hence $`k=|\iota|+2L+1`$.

Set $`\Lambda=[L]\sqcup(\iota\sqcup[L])`$ and choose a bijection $`\Lambda\to\kappa\setminus\{k_0\}`$, which is possible since $`|\Lambda|=k-1`$. Extend it by sending $`0,1`$ in the separate $`[2]`$ block to $`k_0,z`$, respectively, and let $`\Pi`$ be its permutation matrix. Put

```math
\begin{gathered}
A_0=\begin{pmatrix}-1&-N_A\tau\\0&1\end{pmatrix},\qquad
B'=\begin{pmatrix}I_L&0&\tau I_L\\0&I_\iota&0\\ c_0 I_L&0&-\bar\tau c_0 I_L\end{pmatrix},\\
B_F=\Pi(A_0\oplus B').
\end{gathered}
```

The entries of $`B_F`$ lie in $`O`$ (cf. “Matrices with entries in a subring”). Write $`T'=J_{[L],I_\iota}`$ for the split Gram matrix with middle identity on $`\iota`$. Since $`\Pi^*M\Pi=Q_0\oplus I_\Lambda`$, the identities $`\tau+\bar\tau=1`$ and $`\bar c_0c_0=-1`$ give

```math
\begin{aligned}
A_0^*Q_0 A_0
 &=\begin{pmatrix}0&1\\1&N_A(\tau+\bar\tau-1)\end{pmatrix}
 =\begin{pmatrix}0&1\\1&0\end{pmatrix},\\
B'^*B'
 &=\begin{pmatrix}0&0&I_L\\0&I_\iota&0\\I_L&0&0\end{pmatrix}=T'.
\end{aligned}
```

The resulting Gram matrix is invertible over $`O`$, so the square matrix $`B_F`$ has a left inverse over $`O`$ and hence is invertible there. Together with $`k+1=|\iota|+2L+2`$ and $`\mathrm{md}(\det M)=1`$, this gives the hyperbolic basis, with $`L+1`$ pairs.

*Group and congruence sets.*
Write $`G=U(J)`$. It is homeomorphic to the closed matrix locus $`X^*JX=J`$. Such an $`X`$ has left inverse $`J^{-1}X^*J`$, so its determinant is a unit and this is its inverse. The entrywise topology therefore makes $`G`$ a locally compact, second-countable Hausdorff group with continuous inversion. By “Entrywise criterion for membership in the floor subgroup”, the floor group $`H_\rho`$ fixes the two outer blocks pointwise and $`H_n`$ fixes those blocks and $`e_z`$, the top Bessel frame vector. These column equations make both subgroups closed.

Let $`\Gamma(a)=\Gamma_{\bullet,O}(a,J)`$ for $`a\in A^\times`$ ([Definition A.50](../definitions/grh_unitary_level.md)). It is open because membership requires $`\gamma,\gamma^{-1},a^{-1}(\gamma-1)`$ to have entries in the open subring $`O`$. For $`a\in O`$, as here for $`a=1,g_T`$, the congruence subgroup is the kernel of reduction modulo $`aO`$ on $`G\cap\mathrm{GL}_I(O)`$. Write $`K_T=\Gamma(1)=G\cap\mathrm{GL}_I(O)`$ by [Lemma A.52](grh_unitary_level_one.md). Here $`\mathrm{GL}_I(O)`$ denotes its image under subring inclusion ([Definition A.46](../definitions/grh_int_gl_2.md)), characterized by integrality of a matrix and its inverse by “Entrywise characterization of the image of a general linear group over a subring”. The inverse formula and integrality of $`J,J^{-1}`$ identify $`K_T`$ with the closed locus $`X^*JX=J`$ inside compact $`O^{I\times I}`$, so $`K_T`$ is compact. The group $`R^\times`$ of integral units is compact as the first projection of the closed set $`\{(a,b)\in O\times O:ab=1\}`$.

*Level and lattice-level conditions.*
We give the conditions for “Level data for a Hermitian form” that will be used in the construction. For a commutative ring $`A`$ with involution, the place structure of [Definition A.177](../definitions/grh_integral_place.md) supplies the measure $`\mathrm{vol}_A`$, the multiplicative modulus $`\mathrm{md}`$, the skew unit $`\delta`$, the trace-one element $`\tau`$, and Haar measure $`\nu`$ on $`A^-`$. For a finite index set $`\sigma`$ and a matrix $`X`$ on $`\mu`$, write $`J_{\sigma,X}`$ for the Gram matrix on $`\sigma\sqcup(\mu\sqcup\sigma)`$ with $`X`$ on the middle block and identity matrices pairing the two copies of $`\sigma`$. All other blocks are zero. For a middle matrix $`T_0`$ with Hermitian invertible split Gram matrix $`J_{T_0}=J_{[\rho],T_0}`$, the associated group is

```math
G=U(J_{T_0})=\{x\in\mathrm{GL}_I(A):x^*J_{T_0}x=J_{T_0}\}.
```

For a basis parameter $`\ell\in\mathbb N`$, set $`T'_\ell=J_{[\ell],I_\iota}`$ on the split index set $`[\ell]\sqcup(\iota\sqcup[\ell])`$ (using the split-index convention in [Definition A.57](../definitions/grh_fi_level.md)). The hyperbolic basis (see “Hyperbolic basis data with determinant normalization of the form”) is a matrix $`B_F`$ with rows indexed by $`K`$ and columns by $`[2]\sqcup([\ell]\sqcup(\iota\sqcup[\ell]))`$ satisfying

```math
\begin{gathered}
 B_F^*T_0B_F=\begin{pmatrix}0&1\\1&0\end{pmatrix}\oplus T'_\ell,\\
 |\kappa|+1=|\iota|+2\ell+2,\qquad \mathrm{md}(\det T_0)=1.
\end{gathered}
```

For the given shape $`\mathfrak s`$ (cf. “Shape”), index the two outer copies of $`[\rho]`$ by $`e_{a+1}`$ and $`e_{a+1}^*`$, respectively, for $`a\in[\rho]`$. Here these symbols denote coordinate vectors. The Bessel frame ([Definition A.58](../definitions/grh_bessel_frame.md)) sends $`b<\rho`$ to the index $`f(b)`$ of $`e_{b+1}`$ and the top index $`\rho`$ ([Definition A.55](../definitions/grh_shape_top.md)) to $`z`$. The orbit map for frame index $`b`$ is $`x\mapsto x^{-1}e_{f(b)}`$ (see “Inverse image of a Bessel frame vector”). The floor of an index (see “Floor of a Bessel basis index”) is $`a`$ on both outer indices $`a`$, $`\rho`$ at $`z`$, and $`\rho+1`$ on $`\kappa`$. Thus $`H_l`$ is the subgroup of $`G`$ with $`x_{ij}=\delta_{ij}`$ for all $`i`$ and for all $`j`$ of floor less than $`l`$, by “Entrywise criterion for membership in the floor subgroup”. In particular, $`H_\rho`$ fixes every $`e_{a+1}`$ and $`e_{a+1}^*`$, and the Bessel middle group $`H_n`$ also fixes $`e_z`$. The Bessel unipotent group $`\mathsf U`$ (see “Block unitriangular subgroup of the split unitary group”) consists of the $`x\in G`$ with $`x_{ab}=\delta_{ab}`$ whenever $`\mathrm{lev}(a)\ge\mathrm{lev}(b)`$, where the level function takes the values $`i`$ on index $`i`$ of the first copy, $`\rho`$ on $`K`$, and $`2\rho-i`$ on index $`i`$ of the last copy.

For $`b\in\{0,\ldots,\rho\}`$, put $`S_b=\{a\in[\rho]:b\le a\}`$ and $`\mathcal Q_b=[\ell]\sqcup S_b`$. The floor basis $`B_{F,b}`$ has row set $`I`$ and column set $`[2]\sqcup(\mathcal Q_b\sqcup(\iota\sqcup\mathcal Q_b))`$. It is the product of three matrices. On the left, the inclusion matrix ([Definition A.45](../definitions/grh_incl_matrix.md)) of $`K\sqcup(S_b\sqcup S_b)\to I`$ places $`K`$ in the middle block and the two copies of $`S_b`$ in the first and last blocks, respectively, keeping labels. The middle factor is $`B_F\oplus I_{S_b\sqcup S_b}`$. On the right, the inclusion matrix sends the $`[2]`$, $`[\ell]`$, and $`\iota`$ tags to their corresponding columns of $`B_F`$ and the two $`S_b`$ tags to their corresponding columns of $`I_{S_b\sqcup S_b}`$. Hence a $`[2]`$, $`[\ell]`$, or $`\iota`$ column is the corresponding column of $`B_F`$ padded by zeros in the outer rows. A column at tag $`a`$ of the first or second $`S_b`$ copy is $`e_{a+1}`$ or $`e_{a+1}^*`$, respectively.

For a matrix $`X`$ on $`\mu`$ and a skew element $`\beta\in A^-`$, the flat chart on $`(A\times A^\mu)\times A^-`$ is

```math
\varphi_{X,\beta}((t,w),a)
 =\bigl((\bar t)^{-1}_{\mathrm r}\tau(\delta^{-1}\beta-w^*Xw)+ta,\ t,\ w\bigr)
 \in A^{[2]\sqcup\mu}.
```

Here the first two entries have labels $`0,1`$, respectively, and $`(\cdot)^{-1}_{\mathrm r}`$ is inversion on $`A^\times`$ and zero on nonunits. The quadric measure is $`\mathsf q_{X,\beta}=(\varphi_{X,\beta})_*\bigl((\mathrm{vol}_A\otimes\mathrm{vol}_A^{\otimes\mu})\otimes\nu\bigr)`$. At floor $`b`$, the parameter $`\beta_b=\delta(J_{T_0})_{f(b)f(b)}`$ is skew by Hermitian symmetry and $`\bar\delta=-\delta`$. The floor quadric measure is

```math
\mathsf q_b=(v\mapsto B_{F,b}v)_*\mathsf q_{J_{\mathcal Q_b,I_\iota},\,\beta_b}.
```

The hyperbolic Gram matrix in this formula has index set $`\mathcal Q_b\sqcup(\iota\sqcup\mathcal Q_b)`$. A pushforward by a map that is not almost-everywhere measurable is taken to be the zero measure.

A level $`F\in\mathcal L(\iota,T_0,\ell)`$ consists of the hyperbolic basis $`B_F`$, measures $`\theta,\mu_H`$ on $`G`$, a unit $`g\in A^\times`$, a ball $`\mathfrak B\subseteq A^I`$, and a box $`B_{\mathrm{box}}\subseteq G`$ and positions $`C\subseteq G`$. Its conditions are
- Both measures are s-finite and $`\mu_H\ne0`$.
- The measure $`\theta`$ is concentrated on $`H_\rho`$, and its pushforward under $`x\mapsto x^{-1}e_z`$ equals $`\mathsf q_\rho`$.
- The measure $`\mu_H`$ is concentrated on $`H_n`$, satisfies $`\mu_H*\delta_s=\mu_H`$ for every $`s\in H_n`$, and gives $`\{h\in G:\exists u\in\mathsf U,\ u(hx)\in B_{\mathrm{box}}\}`$ mass at most one for every $`x\in G`$. Here $`*`$ denotes multiplicative convolution, so $`\mu_H*\delta_s`$ is the pushforward by $`h\mapsto hs`$.
- The underlying element of $`g`$ satisfies $`\bar g=g`$.
- The ball $`\mathfrak B`$ is open, contains $`0`$, and has compact closure. The box $`B_{\mathrm{box}}`$ is compact, and $`C`$ is measurable.

The congruence group of $`F`$ is $`\Gamma_{\bullet,R}(g,J_{T_0})`$, where $`R`$ is the distinguished integral subring of $`P`$ ([Definitions A.50](../definitions/grh_unitary_level.md) and [A.178](../definitions/grh_integral_place_r.md)).

A lattice level at $`P`$ has the following additional properties, with $`R^\times\subseteq A`$ as in [Definition A.179](../definitions/grh_integral_place_int_units.md).
- The matrix $`J_{T_0}`$ is Hermitian and lies in the image of $`\mathrm{GL}_I(R)`$ in $`\mathrm{GL}_I(A)`$, the entries of $`B_F`$ lie in $`R`$, and $`g\in R`$ with $`\bar g=g`$ (cf. “Unimodularity of the middle lattice Gram matrix” and “Matrices with entries in a subring”).
- The box satisfies $`\mathrm{vol}_A(R^\times)\le\theta(B_{\mathrm{box}})`$, $`B_{\mathrm{box}}=\Gamma_{\bullet,R}(1,J_{T_0})`$, and $`\mu_H(B_{\mathrm{box}})=1`$. The ball is $`\mathfrak B=R^I`$, and $`C=\{y^{-1}uy:y\in G,\ u\in\mathsf U\}\,\Gamma_{\bullet,R}(g,J_{T_0})`$.
- There is $`v\in A^I`$ with $`v^*J_{T_0}=e_z^{\mathsf T}`$ and $`v_z=0`$.

A standard level $`F\in\mathcal L(\iota,T_0,m+1)`$ is a lattice level with $`\zeta_R(m)^n\le1+2^{-n}`$ in $`[0,\infty]`$, $`m<9n`$, and $`13n\le|\iota|`$, with $`n=\rho+1`$, and with a left Haar measure on $`G`$ that is also right invariant ([Definition A.684](../definitions/grh_is_filling_level.md)). In the construction here, the middle matrix is $`T_0=M`$, the split matrix is $`J`$, $`G=U(J)`$, $`\ell=L`$, $`R=O`$, and $`\mathrm{vol}_A=\lambda`$. In particular the level-one subgroup is $`K_T`$ and the congruence group for modulus $`g_T`$ is $`\Gamma(g_T)`$.

*The prescribed orbit measure.*
We must construct $`\theta`$ concentrated on $`H_\rho`$ with $`(x\mapsto x^{-1}e_z)_*\theta=\mathsf q_\rho`$. The top index is $`\rho`$ and its frame index is $`z`$. The prescribed floor measure at $`b`$ is the pushforward under $`v\mapsto B_{F,b}v`$ of the quadric measure for $`J_{\mathcal Q_b,I_\iota}`$ with parameter $`\beta_b=\delta J_{f(b),f(b)}`$. Here $`\mathcal Q_b=[L]\sqcup S_b`$. In the three factors defining $`B_{F,b}`$ the left inclusion places the $`K`$ rows in the middle of $`I`$ and the $`S_b`$ rows in the two corresponding outer blocks. The right inclusion selects the $`[2]`$, $`\iota`$, and $`[L]`$ columns of $`B_F`$ and the two copies of $`S_b`$ from the identity. Indeed, the column at $`s`$ of the inclusion matrix for an index map $`u`$ is the coordinate column at $`u(s)`$ ([Definition A.45](../definitions/grh_incl_matrix.md)). On the two $`S_b`$ copies these columns are $`e_{a+1}`$ and $`e_{a+1}^*`$.

At $`b=\rho`$ the set $`S_b`$ is empty, since $`\rho\le a<\rho`$ is impossible. The tag-preserving identification of $`\mathcal Q_\rho`$ with $`[L]`$ gives the column set $`[2]\sqcup\Lambda`$. For the middle inclusion $`j:K\hookrightarrow I`$, the floor basis is $`B_{F,\rho}=j_*B_F`$, with zero padding of the two outer row blocks. Its Gram matrix is

```math
B_{F,\rho}^*JB_{F,\rho}
 =B_F^*MB_F
 =\begin{pmatrix}0&1\\1&0\end{pmatrix}\oplus T'.
```

The block $`J_{\mathcal Q_\rho,I_\iota}`$ has middle identity $`I_\iota`$ and identity matrices pairing equal labels in the two $`\mathcal Q_\rho`$ blocks. It therefore becomes $`T'=J_{[L],I_\iota}`$ on $`\Lambda`$.

The flat chart at $`b=\rho`$ has complementary index set $`\Lambda`$, matrix $`T'`$, and skew input $`\beta_0=\beta_\rho=\delta J_{zz}=-\delta N_A`$. Thus $`\delta^{-1}\beta_0=-N_A`$. On $`Y=(A\times A^\Lambda)\times A^-`$ the chart and its ambient image are

```math
\begin{aligned}
\chi((t,w),a)
 &=\bigl((\bar t)^{-1}_{\mathrm r}\tau(-N_A-w^*T'w)+ta,\ t,\ w\bigr),\\
\xi((t,w),a)&=B_{F,\rho}\chi((t,w),a).
\end{aligned}
```

The first coordinate has label $`0`$ and the second has label $`1`$ in the distinguished $`[2]`$ block. The $`w`$ coordinates follow on the first $`[L]`$, then $`\iota`$, then the last $`[L]`$. The total inverse is Borel because $`A^\times`$ is open and inversion is continuous there. All other chart operations and the matrix map are continuous, so $`\chi`$ and $`\xi`$ are Borel.

The chart volume uses $`\lambda`$ on the $`t`$ coordinate, its finite product on the $`w`$ coordinates, and $`\nu`$ on $`a`$ ([Definition A.177](../definitions/grh_integral_place.md)), with $`\lambda(O)=1`$ and $`\nu(B)=1`$. The tag-preserving identification preserves product measures by the rectangle formula. Thus

```math
\begin{gathered}
\mu_Y=(\lambda\otimes\lambda^{\otimes\Lambda})\otimes\nu,\\
\mathsf q_\rho=(v\mapsto B_{F,\rho}v)_*(\chi_*\mu_Y)=\xi_*\mu_Y,
\end{gathered}
```

where the last equality follows by composition of Borel pushforwards.

For $`h(v,x)=v^*Jx`$ and $`q=((t,w),a)\in Y`$, the $`z`$-row of $`B_F`$ is $`(0,1,0_\Lambda)`$ in the stated column order, so $`\xi(q)_z=t`$. For unit $`t`$, the Gram identity gives

```math
\begin{aligned}
 h(\xi(q),\xi(q))
 &=(\tau+\bar\tau)(-N_A-w^*T'w)+\bar tt(a+\bar a)+w^*T'w\\
 &=-N_A=h(e_z,e_z).
\end{aligned}
```

The outer coordinates of $`\xi(q)`$ vanish for every $`q`$. For $`q\in Y_O=(R^\times\times O^\Lambda)\times B`$, all chart terms are integral since $`t^{-1}\in O`$ and $`O`$ is stable under conjugation, so $`\xi(q)\in O^I`$. Set $`u_0=-e_{k_0}`$. The $`k_0`$-row of $`J`$ gives $`u_0^*J=e_z^{\mathsf T}`$ and $`(u_0)_z=0`$.

For $`\xi\in A^I`$, put $`\beta=\xi_z`$, $`v=\xi-e_z`$, $`\Delta=h(\xi,\xi)-h(e_z,e_z)`$, and $`s=h(v,\xi)-\tau\Delta`$. Define

```math
W_\xi=I_I+\beta^{-1}_{\mathrm r}
 \bigl(\beta u_0(v^*J)-(v+su_0)(u_0^*J)\bigr).
```

For nonunit $`\beta`$ this is the identity. For unit $`\beta`$, put $`c=\beta^{-1}`$ and $`w_0=v+su_0`$. Then $`W_\xi x=x+u_0h(v,x)-cw_0x_z`$. We have $`h(u_0,u_0)=0`$, $`h(u_0,w_0)=\beta-1`$, and $`s+\bar s=h(v,v)`$, the last identity by $`\tau+\bar\tau=1`$ and $`\bar\Delta=\Delta`$. Expanding $`h(W_\xi x,W_\xi x')-h(x,x')`$ gives coefficients of $`\overline{x_z}h(v,x')`$, $`\overline{h(v,x)}x'_z`$, and $`\overline{x_z}x'_z`$, respectively,

```math
1-\bar c\bar\beta,\qquad 1-c\beta,\qquad
 \bar c c\bigl(h(v,v)-s-\bar s\bigr).
```

They all vanish, so $`W_\xi\in G`$. For $`\xi=\xi(q)`$ each outer coordinate vector has zero $`z`$-coordinate and pairs to zero with $`v`$, so $`W_{\xi(q)}\in H_\rho`$. If $`t`$ is a unit, then $`\beta=t`$ and $`\Delta=0`$, giving $`s=h(v,\xi)`$ and $`W_\xi\xi=\xi-v=e_z`$. On $`Y_O`$, the entries of $`W_{\xi(q)}`$ are in $`O`$, as are those of its inverse by the unitary inverse formula. Thus $`W_{\xi(q)}\in K_T`$ on $`Y_O`$. The map $`q\mapsto W_{\xi(q)}`$ is Borel by Borel total inversion and continuity of the other entrywise operations. The map $`x\mapsto x^{-1}e_z`$ is continuous by continuity of inversion and multiplication by the fixed vector.

Set $`\theta=(q\mapsto W_{\xi(q)})_*\mu_Y`$. The measures on the factors of $`Y`$ are $`\sigma`$-finite by local compactness and second countability. Hence $`\mu_Y`$ is $`\sigma`$-finite, and pushing forward a countable sum of finite measures makes $`\theta`$ s-finite. The map takes values in the closed subgroup $`H_\rho`$. By the product-measure formula $`t`$ is a unit for $`\mu_Y`$-almost every $`q`$. For those $`q`$ we have $`W_{\xi(q)}^{-1}e_z=\xi(q)`$, so

```math
(\gamma\mapsto\gamma^{-1}e_z)_*\theta=\xi_*\mu_Y=\mathsf q_\rho.
```

Every $`q\in Y_O`$ maps into $`K_T`$, giving

```math
\theta(K_T)\ge\mu_Y(Y_O)
 =\lambda(R^\times)\lambda(O)^{|\Lambda|}\nu(B)=\lambda(R^\times).
```

*The middle group measure and the lattice-level conditions.*
Let $`\mathsf H=H_n`$ and $`K_{\mathsf H}=K_T\cap\mathsf H`$. This is a compact open subgroup of the locally compact, second-countable group $`\mathsf H`$. Invert a left Haar measure $`\sigma_L`$ on $`\mathsf H`$ normalized at $`K_{\mathsf H}`$ to obtain a right Haar measure $`\sigma_R`$. Push $`\sigma_R`$ into $`G`$ by inclusion to obtain $`\mu_H`$. The measure on $`\mathsf H`$ is $`\sigma`$-finite, so $`\mu_H`$ is s-finite. It is concentrated on $`\mathsf H`$, has $`\mu_H(K_T)=1`$, and satisfies $`\mu_H*\delta_s=\mu_H`$ for $`s\in\mathsf H`$ by right invariance.

For fixed $`x\in G`$, let $`X=\{h\in G:\exists u\in\mathsf U,\ uhx\in K_T\}`$. It is open as the union of inverse images of $`K_T`$ under the maps $`h\mapsto uhx`$. For $`\xi,\eta\in X\cap\mathsf H`$, take $`u_1,u_2\in\mathsf U`$ with $`u_1\xi x,u_2\eta x\in K_T`$ and put $`\varepsilon=\eta\xi^{-1}\in H_n`$. By the inclusion of the floor subgroup $`H_l`$ in the unitriangular subgroup $`Q_l`$ at the same floor, we have $`\varepsilon\in Q_n`$, which is the Bessel subgroup and normalizes $`\mathsf U`$ by the result “the Bessel subgroup normalizes the unipotent subgroup”. Hence $`u'=u_2\varepsilon u_1^{-1}\varepsilon^{-1}\in\mathsf U`$ and

```math
u'\varepsilon=(u_2\eta x)(u_1\xi x)^{-1}\in K_T.
```

[Lemma A.91](grh_mem_unitary_level_of_bessel_u_mul.md) at modulus $`1`$ gives $`\varepsilon\in K_T`$, hence $`\varepsilon\in K_{\mathsf H}`$. If $`X\cap\mathsf H`$ is nonempty it is therefore contained in $`K_{\mathsf H}\xi`$ for any fixed $`\xi`$ in the intersection. By right invariance and the normalization, $`\mu_H(X)\le1`$. An empty intersection has mass zero.

Take $`F`$ with basis $`B_F`$, measures $`\theta`$ and $`\mu_H`$, unit $`g_T`$, ball $`\mathfrak B=O^I`$, box $`K_T`$, and positions $`C=\{y^{-1}uy:y\in G,\ u\in\mathsf U\}\,\Gamma(g_T)`$, the pointwise product of the two sets. We check the level conditions.
- The rows of $`B_F`$ are indexed by $`K`$ and its columns by $`[2]\sqcup([L]\sqcup(\iota\sqcup[L]))`$. From $`\Pi^*M\Pi=Q_0\oplus I_\Lambda`$ the two block computations give $`B_F^*MB_F=(A_0^*Q_0A_0)\oplus(B'^*B')=\begin{pmatrix}0&1\\1&0\end{pmatrix}\oplus T'`$, with $`T'=J_{[L],I_\iota}`$. The cardinality equation is $`|\kappa|+1=|\iota|+2L+2`$, since $`k=|\iota|+2L+1`$, and $`\mathrm{md}(\det M)=1`$ as above.
- Both $`\theta`$ and $`\mu_H`$ are s-finite measures on $`G`$, and $`g_T\in A^\times`$. Also $`\mu_H\ne0`$ since $`\mu_H(K_T)=1`$.
- The subgroup $`H_\rho`$ is closed, so $`\theta(G\setminus H_\rho)=\mu_Y(\varnothing)=0`$ by the Borel pushforward with values in $`H_\rho`$. The continuous orbit map sends $`\theta`$ to the pushforward of $`\mu_Y`$ under $`q\mapsto W_{\xi(q)}^{-1}e_z`$. This map agrees almost everywhere with $`\xi`$, so the pushforward is $`\mathsf q_\rho`$. All maps used in this comparison are Borel.
- The measure $`\mu_H`$ is concentrated on the closed subgroup $`\mathsf H=H_n`$ by construction. For $`s\in H_n`$, its convolution with $`\delta_s`$ equals $`\mu_H`$ by right invariance of $`\sigma_R`$. The set $`\{h:\exists u\in\mathsf U,\ u(hx)\in K_T\}`$ is the open set $`X`$ above and has $`\mu_H`$-mass at most one.
- The underlying element of $`g_T`$ is $`g1_A`$, which is fixed by conjugation.
- The ball $`O^I`$ is a finite product of open sets and contains $`0`$. It is compact as a finite product of compact sets, so it is closed in the Hausdorff space $`A^I`$ and has compact closure.
- The box $`K_T`$ is compact. Each $`(y^{-1}uy)\Gamma(g_T)`$ is a left translate of the open subgroup $`\Gamma(g_T)`$, so $`C`$ is open and hence Borel.

For the lattice-level conditions at $`R=O`$, the matrix $`J`$ is Hermitian and both $`J`$ and $`J^{-1}=J_{M^{-1}}`$ have entries in $`O`$. By “Entrywise characterization of the image of a general linear group over a subring”, $`J`$ comes from $`\mathrm{GL}_I(O)`$. The basis $`B_F`$ has integral entries, and $`g_T=g1_A`$ is integral and self-conjugate. The box, ball, and positions satisfy the required conditions.
- The box-mass estimate gives $`\lambda(R^\times)\le\theta(K_T)`$.
- The box is $`K_T=\Gamma_{\bullet,O}(1,J)`$.
- The middle-group mass of the box is $`\mu_H(K_T)=\sigma_R(K_{\mathsf H})=\sigma_L(K_{\mathsf H}^{-1})=\sigma_L(K_{\mathsf H})=1`$ because $`K_{\mathsf H}`$ is a subgroup.
- The ball is the set $`O^I`$ of integral vectors.
- The congruence group of $`F`$ is $`\Gamma(g_T)`$, so the chosen positions $`C`$ have the required form.

For the isotropic-vector condition take $`u=u_0=-e_{k_0}`$. For every $`j\in I`$ we have $`(u_0^*J)_j=\sum_i\overline{(u_0)_i}J_{ij}=-J_{k_0j}`$. Row $`k_0`$ of $`M`$ has entry $`-1`$ at $`z`$ and $`0`$ elsewhere, and the outer entries of this row of $`J`$ are zero. Hence $`u_0^*J=e_z^{\mathsf T}`$, the coordinate row of the top frame index, and $`(u_0)_z=0`$ because $`k_0\ne z`$.

For $`T=\varnothing`$, $`A=O`$ is the one-element ring, and $`A^I`$, $`G`$, $`H_\rho`$, $`\mathsf H`$, $`K_T`$, $`\Gamma(g_T)`$, and $`C`$ are singletons. All the matrix and vector identities hold, and the extended inverse is defined at $`0=1`$. The measures $`\lambda,\nu,\mu_Y,\theta,\mu_H`$ are unit point masses, so $`\lambda(R^\times)=1=\theta(K_T)`$ and $`\mu_H(K_T)=1`$. Both measures in the orbit pushforward equality are the unit point mass on $`A^I`$. The topological conditions hold on these one-point spaces. Thus the construction also gives a lattice level when $`T`$ is empty.

*The standard-level conditions.*
Put $`m=L-1=3\rho+5=n+2\rho+4`$. The filling data ([Definition A.612](../definitions/grh_filling_2.md)) give $`n[E:\mathbb Q]\le2^{2\rho}`$. By “Ideal zeta bound for a finite product of local integer rings” and “Power bound for the ideal zeta sum of the integral finite adeles”, with $`u=n`$, $`v=2\rho`$, and exponent $`n`$ in the latter,

```math
\zeta_O(m)^n\le\zeta_{\widehat O_E}(m)^n\le1+2^{-n}.
```

Also $`9n-m=6\rho+4>0`$ and $`d\ge1994\rho+1987\ge13n`$.

Let $`J_f`$ be the split Gram matrix in the lattice basis over the finite adeles. The same block inverses show that $`J_f`$ is Hermitian unimodular over $`\widehat O_E`$. By the result “Orthonormalization of unimodular Hermitian matrices over the integral finite adeles”, there is $`Q\in\mathrm{GL}_I(\widehat O_E)`$ with $`Q^*J_fQ=1`$. Conjugation $`c_Q(h)=QhQ^{-1}`$ gives a continuous group isomorphism $`G_f(E,I)=U(1)\to U(J_f)`$. Let $`\pi:G_f(E,I)\to G`$ be $`c_Q`$ followed by component projection. The projection is continuous, commutes with conjugation, and carries $`J_f`$ to $`J`$ by [Lemma A.616](grh_map_split_gram_lat_middle.md), so $`\pi`$ is a continuous homomorphism.

Let $`D_{\mathrm{off}}`$ be the subgroup of $`h`$ for which $`c_Q(h)`$ and its inverse have entries integral outside $`T`$ ([Definitions A.112](../definitions/grh_integral_off.md) and [A.620](../definitions/grh_is_integral_off.md)). By “Openness of the subring of finite adeles integral outside a finite set” and continuity of the entries of $`c_Q(h)`$ and its inverse, $`D_{\mathrm{off}}`$ is open. By [Lemma A.622](grh_exists_to_places_eq.md), every point of $`G`$ has a lift in $`D_{\mathrm{off}}`$, and multiplication on either side by this lift preserves $`D_{\mathrm{off}}`$. By [Lemma A.629](grh_mem_lat_stabilizer_iff.md) and integrality of $`Q,Q^{-1}`$,

```math
D_{\mathrm{off}}\cap\pi^{-1}(K_T)=K_f(E,I).
```

The subgroup $`K_f(E,I)`$ is compact by “Compactness of the integral subgroup $`K_0`$ of the finite adelic unitary group”. It is open by imposing integrality of the entries of a matrix and its inverse in the open subring $`\widehat O_E`$ (see “Openness of the general linear subgroup over an open subring”). Take the left Haar measure $`\mu`$ on $`G_f(E,I)`$ normalized at $`K_f(E,I)`$. On $`G_\infty(E,I)\times G_f(E,I)`$ take the product left Haar measure $`\widetilde\mu`$ from the quotient-measure construction for the identity Gram matrix with the identity adelic point and all signs $`+1`$ ([Definitions A.120](../definitions/grh_space_2.md) and [A.155](../definitions/grh_space_quot_measure.md)). The rational subgroup $`\Gamma_E`$ is discrete. Indeed, in a neighborhood of the identity where entries of the difference from the identity are integral at every finite place and have modulus less than one at every infinite place, any such entry from $`E`$ is zero by the algebraic integer norm. The adelic group is second countable and locally compact. For the finite factor, the finite adele ring is covered by countably many open restricted-product charts, each a product of finitely many local fields and countably many compact rings of integers, and the finite unitary group is the closed matrix locus $`X^*X=1`$. Thus $`\Gamma_E`$ is countable by second countability.

By “Cutoffs, finite quotient volume, and adelic level subgroups”, the discrete subgroup admits a cutoff. The cutoff $`\beta`$ selected in the quotient-measure definition thus satisfies $`\sum_{\gamma\in\Gamma_E}\beta(\gamma x)=1`$ for every $`x`$ (see “Cutoff property”). Write $`q=\beta\widetilde\mu`$ and $`G_{\mathrm{ad}}=G_\infty(E,I)\times G_f(E,I)`$. By “finite-volume result” for the quotient measure, $`q(G_{\mathrm{ad}})<\infty`$. By Tonelli and left invariance, $`\sum_{\gamma\in\Gamma_E}(L_\gamma)_*q=\widetilde\mu`$, since the resulting density is $`\sum_{\gamma\in\Gamma_E}\beta(\gamma^{-1}x)=1`$. In particular $`q`$ has positive mass. For right translation $`R_j:x\mapsto xj`$, write $`(R_j)_*\widetilde\mu=c_j\widetilde\mu`$ with $`c_j>0`$ by Haar uniqueness. Right translation commutes with every $`L_\gamma`$. Integrating $`\beta`$ against $`(R_j)_*\widetilde\mu`$ gives

```math
c_jq(G_{\mathrm{ad}})
 =\int\sum_{\gamma\in\Gamma_E}\beta(\gamma xj)\,dq(x)
 =q(G_{\mathrm{ad}}).
```

Thus $`c_j=1`$. The infinite factor is a compact product of definite unitary groups of positive finite Haar mass. Right invariance of $`\widetilde\mu`$ on rectangles with the whole infinite factor, translated by $`(1,h)`$, gives right invariance of $`\mu`$.

Let $`\eta`$ be a left Haar measure on $`G`$. Both Haar measures $`\mu`$ and $`\eta`$ are $`\sigma`$-finite because the groups are locally compact and second countable. The homomorphism $`\pi`$, the measurable sets $`D_{\mathrm{off}},K_T`$, and the lifts preserving $`D_{\mathrm{off}}`$ satisfy the hypotheses of “Pushforward of a restricted bi-invariant measure under a group homomorphism”. Its invariance conclusion makes $`\mu(K_f(E,I))(\gamma\mapsto\gamma^{-1})_*\eta`$ left invariant. Since $`\mu(K_f(E,I))=1`$, inversion of $`\eta`$ is left invariant. It is right invariant as the inversion pushforward of a left-invariant measure. Inversion is a homeomorphism, so the resulting measure is Haar.

The lattice-level conditions, the inequalities $`\zeta_O(m)^n\le1+2^{-n}`$, $`m<9n`$, and $`13n\le|\iota|`$, and this bi-invariant Haar measure give the standard-level condition with exponent $`m=L-1`$, $`n=\rho+1`$, and level parameter $`m+1=L`$. The constructed $`P,F`$ have $`\psi_P=\psi_S^{\mathrm{loc}}(T)`$ and $`g_F=g_T`$. These two equalities give the compatibility conditions for a filling level in [Definition A.684](../definitions/grh_is_filling_level.md).

*Results from the literature on which this result depends:* Annihilator of $`\widehat{\mathcal O}_K`$ under the standard finite character is the inverse different [John T. Tate, *Fourier analysis in number fields and Hecke's zeta-functions*, cf. §4.1, p. 328; §2.2, Lemma 2.2.3, p. 309]; Module of multiplication on a local field and on finite products [Weil, *Basic Number Theory*, Chap. I, §2, (2) and Lemma 2, p. 3, and Proposition 1, p. 4]; Unitary group of a Hermitian form over a CM field, its real and adelic points, and its integral subgroup [V. Platonov and A. Rapinchuk, *Algebraic Groups and Number Theory*, §2.3.3, (2.21), pp. 84–85; §5.1, pp. 248–250].

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/GlobalToLocal.lean#L102-L155)

```lean
/-- For every conjugation-stable finite set T of finite places of E, the product ∏_{w∈T} E_w
carries the structure of a finite place with character `Filling.charOnPlaces` and a standard level
of modulus g, as in `Filling.IsFillingLevel`. -/
lemma exists_isFillingLevel [WeilData E]
    (T : Finset _) [T.StarStable] : ∃ _ : IntegralPlace (LocProd T), ∃ F,
  S.IsFillingLevel T F := by
  obtain ⟨y, a, τ, b, e, s, t⟩ := IsAdelic.exists_skew_unit (A := LocProd T)
  let B := {b : skewAdjoint (LocProd T) | b.1 ∈ O}
  let ν := Measure.addHaarMeasure ⟨⟨B, isCompact_O.preimage_val isClosed_skewAdjoint⟩, 0,
    isOpen_O.preimage_val.interior_eq.ge O.zero_mem⟩
  let := TraceOne.mk τ t
  have sp := (map_restrict_addHaar_eq (ν.prod ν) volume (.mk' (fun p ↦ τ * y * p.1.1 + p.2.1) (by
    simp; grind)) (by measurability) .univ (fun x ↦ ⟨(skewPart (-y * x), skewPart (star τ * x)), by
    simp; grind⟩) isCompact_O.measurableSet (C :=
    B ×ˢ B) (Set.ext fun ⟨a, b⟩ ↦ let x := τ * y * a + b
    by simp; grind [(by simp [x]; grind : -y * (x + star x) = a), mul_mem, IsStarStable.star_mem,
          add_mem_cancel_left])).1
  obtain ⟨n : ν B = 1, _⟩ := Measure.addHaarMeasure_self, S.ϱ_le_k; simp [volume_O, n] at sp
  have d a : (∀ r ∈ O, S.charOnPlaces T (r * a) = 1) ↔ a ∈ O := .trans
    (by simp [locProd_O_eq_map_evalPlaces, charOnPlaces, adeleOfLocal_evalPlaces_mul, -map_mul])
    ((S.forall_selfDualChar_mul_eq_one_iff (adeleOfLocal T a)).trans (by simp [mem_Ô_iff T]))
  choose _ m i using fun x : LocProd T ↦ (locallyIntegrable_sqrt_inv_norm _ <| x ·)
  let P := IntegralPlace.mk (toPlace :=
    ⟨.mkOfMulEqOne _ _ e, ν, ⟨⟨fun x ↦ (.ofReal (genIndex x))⁻¹, by simp⟩,
    by simp [↓map_mul, ENNReal.mul_inv, genIndex_eq_inv_prod_norm, Finset.prod_nonneg]⟩,
    S.charOnPlaces T, 1, continuous_ψf.subtype_val.comp ((continuous_adeleOfLocal T).const_mul
    _), by simp [genIndex_eq_inv_prod_norm]; fun_prop, by simp [s], ⟨by fun_prop, sp⟩, by
    simp; simp [genIndex_eq_inv_prod_norm], fun _ _ g u ↦ (map_smul_eq_inv_distribHaarChar_smul
    (GeneralLinearGroup.mk'' g u)).trans (by simp [distribHaarChar_GL_eq_det isOpen_O isCompact_O
    valPair]), by simpa [Pi.isUnit_iff, -Subtype.forall] using! (Measure.ae_eval_ne _ · _), ⟨_, fun
    x ↦ ⟨_, by simp [set_pi_mem_nhds, m], (Integrable.fintype_prod_dep (i x)).mono_measure
    (Measure.restrict_pi_pi ..).le⟩, fun _ ↦ by
    erw [inv_inv, genIndex_eq_inv_prod_norm, ← enorm_pow, ← Finset.prod_pow,
      ← Finset.prod_inv_distrib]; clear * -
    grw [← Real.ofReal_le_enorm]; gcongr; grind [Real.sqrt_nonneg]⟩, by simp [charOnPlaces],
    -- the kernel of Plancherel's inequality is the indicator of the integers
    by
    have q z := setIntegral_char (ν := volume) (M := O.toAddSubgroup) isOpen_O (χ :=
      S.charOnPlaces T ∘ (star · * z))
    clear * - d q; refine ⟨_, IsClopen.continuous_indicator ⟨isCompact_O.isClosed, isOpen_O⟩
      continuous_one, ?_, ?_, ?_, (lintegral_mono ?_).trans ((lintegral_indicator_one_le _).trans_eq
      volume_O)⟩ <;> simp_all [integrable_indicator_iff, isCompact_O.measurableSet, Pi.one_def,
      Pi.le_def, Measure.real_def, volume_O, ← integral_indicator, indicator_apply,
      AddChar.map_add_eq_mul, add_mul, apply_ite ofReal, apply_ite enorm] <;> grind
      [IsStarStable.star_mem, star_star]⟩) ⟨b, neg_mem a, a, rfl, n⟩ d (congrFun rfl)
  have ⟨k, l, h⟩ := exists_orthonormal_Ô (E := E) S.isUnimodular_latMiddle.splitGram
  let c := U.conj k h; have t : Continuous c := .subtype_mk (by fun_prop) _
  refine ⟨P, .imp (fun F h ↦ .mk (toIsStdLevel :=
    ⟨h.1, ⟨by grw [idealZeta_locProd_le, idealZeta_intAdeles_pow_le _ S.degree_le], by simp; lia⟩,
    Measure.haar.inv, { toIsMulLeftInvariant := ?_ }, inferInstance⟩) rfl h.2)
    (P.exists_isLatticeLevel (by simp) (by simp [gIdele_val]) (by simp; omega))⟩
  simpa using (map_restrict_haar_eq (Z := Gf ..) volume _ ((S.toPlaces T).comp c.toMonoidHom)
    ((U.continuous_map : Continuous (S.toPlaces T)).comp t).measurable
    ((isOpen_intGL (isOpen_integralOff T)).preimage_val.preimage t ).measurableSet
    (exists_toPlaces_eq · |>.elim fun g h ↦ ⟨c.symm g, by simp [mul_mem_cancel_left,
    mul_mem_cancel_right, h]⟩) P.measurableSet_unitaryLevel (C := Kf E 𝔰.BesselIndex)
    (Set.ext fun g ↦ (and_comm.trans mem_latStabilizer_iff.symm).trans (le_normalizer l _).symm)).2
```
