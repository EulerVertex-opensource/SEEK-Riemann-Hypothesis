---
type: lemma
title: "Codimension bound for the inverse-power sum of labelled terms"
status: draft
source:
  kind: note
depends_on: [grh_of_size_bounds, grh_is_integral_frame_products, grh_gen_index_algebra_map, grh_frame_gram_term_position, grh_tsum_inv_index_pow_le_of_congr, grh_is_int_matrix_term_position, grh_is_unimodular_lat_middle, grh_gram_class_coord_x0, grh_submodule_index_dvd_of_le, grh_exists_mem_class_unip, grh_class_coord_eq_from_blocks, grh_frame_image_term_position, grh_norm_shared_vector_lt, grh_frame_image_mul, grh_gap_exists_frame_image_to_rows_eq_add, grh_gap_eq_of_frame_image_eq, grh_norm_frame_products_le, grh_det_padded_leading, grh_terms_over_mul, grh_is_adelic_ohat, grh_submodule_index_col_lattice_int_vectors]
uses_definitions: [grh_stably_unram, grh_is_labelled_term, grh_frame_value_index, grh_term_elem, grh_g_idele, grh_shape_k, grh_inv_pow_weight, grh_shape_n, grh_frame_products, grh_padded_leading, grh_filling_g, grh_gen_index_2, grh_frame_middle, grh_sublattice_basis, grh_class_unip0, grh_bessel_frame, grh_frame_image, grh_term_position, grh_filling_is_admissible, grh_filling_g_fin, grh_filling_classes, grh_reduced_image, grh_filling_has_level, grh_lat_middle, grh_form_frame_gram, grh_rat_gram, grh_num_inf_places, grh_filling_2, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.tsum_invPowWeight_le_of_codim_le"
  module: "New.Filling.BlockBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BlockBound.lean"
  lines: "130-215"
  statement_hash: "18195c024c1d"
  proof_hash: "77f3cb38d490"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_v`$ inducing each infinite place $`v`$. Let $`\mathfrak s`$ be a shape with $`\rho`$ hyperbolic planes, finite index set $`\kappa`$ for $`X_0`$, and distinguished index $`k_0\in\kappa`$. Write $`X_0=E^\kappa`$, $`k=|\kappa|`$, $`m=\rho+1`$, and $`f=|V_E^\infty|`$, the number of infinite places. Let $`S`$ be an [admissible](../definitions/grh_filling_is_admissible.md) filling of shape $`\mathfrak s`$ over $`E`$. Write $`G_S(E)`$ for its rational unitary group, $`G^{\mathrm{lat}}_f`$ for its [finite adelic unitary group in the lattice basis](../definitions/grh_filling_g_fin.md), and $`\mathcal C_S`$ for its [set of classes](../definitions/grh_filling_classes.md). Fix $`c\in\mathcal C_S`$, $`j\in\{0,\ldots,\rho+1\}`$, and $`A\subseteq\mathcal C_S\times G_S(E)`$.

Assume $`E`$ contains a primitive $`5040`$th root of unity, that is, $`E`$ is [stably unramified](../definitions/grh_stably_unram.md). Fix $`t\in \overline{\mathsf S}`$, the [reduced image](../definitions/grh_reduced_image.md) of the finite adelic Bessel subgroup $`\mathsf S`$, and $`s\in\mathbb N`$. Suppose every $`p=(c',\gamma)\in A`$ is a [labelled term of level](../definitions/grh_is_labelled_term.md) $`j`$ over $`c`$ with label $`t`$. This means that $`\gamma`$ is near, is the chosen representative of its double coset for $`\mathsf U^0_c(g)`$ on the left and $`\mathsf U^0_{c'}(g)`$ on the right, where $`\mathsf U^0_c(g)`$ is the [frame-fixing class unipotent group](../definitions/grh_class_unip0.md), and [has level](../definitions/grh_filling_has_level.md) $`j`$. It also means that $`a_p=\mathrm{pos}_S(c,c',\gamma)=h_c^{-1}\gamma_fh_{c'}`$, the [term position](../definitions/grh_term_position.md), belongs to the lattice stabilizer and that its reduction has second component $`t`$ under the chosen decomposition of the residue group as the product of the quotient by the reduced Bessel subgroup and that subgroup.

Let $`T\le X_0`$ be an $`E`$-linear subspace and let $`n\colon G^{\mathrm{lat}}_f\to\mathbb N`$. Write $`I_c(a,T)=o_c(a,g,T)`$ for the [frame-value index](../definitions/grh_frame_value_index.md), where $`g=g_0g_1`$ is the product of the level primes, acting as a principal finite idele. More explicitly, let $`Q=T^{\mathrm{lat}}_{S,\mathbb A_{E,f}}`$ be the [middle Gram matrix in the lattice basis](../definitions/grh_lat_middle.md), let $`H_c=B_c^{-1}|_{X_0}`$ be the class coordinates of $`X_0`$, and let $`B_T=B_{H_c}(T)`$ be the [chosen adelic basis matrix](../definitions/grh_sublattice_basis.md) for $`H_c`$ and $`T`$, using the left inverse $`H_c^*Q`$. Use $`\widehat O`$ for the ring of integral finite adeles, $`\mathrm{col}_{\widehat O}`$ for column span over that ring, and $`*`$ for conjugate transpose. With $`F_{\mathrm{mid}}(a)`$ the [middle rows of the Bessel frame image](../definitions/grh_frame_middle.md) of $`a`$, $`Z_Q(a)`$ the [frame submatrix of the split Gram product](../definitions/grh_form_frame_gram.md), and $`Z_X`$ the first $`\rho`$ rows of a frame matrix $`Z`$, set

```math
M_a=\mathrm{col}_{\widehat O}\bigl(F_{\mathrm{mid}}(a)^*QH_cB_T\bigr),\qquad L_a=g\,\mathrm{col}_{\widehat O}\bigl((Z_Q(a)_X)^*\bigr).
```
Then $`I_c(a,T)=[M_a:M_a\cap L_a]`$, with value zero if the index is infinite. If $`I_c(a_p,T)\mid n(a_p)`$ for every $`p\in A`$ and $`k\le\dim_E T+s`$, then in $`[0,\infty]`$,
```math
\sum_{p\in A}\bigl(n(a_p)^k\bigr)^{-1}\le b^{2000m^6(s+1)f},\qquad b\text{ the scale of }S.
```
The reciprocal is taken in $`\mathbb R`$ with $`0^{-1}=0`$, and the resulting nonnegative real weight and the real bound are mapped into $`[0,\infty]`$ by $`x\mapsto\max(x,0)`$. In particular, $`n(a_p)=0`$ gives weight zero because $`k\ge1`$. The sum is the supremum of the sums over finite subsets of $`A`$.

## Proof

Write $`O=\mathcal O_E`$, and use a hat for the diagonal embedding into the finite adeles, applied entrywise to matrices. By the description of integral diagonal finite adeles, a rational element belongs to $`O`$ exactly when its diagonal image belongs to $`\widehat O`$. Both rings are stable under conjugation. Let $`F_\gamma`$ be the matrix whose columns are the images of the Bessel frame under $`\gamma`$, and let $`Z(\gamma)`$ be the [matrix of frame products](../definitions/grh_frame_products.md). Write the rows of $`F_\gamma`$ in three blocks, corresponding to the first isotropic block, the middle block $`X_0\oplus Ez`$, and the dual isotropic block. The last $`\rho`$ rows of $`F_\gamma`$ are the first $`\rho`$ rows of $`Z(\gamma)`$, since the two isotropic blocks pair by the identity in the hyperbolic Gram matrix. Put $`\ell=k-\dim_E T`$. The dimension bound for a subspace of $`X_0`$ and the hypothesis on $`T`$ give $`0\le\ell\le s`$.

For every $`(c',\gamma)\in A`$, the entries of $`Z(\gamma)`$ are integral by [the integrality of the Bessel frame pairings](grh_is_integral_frame_products.md), since a labelled term lies over a residue element. At each $`\Phi_v`$ their absolute values are at most $`b^{5m^2}`$ by [the archimedean bound for frame products of near elements](grh_norm_frame_products_le.md). Let $`\mathcal Z=\{Z(\gamma):(c',\gamma)\in A\}`$ be the set of distinct $`m\times m`$ matrices $`Z(\gamma)`$ arising from $`A`$. Embed $`\mathcal Z`$ into the finite-dimensional real normed space $`V=\mathbb C^{\{0,\ldots,\rho\}^2\times V_E^\infty}`$ of real dimension $`2m^2f`$, equipped with the maximum-modulus norm $`\|\cdot\|_\infty`$, by sending $`Z`$ to $`(\Phi_v(Z_{ab}))_{a,b,v}`$. Every image point has norm at most $`R=b^{5m^2}\ge0`$. If $`Z,Z'\in\mathcal Z`$ are distinct, then some entry $`x=Z_{ab}-Z'_{ab}`$ is a nonzero algebraic integer in $`O`$. Its rational field norm $`N_{E/\mathbb Q}(x)`$ is a nonzero integer, so $`|N_{E/\mathbb Q}(x)|\ge1`$. Because $`E`$ is totally complex, its complex embeddings occur in $`f`$ conjugate pairs $`\{\Phi_v,\overline{\Phi_v}\}`$, giving
```math
1\le|N_{E/\mathbb Q}(x)|=\prod_{v\in V_E^\infty}|\Phi_v(x)|^2.
```
Hence $`|\Phi_v(x)|\ge1`$ for some $`v\in V_E^\infty`$, so the embedded images of $`Z`$ and $`Z'`$ have $`\|\cdot\|_\infty`$-distance at least $`1`$; in particular, the embedding is injective. The open $`\|\cdot\|_\infty`$-balls of radius $`1/2`$ centered at the embedded points of $`\mathcal Z`$ are therefore pairwise disjoint and, by the triangle inequality, lie inside the open ball $`B(0,R+1/2)`$ in $`V`$. Since Lebesgue measure on $`V\cong\mathbb R^{2m^2f}`$ is translation-invariant and scales by $`r^{2m^2f}`$ under dilation by $`r>0`$, comparing volumes for any finite subset $`\mathcal F\subseteq\mathcal Z`$ yields
```math
|\mathcal F|\cdot(1/2)^{2m^2f}\mathrm{vol}(B(0,1))\le(R+1/2)^{2m^2f}\mathrm{vol}(B(0,1)).
```
Since $`0<\mathrm{vol}(B(0,1))<\infty`$, dividing by $`(1/2)^{2m^2f}\mathrm{vol}(B(0,1))`$ gives $`|\mathcal F|\le(1+2R)^{2m^2f}`$. As this holds for every finite subset of $`\mathcal Z`$, the set $`\mathcal Z`$ is finite and satisfies
```math
|\mathcal Z|\le N_Z=(1+2b^{5m^2})^{2m^2f}\le b^{14m^4f}.
```
Indeed, $`b\ge2`$ by [the size bounds for a filling datum](grh_of_size_bounds.md) and $`m\ge1`$, so $`1+2b^{5m^2}\le 4b^{5m^2}\le b^{5m^2+2}`$ and $`2m^2(5m^2+2)\le14m^4`$. Partitioning $`A`$ into its nonempty fibres $`A_Z=\{(c',\gamma)\in A:Z(\gamma)=Z\}`$ for $`Z\in\mathcal Z`$ expresses the sum over $`A`$ in $`[0,\infty]`$ as $`\sum_{Z\in\mathcal Z}\sum_{p\in A_Z}(n(a_p)^k)^{-1}`$, so a uniform bound for the weighted sum on every nonempty subset $`B\subseteq A`$ with constant $`Z(\gamma)`$, multiplied by $`N_Z`$, bounds the full sum. The empty set contributes zero.

