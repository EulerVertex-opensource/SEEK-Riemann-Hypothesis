---
type: lemma
title: "Index bound for a mark operator given twisting data on the tops above a marked prime"
status: draft
source:
  kind: note
depends_on: [grh_is_std_tableau_set_epsilon, grh_card_x, lib_finite_class_number_definite_groups, grh_exists_mul_mem_integral_above, grh_class_aut_column_level_eq_bot, grh_weyl_gauge_le_one_iff, grh_weyl_gauge_mul, grh_weyl_gauge_emb_fin, grh_int_valuation_p, grh_max_compact_at_le_column_level, grh_p_mem_induced_place]
uses_definitions: [grh_parameters_2, grh_data_2, grh_is_marked, grh_integral_columns, grh_column, grh_hecke_split, grh_ceil_log_m, grh_index_dvd, grh_data_a, grh_data_k, grh_tops, grh_data_phi, grh_place_embedding, grh_twisting_data_p, grh_free_level_equiv, grh_column_level, grh_data_kappa, grh_last_entry, grh_weyl_rep, grh_weight_rep, grh_weyl_index, grh_std_tableau, grh_tableau_poly, grh_schur_2, grh_is_std_tableau_set, grh_dvr]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Columns.hasType_markOperator"
  module: "New.Columns.TwistedHeckeType"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/TwistedHeckeType.lean"
  lines: "146-239"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$, with CM field $`E`$, [group of infinite places](../definitions/grh_data_phi.md) $`\Phi`$, [rank](../definitions/grh_data_k.md) $`k`$ and [natural number](../definitions/grh_data_a.md) $`a`$. Let $`p`$ be a prime number and fix a unital ring homomorphism $`\iota_p\colon\mathbb C\to\mathbb C_p`$, with valuation ring $`\mathcal O_{\iota_p}=\{z\in\mathbb C:\lVert\iota_p(z)\rVert\le1\}`$. For $`\sigma\in\Phi`$ let $`\Phi_\sigma\colon E\to\mathbb C`$ be the [chosen embedding](../definitions/grh_place_embedding.md) and put $`\eta_\sigma=\iota_p\circ\Phi_\sigma`$. Each $`u\in\mathcal O_E`$ satisfies a monic polynomial over $`\mathbb Z`$, so $`\eta_\sigma(u)`$ is integral over $`\mathbb Z_p`$ and lies in the closed unit ball of $`\mathbb C_p`$. Let $`\mathfrak P_\sigma`$ be the finite place with prime ideal $`\{u\in\mathcal O_E:\lVert\eta_\sigma(u)\rVert_p<1\}`$, the inverse image of the maximal ideal of that ball. Its contraction to $`\mathbb Z`$ is $`(p)`$ because $`\eta_\sigma`$ fixes $`\mathbb Z`$ and an integer has $`p`$-adic norm less than one exactly when it is divisible by $`p`$. Write $`x\mapsto\bar x`$ for complex conjugation of the CM field $`E`$, and $`\overline w`$ for the pullback of a finite place $`w`$ by complex conjugation. Let $`\Lambda`$ be a finite set of finite places of $`E`$ that is [marked](../definitions/grh_is_marked.md) for $`D`$ at $`p`$, and let $`\mathfrak l\in\Lambda`$. Let $`A_{\mathfrak l}=a\cdot\#\{\tau\in\mathrm{Tops}:\mathfrak P_\tau=\mathfrak l\}`$ be the mark exponent, where $`\mathrm{Tops}`$ is the set of [tops](../definitions/grh_tops.md), let $`r_p`$ be the [ceiling logarithm](../definitions/grh_ceil_log_m.md) of $`m`$ to base $`p`$, and let $`T_{\mathfrak l}=p^{A_{\mathfrak l}}\,T_{\mathfrak l,r_p}`$ be the mark operator, the $`\mathcal O_{\iota_p}`$-linear endomorphism of the [column space](../definitions/grh_column.md) $`\mathcal C_D`$ given by $`p^{A_{\mathfrak l}}`$ times the restriction to $`\mathcal C_D`$ of the [Hecke operator at the split place](../definitions/grh_hecke_split.md) $`\mathfrak l`$ of index $`r_p`$. Write $`M=\mathcal C_{\mathrm{int},\iota}`$ for the module of [integral columns](../definitions/grh_integral_columns.md).

Let $`N\ge1`$ and $`\ell`$ be natural numbers, let $`\kappa,y,z\in\mathbb R`$, and let $`Q`$ be a predicate on $`\Phi`$. Let $`W`$ be the valuation subring $`\{x\in E: v_{\mathfrak l}(x)\le1\}`$ of the $`\mathfrak l`$-adic valuation $`v_{\mathfrak l}`$ of $`E`$ (a commutative local ring). Let $`T`$ be a [twisting datum](../definitions/grh_twisting_data_p.md) for $`(N,W,\mathcal O_{\iota_p})`$: natural numbers $`p_T`$ and $`o_0`$, unital ring homomorphisms $`\iota_i\colon W\to\mathcal O_{\iota_p}`$ for $`i\in\mathbb Z/N\mathbb Z`$, a parity declaring each $`i\in\mathbb Z/N\mathbb Z`$ even or not, and an element $`w\in\mathcal O_{\iota_p}`$, such that $`p_T`$ is prime, $`5\le p_T^{o_0}`$, $`w^2=p_T`$, $`p_T`$ divides $`\iota_{i+1}(x)-\iota_i(x)^{p_T^{o_0}}`$ in $`\mathcal O_{\iota_p}`$ for all $`i`$ and all $`x\in W`$, $`i+1`$ is even exactly when $`i`$ is not even, and the residue field of $`W`$ has exactly $`(p_T^{o_0})^N`$ elements. Put $`q_T=p_T^{o_0}`$. Assume:

1. $`p_T`$ is not a unit of $`\mathcal O_{\iota_p}`$, and $`p_T=p`$;
2. $`t\colon\mathbb Z/N\mathbb Z\to\{\sigma\in\Phi: Q(\sigma)\}`$ is a bijection, and for every $`\sigma\in\Phi`$,
   $`Q(\sigma)\iff\sigma\in\mathrm{Tops}\ \land\ (\mathfrak P_\sigma=\mathfrak l\ \lor\ \mathfrak P_\sigma=\overline{\mathfrak l})`$;
3. for every $`i\in\mathbb Z/N\mathbb Z`$ and every $`x\in W`$, as complex numbers, $`\iota_i(x)=\Phi_{t(i)}(x)`$ if $`i`$ is even and $`\iota_i(x)=\Phi_{t(i)}(\bar x)`$ otherwise;
4. $`A_{\mathfrak l}=a\cdot\#\{i\in\mathbb Z/N\mathbb Z: i\text{ even}\}`$;
5. the size conditions hold for $`(q_T,o_0,N,k,a,r_p,\ell,\kappa,y,z)`$, namely: $`0< r_p`$; $`2r_p\le k`$; $`\kappa\le1`$; $`1\le y`$; $`\ell+\ell=N`$; in $`\mathbb N`$,

   $`\displaystyle N\bigl(a\,(k(\ell+2))\bigr)+a+k< q_T^{\,\ell};`$

   and in $`\mathbb R`$,

   $`\displaystyle 6\bigl(2\,(k+k^2)(o_0N)N+2\bigr)+2\le y,\qquad \frac{2(N+2)k}{y}\le\kappa,\qquad \bigl(y+N(k+1)\bigr)k\,q_T^{\,3r_p}+k+2\le y^{-1}a,`$

   $`\displaystyle N a\Bigl(\frac1{q_T^{\,2r_p}}+\frac{r_p^2}{k\,q_T}\Bigr)\le z .`$

Then for every $`s\in\mathbb N`$ we have $`T_{\mathfrak l}(M)\subseteq M`$, and there is $`l\in\mathbb N`$ with $`l\le(z+\kappa s+y)\dim_{\mathbb C}\mathcal C_D`$ such that the [index](../definitions/grh_index_dvd.md) of $`T_{\mathfrak l}(M)+p_T^{\,s}M`$ in $`M`$ divides $`p_T^{\,l}`$ over $`\mathcal O_{\iota_p}`$:

```math
[M:T_{\mathfrak l}(M)+p_T^{\,s}M]\mid p_T^{\,l}.
```

## Proof

We use $`O=\mathcal O_{\iota_p}`$, $`p=p_T`$, $`q_0=q_T`$, and $`r=r_p`$. All the auxiliary linear algebra, root, interpolation, and volume arguments are proved below. The global input is the existing class, approximation, and gauge results explicitly cited in subsection 21. The local integer parameters denoted $`P,q,n,h`$ in subsections 11–18 are aliases in their stated scopes, separate from the admissible parameter datum $`P`$.

### 1. Elementary matrix-pairing estimate

Here $`O`$ is a valuation domain, $`K`$ its fraction field, $`\mathfrak m`$ its maximal ideal, and $`\mathbf k=O/\mathfrak m`$. In particular, divisibility among any finite set of nonzero elements of $`O`$ is totally ordered. Let $`a,w\in O`$ be nonzero, with $`w\in\mathfrak m`$, and let $`z\in O`$. Let $`Q,M`$ be $`d`$ by $`e`$ matrices, $`R`$ an $`e`$ by $`d`$ matrix and $`\beta`$ an $`e`$ by $`d`$ matrix. Assume

```math
RQ=1,\qquad \beta M-a1\in aw\,M_e(O).
```

Let $`V\subseteq\mathbf k^d`$ be a vector subspace such that whenever

```math
Qu-Mv=awF\quad(u,v\in O^e,\ F\in O^d),
```

the reduction of $`F`$ belongs to $`V`$. Then there is an integer $`h\ge0`$ with

```math
e+h\le\dim_{\mathbf k}V,\qquad
[O^e:\beta Q(O^e)+zO^e]\mid a^e z^h.
```

We give the proof, including the elementary index facts it uses. A finite matrix over $`O`$ can be put in diagonal form by invertible row and column operations: choose a nonzero entry dividing every entry (a minimum in the finite divisibility order), move it to the first position, clear its row and column by subtraction of multiples, and repeat on the remaining rectangle. The pivot continues to divide every entry of that rectangle, so the diagonal entries may be taken successively divisible. The same argument shows that a finite submodule generated by independent vectors is free, by diagonalizing its generator matrix.

If a square matrix $`B`$ has nonzero determinant and $`B(O^e)\subseteq L`$, then

```math
[O^e:L]\mid\det B.
```

Indeed, diagonalize $`B`$. For any given finite family, consider its coordinates after the corresponding change of basis. To arrange that one coordinate of every member be divisible by a given diagonal entry $`b`$, choose a minimum among $`b`$ and the finitely many coordinate values. If $`b`$ divides all of them there is nothing to do. Otherwise a coordinate value $`c`$ divides $`b`$ and all the other values. Invertible operations on the family reduce this coordinate row to $`(c,0,\ldots,0)`$; multiplying the first member by $`b/c`$ then makes it divisible by $`b`$. The determinant of these operations divides $`b`$. Repeat for the other coordinates; the earlier divisibility conditions survive linear combinations. The product determinant divides the product of the diagonal entries, up to a unit. This proves the finite-family assertion, for arbitrary family length, including the empty family.

Two further consequences of the same definition will be used. Index bounds compose: applying the second family-transforming matrix to the family already transformed by the first multiplies determinants. They also pass to images under linear maps, and to a larger target submodule: write every chosen vector as an image vector plus an element already in the target, and apply the matrix to the chosen preimages.

Since $`RQ=1`$, the image of $`Q`$ is a direct summand and $`O^d=\mathrm{im}Q\oplus\ker R`$. The kernel has a finite generating set (the columns of $`1-QR`$) and is torsion-free, so the preceding diagonalization makes it free. After an invertible basis change on $`O^d`$, write

```math
Q=\begin{pmatrix}1\\0\end{pmatrix},\quad
R=\begin{pmatrix}1&0\end{pmatrix},\quad
M=\begin{pmatrix}A\\B\end{pmatrix},\quad
\beta=\begin{pmatrix}C&D\end{pmatrix}.
```

Diagonalize the rectangular matrix $`B`$ by a change of basis of $`\ker R`$ and a change of basis in its source. The latter source change is also applied in the domain of the square matrix $`\beta M`$; equivalently, keep track of it by multiplying the congruence on the right by an invertible matrix $`V_0`$. Thus the congruence becomes

```math
CA+DB=aV_0+awE,
```

where $`V_0`$ is invertible, and $`B`$ is rectangular diagonal. Divide its nonzero diagonal entries $`t_j`$ into those dividing $`aw`$ and the remaining ones. Let $`h`$ be the number in the first class. Each remaining $`t_j`$ is divisible by $`aw`$, because divisibility is total. Write $`B=B_{\rm small}+B_{\rm large}`$ accordingly. The matrix

```math
H=CA+DB_{\rm small}=aV_0+awE-DB_{\rm large}
```

is $`a`$ times an invertible matrix: its quotient by $`a`$ reduces modulo $`\mathfrak m`$ to the invertible matrix $`V_0`$. Therefore $`\det H`$ is a unit times $`a^e`$. If $`L=C(O^e)+DB_{\rm small}(O^e)`$, then the determinant argument gives $`[O^e:L]\mid a^e`$.

The surjection $`O^h\to L/C(O^e)`$ sends the standard basis vectors to the classes of the columns of $`DB_{\rm small}`$ indexed by the $`h`$ nonzero diagonal entries of $`B_{\rm small}`$. Some of these images may be zero. Consequently

```math
[L:C(O^e)+zL]\mid z^h.
```

For precision, the diagonal matrix $`z1_h`$ gives $`[O^h:zO^h]\mid z^h`$ by the preceding determinant argument when $`z\ne0`$; when $`z=0`$ and $`h>0`$ the same assertion follows by taking the zero family-transforming matrix for every nonempty family, while the empty matrix has determinant $`1\mid0`$. Map this assertion by the map taking the standard generators to those $`h`$ columns, adding the submodule $`C(O^e)`$ already in the target. For $`h=0`$ the assertion is simply containment. Composition and $`zL\subseteq zO^e`$ prove the desired index bound.

Finally, $`V`$ contains the reductions of all $`e`$ columns of $`Q`$: take $`u=aw e_j`$, $`v=0`$. It also contains each of the $`h`$ coordinate vectors in the complementary summand corresponding to a nonzero $`t_j\mid aw`$: take $`v=(aw/t_j)e_j`$ in the diagonalized source and $`u=Av`$, with the appropriate opposite sign. Then $`Qu-Mv`$ is $`-aw`$ times that complementary vector. These $`e+h`$ reductions are linearly independent, because the basis changes used above are invertible over $`O`$ and hence remain invertible over $`\mathbf k`$. This proves $`e+h\le\dim V`$.

### 2. Integral parahoric compatibility and the determinant part of depth factorization

Put $`q_0=q_T`$, $`Q_0=q_0^N=|W/\mathfrak m_W|`$, and let $`\rho`$ be the tensor product, over the $`N`$ letters, of the degree-$`a`$ symmetric powers of the letter matrix. The letter matrix is $`\iota_i(g)`$ at an even letter and $`\iota_i(g^{-\mathrm t})`$ at an odd letter. Its integral coordinate index set is

```math
\mathcal B=\left\{(\beta_i)_{i\in\mathbb Z/N\mathbb Z}:\ \beta_i\in\mathbb N^k,\ \sum_b\beta_i(b)=a\right\}.
```

Write $`r=r_p`$ and define the depth of $`\beta`$ as the sum of $`\beta_i(b)`$ over the variables with $`b\ge r`$ at even letters and $`b< r`$ at odd letters. It lies between $`0`$ and $`Na`$. Let $`\mathcal P\subseteq\mathrm{GL}_k(W)`$ be the parahoric whose residue matrices are lower block triangular for the two blocks $`r,k-r`$.