Fix such a $`B`$, with common matrix $`Z`$, and let $`P`$ be the first $`\rho`$ rows of $`Z`$. Form the [padded leading matrix](../definitions/grh_padded_leading.md) $`Y=\mathrm{pad}_j(Z)`$ by taking the rows of $`Z`$ at indices below $`j`$ and the rows of the identity at indices at least $`j`$. Put $`\delta=\det Y`$ and $`C=\mathrm{adj}(Y)`$. By [the determinant formula for the padded leading matrix](grh_det_padded_leading.md), $`\delta`$ is the leading principal minor of size $`j`$, which is nonzero by the level condition. Set
```math
M=g_0^{m^4},\qquad \lambda=Mg\det(YY^*)=Mg\delta\bar\delta,
```
and let $`d`$ be the principal finite idele of $`\lambda`$. The entries of $`Y`$ and $`C`$ belong to $`O`$. Since $`g_0`$ and $`g_1`$ are positive primes, $`\lambda`$ is nonzero. It is integral and fixed by conjugation, so $`d`$ belongs to $`\widehat O`$. Write $`D_d=\mathrm{ind}_{\mathbb A_{E,f}}(d)>0`$ for its [generalised index](../definitions/grh_gen_index_2.md). By [the generalized index of a diagonal finite adele](grh_gen_index_algebra_map.md) and the absolute field norm as a product of squared complex moduli,
```math
D_d=|N_{E/\mathbb Q}(\lambda)|=\prod_{v\in V_E^\infty}|\Phi_v(\lambda)|^2\le b^{90m^4f}.
```
The [filling bounds](../definitions/grh_filling_2.md) give $`g_0\le b^{11}`$, $`g\le b^{23}`$ and $`m\le b`$. Since $`\delta`$ is the leading minor of size $`j`$, its Leibniz expansion at $`v`$ has $`j!`$ terms, each a product of $`j`$ entries up to sign. The [frame-product bound](grh_norm_frame_products_le.md) for our near element therefore gives $`|\Phi_v(\delta)|\le j!\,b^{5m^2j}`$, including the empty determinant $`1`$ at $`j=0`$. For $`j\le1`$ the factorial is $`1`$. For $`j\ge2`$, we have $`2\le j\le m\le b`$, so $`j!\le j^j\le b^j`$ and hence $`(j!)^2\le b^{2j}\le b^{2m}\le b^{m^3}`$ (as $`m\ge2`$). Squaring the determinant estimate and using $`10m^2j\le10m^3`$ gives $`|\Phi_v(\delta)|^2\le b^{11m^3}`$. Since $`\Phi_v`$ is a complex embedding of the CM field $`E`$, it intertwines CM conjugation with complex conjugation, so $`|\Phi_v(\lambda)|=Mg|\Phi_v(\delta)|^2\le b^{11m^4+23+11m^3}`$. Thus the exponent in the product is at most $`2(11m^4+23+11m^3)f\le90m^4f`$ (since $`m\ge1`$).

For $`p\in B`$, put $`W_p=F_{\mathrm{mid}}(a_p)^*`$. This matrix is integral over $`\widehat O`$ by [the entrywise integrality of the term position](grh_is_int_matrix_term_position.md) and stability under conjugation. Consider the $`\widehat O`$-submodule
```math
L=g\,\mathrm{col}_{\widehat O}(\widehat P^*)+\{v\in\mathbb A_{E,\mathrm f}^{m}:\widehat{(g^{-1}Y^{-1})^*}v\in\widehat O^m\}.
```
It contains $`d\widehat O^m`$, since $`\lambda(g^{-1}Y^{-1})^*=M\delta C^*`$ has entries in $`O`$. The matrix $`H_cB_T`$ is primitive over $`\widehat O`$ by the choice of $`B_T`$ (using [the Gram identity for the standard basis](grh_gram_class_coord_x0.md) of $`X_0`$ in class coordinates for the left inverse $`H_c^*Q`$), meaning that it and a left inverse have entries in $`\widehat O`$. By [the unimodularity of the middle lattice Gram matrix](grh_is_unimodular_lat_middle.md), $`Q`$ and $`Q^{-1}`$ are integral over $`\widehat O`$, so $`QH_cB_T`$ is primitive as well. Its product with $`W_p`$ has column lattice $`M_{a_p}`$. The first summand of $`L`$ is $`L_{a_p}`$ for every $`p\in B`$ by [the frame Gram matrix of a term position](grh_frame_gram_term_position.md). Since $`L_{a_p}\subseteq L`$, [the divisibility of relative submodule indices under a linear map](grh_submodule_index_dvd_of_le.md) gives
```math
[M_{a_p}:M_{a_p}\cap L]\mid [M_{a_p}:M_{a_p}\cap L_{a_p}]=I_c(a_p,T)\mid n(a_p).
```
The first divisibility also follows from the surjection of the quotient by $`M_{a_p}\cap L_{a_p}`$ onto the quotient by $`M_{a_p}\cap L`$. If the source quotient is infinite, its natural-number cardinality is zero by item 13 of the [total-function conventions](../definitions/grh_formalization_conventions.md), and every index divides zero.