First, if $`x\in\mathfrak m_W`$, then $`p\mid\iota_i(x)`$ in $`O`$. Iterating the twisting congruence around the $`N`$ letters gives $`p\mid\iota_i(x)-\iota_i(x)^{Q_0}`$. The element $`1-x^{Q_0-1}`$ is a unit of $`W`$, since $`x`$ is in its maximal ideal and $`Q_0>1`$, so its image is a unit of $`O`$. Cancelling this unit gives the assertion. Thus the off-block entries required to vanish modulo $`\mathfrak m_W`$ become divisible by $`p=w^2`$ after applying a letter embedding. The assertion applies to $`g^{-1}`$ as well as $`g`$ for $`g\in\mathcal P`$.

It follows by expansion of symmetric powers that

```math
D_w\rho(g)D_w^{-1}\in\mathrm{GL}_{\mathcal B}(O),\qquad
D_w=\mathrm{diag}(w^{\mathrm{depth}(\beta)}),\quad g\in\mathcal P.
```

To check integrality before symmetric powers, multiply an entry in a deep row and shallow column by $`w`$, an entry in a shallow row and deep column by $`w^{-1}`$, and leave equal-depth entries unchanged. The potentially negative exponent occurs exactly in an off-block entry already divisible by $`w^2`$. The inverse has the same property. Symmetric powers and tensor products preserve integrality and invertibility.

Let $`X`$ be a finite set. Choose a finite set $`E_0`$ and data $`s_e\in X`$, $`g_e\in\mathrm{GL}_k(W)`$ such that

```math
e\longmapsto(s_e,g_e^{-1}\mathcal P)
```

surjects onto $`X\times\mathrm{GL}_k(W)/\mathcal P`$. Define a matrix $`J`$ from $`(O^{\mathcal B})^X`$ to $`(O^{\mathcal B})^{E_0}`$ by

```math
(JF)_e=D_w\rho(g_e)F_{s_e}.
```

This matrix is injective over $`K`$: for each $`x`$ there is a row block $`e`$ with $`s_e=x`$ and $`g_e^{-1}\mathcal P=\mathcal P`$, and its block matrix is invertible over $`K`$. Diagonalize $`J`$ as above, retaining all $`v=|X||\mathcal B|`$ nonzero diagonal entries $`t_j`$. This gives

```math
J=Qd,\qquad RQ=1,
```

with $`d`$ square, $`Q`$ a split injection, and $`R`$ a left inverse.

If $`JF`$ is divisible by a scalar $`b`$, then $`D_w\rho(g)F_x`$ is divisible by $`b`$ for every $`x`$ and every $`g\in\mathrm{GL}_k(W)`$. Indeed choose a row block with $`s_e=x`$ and $`g_e^{-1}\mathcal P=g^{-1}\mathcal P`$. Put $`A=D_w\rho(g_e g^{-1})D_w^{-1}`$. Since $`g_e g^{-1}\in\mathcal P`$, the parahoric calculation gives $`A^{-1}\in\mathrm{GL}_{\mathcal B}(O)`$. Thus $`D_w\rho(g)F_x=A^{-1}(JF)_e`$ is divisible by $`b`$. This also proves the converse, by taking $`g=g_e`$.

For each diagonal entry $`t_j`$, there is a vector $`F_j`$ in an $`O`$-basis of the source such that $`JF_j`$ is divisible by $`t_j`$. Taking $`g=1`$ in the preceding assertion shows $`t_j\mid w^x`$ for any integer $`x`$ at least every depth: each $`F_j`$ has a unit coordinate, and the corresponding depth is at most $`x`$. For each nonnegative integer $`\tau`$, let $`V_\tau\subseteq\mathbf k^{\mathcal B}`$ be the subspace of residue forms whose translates under the reduction of $`\rho`$ have no nonzero coefficient at depth less than $`\tau`$. If $`0\le\tau< x`$ and $`t_j\nmid w^\tau`$, then the reduction of $`F_j`$ lies in $`V_\tau^X`$. For if such a coefficient were a unit and had depth $`d<\tau`$, divisibility of $`w^d`$ times that coefficient by $`t_j`$ would imply $`t_j\mid w^\tau`$, a contradiction. As the reductions of the $`F_j`$ are independent,

```math
\#\{j:t_j\nmid w^\tau\}\le |X|\dim_{\mathbf k}V_\tau.
```

Put $`m_j=\#\{\tau\in\{0,\ldots,x-1\}:t_j\nmid w^\tau\}`$. Since divisibility by the increasing powers of $`w`$ changes only once and $`t_j\mid w^x`$, we have $`t_j\mid w^{m_j}`$. Multiplying these divisibilities and interchanging the finite counts proves

```math
\det d\mid w^{|X|\sum_{\tau< x}\dim_{\mathbf k}V_\tau}.
```

This establishes the determinant assertion of depth factorization. Its primitive-image excess property is proved in subsections 9 and 11.

### 3. Constants and coordinate rank

Put

```math
C_0=(k+k^2)(o_0N)N,\qquad c=2C_0+2,\qquad v_0=|\mathcal B|=\binom{a+k-1}{k-1}^{N}.
```

### 4. The excess-condition spaces

For adjacent rows $`b,b+1`$, a letter $`i`$, and variable $`(d,j)`$, define the real excess weight

```math
\omega_{i;b,b+1}(d,j)=
\frac{\mathbf1_{(d,j)=u_j}q_0^{1+(j-1-i)_{N}}-
\mathbf1_{(d,j)=\bar u_j}q_0^{(j-i)_{N}}}{Q_0},
```

where $`(j-i)_N\in\{0,\ldots,N-1\}`$, $`u_j=(b+1,j)`$ at an even letter and $`(b,j)`$ at an odd letter, and $`\bar u_j`$ is the other of these two variables. For the two blocks $`r,k-r`$, let $`E_\theta(I)`$ be the module of coefficient vectors $`F`$ such that in every block-diagonal frame $`g`$, every coefficient of $`\rho(g)F`$ with $`\omega_{i;r-1,r}\cdot\beta>\theta`$ belongs to $`I`$, for every letter $`i`$. Its reduction version is $`E_\theta=E_\theta(0)`$ over $`\mathbf k`$.

### 5. Polynomial interpolation on a local Levi group

The interpolation result below is used to construct the invariant mean in subsection 6. They do not assume the root lemma or the Frobenius coefficient-localization assertion. To avoid collision with the rank and coefficient rings in the target, write $`d`$ for a polynomial degree, $`h`$ for a positive integer, $`q=p^h`$, and $`\mathbf f`$ for the residue field of $`W`$. Let $`\iota:W\to O`$ be any of the letter maps. Let $`\tau`$ label the blocks of a Levi group $`G_\tau\subseteq\mathrm{GL}_k(W)`$.

We first prove an elementary interpolation assertion. If a homogeneous polynomial over $`\mathbf f`$ of total degree at most $`|\mathbf f|`$ vanishes at every point, it is zero. For degrees strictly less than $`|\mathbf f|`$, successively regarding it as a polynomial in one variable proves this by the univariate root bound. At degree exactly $`|\mathbf f|`$, evaluation at the coordinate axes shows that the coefficient of every pure power $`X_j^{|\mathbf f|}`$ is zero. Every remaining monomial has degree less than $`|\mathbf f|`$ in each individual variable. Successive univariate interpolation again applies. This argument includes zero variables and degree zero, with the evident constant-polynomial interpretation.

Suppose $`D_0`$ is a homogeneous polynomial on $`W^s`$ of degree $`e`$, some value of $`D_0`$ is a unit, and $`d+e\le|\mathbf f|`$. The vectors

```math
\bigl(\iota(b^\alpha)\bigr)_{|\alpha|=d},\qquad
b\in W^s,\quad D_0(b)\in W^\times,
```

span $`O^{\{\alpha:|\alpha|=d\}}`$. To prove this first over $`\mathbf f`$, a linear form annihilating all such vectors gives a homogeneous polynomial $`H`$ of degree $`d`$ vanishing wherever $`\overline D_0`$ is nonzero. Hence $`H\overline D_0`$ vanishes everywhere. The preceding interpolation assertion and $`d+e\le|\mathbf f|`$ imply $`H\overline D_0=0`$. The polynomial $`\overline D_0`$ is nonzero because of its unit value, and the polynomial ring over the field $`\mathbf f`$ is a domain, so $`H=0`$. The evaluation vectors therefore span their finite-dimensional coordinate space. Select a basis among them and lift the corresponding points to $`W^s`$. The square evaluation matrix has unit determinant in $`W`$, and its inverse has entries in $`W`$ by the adjugate formula. Applying $`\iota`$ proves the spanning assertion over $`O`$. No locality assumption on $`\iota`$ is needed.

Apply this with the generic block-diagonal matrix $`Y=(Y_{ij})`$, where $`Y_{ij}=0`$ for different blocks and $`Y_{ij}=X_{ji}`$ within a block, and with $`D_0=\det Y`$. This determinant is homogeneous of degree $`k`$ and takes the unit value $`1`$ at the identity. Thus if $`d+k\le|\mathbf f|`$, evaluation on $`G_\tau`$ spans the dual of the homogeneous degree-$`d`$ coordinate polynomials of a generic Levi matrix, over both $`W`$ and $`O`$. Equivalently, whenever a matrix-valued polynomial is homogeneous of degree $`d`$, the span of its coefficient matrices equals the span of its evaluations at $`G_\tau`$. This follows by applying the just-established inverse evaluation matrix entrywise.

### 6. Integral diagonal forms and invariant means

Continue with a valuation domain $`O`$ of characteristic zero and a prime $`p`$ which is not a unit of $`O`$. Every integer prime to $`p`$ is a unit in $`O`$, since a Bezout identity with $`p`$ reduces to a nonzero constant in its residue field. Fix an integer $`h>0`$ and put $`C_s=p^{sh}`$. For a multi-index $`\alpha`$ on $`s`$ variables with $`d=|\alpha|< p^h`$, its multinomial coefficient divides $`C_s`$ in $`O`$. For $`s=0`$ the empty multinomial is $`1=p^{0h}`$. For $`s\ge1`$, including both applications $`s=k`$ and $`s=k^2`$ since $`0< r`$ and $`2r\le k`$, Legendre's formula, obtained by counting multiples of $`p,p^2,\ldots`$ in each factorial, gives

```math
v_p\binom d\alpha
=\sum_{j\ge1}\left(\left\lfloor d/p^j\right\rfloor
-\sum_t\left\lfloor\alpha_t/p^j\right\rfloor\right)
\le(s-1)(h-1)\le sh.
```

The summands vanish for $`j\ge h`$ and each earlier summand is at most $`s-1`$. The prime-to-$`p`$ part of the multinomial is a unit, proving the divisibility. Set

```math
q_\alpha=\frac{p^{sh}}{\binom d\alpha}\in O.
```

These quotients, interpreted in the fraction field, remove any ambiguity in their choice. For every square matrix $`A`$ acting by linear substitution and every pair of degree-$`d`$ multi-indices $`\alpha,\beta`$,

```math
q_\alpha\,[X^\alpha](A\cdot X^\beta)
=q_\beta\,[X^\beta](A^{\mathsf T}\cdot X^\alpha).          \qquad\text{(6.1)}
```

For a direct check, expand each substitution by nonnegative integer matrices $`m=(m_{ij})`$ with row sums $`\alpha`$ and column sums $`\beta`$. The coefficient on the left before multiplication by $`q_\alpha`$ is the sum of
$`\prod_j\beta_j!\prod_{ij}A_{ij}^{m_{ij}}/\prod_{ij}m_{ij}!`$.
After multiplication by $`q_\alpha=p^{sh}\prod_i\alpha_i!/d!`$, it is symmetric in $`\alpha,\beta`$ and transposition of $`A`$. This proves (6.1) over the fraction field and therefore over $`O`$.

Here is the full invariant-mean construction. Let $`x:\{0,\ldots,k-1\}\to\mathbb R`$ be any weights and let $`P`$ be any predicate on real numbers. Fix a nonnegative integer degree cutoff $`D`$ and assume

```math
D< p^h,\qquad D+k<|\mathbf f|.
```

There is an $`O`$-linear form $`\kappa_P`$ on the polynomial ring in a generic $`k`$ by $`k`$ matrix with all the following properties:

* $`\kappa_P`$ is invariant under conjugation by $`G_\tau`$.
* It vanishes on a monomial when the sum of its row weights differs from the sum of its column weights.
* For a monomial $`X^\alpha`$ whose row weight satisfies $`P`$,

  $`\displaystyle \kappa_P(X^\alpha)= \begin{cases} p^{k^2h}X^\alpha(1_k),&|\alpha|\le D,\\ 0,&|\alpha|>D. \end{cases}                                             \qquad\text{(6.2)}`$

* It is a finite $`O`$-linear combination of forms $`l\circ\mathrm{conj}_g`$, $`g\in G_\tau`$, such that $`l(X^\alpha)=0`$ whenever the row weight of $`\alpha`$ does not satisfy $`P`$. Here $`\mathrm{conj}_g`$ substitutes $`\iota(g)^{-1}X\iota(g)`$.

To prove this fix a degree $`d\le D`$ and let $`T_d=(O^k)^{\otimes d}`$ with basis indexed by tuples $`t=(t_1,\ldots,t_d)`$. Its weight at $`t`$ is $`x(t)=\sum_jx(t_j)`$. Let $`\mathscr A_d`$ be the span of the matrices $`\iota(g)^{\otimes d}`$, $`g\in G_\tau`$. This is a unital algebra, since products of evaluations are again evaluations. If $`l`$ is a linear form on degree-$`d`$ generic-matrix polynomials, let

```math
S_d(l)_{m,t}=l\!\left(\prod_{j=1}^dY_{m_jt_j}\right).
```

The matrix $`Y`$ is the block-diagonal transposed generic matrix from subsection 5. Define $`\mathrm{ev}_g`$ by $`X_{ij}\mapsto\iota(g_{ji})`$. Then $`Y_{ij}`$ evaluates to $`\iota(g_{ij})`$ within each block, and both entries vanish off the blocks because $`g\in G_\tau`$. Hence $`S_d(\mathrm{ev}_g)=\iota(g)^{\otimes d}`$. By subsection 5, $`\mathscr A_d`$ is also the image of $`S_d`$: its coefficient matrices and its evaluation matrices have the same span.

Let $`N_P\subseteq T_d`$ be the sum of $`\mathscr A_de_t`$ over the tuples $`t`$ with $`P(x(t))`$. It is finitely generated: both $`T_d`$ and the monomial coordinate space used by $`S_d`$ have finite rank, and their coefficient matrices provide a finite generating family. It is a submodule of a finite free module over a valuation domain, hence is free by the finite-matrix diagonalization already established in subsection 1. It is stable under $`\mathscr A_d`$.

Use the diagonal coefficients just constructed for $`s=k^2`$ variables. Define $`K_d(X^\alpha)=q_\alpha l_\alpha`$, where $`l_\alpha`$ extracts the coefficient of $`X^\alpha`$, and put

```math
\kappa_{P,d}(f)=\mathrm{tr}_{N_P}\bigl(S_d(K_df)|_{N_P}\bigr).
```

For $`d=0`$ use the empty tensor $`T_0=O`$ and the same formula; it gives $`p^{k^2h}f(1)`$ when $`P(0)`$ and zero otherwise.
All the matrices in this expression are integral. The diagonal adjoint identity (6.1), applied to conjugation of a generic matrix, gives

```math
S_d(K_d(\mathrm{conj}_g f))
=\iota(g)^{\otimes d}S_d(K_df)\iota(g^{-1})^{\otimes d}.    \qquad\text{(6.3)}
```

One can also see the same identity in the fraction field by writing
$`K_df=p^{k^2h}f(\partial)/d!`$ at zero: a linear change of the matrix variables changes constant-coefficient derivatives by the transpose inverse. Its contraction against $`Y^{\otimes d}`$ gives (6.3), including the transposition in $`Y`$. The invariant submodule $`N_P`$ is carried bijectively to itself by both outer matrices. Cyclicity of the trace of finite free endomorphisms proves conjugation invariance.

For a monomial $`X^\alpha`$, a nonzero matrix entry of $`S_d(K_dX^\alpha)`$ has column tuple $`t`$ of weight equal to the row weight of $`\alpha`$, and row tuple $`m`$ of weight equal to its column weight. If these two weights differ, its square is zero. Its restriction to $`N_P`$ is therefore nilpotent and has trace zero: over the fraction field a nilpotent matrix has characteristic polynomial a power of $`T`$, and its trace coefficient is zero; injectivity of $`O`$ into that field gives the same conclusion over $`O`$.

If the row weight of $`\alpha`$ satisfies $`P`$, the entire image of $`S_d(K_dX^\alpha)`$ belongs to $`N_P`$, since its nonzero columns come from $`e_t`$ with $`P(x(t))`$ and its matrix lies in $`\mathscr A_d`$. The trace on $`N_P`$ equals the trace on $`T_d`$. To verify this even when $`N_P`$ is not a direct summand, tensor with the fraction field, extend a basis of its span, and use that the quotient block of this matrix is zero. On the diagonal $`m=t`$, the matrix has no nonzero coefficient unless $`\alpha`$ uses only diagonal variables. In that case its trace is $`q_\alpha\binom d\alpha=p^{k^2h}`$. This proves (6.2) in degree $`d`$.

For completeness the support assertion also follows from this construction. Write a finite basis of $`N_P`$ as $`n_j`$ with coordinate forms $`\lambda_j`$. By its defining span and subsection 5 each $`n_j`$ is a finite sum of $`A e_t`$ with $`A=\iota(g)^{\otimes d}`$, $`g\in G_\tau`$, and $`P(x(t))`$. A summand of the trace is

```math
\lambda_jS_d(K_df)Ae_t
=\lambda_j A S_d(K_d(\mathrm{conj}_{g^{-1}}f))e_t
```

by (6.3). The form $`l(f)=\lambda_j A S_d(K_df)e_t`$ kills every monomial whose row weight is different from $`x(t)`$, hence every monomial outside $`P`$. The coordinate form can be applied here since $`S_d(K_df)e_t\in N_P`$: this is the defining property of $`N_P`$ for our tuple $`t`$. Thus each trace summand has exactly the required form. Sum over the finitely many basis elements, then over $`0\le d\le D`$, and define $`\kappa_P`$ to be zero on higher degrees. Conjugation preserves degree, so all four assertions follow.

### 7. The diagonal form for the circle of symmetric powers

Return to $`h=o_0N`$, $`q_0=p^{o_0}`$, and $`Q_0=q_0^N=p^h`$. The target's size assumption implies $`a< Q_0`$. For a degree-$`a`$ monomial $`\beta_s`$ in the $`k`$ variables of one letter, subsection 6 with $`s=k`$ gives an integral scalar

```math
b_s(\beta_s)=\frac{p^{kh}}{\binom a{\beta_s}}.
```

Let $`b(\beta)=\prod_s b_s(\beta_s)`$ and
$`b'(\beta)=\prod_s\binom a{\beta_s}`$. Then

```math
b(\beta)b'(\beta)=p^{khN}.                              \qquad\text{(7.1)}
```

Formula (6.1) in each letter, followed by multiplication, proves

```math
\mathrm{diag}(b)\rho(g^{\mathsf T})
=\rho(g)^{\mathsf T}\mathrm{diag}(b).               \qquad\text{(7.2)}
```

At odd letters use $`(g^{-1})^{\mathsf T}`$ in (6.1); transposing $`g`$ changes that matrix to $`g^{-1}`$, which is the transpose required in that formula. Thus (7.2) is valid for the alternating even/odd circle, without assuming the determinant of $`g`$ is one. This proves the invariant diagonal-pairing assertion of the proposed projector and its exact scalar contribution $`p^{khN}`$.

### 8. Construction of the projector

We use the coefficient-localization calculation of subsection 12. Put $`r=r_p`$, $`b_*=r-1`$, and let $`\ell+\ell=N`$. For a family of generic matrices $`X_s`$, form the polynomial matrix $`\Psi`$ as follows. At letter $`s`$ and a row $`j`$, take the ordered product of the Frobenius matrices

```math
X_{s-d}^{[q_0^d]},\qquad 0\le d<\ell+\delta_r(j,s).
```

Here $`\delta_r(j,s)`$ is the deep-variable indicator defined in subsection 2. For an even letter use that product's row $`j`$; for an odd letter use the row $`j`$ of its transposed adjugate. Take the degree-$`a`$ symmetric power in each letter and their tensor product. Call this the generic Frobenius operator. Its entries have degree in every single letter at most

```math
D=N\bigl(a k((\ell+2)q_0^\ell)\bigr).                  \qquad\text{(8.1)}
```

To check (8.1), an entry of a product of at most $`\ell+1`$ Frobenius matrices has total degree at most $`(\ell+1)q_0^\ell`$. An entry of its adjugate uses at most $`k-1`$ such entries and has degree at most $`k(\ell+1)q_0^\ell`$. Each symmetric-power entry is homogeneous of degree $`a`$ in those entries, and there are $`N`$ letters. The bound (8.1) is consequently valid even without using the more precise separate-letter degrees.

The strict size inequality in the target gives both

```math
D< p^{o_0N},\qquad D+k<|\mathbf f|=p^{o_0N}.              \qquad\text{(8.2)}
```

Indeed multiply $`Na k(\ell+2)+a+k< q_0^\ell`$ by $`q_0^\ell`$ and use $`2\ell=N`$. Its left side includes $`D+k`$ because $`q_0^\ell\ge1`$. This is exactly the place where the large-residue-field condition is used in the mean construction.

Let $`x(j)=(\mathbf1_{j=r}-\mathbf1_{j=b_*})/q_0^\ell`$. For a threshold $`\theta`$, apply subsection 6 independently at each letter with the two predicates

```math
P_{\rm all}(t)=\mathrm{true},\qquad
P_{\rm high}(t)=(\theta-(2c+1)< t).
```

Write the resulting forms as $`\kappa_{{\rm all},s}`$ and $`\kappa_{{\rm high},s}`$ and their difference as $`\lambda_s`$. Applying a tuple of linear forms to a polynomial means summing its finitely many coefficients times the product of the forms applied to the monomial in each separate letter. This defines their tensor product without any completion. Define

```math
Z=\left(\bigotimes_s\lambda_s\right)(\Psi)
\mathrm{diag}(b').                                 \qquad\text{(8.3)}
```

The coefficient-localization assertion, proved in subsection 12, has the following precise form. For a fixed Levi element $`g`$, replace the matrix at $`(s,d)`$ by

```math
\psi^g_{s,d}=\iota_s(g)
\bigl(\iota_{s-d}(g^{-1})X_{s-d}\iota_{s-d}(g)\bigr)^{[q_0^d]}
\iota_s(g^{-1}).
```

The square brackets mean entrywise powers; the outer frames therefore must not be combined with those powers as if they were matrix powers. Form the same row-selected products, adjugates and symmetric powers from these matrices. For a coefficient with exponent $`\nu`$, assume that the row and column $`x`$-weights of $`\nu_s`$ agree at every letter $`s\ne i`$. Then, in row $`\beta`$ of this conjugated Frobenius operator, the coefficient is divisible by $`w^c`$ whenever

```math
\left|\mathrm{excess}_{i+\ell}(\beta)
-\mathrm{rowweight}_x(\nu_i)\right|>2c+1.           \qquad\text{(8.4)}
```

Given (8.4), (8.3) has both required projector properties. To show $`ZF\in E_\theta((w^c))`$, conjugate by any Levi frame and consider a row of excess greater than $`\theta`$ at letter $`i+\ell`$. Terms unbalanced at another letter disappear under that letter's $`\lambda_s`$. For a remaining coefficient not already divisible by $`w^c`$, (8.4) implies
$`\mathrm{rowweight}_x(\nu_i)>\theta-(2c+1)`$.
The exact value property (6.2) makes $`\lambda_i(X^{\nu_i})=0`$, by (8.1)–(8.2). Thus every surviving row coefficient is divisible by $`w^c`$. Multiplication by the integral diagonal $`b'`$ preserves this divisibility. The covariance needed to move a Levi frame across $`\Psi`$ follows directly from cancelling consecutive conjugating matrices in each ordered product; the different row lengths are compatible because the Levi frame preserves the two blocks. For odd letters use $`(ABC)^{\mathrm{adj},\mathsf T}=A^{\mathrm{adj},\mathsf T}B^{\mathrm{adj},\mathsf T}C^{\mathrm{adj},\mathsf T}`$ with the corresponding inverse determinants, which cancel for the two outer inverse frames.

For the pairing property expand
$`\bigotimes_s\lambda_s-\bigotimes_s\kappa_{{\rm all},s}`$
by telescoping one letter at a time. In each term one letter $`i`$ contributes $`-\kappa_{{\rm high},i}`$ and every other letter contributes an invariant balanced form. The support assertion from subsection 6 writes this high factor as a finite sum of conjugates of forms supported on row weight greater than $`\theta-(2c+1)`$. The invariance at every other letter permits using the same Levi conjugation at all letters. Move that conjugation across $`\Psi`$ and across the pairing with (7.2). If $`y\in E_{\theta-(4c+2)}((w^c))`$, the transformed coefficient $`y_\beta`$ is divisible by $`w^c`$ whenever its excess exceeds $`\theta-(4c+2)`$. In all other rows, a supported high input has

```math
\mathrm{rowweight}_x(\nu_i)
-\mathrm{excess}_{i+\ell}(\beta)>2c+1,
```

so (8.4) supplies the divisibility instead. Every error term therefore pairs into $`(w^c)`$.

For the remaining all-mean tensor, (6.2) on every monomial and (8.1) gives exactly $`p^{k^2hN}`$ times evaluation at all identity matrices. At these identities $`\Psi=1`$. In combination with (7.1), the pairing's main term is

```math
p^{(k+k^2)hN}\,y^{\mathsf T}F=p^{C_0}y^{\mathsf T}F.
```

This proves the proposed projector, including its exact exponent, using (8.4), proved in subsection 12. It does not rely on a semisimplicity or averaging argument in positive characteristic: subsection 6 supplies integral invariant means directly.

### 9. Primitive-image excess from the root lemma

We derive the primitive-image assertion from the root lemma proved in subsection 11. It avoids repeating any determinant argument in subsection 2. Each column of the saturated primitive image has the form $`w^{-x}JF`$ over the fraction field for an integral source vector $`F`$, because every Smith entry of $`J`$ divides $`w^x`$. Consequently

```math
w^x\mid w^{\mathrm{depth}(\beta)}(\rho(g)F_v)_\beta
\qquad\text{for all }g,v,\beta.                          \qquad\text{(9.1)}
```

Fix a letter $`i`$ and put the real variable weights

```math
\omega=\delta_r-\tfrac12\Omega_i.
```

Here $`\Omega_i`$ is the excess weight from subsection 4 for the root $`(b_*,r)`$. The difference $`\omega(u_s)-\omega(\bar u_s)`$ belongs to $`[2/5,8/5]`$ at every letter: the depth difference is $`1`$, while each of the two excess weights lies between $`-1/5`$ and $`1`$. For each monomial $`\gamma`$ set $`C_\gamma=\max\{0,\lfloor x-\omega\cdot\gamma\rfloor+1\}`$ and let $`l_\gamma`$ be the largest integer in $`[0,C_\gamma]`$ such that every coefficient $`(\rho(g)F_v)_\gamma`$ is divisible by $`w^{l_\gamma}`$. If there is no coefficient with finite order before that cutoff, choose the cutoff. There are finitely many monomials, so choose $`\gamma`$ minimizing $`l_\gamma+\omega\cdot\gamma`$.

If this minimum were below $`x`$, the cutoff is not attained and there would be a frame $`g_0`$ whose $`\gamma`$-coefficient is not divisible by $`w^{l_\gamma+1}`$. All coefficients in every translate of $`\rho(g_0)F_v`$ have $`w`$-order plus $`\omega`$-weight at least this minimum. The exact root lemma would give $`\mathrm{excess}_i(\gamma)\le0`$. Hence $`\omega\cdot\gamma\ge\mathrm{depth}(\gamma)`$, and (9.1) implies

```math
l_\gamma+\omega\cdot\gamma
\ge l_\gamma+\mathrm{depth}(\gamma)\ge x,
```

a contradiction. (For the second inequality, if $`l_\gamma+\mathrm{depth}(\gamma)< x`$, cancellation of powers of the nonzero $`w`$ in (9.1) forces the coefficient in the chosen frame to be divisible by $`w^{l_\gamma+1}`$.) Thus the minimum is at least $`x`$. It follows that every translated coefficient is divisible by
$`w^{\lceil x-\omega\cdot\beta\rceil_+}`$.
Multiplying it by $`w^{\mathrm{depth}(\beta)-x}`$ shows that the corresponding primitive-image coefficient is divisible by
$`w^{\lceil\mathrm{excess}_i(\beta)/2\rceil}`$ whenever this excess is positive. In particular an excess greater than $`\theta\ge2c`$ forces divisibility by $`w^c`$.
The depth diagonal commutes with the Levi action, so this reasoning applies after every Levi frame, giving exactly $`E_\theta((w^c))`$.

### 11. The root lemma by two explicit substitutions

This subsection proves the root lemma used in subsection 9. All notation in this subsection is local. Write $`P=q_0\ge5`$ and $`q=P^N`$, fix distinct row indices $`a_0,a_1`$ in the same block of a Levi group $`G_\tau`$, and fix a letter $`i`$. Let $`y_s=u_s`$ and $`x_s=\bar u_s`$ be the root variables for this ordered pair, as in subsection 4. Let $`c_z`$ be real weights on all the polynomial variables, and assume

```math
2/5\le\Delta_s:=c_{y_s}-c_{x_s}\le8/5.
```

For a real $`t`$, say a coefficient has $`w`$-order at least $`t`$ when it is divisible by $`w^{\max(\lceil t\rceil,0)}`$. Suppose that, for every $`g\in G_\tau`$, the coefficient of $`z^\beta`$ in $`\rho(g)f`$ has $`w`$-order at least $`l+c\cdot\alpha-c\cdot\beta`$, where $`l\ge0`$ is an integer. Assume $`w^{l+1}\nmid f_\alpha`$. We prove that the excess of $`\alpha`$ at $`i`$ is nonpositive. No homogeneity assumption on $`f`$ is needed.

We use the following elementary filtration rule. Give finitely many polynomial variables real weights, and give a coefficient divisible by $`w^j`$ the lower weight $`j`$. Polynomials all of whose terms have weight at least $`t`$ form an additive subgroup, are decreasing in $`t`$, and products of groups at $`t,t'`$ lie in the group at $`t+t'`$. Indeed $`\lceil t\rceil_++\lceil t'\rceil_+\ge\lceil t+t'\rceil_+`$. If a substitution sends each variable of weight $`c_z`$ to a polynomial of weight at least $`c_z`$, it preserves these groups. If two such substitutions differ on each variable by a polynomial of weight at least $`c_z+\delta`$, their values on a polynomial of weight at least $`t`$ differ by weight at least $`t+\delta`$: expand each monomial's difference as a telescoping sum, with one difference factor in every summand. These statements hold with an additional variable of any real weight and over the present coefficient ring.

The substitution rule also permits different source and target variable weights: one only requires that the image of each source variable have target weight at least its source weight. For the difference rule, both substitutions must satisfy that condition, and their variable differences must gain the stated extra target weight. This is the version used below with the two modified filtrations.

Put $`n_s=(s-i)_N`$ and $`\eta=\Delta_i/q>0`$. Define nonnegative integer functions on the original variables by

```math
m(x_s)=qP^{n_s},\quad m(y_s)=0,\qquad
e(y_s)=\begin{cases}q&s=i,\\P^{n_s}&s\ne i,\end{cases}
\quad e(x_s)=0,
```

and set both functions to zero on the other variables. Let $`\pi`$ merge $`y_i`$ into $`x_i`$ and fix every other variable; let $`\sigma`$ swap $`x_s,y_s`$ at every letter. Set $`\varepsilon_s=-1`$ when $`s`$ and $`i`$ have the same parity and $`\varepsilon_s=1`$ otherwise. In $`O[z,T]`$ define substitutions $`\chi,\psi`$ by fixing the other variables and by