Apply [the inverse-index sum bound from column congruences](grh_tsum_inv_index_pow_le_of_congr.md) with the matrices $`W_p`$, the primitive matrix $`QH_cB_T`$, the congruence submodule $`L`$, the idele $`d`$, and weight exponent $`k`$. The output row index set has size $`m`$. The middle index set has size $`k+1=\dim_E T+(\ell+1)`$, so the complement in the lemma has size $`\ell+1`$. The number of columns of the primitive matrix is $`\dim_E T\le k`$, as required. The lemma bounds the weighted sum on $`B`$ by $`D_d^{m(m+\ell+1)}`$ times a uniform bound on the cardinalities of nonempty subsets $`D\subseteq B`$ satisfying
```math
\mathrm{col}_{\widehat O}(W_p-W_q)\subseteq L\qquad(p,q\in D).
```

Fix such a $`D`$ and choose $`p_1=(c_1',\gamma_1)\in D`$. For each $`p=(c',\gamma)\in D`$, apply [the comparison of the lower frame rows of two elements of level](grh_gap_exists_frame_image_to_rows_eq_add.md) $`j`$ with the same frame products, with the identity embedding of the first $`\rho`$ indices. Both rational elements have level $`j`$ and common frame-product matrix $`Z`$. The column-membership hypothesis follows from the inclusion for $`W_{p_1}-W_p`$, since each column belongs to the column lattice. The lemma gives a matrix $`L_p`$ over $`E`$ such that $`H_c\widehat L_p`$ is integral. It also gives the difference between the lower rows of $`F_{\gamma_1}`$ and $`F_\gamma`$. The difference is $`gL_pP`$ on $`X_0`$ and zero on $`Ez`$ and the dual isotropic block.