```math
\begin{array}{lll}
s\ne i:&\chi(x_s)=x_sT^{qP^{n_s}},&\chi(y_s)=y_s,\\
&\psi(x_s)=x_sT^{qP^{n_s}}-\varepsilon_sy_sT^{P^{n_s}},
&\psi(y_s)=y_s-\varepsilon_sx_s;\\[2pt]
s=i:&\chi(x_i)=\psi(x_i)=x_iT^q,
&\chi(y_i)=\psi(y_i)=x_i.
\end{array}                                                    \qquad\text{(11.1)}
```

First give $`z`$ weight $`c_z+\eta m(z)`$ and $`T`$ weight $`-\eta`$; call this the minus filtration. Each $`\chi(z)`$ has weight exactly $`c_z`$. For $`y_i`$ this uses $`\eta q=\Delta_i`$. At $`s\ne i`$, the two possible error terms in $`\psi-\chi`$ have excess weights over $`c_z`$ respectively

```math
\Delta_s-\eta P^{n_s}\ge2/5-8/25=2/25,
\qquad
\eta qP^{n_s}-\Delta_s\ge2-8/5=2/5.
```

Here $`P^{n_s}\le q/5`$ and $`P^{n_s}\ge5`$. Thus $`\psi`$ preserves the filtration and $`\psi f-\chi f`$ has weight at least $`l+c\cdot\alpha+1/20`$, since the identity translate gives the corresponding bound for $`f`$.

Let $`A_l=O/(w^{l+1})`$ and extract the coefficient of $`z^{\pi\alpha}`$ from $`\psi f`$, reducing its coefficients to $`A_l`$; denote the resulting polynomial by $`\Phi(T)`$. Put $`M=m\cdot\alpha`$ and $`E=e\cdot\alpha`$. The minus weight of $`z^{\pi\alpha}T^j`$ is

```math
c\cdot\alpha+\eta(M-j).                              \qquad\text{(11.2)}
```

Consequently its coefficient vanishes in $`A_l`$ for $`j>M`$. For $`j=M`$, the coefficient of $`\psi f-\chi f`$ also vanishes in $`A_l`$, by the strict $`1/20`$ improvement. The coefficient of $`z^{\pi\alpha}T^M`$ in $`\chi f`$ is exactly $`f_\alpha`$: equality $`\pi\beta=\pi\alpha`$ fixes every exponent except those of $`x_i,y_i`$, and equality $`m\cdot\beta=M`$ then fixes the $`x_i`$ exponent, since $`m(x_i)=q>0`$. Thus $`\Phi`$ is nonzero and has degree exactly $`M`$.

For the second substitution estimate give $`z`$ weight $`c_z-\eta e(z)`$ and $`T`$ weight $`\eta`$; call this the plus filtration. For any $`r_0\in W`$, put $`t_0=\iota_i(r_0)`$ and $`r_s=\iota_s(r_0)`$. There is $`g(r_0)\in G_\tau`$ whose polynomial action fixes the other variables and is

```math
x_s\longmapsto y_s,\qquad
y_s\longmapsto x_s+\varepsilon_s r_s y_s.              \qquad\text{(11.3)}
```

Explicitly its two by two block on the rows $`(a_0,a_1)`$ is
$`\left(\begin{smallmatrix}0&1\\1&-r_0\end{smallmatrix}\right)`$ if $`i`$ is even and
$`\left(\begin{smallmatrix}0&1\\1&r_0\end{smallmatrix}\right)`$ if $`i`$ is odd. Its determinant is $`-1`$; computing its inverse transpose at odd letters and reordering the two variables gives (11.3). It belongs to the Levi group because the two indices lie in one block.

Let $`B_{r_0}`$ be (11.3), followed by $`\psi`$, followed by $`T\mapsto T+t_0`$. We claim $`B_{r_0}(z)`$ has plus weight at least $`c_z`$. The iterated twisting congruence and the binomial theorem modulo $`p=w^2`$ show that every coefficient of

```math
R_{d,r_0}(T)=(T+t_0)^{P^d}-T^{P^d}-\iota_{i+d}(r_0)
```

is divisible by $`w^2`$, for every $`d\ge0`$. This follows because raising to the $`P^d`$ power is additive modulo $`p`$, and $`\iota_{i+d}(r_0)\equiv t_0^{P^d}\pmod p`$. For $`s\ne i`$ a direct expansion gives

```math
\begin{split}
B_{r_0}(x_s)&=\psi(y_s),\\
B_{r_0}(y_s)&=\psi(x_s)
+x_sR_{N+n_s,r_0}(T)-\varepsilon_sy_sR_{n_s,r_0}(T).
\end{split}                                                    \qquad\text{(11.4)}
```

At $`i`$ these formulas become $`B_{r_0}(x_i)=x_i`$ and
$`B_{r_0}(y_i)=x_iT^q+x_iR_{N,r_0}(T)`$. In the plus filtration $`\psi(y_s)`$ has weight at least $`c_{x_s}`$, since $`\Delta_s\ge\eta P^{n_s}`$; $`\psi(x_s)`$ has weight at least $`c_{y_s}`$, since $`\eta qP^{n_s}\ge\Delta_s`$. At $`i`$ the same assertions use $`\eta q=\Delta_i`$. The error terms in (11.4) have weight at least $`c_{y_s}`$: their coefficients gain $`2`$, all their $`T`$-powers have nonnegative weight, and $`\Delta_s\le8/5<2`$, $`\eta e(y_s)\le8/5<2`$. This proves the claim, including the other variables which are fixed.

Apply the claim to $`f_{r_0}=\rho(g(r_0)^{-1})f`$, which obeys the hypothesis on translated coefficients. Since $`B_{r_0}(f_{r_0})=\psi f(z,T+t_0)`$, the latter polynomial has plus weight at least $`l+c\cdot\alpha`$. The plus weight of $`z^{\pi\alpha}T^j`$ is

```math
c\cdot\alpha+\eta(j-E).                              \qquad\text{(11.5)}
```

Indeed $`c-\eta e`$ has equal values at $`x_i,y_i`$, so merging them does not change this weight. For $`j< E`$, (11.5) forces divisibility by $`w^{l+1}`$. Hence $`T^E\mid\Phi(T+t_0)`$ in $`A_l[T]`$ for every $`r_0\in W`$.

Choose lifts in $`W`$ of all $`q`$ residue classes of its residue field. Distinct lifts differ by a unit of $`W`$, so their images under $`\iota_i`$, and then in $`A_l`$, differ by a unit. Their monic linear factors are pairwise comaximal. Their $`E`$th powers are also pairwise comaximal: if $`u+v=1`$ with $`u`$ in one factor ideal and $`v`$ in the other, expand $`(u+v)^{2E-1}`$ when $`E>0`$; every term belongs to one of the two $`E`$th powers. Pairwise comaximal divisors of a polynomial have product dividing it, by the identity $`au+bv=1`$ for two such divisors and induction. Therefore a monic polynomial of degree $`qE`$ divides the nonzero $`\Phi`$. Multiplication by a monic polynomial has additive degree even over $`A_l`$, so $`qE\le M`$. The excess is exactly

```math
\Omega_i\cdot\alpha=\frac{E-M/q}{q}\le0.               \qquad\text{(11.6)}
```

This proves the root lemma. For subsection 9 use the constant block label $`\tau`$, so $`G_\tau=\mathrm{GL}_k(W)`$: although $`b_*,r`$ lie in different blocks of the later two-block Levi, they lie in the single block used here, and (9.1) gives the hypothesis for all such frames. Thus the conditional primitive-image argument of subsection 9 is now unconditional. This distinction between the two Levi groups is necessary.

### 12. Frobenius coefficient localization

We now prove (8.4), using $`P=q_0`$, $`q=P^N`$, $`N=2\ell`$, $`r=b_*+1`$, and the degree $`a`$ from the target. Write

```math
x_b=\frac{\mathbf1_{b=r}-\mathbf1_{b=b_*}}{P^\ell},
\qquad u=\frac1{2P^\ell},\qquad B_0=Na k(\ell+2).
```

The size assumption gives $`B_0\le P^\ell`$ and $`\ell\le N`$. Fix the distinguished input letter $`i`$ and choose a sign $`\epsilon\in\{1,-1\}`$. For $`m\ge0`$ set

```math
A_m(b)=\frac\epsilon2\,x_b\frac{P^m}{q},\qquad
\alpha_{s,d}(b)=A_{d+(s-d-i)_N}(b).
```

Each $`A_m`$ sums to zero over $`b`$, and $`|\alpha_{s,0}(b)|\le u`$. Give the generic matrix variable $`X_{j,bc}`$ weight

```math
\omega(j,b,c)=
\begin{cases}
A_N(b)&j=i,\\
A_{(j-i)_N}(b)-A_{(j-i)_N}(c)&j\ne i.
\end{cases}                                                   \qquad\text{(12.1)}
```

Use the Gauss filtration with coefficient $`w`$-order and these weights, in the sense proved at the start of subsection 11.

For $`0\le d\le\ell`$, put $`j=s-d`$. The pure Frobenius monomial $`X_{j,bc}^{P^d}`$ has weight at least

```math
t_{s,d,b,c}=\alpha_{s,d+1}(b)-\alpha_{s,d}(c)-u.          \qquad\text{(12.2)}
```

If $`j\ne i`$, the integer $`(j-1-i)_N`$ equals $`(j-i)_N-1`$, so its weight equals (12.2) plus $`u`$. If $`j=i`$, its weight is $`A_{d+N}(b)`$ and (12.2) is $`A_{d+N}(b)-A_d(c)-u`$; here $`|A_d(c)|\le u`$. This proves the assertion in both cases.

For every integral invertible frame $`g`$, not necessarily in the Levi, the entries of $`\psi^g_{s,d}-X_{s-d}^{[P^d]}`$ have coefficients divisible by $`p=w^2`$. To check this explicitly, work modulo $`p`$. The map raising entries to $`P^d`$ is a ring homomorphism there, and iterated twisting gives
$`\iota_{s-d}(g)^{[P^d]}=\iota_s(g)`$ and the same identity for $`g^{-1}`$. Thus the two outer frames in the definition of $`\psi^g`$ cancel the two inner frames after Frobenius. The difference is homogeneous of degree $`P^d`$ in the variables at letter $`j=s-d`$. Every variable weight in (12.1) has absolute value at most $`P^{-\ell}\le P^{-d}`$; therefore every monomial of this difference has weight at least $`-1`$. Its coefficient gains $`2`$, giving total weight at least $`1`$. On the other hand, all indices of the $`A`$'s in (12.2) are at most $`N+\ell`$, so their absolute values are at most $`1/2`$. Consequently $`t_{s,d,b,c}\le1`$. Combining this with the pure monomial proves that each entry of $`\psi^g_{s,d}`$ lies in filtration level (12.2).

Here is the complete matrix-product step. Let
$`M_{s,m}=\psi^g_{s,m-1}\cdots\psi^g_{s,0}`$. Expanding its entries along index paths and adding (12.2) telescopes the intermediate $`\alpha`$'s, so

```math
(M_{s,m})_{bc}\text{ has level at least }
\alpha_{s,m}(b)-\alpha_{s,0}(c)-mu
\ge\alpha_{s,m}(b)-(m+1)u.                              \qquad\text{(12.3)}
```

This includes $`m=0`$: the identity entries have the asserted lower levels since $`|\alpha_{s,0}|\le u`$. The transposed adjugate entry in row $`b`$ is a signed cofactor omitting row $`b`$ of $`M_{s,m}`$. Each determinant term of that cofactor has level at least

```math
\sum_{v\ne b}\alpha_{s,m}(v)-(k-1)(m+1)u
=-\alpha_{s,m}(b)-(k-1)(m+1)u,                          \qquad\text{(12.4)}
```

because $`\sum_v\alpha_{s,m}(v)=0`$. For the row-selected matrix take $`m=\ell+\delta_r(b,s)\le\ell+1`$. Both (12.3) at an even letter and (12.4) at an odd letter imply the lower bound

```math
\xi(b,s)-k(\ell+2)u,\qquad
\xi(b,s)=\begin{cases}
\alpha_{s,\ell+\delta_r(b,s)}(b)&s\text{ even},\\
-\alpha_{s,\ell+\delta_r(b,s)}(b)&s\text{ odd}.
\end{cases}
```

Directly substituting $`A_m`$ gives

```math
\xi(b,s)=\frac\epsilon2\Omega_{i+\ell}(b,s).             \qquad\text{(12.5)}
```

For clarity, at an even letter $`b=r`$ uses $`m=\ell+1`$ and contributes
$`\epsilon P^{1+(s-1-i-\ell)_N}/(2q)`$, whereas $`b=b_*`$ uses $`m=\ell`$ and contributes
$`-\epsilon P^{(s-i-\ell)_N}/(2q)`$. At an odd letter the roles of the two indices reverse, as do their signs before the final parity sign. Other indices contribute zero. These are exactly the two terms in the excess weight.

In a symmetric-power entry of output row $`\beta_s`$, each product term uses each row $`b`$ exactly $`\beta_s(b)`$ times. Multinomial integer coefficients cannot lower the filtration level. Tensoring the $`N`$ degree-$`a`$ symmetric powers, the entire entry of output row $`\beta`$ therefore has level at least

```math
\frac\epsilon2\Omega_{i+\ell}\cdot\beta-B_0u.            \qquad\text{(12.6)}
```

For an exponent $`\nu`$, its monomial weight in (12.1) equals
$`\epsilon\mathrm{rowweight}_x(\nu_i)/2`$ whenever its row and column $`x`$-weights agree at every $`j\ne i`$: at those letters the contribution is
$`\epsilon P^{(j-i)_N}(\mathrm{rowweight}_x(\nu_j)-\mathrm{colweight}_x(\nu_j))/(2q)=0`$.
Hence (12.6) forces its coefficient to have $`w`$-order at least

```math
\frac\epsilon2\left(\Omega_{i+\ell}\cdot\beta
-\mathrm{rowweight}_x(\nu_i)\right)-B_0u.
```

Choose $`\epsilon`$ to make the parenthesis nonnegative after multiplication. Since $`B_0u\le1/2`$, the inequality in (8.4) makes this lower order strictly greater than $`c`$. In particular the coefficient is divisible by $`w^c`$. This proves (8.4) for every frame required in subsection 8. Together with that subsection, it establishes the proposed Frobenius projector and its pairing loss. All entrywise powers, inverse frames, and adjugate contributions have been included in the estimate.

### 14. Coefficient amplification and the dimension-to-volume inequality

We now prove $`[\mathrm{GL}_k(W):\mathcal P]\dim_{\mathbf k}E_y\le(1+\kappa)|\mathcal B|`$. Use the local notation $`P=q_0`$, $`q=P^N`$, $`r=r_p`$, and $`n=a`$. Let $`h\ge0`$ be the real excess threshold, specialized to $`h=y`$ in subsection 16; rows are numbered $`0,\ldots,k-1`$. All vector spaces and polynomials in this subsection are over $`\mathbf k`$, the residue field of $`O`$. Reduction of a letter map kills $`\mathfrak m_W`$ by subsection 2, so it factors through an embedding of the $`q`$-element field $`\mathbf f=W/\mathfrak m_W`$ in $`\mathbf k`$. In particular its values are fixed by the $`q`$th power map, and the twisting congruence becomes the equality $`\bar\iota_{s+1}(t)=\bar\iota_s(t)^P`$.

Let $`L`$ be the block diagonal subgroup for $`r,k-r`$, let $`I`$ be the subgroup of matrices lower triangular modulo $`\mathfrak m_W`$, and put $`I_L=I\cap L`$. Choose a finite set $`R\subset L`$ with $`L=I_LR`$, containing the identity. Set $`f_L=|R|=[L:I_L]`$. For real $`H`$, define

```math
C_H=\{\beta\in\mathbb R^{kN}:\ \Omega_{i;b,b+1}\cdot\beta\le H\mathbf1_{b+1=r}\text{ for every }i,b\},
```

where $`\Omega`$ is the excess weight in subsection 4, with the two indicated adjacent rows in place of $`r-1,r`$. For a vector $`D=(D_s)`$, write

```math
\Sigma(D)=\{\beta\ge0:\ D_s-1\le\sum_b\beta_{b,s}\le D_s\text{ for every }s\}.
```

We claim

```math
\dim E_h\le f_L\mathrm{vol}\bigl(C_{h+N(k+1)}\cap\Sigma(n+k+1)\bigr).       \qquad\text{(14.1)}
```

Here $`\Sigma(n+k+1)`$ has constant $`D_s=n+k+1`$, and volume is ordinary Lebesgue measure in all $`kN`$ coordinates. The proof includes the amplification needed to get volume, rather than an unscaled lattice count.

Fix $`m=q^t`$ with $`t\ge0`$. Let $`U_m=\{0,\ldots,m-1\}^{kN}`$ and distinguish row $`b_0=r-1`$. For $`u\in U_m`$ define

```math
\gamma_u(b,s)=u(b,s)+m\mathbf1_{b=b_0}\left(k-\left\lfloor\frac{\sum_cu(c,s)}m\right\rfloor\right).
```

These are nonnegative exponents: $`\sum_cu(c,s)< km`$. Their residues modulo $`m`$ are $`u`$, and their degree at each letter belongs to $`[km,(k+1)m)`$. Define a linear map on $`\bigoplus_{u\in U_m}E_h`$ by

```math
\mathcal A((F_u)_u)=\sum_u x^{\gamma_u}F_u(x^m).
```

Its monomials for different $`u`$ have different residues modulo $`m`$ in the exponent vector. Thus $`\mathcal A`$ is injective, and its domain has dimension $`m^{kN}\dim E_h`$. It is substitution $`F(x^m)`$, with unchanged coefficients. Substitution by any frame commutes with it because the frame entries lie in a $`q`$-element subfield of $`\mathbf k`$ and $`m=q^t`$; expanding a power $`m`$, in characteristic $`p`$, gives exactly the same linear substitution raised to the $`m`$th power.

For a nonzero $`f=\mathcal A((F_u))`$, choose among all nonzero monomials of all $`\rho(v)f`$, $`v\in R`$, an exponent $`\alpha`$ minimizing the weight

```math
c(b,s)=\begin{cases}b&s\text{ even},\\-b&s\text{ odd}.\end{cases}
```

Denote a frame attaining it by $`v_0`$, and its weight by $`\mu`$. An element of $`I_L`$ cannot lower this weight: at an even letter its matrix is lower triangular after reduction, so the substitution for $`x_{b,s}`$ uses only rows $`c\ge b`$; at an odd letter its inverse transpose is upper triangular, so it uses only $`c\le b`$. All those variables have weight at least $`c(b,s)`$. Consequently every monomial of every $`L`$-translate of $`f`$ has weight at least $`\mu`$, using $`L=I_LR`$. The same is true for every $`L`$-translate of $`\rho(v_0)f`$.

For an adjacent pair inside either block, $`c(u_s)-c(\bar u_s)=1`$. The root argument of subsection 11 applies over $`\mathbf k`$ with $`w=0`$ and $`l=0`$. To justify this specialization, its filtration is now the whole field at levels at most zero and zero at positive levels; a nonzero coefficient is exactly a coefficient not divisible by $`w`$. The two substitutions (11.1) and (11.3) are unchanged. Every twisting error $`R_{d,r_0}`$ in (11.4) is zero by the exact Frobenius identity, so its filtration bound holds. The unique leading coefficient, the coefficient vanishings in the plus filtration, and the unit-separated multiplicity count therefore give the same conclusion (11.6). The proof uses no division by $`w`$ or characteristic-zero assumption. Applying it to our minimizing monomial shows

```math
\Omega_{i;b,b+1}\cdot\alpha\le0\qquad(b+1\ne r).     \qquad\text{(14.2)}
```

At the remaining adjacent pair, expand

```math
\rho(v_0)f=\sum_u\rho(v_0)(x^{\gamma_u})\,(\rho(v_0)F_u)(x^m).
```

A nonzero coefficient at $`\alpha`$ has a nonzero summand, hence $`\alpha=m\delta+\epsilon`$ for a nonzero coefficient $`\delta`$ of some $`\rho(v_0)F_u`$ and a nonzero coefficient $`\epsilon`$ of $`\rho(v_0)x^{\gamma_u}`$. The first has excess at most $`h`$ at every letter by the definition of $`E_h`$. The second is nonnegative, with degree at each letter less than $`(k+1)m`$. Each coordinate of every $`\Omega_i`$ is at most $`1`$, directly from the formula in subsection 4. Thus

```math
\Omega_{i;r-1,r}\cdot\alpha\le mh+N(k+1)m.
```

Frame substitution preserves each letter's degree, so $`\alpha/m\in\Sigma(n+k+1)`$. Together with (14.2), this puts $`\alpha/m`$ in the region in (14.1).

It follows that the linear map taking an amplified polynomial to all its coefficients in all $`R`$-frames at exponents $`\alpha`$ with $`\alpha/m`$ in this region is injective: any nonzero polynomial has the coefficient just constructed. Therefore

```math
m^{kN}\dim E_h\le f_L\#\bigl(m^{-1}\mathbb Z^{kN}\cap C_{h+N(k+1)}\cap\Sigma(n+k+1)\bigr).       \qquad\text{(14.3)}
```

The region is a bounded polytope, since its nonnegative coordinates are at most $`n+k+1`$. Its boundary is contained in finitely many hyperplanes. Indeed discard identically true inequalities; an interior point where all remaining inequalities are strict has a small ball in the region, and if the region has no interior its affine span is a proper affine subspace. The grid count divided by $`m^{kN}`$ tends to its volume: associate to every grid point the half-open cube of side $`1/m`$ based there. The difference between the union of those cubes and the polytope lies within distance $`\sqrt{kN}/m`$ of its boundary. Inside a fixed bounded box each such hyperplane neighborhood has volume tending to zero, as is seen by integrating in a coordinate in which its normal is nonzero. This also covers lower-dimensional polytopes. Letting $`m=q^t\to\infty`$ in (14.3) proves (14.1).

### 15. Cyclic interlacing volume, with the normalization computed

Here the parity may be any pattern on the $`N`$ cyclic letters; write $`\varepsilon_s=1`$ at an even letter and $`-1`$ otherwise. For a family of row permutations $`\pi_s\in S_k`$, define the invertible real linear map

```math
(D_\pi\nu)_{b,s}=\varepsilon_s\bigl(P\nu_{b,s+1}-\nu_{\pi_s(b),s}\bigr).
```

Use $`D_1`$ when all permutations are the identity. Substitution into the excess formula and telescoping around the letters gives, for adjacent rows,

```math
\Omega_{i;b,b+1}\cdot D_1\nu
=(1-q^{-1})\bigl((D_1\nu)(u_i)-(\nu_{b,i}-\nu_{b+1,i})\bigr).       \qquad\text{(15.1)}
```

One can check the cancellation coefficient by coefficient: for a letter other than $`i`$ the two contributions to each $`\nu_{b,s}`$ and $`\nu_{b+1,s}`$ have consecutive powers of $`P`$ and opposite signs; at $`i`$ their cyclic wrap changes the power by $`q`$, leaving the factor $`1-q^{-1}`$. Thus $`D_1\nu\in C_0`$ is precisely the system

```math
\begin{cases}P\nu_{b+1,s+1}\le\nu_{b,s}&s\text{ even},\\
\nu_{b+1,s}\le P\nu_{b,s+1}&s\text{ odd},\end{cases}
\qquad 0\le b< k-1.                                    \qquad\text{(15.2)}
```

We prove the exact identity

```math
F_k(q)\mathrm{vol}(C_0\cap\Sigma(D))=\mathrm{vol}\Sigma(D),\qquad
F_k(q)=\prod_{j=1}^k\frac{q^j-1}{q-1}.                 \qquad\text{(15.3)}
```

The argument works for arbitrary $`D`$. It also applies to an empty or zero-volume slab. First compute the Jacobians. If $`\pi`$ has cyclic product $`\theta\in S_k`$, elementary block elimination gives

```math
|\det D_\pi|=P^{kN}\det(1-q^{-1}A_\theta)
=P^{kN}\prod_{B\text{ cycle of }\theta}(1-q^{-|B|}).    \qquad\text{(15.4)}
```

Here $`A_\theta`$ is a permutation matrix; its inverse or a conjugate has the same determinant in this formula. For the elimination, relabel the row coordinates successively along the cyclic letters to remove $`N-1`$ of the permutations, leaving their product on the last edge. Eliminate $`N-1`$ blocks from the equations $`P\nu_{s+1}-\nu_s=\beta_s`$. The remaining block is $`1-P^{-N}A_\theta`$, with the factors $`P`$ on each of the $`kN`$ eliminated or normalized coordinates accounting for $`P^{kN}`$. On a cycle of length $`d`$, expansion of $`\det(1-tA)`$ has just the identity term and the full cycle term, giving $`1-t^d`$. This proves (15.4) and invertibility, since $`q>1`$.

We next give the indicator identity used in the volume calculation. For decreasing real vectors $`x,y`$ with distinct entries, the determinant of the matrix $`\mathbf1_{y_c< x_b}`$ is $`1`$ when

```math
x_1>y_1\ge x_2>y_2\ge\cdots\ge x_k>y_k
```

and is $`0`$ otherwise. Indeed each row consists of zeros followed by ones, with the number of initial zeros weakly increasing down the rows. Subtract each next row from its predecessor. The resulting rows have disjoint interval supports, and the last row has a final interval support. A nonzero determinant requires all these $`k`$ intervals to be nonempty; as they lie in $`k`$ columns this says that each is a singleton. Their diagonal entries are then $`1`$. This is exactly the displayed interlacing condition.

For $`\nu`$, let $`B_s(\nu)`$ be the $`k`$ by $`k`$ matrix whose $`(b,c)`$ entry is

```math
\begin{cases}\mathbf1_{\nu_{c,s}< P\nu_{b,s+1}}&s\text{ even},\\
\mathbf1_{P\nu_{b,s+1}<\nu_{c,s}}&s\text{ odd}.\end{cases}
```

Expanding its determinant and multiplying over $`s`$ shows

```math
\prod_s\det B_s(\nu)
=\sum_{\pi\in(S_k)^N}\mathrm{sgn}\Bigl(\prod_s\pi_s\Bigr)
\mathbf1_{D_\pi\nu>0}.                               \qquad\text{(15.5)}
```

Away from the hyperplanes where entries in a letter are equal, sort the rows at each letter in decreasing order. Row and column signs introduced in the product of determinants cancel, because each letter occurs once as a row permutation and once as a column permutation. The preceding determinant test, using a transpose at an even letter when necessary, says that the product is $`1`$ precisely when those sorted vectors interlace in the directions (15.2), with $`D_1\nu>0`$; otherwise it is zero. Conversely, (15.2) and strict positivity force strictly decreasing rows at each letter: at an even edge $`P\nu_{b,s+1}>\nu_{b,s}\ge P\nu_{b+1,s+1}`$, and also $`\nu_{b,s}\ge P\nu_{b+1,s+1}>\nu_{b+1,s}`$; the odd edge gives the same two strict orderings with the roles reversed. Thus, if $`U_\eta`$ permutes rows at each letter by $`\eta_s`$, (15.5) is also

```math
\sum_{\eta\in(S_k)^N}\mathbf1_{D_1U_\eta\nu\in C_0,\ D_1U_\eta\nu>0}.     \qquad\text{(15.6)}
```

All these identities are needed only outside finitely many hyperplanes; those hyperplanes have measure zero by the coordinate integration argument of subsection 14.

The letter sums of $`D_\pi\nu`$ are independent of $`\pi`$ and of row permutations of $`\nu`$. Multiply (15.5)=(15.6) by the indicator that those sums belong to $`[D_s-1,D_s]`$, and integrate over $`\nu`$. Each summand is integrable: its positive coordinates and bounded letter sums put its image in a bounded slab, and all the linear maps in (15.4) are invertible. Change of variables gives, with $`V=\mathrm{vol}\Sigma(D)`$ and $`V_C=\mathrm{vol}(C_0\cap\Sigma(D))`$,

```math
\frac{(k!)^NV_C}{P^{kN}(1-q^{-1})^k}
=\frac{(k!)^{N-1}V}{P^{kN}}\sum_{\theta\in S_k}
\frac{\mathrm{sgn}\theta}{\prod_{B\text{ cycle of }\theta}(1-q^{-|B|})}.       \qquad\text{(15.7)}
```

There are exactly $`(k!)^{N-1}`$ families of permutations with a given cyclic product, by freely choosing $`N-1`$ permutations and solving for the last.

For completeness compute the finite sum. Put $`t=q^{-1}\in(0,1)`$ and let $`S_k(t)`$ denote that sum. Counting permutations with $`a_d`$ cycles of length $`d`$, whose number is $`k!/\prod_d(d^{a_d}a_d!)`$, gives

```math
\sum_{k\ge0}\frac{S_k(t)}{k!}z^k
=\exp\left(\sum_{d\ge1}\frac{(-1)^{d-1}z^d}{d(1-t^d)}\right)
=\prod_{j\ge0}(1+zt^j).
```

The first equality follows by multiplying the exponential series for each cycle length; the second follows by expanding $`(1-t^d)^{-1}=\sum_{j\ge0}t^{jd}`$ and the logarithm of $`1+zt^j`$. These series converge absolutely for sufficiently small $`|z|`$. If $`c_k`$ is the coefficient of the last product, its identity $`G(z)=(1+z)G(tz)`$ gives $`(1-t^k)c_k=t^{k-1}c_{k-1}`$ and $`c_0=1`$. Therefore

```math
\frac{S_k(t)}{k!}=\frac{t^{k(k-1)/2}}{\prod_{j=1}^k(1-t^j)}.
```

Substitution into (15.7) proves

```math
V_C=(1-q^{-1})^k\frac{q^{-k(k-1)/2}}{\prod_{j=1}^k(1-q^{-j})}V=F_k(q)^{-1}V,
```

including when $`V=0`$, since (15.7) required no division by $`V`$. This is (15.3).

### 16. Explicit shift, flag count, and the first residue bound

We now account for the positive excess allowance in (14.1). Define

```math
u_b=\begin{cases}2P^{2(r-1-b)}&b< r,\\0&b\ge r,\end{cases}
\qquad
\nu_{b,s}=\begin{cases}u_b&s\text{ even},\\Pu_b&s\text{ odd},\end{cases}
\qquad \sigma=D_1\nu.
```

Then $`\sigma_{b,s}=(P^2-1)u_b`$ at an even letter and $`0`$ at an odd letter. In particular

```math
0\le\sigma_{b,s}\le2P^{2r}\le P^{3r},                 \qquad\text{(16.1)}
```

using $`P\ge5`$ and $`r\ge1`$. For adjacent rows,

```math
u_b=P^2u_{b+1}+2\mathbf1_{b+1=r}.
```

Formula (15.1) now gives excess $`-2(1-q^{-1})\mathbf1_{b+1=r}`$ at an even input letter; at an odd input letter it gives $`-P(1-q^{-1})(u_b-u_{b+1})`$. The latter is nonpositive at every adjacent pair and is $`-2P(1-q^{-1})`$ at the distinguished pair. As $`q\ge5`$, both distinguished excesses are at most $`-1`$. Thus $`\sigma\in C_{-1}`$.

Put $`H=h+N(k+1)`$ and $`\tau=H\sigma`$. Here $`H\ge0`$. Translation by $`\tau`$ sends $`C_H\cap\Sigma(n+k+1)`$ into $`C_0\cap\Sigma(D)`$, where

```math
D_s=n+k+1+\sum_b\tau_{b,s}\le n+k+1+HkP^{3r}.         \qquad\text{(16.2)}
```

For the cone inequalities add the two excesses: at the distinguished pair $`H+H(-1)=0`$, and at the other pairs both are nonpositive. Nonnegativity survives translation. Each letter sum is translated by the fixed number $`\sum_b\tau_{b,s}`$, so its interval still has width one, exactly as in $`\Sigma(D)`$. Translation preserves volume. Consequently (14.1) and (15.3) give