Let $`I_X`$ include the first isotropic block into the whole space and write $`J_S`$ for the [Gram matrix](../definitions/grh_rat_gram.md) over $`E`$ in the split basis. Apply [the construction of a Bessel unipotent at principal level](grh_exists_mem_class_unip.md) with this inclusion, with auxiliary matrix $`U_p`$ having block $`-L_p`$ on $`X_0`$ and zero elsewhere, and with skew-Hermitian parameter zero. The dual-isotropic rows of $`U_p`$ vanish, and its columns pair to zero with every frame vector. Its columns are integral in the class-$`c`$ coordinates by the integrality of $`H_c\widehat L_p`$ and [the block decomposition of the class coordinate matrix](grh_class_coord_eq_from_blocks.md). Thus the lemma gives $`u_p\in \mathsf U^0_c(g)`$. In the lemma's matrix formula the terms with left factor $`I_X`$ affect only the first isotropic block. The remaining change to the frame image is $`-gU_p I_X^*J_SF_\gamma=-gU_pP`$, since $`I_X^*J_SF_\gamma=P`$. Consequently the lower rows of every $`F_{u_p\gamma}`$ agree with those of $`F_{\gamma_1}`$.

For each $`p=(c',\gamma)\in D`$, record the residues modulo $`d\widehat O^m`$ of the first $`\rho`$ rows of the frame image of $`\mathrm{pos}_S(c,c',u_p\gamma)`$. These are integral rows. By the definition of the class unipotent group, $`u_p`$ lies over the identity reduction from $`c`$ to $`c`$. Thus [the multiplication of terms over matching double coset classes](grh_terms_over_mul.md) preserves the residue element over which $`\gamma`$ lies, and the [entrywise integrality of the term position](./grh_is_int_matrix_term_position.md) gives integrality. Since $`E`$ is a stably unramified CM field, $`\widehat O\subseteq\mathbb A_{E,f}`$ [is adelic](grh_is_adelic_ohat.md). The scalar matrix $`dI_m\in\mathrm{GL}_m(\mathbb A_{E,f})`$ has entries in $`\widehat O`$, column lattice $`d\widehat O^m`$, and determinant $`d^m=\widehat{\lambda^m}`$. By [the index of the column lattice of an integral invertible matrix](grh_submodule_index_col_lattice_int_vectors.md) and [the generalized index of a diagonal finite adele](grh_gen_index_algebra_map.md),
```math
|\widehat O^m/d\widehat O^m|_{\mathbb N}=\mathrm{ind}_{\mathbb A_{E,f}}(d^m)=|N_{E/\mathbb Q}(\lambda^m)|=|N_{E/\mathbb Q}(\lambda)|^m=D_d^m>0.
```
Because an infinite quotient has natural-number cardinality $`0`$, the quotient $`\widehat O^m/d\widehat O^m`$ is finite of order $`D_d^m`$. There are therefore at most $`D_d^{m\rho}`$ residue tuples.

Suppose $`p=(c',\gamma)`$ and $`q=(c'',\gamma')`$ in $`D`$ have the same tuple. Let $`\Xi`$ be the first block of $`F_{u_q\gamma'}-F_{u_p\gamma}`$. By [the frame image of a term position](grh_frame_image_term_position.md) and the identity first block in the [block decomposition of the class coordinate matrix](./grh_class_coord_eq_from_blocks.md), the first rows used for the residues are the diagonal images of the corresponding rational rows. Hence $`\Xi=\lambda X`$ with $`X`$ integral over $`O`$. Both adjusted frame images have the original frame Gram matrix under $`J_S`$ by unitarity. Their lower rows agree and their common last block is $`P`$. Subtraction of their Gram matrices therefore gives $`\Xi^*P=-P^*\Xi`$, since the only terms that change are the pairings of the first and dual isotropic blocks. Let $`J_0`$ include the first $`\rho`$ coordinates into the $`m`$ frame coordinates. Put $`\alpha=CJ_0`$ and $`H=X\alpha`$. Cancelling the nonzero conjugation-invariant scalar $`\lambda`$ and multiplying on the left by $`\alpha^*`$ yields
```math
H^*P=-(P\alpha)^*X.
```

For every column index $`a\ge j`$, column $`a`$ of $`XC`$ is zero. Indeed, [the archimedean bound for shared frame coordinates at level](grh_norm_shared_vector_lt.md) $`j`$ applies to each of the original elements $`\gamma,\gamma'`$ with its respective multiplier $`u_p,u_q`$, since each original element is near and has level $`j`$ and each multiplier belongs to the frame-fixing Bessel unipotent subgroup. The common padded matrix is $`Y`$, and the coefficient vector in the estimate is column $`a`$ of $`\delta Y^{-1}=C`$. Each first-block entry obtained with this vector has absolute value less than $`M/2`$ at every infinite place. Subtracting gives $`|\Phi_v((\Xi C)_{ia})|< M`$ for every first-block row $`i`$ and every $`v`$. Now
```math
(\Xi C)_{ia}/M=g\delta\bar\delta(XC)_{ia}
```
is integral and has absolute value less than one at every infinite place. Since its absolute field norm is $`\prod_{v\in V_E^\infty}|\Phi_v(g\delta\bar\delta(XC)_{ia})|^2<1`$ and the field norm of an algebraic integer is a rational integer, that norm is zero, so $`g\delta\bar\delta(XC)_{ia}=0`$. Cancelling $`g\delta\bar\delta`$ gives the claimed vanishing.