```math
\dim E_h\le\frac{f_L}{F_k(q)}\mathrm{vol}\Sigma(D).       \qquad\text{(16.3)}
```

The full flag count here has exactly the requisite parahoric normalization. Reduction $`\mathrm{GL}_k(W)\to\mathrm{GL}_k(\mathbf f)`$ is surjective: lift matrix entries, whose determinant remains a unit. Over $`\mathbf f`$, full flags are counted by choosing their first line, then a flag in the quotient, yielding $`F_k(q)`$ by induction. Lower triangular matrices stabilize the descending standard flag, so $`[\mathrm{GL}_k(W):I]=F_k(q)`$. The lower two-block parabolic modulo its lower triangular subgroup has the same cosets as its block diagonal subgroup modulo its lower triangular subgroup: project to the diagonal blocks; the lower off-block unipotent kernel already lies in the lower triangular subgroup. Lifting proves $`[\mathcal P:I]=[L:I_L]=f_L`$. The index formula therefore gives

```math
[\mathrm{GL}_k(W):\mathcal P]f_L=F_k(q).               \qquad\text{(16.4)}
```

It remains to bound the slab volume, for which we give the elementary calculation. In $`k`$ nonnegative coordinates the volume of the simplex with coordinate sum at most $`d\ge0`$ is $`d^k/k!`$: induction integrates $`(d-x)^{k-1}/(k-1)!`$ from $`0`$ to $`d`$. Hence a slab with sum in $`[d-1,d]`$ has volume $`\int_{\max(0,d-1)}^d t^{k-1}/(k-1)!\,dt`$, and at most $`d^{k-1}/(k-1)!`$. The $`N`$ letter groups are independent, so their slab volumes multiply.

Use now $`h=y`$ and the target's size assumptions. Their shift inequality is

```math
(h+N(k+1))kP^{3r}+k+2\le n/h.
```

It implies from (16.2) that $`D_s\le n+n/h-1\le e^{1/h}n`$, since $`e^x\ge1+x`$ for $`x\ge0`$. In particular $`n>0`$. Thus

```math
\mathrm{vol}\Sigma(D)
\le e^{N(k-1)/h}\left(\frac{n^{k-1}}{(k-1)!}\right)^N
\le e^{Nk/h}\binom{n+k-1}{k-1}^N.                     \qquad\text{(16.5)}
```

The binomial comparison follows by writing its numerator as $`\prod_{j=1}^{k-1}(n+j)`$. The remaining size inequality gives $`0<2Nk/h\le\kappa\le1`$. For $`0\le t\le1/2`$, the exponential series gives $`e^t\le1+2t`$: indeed $`\sum_{j\ge1}t^j/j!\le t\sum_{j\ge0}t^j\le2t`$. Therefore $`e^{Nk/h}\le1+2Nk/h\le1+\kappa`$. Multiplying (16.3) by the parahoric index and using (16.4)–(16.5) proves the exact required estimate

```math
[\mathrm{GL}_k(W):\mathcal P]\dim_{\mathbf k}E_y
\le(1+\kappa)\binom{a+k-1}{k-1}^N.                    \qquad\text{(16.6)}
```

### 17. The cost bound and the second residue estimate

Here $`P=q_0`$, $`q=Q_0`$, $`n=a`$, and $`h=y`$, as in subsections 14–16.

The nonzero-coefficient bound proved in subsection 18 states that, for $`2r\le k`$, $`2r< N`$, and a nonzero residue form $`F\in V_d`$, $`F`$ has a nonzero coefficient at some $`\beta`$ satisfying

```math
d\le\mathrm{cost}(\beta):=
\sum_{b,s}\beta_{b,s}\mathbf1_{(b,s)\text{ deep}}
\begin{cases}P^{-1}&b<2r,\\P^{-2r}&b\ge2r.\end{cases}                  \qquad\text{(17.1)}
```

We first deduce the second residue estimate from (17.1), and then prove (17.1) by weighted multiplicity interpolation in subsection 18.

First its parameter hypotheses follow from the given size assumptions. Since $`h\ge1`$, $`k\ge2r\ge2`$ and $`H=h+N(k+1)\ge1`$, the shift inequality implies $`P^{3r}\le n`$. The first size inequality gives $`n< P^\ell`$. As $`P>1`$, these imply $`3r<\ell`$, and hence $`2r< N=2\ell`$. The other hypothesis $`2r\le k`$ is explicitly assumed.

Using (17.1), Projection to the coefficients with $`d\le\mathrm{cost}(\beta)`$ is injective on $`V_d`$: otherwise a nonzero vector in its kernel contradicts (17.1). Thus, for any nonnegative integer cutoff $`M`$, writing $`v_0=|\mathcal B|`$,

```math
\sum_{0\le d< M}\dim V_d
\le\sum_{\beta\in\mathcal B}\#\{0\le d< M:d\le\mathrm{cost}(\beta)\}
\le v_0+\sum_{\beta\in\mathcal B}\mathrm{cost}(\beta).        \qquad\text{(17.2)}
```

The last inequality uses nonnegative cost and the elementary count $`\lfloor t\rfloor+1\le t+1`$. At any fixed letter $`s`$, permutation of rows is a bijection of $`\mathcal B`$. Consequently the sum $`\sum_\beta\beta_{b,s}`$ is independent of $`b`$; summing over $`b`$ gives $`nv_0`$, so each equals $`nv_0/k`$. Exactly $`N/2`$ letters are even and $`N/2`$ odd: translation by one interchanges the two sets. At an even letter the deep rows of cost $`P^{-1}`$ are $`r,\ldots,2r-1`$, and of cost $`P^{-2r}`$ are $`2r,\ldots,k-1`$; at an odd letter the deep rows are $`0,\ldots,r-1`$, all of cost $`P^{-1}`$. Therefore

```math
\sum_{\beta\in\mathcal B}\mathrm{cost}(\beta)
=\frac{nv_0}{k}\frac N2\left(\frac{2r}{P}+\frac{k-2r}{P^{2r}}\right)
\le Nnv_0\left(\frac1{P^{2r}}+\frac{r^2}{kP}\right)
\le zv_0.                                                   \qquad\text{(17.3)}
```

Here $`r\le r^2`$, $`0\le(k-2r)/(2k)\le1`$, and the final inequality is the target's last size assumption. Equations (17.2)–(17.3) give the desired second estimate $`\sum_{d< M}\dim V_d\le(1+z)v_0`$, using (17.1), proved in subsection 18. The exact row-symmetric mean also explains why the weaker stated $`r^2/(kP)`$ constant is sufficient.

### 18. Weighted multiplicity interpolation and the low-cost coefficient

We prove the assertion (17.1), including its interpolation ingredient. The notation $`P,q,n`$ remains the local notation of subsection 17; the coefficient field in the next paragraph is an arbitrary field $`L`$.

**Weighted multiplicity interpolation.** Let $`U`$ be a finite variable set of cardinality $`b`$, let $`K_u`$ be positive integers, and put $`\lambda_u=1/K_u`$. Suppose $`Z`$ is a finite set of distinct points in $`L^U`$, with $`|Z|\ge\prod_uK_u`$, and that for every $`u`$ there is a polynomial $`g_u`$ all of whose monomials have $`\lambda`$-weight strictly less than $`1`$, such that $`z_u^{K_u}=g_u(z)`$ for every $`z\in Z`$. If a nonzero polynomial $`f`$ belongs to $`\mathfrak m_z^d`$ for every $`z\in Z`$, where $`\mathfrak m_z=(X_u-z_u)_u`$, then some monomial of $`f`$ has $`\lambda`$-weight at least $`d`$.

Here is a proof over every characteristic. Write $`H_u=X_u^{K_u}-g_u`$ and

```math
B_{\alpha,\gamma}=X^\alpha\prod_u H_u^{\gamma_u},\qquad
0\le\alpha_u< K_u.
```

These polynomials form a basis, triangular for $`\lambda`$-weight, of $`L[X_u:u\in U]`$. More explicitly, allow an arbitrary nonnegative $`\alpha`$ temporarily. If $`\alpha_u\ge K_u`$, the identity

```math
X^\alpha H^\gamma
=X^{\alpha-K_ue_u}H^{\gamma+e_u}
+\sum_{\delta}[X^\delta]g_u\,X^{\alpha-K_ue_u+\delta}H^\gamma                 \qquad\text{(18.1)}
```

reduces the $`\lambda`$-weight of the exponent in the $`X`$ factor strictly in each term: by $`1`$ in the first, and by $`1-\lambda\cdot\delta>0`$ in every other term. All these weights are nonnegative integer multiples of the reciprocal of a common multiple of the $`K_u`$, so recursion terminates. It expresses any monomial as a finite combination of the displayed $`B_{\alpha,\gamma}`$, with $`\lambda\cdot\alpha+|\gamma|`$ at most its original weight. Moreover $`B_{\alpha,\gamma}`$ has unique top-weight monomial $`X^{\alpha+(K_u\gamma_u)_u}`$ with coefficient $`1`$. These exponents are different for different pairs $`(\alpha,\gamma)`$, by coordinatewise division with remainder. Looking at the greatest weight in any finite putative relation proves their independence.

For $`d\ge1`$, the images of the $`B_{\alpha,\gamma}`$ with $`|\gamma|< d`$ span

```math
L[X]/\bigcap_{z\in Z}\mathfrak m_z^d,                 \qquad\text{(18.2)}
```

since each $`H_u`$ vanishes at every point and terms with $`|\gamma|\ge d`$ belong to every $`\mathfrak m_z^d`$. This spanning family has cardinality $`(\prod_uK_u)\binom{b+d-1}{b}`$. The quotient (18.2) has dimension $`|Z|\binom{b+d-1}{b}`$. To justify this assertion directly, distinct points have comaximal maximal ideals: a coordinate where they differ gives a nonzero constant in their sum. Their $`d`$th powers are comaximal too, by expanding $`1=(a+b)^{2d-1}`$ when $`a+b=1`$. The Chinese remainder decomposition follows by solving two comaximal congruences with this identity and then inducting over the points. Translation identifies each factor with $`L[X]/(X_u)_u^d`$, whose basis consists of the monomials of total degree less than $`d`$. Their number is $`\binom{b+d-1}{b}`$, by introducing a slack coordinate to count nonnegative solutions of sum $`d-1`$. The cardinality assumption on $`Z`$ and the spanning assertion therefore force equality of these dimensions, and the spanning family is independent in (18.2). If every monomial of $`f`$ had weight less than $`d`$, (18.1) would express it using only $`B_{\alpha,\gamma}`$ with $`\lambda\cdot\alpha+|\gamma|< d`$, hence $`|\gamma|< d`$. Vanishing in (18.2) would force every coefficient in that expression to be zero, contrary to $`f\ne0`$. For $`d=0`$ any nonzero monomial suffices. This proves the ingredient.

Return to the residue field $`\mathbf k`$ of $`O`$, and put $`\mathbf f=W/\mathfrak m_W`$, of cardinality $`q=P^N`$. The reductions of the letter embeddings induce injective field maps $`\tau_s:\mathbf f\to\mathbf k`$ and satisfy

```math
\tau_{s+j}(a)=\tau_s(a)^{P^j}.                         \qquad\text{(18.3)}
```

Indeed subsection 2 showed that every element of $`\mathfrak m_W`$ maps to a multiple of $`p`$, and the nonzero unital induced map from the residue field is injective. The twisting congruences give (18.3) by iteration.

Write $`k=2r+m`$, and use independent indeterminates $`t_{b,s}`$ for all variables $`(b,s)`$. Let $`L=\mathbf k(t_{b,s})`$. For each variable $`v=(b,s)`$ set

```math
K_v=\begin{cases}
1,&v\text{ shallow},\\
P,&v\text{ deep and }b<2r,\\
P^{2r},&v\text{ deep and }b\ge2r.
\end{cases}                                           \qquad\text{(18.4)}
```

The relevant parameter set is $`\mathcal J=\{(a,0):0\le a< r\}\sqcup\{(a,c):0\le a< r,\ 2r\le c< k\}`$. Its cardinality is $`r(m+1)`$. Write $`\mathrm{row}(a,c)=a`$ and $`\sigma(a,0)=a+r`$, $`\sigma(a,c)=c`$ for $`c\ge2r`$. For $`y\in\mathbf f^{\mathcal J}`$ define a point $`z(y)\in L^{\{(b,s)\}}`$ by

```math
z(y)_{b,s}=\begin{cases}
\displaystyle\sum_{j:\sigma(j)=b}\tau_s(y_j)t_{\mathrm{row}(j),s},&s\text{ even and }b\ge r,\\
\displaystyle-\sum_{j:\mathrm{row}(j)=b}\tau_s(y_j)t_{\sigma(j),s},&s\text{ odd and }b< r,\\
0,&(b,s)\text{ shallow}.
\end{cases}                                           \qquad\text{(18.5)}
```

We verify that every linear expression $`\sum_j u_j\tau_i(y_j)`$, with arbitrary $`u_j\in L`$, is the evaluation at $`z(y)`$ of a polynomial all of whose $`(1/K_v)`$-weights are strictly less than $`1`$.

For a fixed letter $`i`$, put $`\delta_i=0`$ if it is even and $`1`$ otherwise, and $`j_a=2a+\delta_i`$. The letters $`s_a=i-j_a`$ are even and are distinct, since $`0\le j_a<2r< N`$. Select the following $`r(m+1)`$ point coordinates, raised to the indicated powers: for $`(a,0)`$ use $`z_{a+r,i}`$ when $`i`$ is even and $`z_{a,i}`$ when $`i`$ is odd, with power $`1`$; for $`(a,c)`$ with $`c\ge2r`$ use $`z_{c,s_a}^{P^{j_a}}`$. By (18.3) these are $`L`$-linear expressions in the entries $`\tau_i(y_j)`$. Order the paired entries $`(a,0)`$ first, then the extra entries grouped by $`c`$. The matrix of these expressions is block upper triangular. Its paired diagonal block is diagonal with entries $`t_{a,i}`$ at an even $`i`$, and $`-t_{a+r,i}`$ at an odd $`i`$. Each extra diagonal block is the same $`r`$ by $`r`$ matrix

```math
\bigl(t_{a',s_a}^{P^{j_a}}\bigr)_{a,a'=0}^{r-1}.        \qquad\text{(18.6)}
```

There are no entries from an extra row into a paired column, since the extra row uses the even-letter coordinate of a row $`c\ge2r`$. The determinant of (18.6) is nonzero: the product attached to each permutation has a different variable at some letter $`s_a`$, and those letters are distinct. Thus its determinant expansion consists of distinct monomials with nonzero coefficients. All the diagonal blocks are invertible over $`L`$. Inverting this finite system expresses the required linear expression as a linear combination of the selected powers of coordinates. Every paired coordinate has $`K_v=P`$ and power $`1`$, hence weight $`1/P`$; each extra coordinate has $`K_v=P^{2r}`$ and power $`P^{j_a}`$, hence weight $`P^{j_a-2r}\le1/P`$. This proves the asserted strict weight bound, including for arbitrary $`u_j`$.

This assertion gives both the point injectivity and the equations needed in weighted multiplicity interpolation. For injectivity take $`i=0`$ and the individual coordinate linear forms $`\tau_0(y_j)`$; equality of points gives equality of all these values, and then of $`y`$, since $`\tau_0`$ is injective. For the equation at a deep variable $`v=(b,s)`$ write $`K_v=P^h`$. Raising (18.5) to $`P^h`$ gives a linear expression in $`\tau_{s+h}(y_j)`$ with coefficients in $`L`$. This uses the characteristic-$`p`$ Frobenius identity, including the signs. Apply the linear-expression assertion at $`i=s+h`$ to obtain $`g_v`$ of weight less than $`1`$ satisfying $`g_v(z(y))=z(y)_v^{K_v}`$. At a shallow variable take $`g_v=0`$, since its point coordinate is zero. Finally the number of points is exactly the required product:

```math
|\mathbf f^{\mathcal J}|=P^{Nr(m+1)}
=\prod_vK_v.                                          \qquad\text{(18.7)}
```

For the product, there are $`N/2`$ letters of each parity. At even letters the deep rows contribute exponent $`r+2rm`$, and at odd letters exponent $`r`$. The total is $`Nr(m+1)`$. The equality of parity counts follows by translation by one, as in subsection 17.

Let now $`F\ne0`$ belong to $`V_d`$, viewed as its coefficient polynomial over $`\mathbf k`$. Define $`\widetilde F\in L[X_{b,s}]`$ by replacing each shallow variable by the corresponding $`t_{b,s}`$ and retaining each deep variable as $`X_{b,s}`$. This polynomial is nonzero: substituting $`X_{b,s}=t_{b,s}`$ afterward returns the original nonzero polynomial in algebraically independent variables.

It vanishes to order at least $`d`$ at every point (18.5). To see this, choose arbitrary lifts of $`y_j`$ to $`W`$ and form the matrix $`A`$ with these entries at $`(\mathrm{row}(j),\sigma(j))`$ and zero elsewhere. Its nonzero rows are less than $`r`$ and its nonzero columns are at least $`r`$, so $`A^2=0`$. Hence $`g=1+A`$ lies in $`\mathrm{GL}_k(W)`$, with inverse $`1-A`$. By $`F\in V_d`$, every monomial of $`\rho(g)F`$ has at least $`d`$ deep factors. In the action of $`g^{-1}`$, shallow variables are unchanged. At an even letter a deep variable becomes $`X_{b,s}-\sum_{\sigma(j)=b}\tau_s(y_j)t_{\mathrm{row}(j),s}`$, and at an odd letter it becomes $`X_{b,s}+\sum_{\mathrm{row}(j)=b}\tau_s(y_j)t_{\sigma(j),s}`$, since the odd-letter inverse transpose of $`g^{-1}`$ is $`1+A^{\mathsf T}`$. These are exactly $`X_v-z(y)_v`$. The identity $`F=\rho(g^{-1})\rho(g)F`$ therefore puts $`\widetilde F`$ in $`\mathfrak m_{z(y)}^d`$.

Apply the proved interpolation ingredient using (18.4)–(18.7). Some nonzero monomial of $`\widetilde F`$ has weight at least $`d`$. It contains only deep variables. Its nonzero coefficient is a sum of terms from coefficients of $`F`$ with that same deep exponent, with shallow monomials in the $`t`$ variables; at least one of those original coefficients is nonzero. For the corresponding $`\beta`$ its weight is exactly the cost in (17.1), since shallow variables contribute zero there. This proves (17.1) without any additional prerequisite. Equations (17.2)–(17.3) now apply, giving the second residue estimate; (16.6) gives the first.

### 19. Full assembly for the finite correspondence matrix

In subsection 19 we assemble the finite correspondence matrix, keeping the diagonal pairing as an integral factor. Put $`B=\mathrm{diag}(b)`$ for the pairing from subsection 7, and let $`Z`$ be the projector at threshold $`y`$ from subsection 8. Thus $`BZ`$ pairs with every vector in $`E_{y-(4c+2)}((w^c))`$ as $`\alpha`$ times the ordinary pairing modulo $`w^c`$, where $`\alpha=p^{C_0}`$ and $`c=2C_0+2`$. Let $`\mathcal G=\mathrm{GL}_k(W)/\mathcal P`$ and $`\mathcal E=X\times\mathcal G`$. Let $`H`$ be a finite coordinate index set. Consider arbitrary data

```math
\mathrm{src}:\mathcal E\to X,\qquad h_e\in\mathrm{GL}_k(W),\qquad U_e\in\mathrm{GL}_H(O),
```

such that $`e\mapsto(\mathrm{src}(e),(h_e^{\mathsf T})^{-1}\mathcal P)`$ is injective. Its source and target have the same finite cardinality, so it is bijective. Choose a representative $`v_b\in\mathrm{GL}_k(W)`$ for every $`b\in\mathcal G`$. On $`\mathcal N=(O^{H\times\mathcal B})^X`$ define the integral operator $`Y`$ by its blocks, with $`e=(x,b)`$:

```math
(YF)_{x,\eta,\beta}
=\sum_{b,\eta',\beta'}(U_{(x,b)})_{\eta,\eta'}
\bigl(\rho(h_{(x,b)})D_w^2\rho(v_b^{-1})\bigr)_{\beta',\beta}
F_{\mathrm{src}(x,b),\eta',\beta'}.                \qquad\text{(19.1)}
```

Every entry is integral, so $`Y\mathcal N\subseteq\mathcal N`$.

Define two depth maps, with target $`(O^{H\times\mathcal B})^{\mathcal E}`$, by

```math
(J_{\rm in}F)_e=D_w\rho(h_e^{\mathsf T})F_{\mathrm{src}(e)},\qquad
(J_{\rm out}F)_{(x,b)}=D_w\rho(v_b^{-1})F_x.
```

The matrices act on the $`\mathcal B`$ factor and leave the $`H`$ factor fixed. Both satisfy the coverage condition of subsection 2: for $`J_{\rm in}`$ this is the preceding bijectivity, and for $`J_{\rm out}`$ it is the identity correspondence on $`(x,b)`$. Write their primitive factorizations as

```math
J_{\rm in}=Qd,\quad RQ=1,\qquad
J_{\rm out}=Q'd',\quad R'Q'=1.                         \qquad\text{(19.2)}
```

Their primitive-image assertions from subsection 9 hold respectively at thresholds $`y`$ and $`y-(4c+2)`$, both at least $`2c`$ by hypothesis. Let $`\mathcal U`$ be the block diagonal matrix with blocks $`U_e`$, let $`\mathcal B_0`$ be the direct sum of $`B`$ over $`X\times H`$, and let $`\mathcal B_1`$ and $`\mathcal Z`$ be the direct sums of $`B`$ and $`Z`$ over $`\mathcal E\times H`$. Since the $`U_e`$ act on $`H`$, they commute with $`\mathcal B_1`$ and $`\mathcal Z`$. Put

```math
\beta=Q'^{\mathsf T}\mathcal U\mathcal B_1,\qquad
M=\mathcal U^{-1}\mathcal ZR'^{\mathsf T}.              \qquad\text{(19.3)}
```

The pairing assertion applied to each column of $`Q'`$ gives

```math
\beta M-\alpha1
=Q'^{\mathsf T}\mathcal B_1\mathcal ZR'^{\mathsf T}-\alpha1
\in w^cM_e(O)\subseteq\alpha wM_e(O),                  \qquad\text{(19.4)}
```

where $`e=|X||H|v_0`$ and $`Q'^{\mathsf T}R'^{\mathsf T}=1`$ was used. In (19.4), $`w^c=\alpha w^2`$ and $`w^2=p`$.

If $`Qu-Mv=\alpha wF`$, both terms on the left belong blockwise to $`E_y((w^c))`$. This holds for $`Qu`$ by its primitive-image assertion, and for $`Mv`$ because $`Z`$ has this property and the integral $`H`$-factor $`\mathcal U^{-1}`$ preserves it. For each forbidden coefficient in every Levi translate, cancellation of the nonzero scalar $`\alpha w=w^{c-1}`$ therefore shows that the corresponding coefficient of $`F`$ is divisible by $`w`$. Reduction of $`F`$ belongs to the direct sum, over $`\mathcal E\times H`$, of the residue spaces $`E_y`$. The elementary pairing estimate in subsection 1 applies. It supplies an integer $`h\ge0`$ such that

```math
[\mathcal N:\beta Q\mathcal N+p^s\mathcal N]\mid p^{C_0e+sh},\qquad
e+h\le|X||H||\mathcal G|\dim E_y\le(1+\kappa)e.        \qquad\text{(19.5)}
```

In particular $`h\le\kappa e`$.

The transpose identity $`B\rho(g^{\mathsf T})=\rho(g)^{\mathsf T}B`$ and commutation of $`B`$ with $`D_w`$ give the exact identity

```math
Y\mathcal B_0
=J_{\rm out}^{\mathsf T}\mathcal U\mathcal B_1J_{\rm in}
=d'^{\mathsf T}\beta Qd.                              \qquad\text{(19.6)}
```

Indeed, transposing the $`\mathcal B`$-matrix in (19.1) gives $`\rho(v_b^{-1})^{\mathsf T}D_w^2\rho(h_e)^{\mathsf T}`$, and multiplication by $`B`$ on its right replaces $`\rho(h_e)^{\mathsf T}B`$ by $`B\rho(h_e^{\mathsf T})`$, which is precisely the corresponding summand of the middle expression of (19.6). There is no inversion of $`B`$: it is integral, so $`Y\mathcal B_0\mathcal N\subseteq Y\mathcal N`$ suffices.

Let $`x_0`$ be an integer bounding all depths, and put

```math
A=|X||H|\sum_{0\le d< x_0}\dim V_d.
```

Subsection 2 gives $`\det d\mid w^A`$ and $`\det d'\mid w^A`$. Compose their determinant-index estimates with (19.5), using the image and composition properties from subsection 1 and adjoining $`p^s\mathcal N`$ at each step. In detail, apply the $`d`$ estimate through $`\beta Q`$, then the $`\beta Q`$ estimate through $`d'^{\mathsf T}`$, and precede these by the $`d'^{\mathsf T}`$ estimate. Adding the fixed modulus in the target at every passage is permitted by the larger-target property. By (19.6) and $`w^{2A}=p^A`$ this proves

```math
[\mathcal N:Y\mathcal N+p^s\mathcal N]\mid p^l,\qquad
l=C_0e+sh+A\in\mathbb N.                              \qquad\text{(19.7)}
```

The dimension estimates (16.6), (17.2)–(17.3), now proved unconditionally by subsection 18, give

```math
l\le(C_0+1+z+\kappa s)e\le(y+z+\kappa s)e.             \qquad\text{(19.8)}
```

Here $`C_0+1=c/2\le y`$. This proves the finite-matrix assertion, including integral preservation and an integer exponent. Subsection 21 identifies the actual mark operator with this matrix.

### 21. The global column lattice and the exact mark correspondence

In this subsection put $`O=\mathcal O_{\iota_p}`$, $`G=G_f(E,X_0)`$, $`\Gamma=U(I_{X_0})(E)`$ and $`K_0=K^{\mathrm{col}}_0`$. Write $`R_D`$ for the [rational weight representation](../definitions/grh_weight_rep.md) on its coordinate space $`V_D`$. The rational embedding $`\Gamma\to G`$ is injective, since the field embeds in every completion. By [the cardinality of the basis index set](../assets/grh_card_x.md), $`|X_0|=k`$; fix a bijection with $`\{0,\ldots,k-1\}`$. The level $`K_0`$ is compact open: its definition imposes finitely many congruences inside the compact open integral subgroup. The standard unitary group is defined over the maximal real subfield and is compact at infinity, because its defining form is positive definite at every infinite place. [Finite class numbers for definite groups](../library/borel_finiteness_properties/assets/lib_finite_class_number_definite_groups.md) therefore makes

```math
X=\Gamma\backslash G/K_0
```

finite. Starting with any representatives, apply [weak approximation for simultaneous integrality above a prime](../assets/grh_exists_mul_mem_integral_above.md), with its second adelic element equal to $`1`$, separately to each representative. Left multiplication by the rational element it supplies does not change the class. We obtain representatives $`r_x`$ integral, with integral inverse, at every place above $`p`$.

[Trivial rational stabilizers at the initial column level](../assets/grh_class_aut_column_level_eq_bot.md) and [evaluation at class representatives](../definitions/grh_free_level_equiv.md), with the trivial level character, give

```math
\mathrm{ev}_r:\mathcal C_D\simeq V_D^X.
```

This also identifies the integral columns with $`(O^{I_D})^X`$, where $`I_D`$ is the [Weyl coordinate index set](../definitions/grh_weyl_index.md). Indeed an integral column has integral coordinates at each $`r_x`$ by [the Weyl gauge unit ball at an element integral above](../assets/grh_weyl_gauge_le_one_iff.md) $`p`$. Conversely prescribe integral coordinates there, and let $`F`$ be the inverse evaluation form. For any $`g\in G`$, the double-coset factorization gives $`g=\gamma_f r_x u`$ with $`u\in K_0`$. The form takes the value $`R_D(\gamma)F(r_x)`$ at $`g`$. Since $`K_0`$ is contained in the integral subgroup, $`u`$ is integral above $`p`$. [Right invariance of the Weyl gauge](../assets/grh_weyl_gauge_mul.md) and [its rational-unitary invariance](../assets/grh_weyl_gauge_emb_fin.md) give

```math
\|F(g)\|_{\iota_p,g}
=\|R_D(\gamma)F(r_x)\|_{\iota_p,\gamma_f r_x}
=\|F(r_x)\|_{\iota_p,r_x}\le1.
```

Thus this is an $`O`$-linear isomorphism of the lattice $`M`$, not merely an injection into the complex column space.

We next verify the local uniformizer used in the correspondence. Markedness, since $`\mathfrak l\in\Lambda`$, says that $`\chi_K(p)=-1`$, that $`\mathfrak l`$ is induced at $`p`$, and that $`\overline{\mathfrak l}\ne\mathfrak l`$. Choose a top $`\tau`$ inducing $`\mathfrak l`$, as supplied by markedness. The [induced prime ideal contains](grh_p_mem_induced_place.md) $`p`$ for this top and the chosen ring map, since $`\lVert\eta_\tau(p)\rVert_p=p^{-1}<1`$. Let $`s_D`$ be the tower exponent of $`D`$, so that $`E=E_{s_D}`$. We have $`p\nmid N_1(s_D)d`$. Here $`\chi_K(p)=-1`$ excludes $`p=d`$. The parameter congruences give $`d\equiv7\pmod8`$, so $`\chi_K(2)=1`$. For every odd prime $`q\mid N_0`$, quadratic reciprocity, $`d\equiv3\pmod4`$, and $`d\equiv-1\pmod q`$ give $`\chi_K(q)=(-d/q)=1`$; in particular this includes $`q=3`$. The only prime factors added in $`N_1(s_D)/N_0`$ are $`2`$ and $`3`$. Thus $`p`$ divides neither $`N_1(s_D)`$ nor $`d`$. Apply [the valuation of a prime away from the level and quadratic parameter](../assets/grh_int_valuation_p.md) to $`\mathfrak l`$ in $`E_{s_D}`$. The field valuation restricts to the stated valuation on the integers, so $`v_{\mathfrak l}(p)=\mathrm{exp}(-1)`$. Hence $`p`$ is a uniformizer in the [discrete valuation ring](../definitions/grh_dvr.md) $`W`$ and in $`O_{E_{\mathfrak l}}`$.

Write $`r=r_p`$, and put

```math
d=\mathrm{diag}(\underbrace{p,\ldots,p}_{r},1,\ldots,1)\in\mathrm{GL}_k(E),
\qquad \mathcal P=\{v\in\mathrm{GL}_k(W):v\bmod\mathfrak m_W
\text{ is lower block triangular for }r,k-r\}.
```

If $`j_{\mathfrak l}`$ denotes passage to the completion, entrywise calculation gives

```math
j_{\mathfrak l}(d^{-1}vd)\in\mathrm{GL}_k(O_{E_{\mathfrak l}})
\quad\Longleftrightarrow\quad v\in\mathcal P,
\qquad v\in\mathrm{GL}_k(W).                         \qquad\text{(21.1)}
```

The only entries divided by $`p`$ are the upper-right block, which must vanish modulo $`p`$; the inverse has the same condition, since the reduction is an invertible block triangular matrix. This proves both directions. Choose representatives $`v_b\in\mathrm{GL}_k(W)`$ for $`b\in\mathcal G=\mathrm{GL}_k(W)/\mathcal P`$. They also represent the analogous quotient of $`\mathrm{GL}_k(O_{E_{\mathfrak l}})`$: lift a residue matrix to $`W`$, with unit determinant. Two such lifts have the same parahoric coset exactly when their residues do. Consequently the matrices $`v_b d`$ represent precisely the right integral cosets in the basic double coset $`K_{\mathfrak l}dK_{\mathfrak l}`$. Under left multiplication by $`K_{\mathfrak l}`$, the coset $`dK_{\mathfrak l}`$ has stabilizer $`K_{\mathfrak l}\cap dK_{\mathfrak l}d^{-1}`$, whose inverse image in $`\mathrm{GL}_k(W)`$ is $`\mathcal P`$ by (21.1). This also proves that $`\mathcal G`$ is finite.

Let $`a_{\mathfrak l}:\mathrm{GL}_k(E_{\mathfrak l})\to G`$ be the split-place embedding in the Hecke definition; it is supported on $`\{\mathfrak l,\overline{\mathfrak l}\}`$. For $`e=(x,b)\in X\times\mathcal G`$ put

```math
\delta_e=(r_x)_{\mathfrak l}^{-1}j_{\mathfrak l}(v_b d),
\qquad r_xa_{\mathfrak l}(\delta_e)
=(\gamma_e)_f r_{o_e}u_e,
\quad \gamma_e\in\Gamma,\quad u_e\in K_0.             \qquad\text{(21.2)}
```

Such a factorization exists by the definition of the class set. Since $`(r_x)_{\mathfrak l}`$ is integral invertible, the $`\delta_e`$, for fixed $`x`$, still enumerate the right cosets of the same basic double coset.

Let $`F`$ be a column and $`u\in K_0`$. Since $`K_0`$ is integral, $`u_{\mathfrak l}\in K_{\mathfrak l}`$. Since $`\mathfrak l\in\Lambda`$ and $`\Lambda`$ is marked, [the integral group at a marked prime lies in the column level](../assets/grh_max_compact_at_le_column_level.md), so $`a_{\mathfrak l}(K_{\mathfrak l})\subseteq K_0`$. Write $`u=a_{\mathfrak l}(u_{\mathfrak l})u'`$. Then $`u'\in K_0`$ and its components at $`\mathfrak l`$ and $`\overline{\mathfrak l}`$ are both $`1`$, the latter by unitarity. Thus $`u'`$ commutes with every $`a_{\mathfrak l}(\delta)`$ in the Hecke sum. Left multiplication by $`u_{\mathfrak l}`$ permutes the cosets $`\delta K_{\mathfrak l}`$ in $`K_{\mathfrak l}dK_{\mathfrak l}`$. If $`u_{\mathfrak l}\delta=\delta'k`$ for the permuted representative $`\delta'`$ and $`k\in K_{\mathfrak l}`$, then for every $`g\in G`$,
```math
F(gu a_{\mathfrak l}(\delta))
=F(g a_{\mathfrak l}(\delta')a_{\mathfrak l}(k)u')
=F(g a_{\mathfrak l}(\delta')),
```
by right $`K_0`$-invariance of $`F`$. Summing over the permutation gives the same value at $`gu`$ and $`g`$, and multiplication by $`p^{A_{\mathfrak l}}`$ preserves this equality. Hence the mark operator maps columns to columns. Evaluating the sum at $`r_x`$ using (21.2) gives

```math
(T_{\mathfrak l}F)(r_x)
=p^{A_{\mathfrak l}}\sum_{b\in\mathcal G}
R_D(\gamma_{(x,b)})F(r_{o_{(x,b)}}).                  \qquad\text{(21.3)}
```

There is no stabilizer divisor or measure multiplier: the split Hecke definition is the sum over these right cosets, and the level character is $`1`$.

At $`\mathfrak l`$, (21.2) says $`j_{\mathfrak l}(v_bd)=j_{\mathfrak l}(\gamma_e)(r_{o_e})_{\mathfrak l}(u_e)_{\mathfrak l}`$. Thus the rational matrix

```math
g_e=(v_bd)^{-1}\gamma_e
```

and its inverse are integral at $`\mathfrak l`$. Equivalently $`g_e\in\mathrm{GL}_k(W)`$, and we have the rational identity $`\gamma_e=v_bdg_e`$. The reversed correspondence needed in subsection 19 is exactly

```math
e\longmapsto\bigl(o_e,g_e^{\mathsf T}\mathcal P\bigr).
                                                               \qquad\text{(21.4)}
```

We prove its injectivity, including the passage from local integrality to the column level. Suppose $`o_e=o_{e'}`$ and $`g_e^{\mathsf T}\mathcal P=g_{e'}^{\mathsf T}\mathcal P`$, with $`e=(x,b)`$ and $`e'=(x',b')`$. Put $`A=g_eg_{e'}^{-1}`$. The coset equality says $`A^{\mathsf T}\in\mathcal P`$; hence $`A`$ is upper block triangular modulo $`p`$, and $`dAd^{-1}`$ is integral invertible. The rational unitary element $`q=\gamma_e\gamma_{e'}^{-1}`$ therefore has

```math
q_{\mathfrak l}=j_{\mathfrak l}(v_b dAd^{-1}v_{b'}^{-1})
\in K_{\mathfrak l}.
```

Its conjugate-place component is integral invertible too, by unitarity. From (21.2), with $`u_{e,e'}=u_e^{-1}u_{e'}\in K_0`$, we get

```math
r_x^{-1}q_f r_{x'}=a_{\mathfrak l}(\delta_e)\,u_{e,e'}\,
a_{\mathfrak l}(\delta_{e'})^{-1}.                   \qquad\text{(21.5)}
```

Outside $`\{\mathfrak l,\overline{\mathfrak l}\}`$ the right side is $`u_{e,e'}`$. At these two places the left side is integral invertible, because $`r_x,r_{x'}`$ were chosen integral above $`p`$ and $`q`$ is integral there. Thus $`(r_x^{-1}q_fr_{x'})u_{e,e'}^{-1}`$ is supported on this pair and integral everywhere. The supported-integral containment just invoked puts it in $`K_0`$, so $`r_x^{-1}q_fr_{x'}\in K_0`$. Taking double-coset classes gives $`x=x'`$. Now $`q_f`$ belongs to $`\Gamma_f\cap r_xK_0r_x^{-1}`$, which is trivial; injectivity of the rational embedding gives $`q=1`$ and $`\gamma_e=\gamma_{e'}`$. Hence

```math
d^{-1}v_{b'}^{-1}v_bd=g_{e'}g_e^{-1}\in\mathrm{GL}_k(W).
```

By (21.1), $`v_{b'}^{-1}v_b\in\mathcal P`$, giving $`b=b'`$ and $`e=e'`$. The finite source and target of (21.4) have the same cardinality, so (21.4) is bijective. With $`h_e=g_e^{-1}`$, its coset is $`(h_e^{\mathsf T})^{-1}\mathcal P`$, exactly the orientation assumed in subsection 19.

It remains to identify every weight coordinate and scalar in (21.3). At stage zero the [determinant exponent](../definitions/grh_last_entry.md) is zero. The [column multiplicities](../definitions/grh_data_kappa.md), restricted to heights below $`|X_0|=k`$, are $`a`$ columns of height $`1`$ at a top and zero at every other height. Thus the [Schur](../definitions/grh_schur_2.md) coordinate basis at a top is identified with the degree-$`a`$ monomials in $`k`$ variables; at a nontop it is the one-dimensional degree-zero basis. This assertion needs no irreducible-representation comparison: every filling with only height-one columns has [tableau polynomial](../definitions/grh_tableau_poly.md) $`\prod_bX_b^{\beta(b)}`$, where $`\beta(b)`$ is its multiplicity of the row $`b`$, since all its minors have size $`1`$. Every degree-$`a`$ monomial occurs in this way. By [the chosen standard tableaux form a standard tableau set](grh_is_std_tableau_set_epsilon.md), applied to the finite row set of cardinality $`k`$, the [chosen standard tableau](../definitions/grh_std_tableau.md) polynomials form a basis of their span, as required by the definition of a [standard tableau set](../definitions/grh_is_std_tableau_set.md), so they contain each such monomial exactly once: duplicate monomials would contradict independence, and a missing monomial would contradict spanning. This gives the required bijection even if the chosen standard fillings are not the sorted ones. Expanding substitution in these monomials gives, with $`S_a`$ denoting the symmetric-power substitution convention of subsection 2,

```math
c^a\mathrm{Schur}(z)_{\beta,\beta'}
=S_a(cz^{\mathsf T})_{\beta',\beta}.                \qquad\text{(21.6)}
```

Indeed both sides are the coefficient of the same substituted monomial, with input $`\beta`$ and output $`\beta'`$; multiplying all substituted linear forms by $`c`$ contributes exactly $`c^a`$. For $`a=0`$ this says $`1=1`$. This proves the integral coordinate identification and, in particular, its transpose convention.

Separate the factors indexed by $`Q`$ from all other infinite places. The bijection $`t`$ identifies the first factors with the circle indexed by $`s\in\mathbb Z/N\mathbb Z`$, with monomial set $`\mathcal B`$ in subsection 2. Let $`H`$ be the tensor coordinate set of the other factors, including their degree-zero factors. We obtain $`I_D\simeq H\times\mathcal B`$ and

```math
M\simeq\mathcal N=(O^{H\times\mathcal B})^X,
\qquad \dim_{\mathbb C}\mathcal C_D=|X||H||\mathcal B|.          \qquad\text{(21.7)}
```

For each $`e`$, the weight action on the $`H`$ factor is a matrix $`U_e\in\mathrm{GL}_H(O)`$. Here are the integrality and inverse assertions explicitly. A nontop contributes degree zero, hence the identity. If $`\tau`$ is a top outside $`Q`$, the hypothesis defining $`Q`$ says that $`\mathfrak P_\tau`$ is neither $`\mathfrak l`$ nor $`\overline{\mathfrak l}`$. The place of the weight embedding $`\iota_p\circ\Phi_\tau\circ\mathrm{conj}`$ is $`\overline{\mathfrak P_\tau}`$, also outside this pair and above $`p`$. At every such place (21.2) gives $`\gamma_e=r_xu_e^{-1}r_{o_e}^{-1}`$ on local components, since the supported element is the identity there. Each factor and its inverse is integral there. For any rational scalar $`a_0`$ integral at this place, $`\Phi_\tau(\overline{a_0})\in O`$: the pullback of the valuation by $`\iota_p\Phi_\tau\mathrm{conj}`$ is equivalent to that finite-place valuation, and equivalent valuations have exactly the same unit ball. The same applies entrywise to $`\gamma_e`$ and $`\gamma_e^{-1}`$. Hence $`\Phi_\tau(\overline{\gamma_e})\in\mathrm{GL}_k(O)`$. Symmetric-power matrices and their inverses have integral entries, because their entries are polynomial expressions with integer coefficients and their inverses are obtained by substituting the inverse matrix. Equation (21.6), and then tensoring over the finitely many $`\tau`$, prove $`U_e\in\mathrm{GL}_H(O)`$. Thus no extension of an arbitrary complex automorphism is presumed to preserve $`O`$; the particular embedding is controlled by its induced place.

For the $`Q`$ factors the identity $`\gamma_e=v_b d g_e`$, together with the rational unitarity identity $`\overline{\gamma_e}=\gamma_e^{-\mathsf T}`$, gives the following two matrices before taking symmetric powers. At an even $`s`$, hypothesis 3 identifies $`\iota_s`$ with $`\Phi_{t(s)}`$ on $`W`$, and

```math
p\,\Phi_{t(s)}(\overline{\gamma_e})^{\mathsf T}
=\iota_s(g_e^{-1})\,
\mathrm{diag}(1_{r},p\,1_{k-r})\,
\iota_s(v_b^{-1}).                                  \qquad\text{(21.8)}
```

This identity follows first over the field from $`p\gamma_e^{-1}=g_e^{-1}(pd^{-1})v_b^{-1}`$, and all factors on its right lie in $`W`$, so the displayed use of $`\iota_s`$ is legitimate. At an odd $`s`$, hypothesis 3 identifies $`\iota_s`$ with $`\Phi_{t(s)}\circ\mathrm{conj}`$ on $`W`$, and

```math
\Phi_{t(s)}(\overline{\gamma_e})^{\mathsf T}
=\iota_s(g_e^{\mathsf T})\,
\mathrm{diag}(p\,1_r,1_{k-r})\,
\iota_s(v_b^{\mathsf T}).                            \qquad\text{(21.9)}
```

This is $`\iota_s(\gamma_e^{\mathsf T})`$ expanded using $`\gamma_e=v_b d g_e`$. The factors $`\rho_s(h_e)`$ and $`\rho_s(v_b^{-1})`$ are exactly the symmetric powers of the first and last matrices of (21.8) or (21.9): at an odd letter the letter matrix of $`h_e=g_e^{-1}`$ is $`\iota_s(h_e^{-\mathsf T})=\iota_s(g_e^{\mathsf T})`$. The middle diagonal matrices contribute $`p`$ precisely on the deep variables of subsection 2. Their tensor symmetric power is $`D_w^2`$, since $`w^2=p`$.

Finally hypothesis 4 gives $`p^{A_{\mathfrak l}}=\prod_{s\text{ even}}p^a`$. Distribute these factors to (21.6) at the even letters, using (21.8); at the odd letters use (21.9) and $`c=1`$. The [rational weight representation](../definitions/grh_weight_rep.md) has [Weyl matrix](../definitions/grh_weyl_rep.md) $`\bigotimes_\tau\mathrm{Schur}(\Phi_\tau(\overline{\gamma_e}))`$ because the determinant exponent is zero. Consequently (21.3), in the coordinates (21.7), is exactly

```math
(T_{\mathfrak l}F)_{x,\eta,\beta}
=\sum_{b,\eta',\beta'}(U_{(x,b)})_{\eta,\eta'}
\bigl(\rho(h_{(x,b)})D_w^2\rho(v_b^{-1})\bigr)_{\beta',\beta}
F_{o_{(x,b)},\eta',\beta'}.                          \qquad\text{(21.10)}
```

This is (19.1), with integral $`U_e`$ and bijective reversed correspondence (21.4). The bound (19.7) therefore applies to the actual lattice $`M`$ and the actual mark operator. By (19.8) and (21.7) it gives an integer $`l\ge0`$ with

```math
l\le(y+z+\kappa s)\dim_{\mathbb C}\mathcal C_D,
\qquad [M:T_{\mathfrak l}(M)+p_T^sM]\mid p_T^l.
```

All matrix entries in (21.10) are integral, so it also gives $`T_{\mathfrak l}(M)\subseteq M`$. Here $`p_T=p`$ was used throughout. This completes the proof.

## Notation audit

The plan uses the draft index-divisibility definition with its finite-family meaning throughout. The valuation-domain symbols, source and target ranks, residue spaces, local depth, excess weights, and the three constants $`C_0,c,v_0`$ are defined before use. The scalar $`a\in O`$ of subsection 1 is specialized to $`\alpha=p^{C_0}`$ in (19.4). The configured macro and notation files contain comments only. The named existing nodes have exact verified relative links. Subsection 21 uses the added prerequisite that [the induced prime ideal contains](grh_p_mem_induced_place.md) $`p`$.

## Formalization

```lean
lemma Columns.hasType_markOperator {P p} {D : Data P} [Fact p.Prime] [PadicPlace p] {Λ l N W ℓ x y z
  Q} [NeZero N] (L : D.IsMarked Λ) (a : l ∈ Λ) (hW : W = (l.valuation D.E).valuationSubring)
  (T : TwistingData N W embValRing) (hp : ¬IsUnit (T.p : embValRing)) (e : T.p = p) (t : _ ≃ Subtype
  Q) (hS : ∀ σ, Q σ ↔ σ ∈ D.tops ∧ (inducedPlace σ = l ∨ inducedPlace σ = star l)) (hc : ∀ s x,
  T.ι s x = ite (T.isEven s) (Φ (t s).1) ((Φ (t s)).comp conj) x) (hA : markExponent l = D.a * #{s
  | T.isEven s}) (big : HeckeSizes T.P T.o₀ N D.k D.a (D.ceilLogM p) ℓ x y z) s : HasType ↑T.p
  D.integralColumns s (L.markOperator ⟨l, a⟩) ((z + x * s + y) * Module.finrank ℂ D.Column) := by
```