Define the $`\rho\times\rho`$ matrix
```math
\Sigma=M\bigl(\bar\delta H-\delta H^*-(P\alpha)^*H\bigr).
```
Its entries are integral because $`Y,C,P,X`$ have entries in $`O`$ and $`O`$ is stable under conjugation. Right-multiplying $`H^*P=-(P\alpha)^*X`$ by $`\alpha`$ gives
```math
H^*P\alpha=-(P\alpha)^*H.
```
The left side is the conjugate transpose of $`(P\alpha)^*H`$, so that term is skew-Hermitian. The difference $`\bar\delta H-\delta H^*`$ is also skew-Hermitian, and $`M`$ is fixed by conjugation. Thus $`\Sigma^*=-\Sigma`$. The same identity for $`H^*P`$ gives
```math
M^{-1}\Sigma P=\bar\delta HP+(P\alpha)^*(\delta X-HP).
```
If $`j=\rho+1`$, then $`Y=Z`$, and $`P\alpha=J_0^*YCJ_0=\delta I_\rho`$ by the adjugate identity. The right side is then $`\bar\delta\delta X`$. If $`j\le\rho`$, the columns of $`XC`$ at indices at least $`j`$ vanish. Hence
```math
HP=XCJ_0J_0^*Z=XCY=\delta X.
```
Here $`J_0J_0^*`$ retains every column where $`XC`$ may be nonzero, and $`Z`$ and $`Y`$ agree in all rows below $`j`$, the only rows that contribute to the product. The right side of the formula for $`M^{-1}\Sigma P`$ is again $`\bar\delta\delta X`$. Thus in both cases $`g\Sigma P=\lambda X=\Xi`$.

Apply the construction of a Bessel unipotent at principal level with inclusion $`I_X`$, auxiliary matrix zero, and skew-Hermitian parameter $`\Sigma`$. The integrality and skew-Hermitian conditions proved above give an element $`r\in \mathsf U^0_c(g)`$ with matrix $`I+gI_X\Sigma I_X^*J_S`$. By [the frame image of a product of unitary matrices](grh_frame_image_mul.md), $`F_{ru_p\gamma}=rF_{u_p\gamma}`$, so acting by $`r`$ adds $`g\Sigma P=\Xi`$ to the first block of $`F_{u_p\gamma}`$ and leaves its lower rows unchanged. Hence $`F_{ru_p\gamma}=F_{u_q\gamma'}`$. Since $`ru_p`$ and $`u_q`$ both lie in $`\mathsf U^0_c(g)`$ and $`p,q`$ are labelled terms for the same $`j,c,t`$, [the uniqueness of labelled terms with the same frame image up to the frame-fixing class unipotent group](grh_gap_eq_of_frame_image_eq.md) gives $`p=q`$. The residue map is therefore injective, and $`|D|\le D_d^{m\rho}`$.

Combining this cardinality bound with the lattice congruence estimate bounds the weighted sum on $`B`$ by $`D_d^{m(m+\ell+1)+m\rho}=D_d^{2m^2+m\ell}`$. Multiplying the resulting uniform bound by the estimate for the number of distinct matrices $`Z`$ gives
```math
\sum_{p\in A}\bigl(n(a_p)^k\bigr)^{-1}
\le b^{14m^4f+90m^4f(2m^2+m\ell)}
\le b^{2000m^6(s+1)f}.
```
Indeed $`2m^2+m\ell\le2m^2(s+1)`$ and $`14m^4f\le14m^6(s+1)f`$, since $`\ell\le s`$ and $`m\ge1`$. The sum estimates hold in $`[0,\infty]`$, with real reciprocals taken as in item 1 of the [total-function conventions](../definitions/grh_formalization_conventions.md).


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BlockBound.lean#L130-L215)

```lean
/-- Under `Filling.IsAdmissible`, let A consist of pairs (c',γ) with `Filling.IsLabelledTerm` j c t,
and let T ⊂ X₀ have codimension ≤ s. If on A the index `Filling.frameValueIndex` (a = g, V = T) of k
= h_c⁻¹γh_c' divides n(k), then ∑_A n(k)^(−|κ|) ≤ b^(2000(ϱ+1)⁶(s+1)f). -/
lemma tsum_invPowWeight_le_of_codim_le [StablyUnram E]
    {t} s (h : A ⊆ {p | S.IsLabelledTerm j c t p}) T {n : _ → ℕ}
    (hQ : ∀ p ∈ A, S.frameValueIndex c (S.termElem c p) S.gIdele T ∣ n (S.termElem c p)) (hT : 𝔰.k ≤
  finrank E T + s) : ∑' p : A, S.invPowWeight c n p ≤
  .ofReal (S.b ^ (2000 * 𝔰.n ^ 6 * (s + 1) * numInfPlaces E)) := S.of_size_bounds fun _ _ _ o ↦ by
  cases' T.finrank_le.dest with l hl; simp at hl
  intros; have K {p} a := (@h p a).2.choose_spec.1
  grw [tsum_le_of_encard_range_le (R := (S.frameProducts ·.2 = S.frameProducts ·.2)) _
    (encard_integral_le Function.uncurry (by bound) (Set.forall_mem_range.2 fun p i ↦
    ⟨isIntegral_frameProducts (K p.2) .., ((h p.2).1.1.1.norm_frameProducts_le · ..)⟩)
    Function.uncurry_injective.injOn) (by tauto) fun A hA p₀ h₀ e ↦ ?_]; rotate_right
  obtain ⟨⟨⟨⟨N⟩, -, D⟩⟩, F⟩ := h (hA h₀), fun {p} a ↦ And.intro (h (hA a)) (e p a _ h₀)
  let O := (Ô E).comap (algebraMap E _)
  have : IsStarStable O := ⟨(by simpa [O] using star_mem_Ô ·)⟩
  let Y := paddedLeading j (S.frameProducts p₀.2)
  have iY :
    IsIntMatrix O Y := by simp [O, Y, paddedLeading, ite_mem, isIntegral_frameProducts (K (hA h₀))]
  let M := S.levelPrime 0 ^ 𝔰.n ^ 4
  have iy := nsmul_mem (iY.mul iY.isInt_conjTranspose).det_mem S.g
  have n0 : M • S.g • (Y * Yᴴ).det ≠ 0 := by simp [M, Y, D]
  let d := principalIdele n0.isUnit.unit
  have hd : ↑d ∈ Ô E := nsmul_mem iy M
  have nd : genIndex d.1 ≤ _ := (genIndex_algebraMap _).trans_le (by
    simp [M, Y, abs_norm_eq_prod_norm_sq, ← sq]; grw [g_le_b_pow, N.norm_map_leadingMinor_le,
      levelPrime_le])
  have := genIndex_pos d; simp [frameValueIndex, frameGram_termPosition, invPowWeight] at hQ ⊢
  grw [tsum_inv_index_pow_le_of_congr hd (fun p ↦ (frameMiddle (S.termElem c p).1.1)ᴴ)
    (fun p h _ _ ↦ (termsOver.isIntMatrix_termPosition (K (hA h))).isInt_conjTranspose
    _ _) ((isPrimitiveMatrix_iff.2 S.isUnimodular_latMiddle.2).mul_iff.2
    (sublatticeBasis (gram_classCoordX₀ c) T).2.1) (equivOfCardEq
    (by simp [← hl, add_assoc]; rfl)) (le_sup_of_le_right _) (n <| S.termElem c ·) (fun p h ↦ .trans
    (submoduleIndex_dvd_of_le .id le_sup_left (by simp)) ((F h).2 ▸ hQ p (hA h))) _ (by simp [← hl])
    fun B hB p₁ h₁ e ↦ (F (hB h₁)).elim fun G' f ↦ ?_, nd]
  rotate_left 2
  choose! u hu eu using fun p h ↦ (@F p (hB h)).elim fun a b ↦
    (a.1.2.exists_frameImage_toRows₂_eq_add (.refl _) (by simp) G'.1.2 (b ▸ f)
    (by simpa [b] using! e _ h₁ p h <| col_mem_colLattice ·)).elim fun l i ↦ show ∃ u ∈ S.classUnip₀
    c, ∀ i a, (u * p.2).1 (.inr i) (𝔰.besselFrame a) = p₁.2.1 (.inr i) (𝔰.besselFrame a) from
    (S.exists_mem_classUnip c id (-fromRows 0 ((l.fromRows 0).fromRows 0)) 0 (by simp) (by simp) (by
    simpa [classCoord_eq_fromBlocks] using i.1) (by simp) rfl).imp (by clear * - i; simp_all
    [middleGram, Fin.forall_fin_succ', Subgroup.coe_mul, ← ext_iff, frameGram])
  grw [tsum_le_of_colouring (fun p ↦ (frameImage (S.termPosition c p.1 (u p * p.2)).1.1).toRows₁)
    (submoduleIndex_smul_ne_zero hd) (fun _ a _ _ ↦ termsOver.isIntMatrix_termPosition
    (.mul (hu _ a).1.2 (K (hA (hB a)))) _ _) (fun _ ↦ 1) 1, submoduleIndex_smul_intVectors hd, nd]
  simp; norm_cast; simp [Set.encard_le_one_iff]
  intro C hC _ _ H' p q a b
  let ξ := (frameImage (u q * q.2) - frameImage (u p * p.2).1.1).toRows₁
  have ⟨X, x, iX⟩ : ∃ X, ξ = _ • X ∧ IsIntMatrix O X := ⟨_, (smul_inv_smul₀ n0 _).symm, (by
    simpa [ξ, O, d, frameImage_termPosition, classCoord_eq_fromBlocks, Units.smul_def,
      intVectors] using Set.mem_smul_set_iff_inv_smul_mem (a := d).1 <| H' _ b _ a ·)⟩
  grw [hC] at a b
  let P := xRows (S.frameProducts p₁.2)
  let α := (xRows Y.adjugateᵀ)ᵀ
  let T := X * α
  have s : Tᴴ * P = -(P * α)ᴴ * X := (smul_right_inj n0).1 (by
    simpa [x, T, mul_comm Y.det] using congr(αᴴ * $((by
    linear_combination (norm := (ext; simp [ξ, P, eu, a, b, frameGram, mul_sub]; ring))
      congr(submatrix $((u q * q.2).2.trans (u p * p.2).2.symm) 𝔰.besselFrame 𝔰.besselFrame) :
      ξᴴ * P = Pᴴ * -ξ))))
  have z i k (J : ↑j ≤ k.1) : (X * Y.adjugate) i k = 0 := (mul_eq_zero_iff_left (by simp [Y, D])).1
    (eq_zero_of_norm_Φ (algebraMap_mem_Ô.1 ((iX.mul iY.adjugate).smul iy i k)) fun v ↦ by
    have t p h := (F (hB h)).2 ▸ HasLevel.norm_shared_vector_lt ((F (hB h)).1.1.imp And.left id) (hu
      p h).2 J rfl v i
    have := congr(‖Φ v (($x * Y.adjugate) i k)‖).ge
    simp [ξ, Y, M, inv_def, entrywise, D, ← Finset.mul_sum] at *
    by_contra! h; grw [← h, norm_sub_le] at this
    linarith [t _ b, t _ a])
  let σ := (M : E) • (Yᴴ.det • T - Y.det • Tᴴ - (P * α)ᴴ * T)
  have k : S.g • (σ * P) =
    ξ := by cases ((lt_or_ge 𝔰.ϱ j).imp (by simpa [P, α, Y, ← ext_iff, paddedLeading,
    f, ·.trans'] using (congr(submatrix $Y.mul_adjugate Fin.castSucc Fin.castSucc))) fun J ↦
    Matrix.ext fun a b ↦ sum_of_injective _ Fin.castSuccEmb.2 _ _ (by simp +contextual [z, J.trans])
    fun c ↦ mul_eq_mul_left_iff.2 ((em' _).imp (by simp +contextual [Y, P, paddedLeading, f]) (z a
    _)) : P * α = Y.det • 1 ∨ T * P = X * Y.adjugate * Y) <;> simp [σ, adjugate_mul, *] <;> module
  have ⟨r, _, hr, τ, er⟩ := S.exists_mem_classUnip c id 0 _ (by simp) (by simp [σ, s]; module)
    (by simp) (show IsIntMatrix O σ by apply_rules (transparency := .reducible) [IsIntMatrix.smul,
    IsIntMatrix.sub, IsIntMatrix.mul, IsIntMatrix.isInt_conjTranspose, IsIntMatrix.det_mem] <;>
    simp [α, iY.adjugate _, O, P, isIntegral_frameProducts (K (hA h₀)), f]) rfl
  apply (F (hB a)).1.eq_of_frameImage_eq (mul_mem (hr (by simp)) (hu _ a)) (hu _ b) (F (hB b)).1
  simpa [↓frameImage_mul (s := r), ← ext_iff, er, eu, a, b, P, frameGram, ξ,
    eq_sub_iff_add_eq'] using k
  grw [one_le_two, add_le_mul le_rfl, o, o]
  simp (disch := bound); gcongr; simpa; grw [show l ≤ s by lia]; lia; bound
  rintro _ ⟨v, h, rfl⟩
  simpa [d, Y, preimageLattice, inv_def, smul_smul, D, mul_left_comm _⁻¹, -map_mul] using
    (iY.adjugate.isInt_conjTranspose.smul (nsmul_mem iY.det_mem M)).mulVec (M := finAdeleMat _) h
```
