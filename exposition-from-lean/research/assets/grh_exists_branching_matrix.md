---
type: lemma
title: "Existence of an integral branching matrix from GL(n+1) to GL(n)"
status: draft
source:
  kind: note
depends_on: [grh_exists_smul_weyl_kernel_mul_eq_to_poly, grh_exists_int_branching_of_weyl_kernel, grh_weyl_norm_sq_le_mul_of_to_poly_eq, grh_scalar_of_commute_schur, grh_weyl_gram_pos_def, grh_weyl_gram_is_symm, grh_weyl_gram_mul_schur, grh_weyl_norm_sq_smul, grh_weyl_norm_sq_weyl_eval_perm_array, grh_nabla_combination_weyl_gram_over_mul_vec, grh_vec_mul_schur_eq_iff, grh_row_subst_weyl_kernel_perm_array, grh_eval_weyl_kernel_perm_array, grh_ext_weyl_eval, grh_schur_square_part_mul_vec, grh_schur_mul_vec_weyl_eval_of_det_exp_zero, grh_schur_map, grh_sum_coords_nabla_basis, grh_to_poly_weyl_eval, grh_weyl_norm_sq_nonneg]
uses_definitions: [grh_weyl_index_fam, grh_weyl_rep, grh_block_scalar, grh_diagram_weight, grh_weyl_norm_sq, grh_spans_branching_maps, grh_row_pos, grh_perm_array, grh_weyl_eval, grh_weyl_kernel, grh_to_poly, grh_nabla_combination, grh_nabla_basis, grh_weyl_gram, grh_weyl_gram_over, grh_schur_2, grh_nabla_fam, grh_square_part, grh_row_subst, grh_det_pow_2, grh_is_std_tableau_set]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_branching_matrix"
  module: "Lib.GLn.Branching.Branching"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/Branching/Branching.lean"
  lines: "230-276"
---

## Statement

Let $`\Phi`$ be a finite set. For each $`\tau\in\Phi`$ let $`n_\tau`$ and $`N_\tau`$ be finite sets with a bijection $`\iota_\tau\colon n_\tau\sqcup\{*\}\to N_\tau`$, and put $`r_\tau=|n_\tau|`$, so that $`|N_\tau|=r_\tau+1`$. For a family of row sets $`m`$ and column multiplicities $`\lambda\colon\Phi\to(\mathbb N\to\mathbb N)`$, write $`I_{m,\lambda}`$ for the [Weyl index set](../definitions/grh_weyl_index_fam.md), $`\rho^m_{\lambda,d}`$ for the [determinant-twisted Weyl representation](../definitions/grh_weyl_rep.md) with determinant exponents $`d\colon\Phi\to\mathbb Z`$, and $`\|\cdot\|^2_{G_{m,\lambda}}`$ for the [Weyl squared norm](../definitions/grh_weyl_norm_sq.md) on $`\mathbb C^{I_{m,\lambda}}`$. Write $`\mathrm{diag}(g_\tau,s_\tau)`$ for the [block diagonal matrix with a scalar block](../definitions/grh_block_scalar.md), reindexed along $`\iota_\tau`$.

Let $`\kappa,\gamma,\kappa',\kappa_0\colon\Phi\to(\mathbb N\to\mathbb N)`$, $`q\in\mathbb N`$ and $`e,e_0\colon\Phi\to\mathbb Z`$. Assume that $`\gamma+\kappa'=\kappa`$, and that for every $`\tau`$: $`\kappa_0(\tau,h)=\kappa'(\tau,h)+\gamma(\tau,h+1)`$ for every $`0< h< r_\tau`$; $`\kappa'(\tau,i)=0`$ for every $`i< q`$; and $`e_0(\tau)=e(\tau)+\kappa'(\tau,r_\tau)`$. Put $`d_\tau=\lambda_{|N|,\gamma}(\tau,0)=\sum_{0< h\le r_\tau}\gamma(\tau,h)`$, the [diagram weight](../definitions/grh_diagram_weight.md) at $`(\tau,0)`$.

Then there is an integer matrix $`B`$ with rows indexed by $`I_{n,\kappa_0}`$ and columns indexed by $`I_{N,\kappa}`$, with image $`B_R`$ in a ring $`R`$, such that:

1. for every field $`R`$ of characteristic zero, every $`g\in\prod_\tau\mathrm{GL}(n_\tau,R)`$, every $`s\in(R^\times)^\Phi`$ and every $`x\in\prod_\tau\mathrm{GL}(N_\tau,R)`$ whose underlying matrix at each $`\tau`$ is $`\mathrm{diag}(g_\tau,s_\tau)`$,

   $`\displaystyle B_R\,\rho^N_{\kappa,e}(x)=\left(\prod_{\tau\in\Phi}s_\tau^{\,d_\tau+e(\tau)}\right)\rho^n_{\kappa_0,e_0}(g)\,B_R;`$

2. for every $`L\in\mathbb N`$ with $`\sum_{\tau\in\Phi}\sum_{q\le h< r_\tau}h\,\kappa_0(\tau,h)\le L`$ and every $`\xi\in\mathbb C^{I_{N,\kappa}}`$, one has $`\|B_{\mathbb C}\xi\|^2_{G_{n,\kappa_0}}\le (L^L)^6\,\|\xi\|^2_{G_{N,\kappa}}`$, with $`0^0=1`$;

3. $`B_{\mathbb C}`$ [spans the branching maps](../definitions/grh_spans_branching_maps.md) for $`\iota,e_0,e`$: every complex matrix $`T`$ with $`T\rho^N_{\kappa,e}(x)=\rho^n_{\kappa_0,e_0}(g)T`$ for all unitary $`g`$ and $`x`$ with underlying matrices $`\mathrm{diag}(g_\tau,1)`$ is a complex multiple of $`B_{\mathbb C}`$.

## Proof

The proof follows the Lean proof of `exists_branching_matrix` (Lib/GLn/Branching/Branching.lean:230-276). An integral identity between Weyl kernels supplies $`B`$ and its equivariance. Schur's lemma for the unitary group makes $`B`$ a multiple of a partial isometry, which gives the norm bound. A cyclic vector for the lower triangular matrices, together with the Zariski density of the unitary group, gives the spanning property.

**Notation.** Let $`p_\tau=\mathrm{num}_\tau`$ be the [fixed numbering of rows](../definitions/grh_row_pos.md) of $`n_\tau`$. For a family of bijections $`e`$, $`\delta_e`$ is its [indicator array](../definitions/grh_perm_array.md). For a row family $`m`$, multiplicities $`\mu`$ and an array $`y`$, write $`b^{m,\mu}(y)`$ for the [Weyl evaluation vector](../definitions/grh_weyl_eval.md), $`b_i=b_i^{R,m,\mu}`$ for the [blockwise products of tableau minors](../definitions/grh_nabla_basis.md), $`\mathbf b^{R,m,\mu}(\xi)=\sum_i\xi_ib_i`$ for their [linear combination](../definitions/grh_nabla_combination.md), $`\mathrm{poly}_\mu`$ for the [map from Weyl coordinates to polynomials](../definitions/grh_to_poly.md), $`G_{m,\mu}`$ for the [Weyl Gram matrix](../definitions/grh_weyl_gram.md) (over $`\mathbb C`$, the [Gram matrix over a ring](../definitions/grh_weyl_gram_over.md)), $`S_\mu`$ for the [Schur matrix](../definitions/grh_schur_2.md), and $`K^{m,\mu}_y=f^+_\mu(y^{\mathsf T}X)`$ for the [Weyl kernel](../definitions/grh_weyl_kernel.md). Vectors are columns; $`{}^{\mathsf T}`$ is the transpose and $`{}^*`$ the conjugate transpose. Since $`\kappa=\gamma+\kappa'`$, we have $`I_{N,\kappa}=I_{N,\gamma+\kappa'}`$ and $`S_\kappa=S_{\gamma+\kappa'}`$.

Put $`u_0=b^{n,\kappa_0}(\delta_p)\in\mathbb C^{I_{n,\kappa_0}}`$, $`G_0=G_{n,\kappa_0}`$, $`G=G_{N,\kappa}`$ and $`x_0=G_0u_0`$. For a family $`g`$ of complex $`n_\tau\times n_\tau`$ matrices, put

```math
S(g)=S_\kappa\bigl((\mathrm{diag}(g_\tau,1))_\tau\bigr),\qquad U(g)=S_{\kappa_0}(g),\qquad \delta(g)=\prod_{\tau\in\Phi}\det(g_\tau)^{\kappa'(\tau,r_\tau)}.
```

The matrices $`G`$ and $`G_0`$ have integer entries and are symmetric ([symmetry of the Weyl Gram matrix](grh_weyl_gram_is_symm.md)), hence real symmetric. They are also positive definite ([positive definiteness of the Weyl Gram matrix](grh_weyl_gram_pos_def.md)). So $`\langle\xi,\xi'\rangle_G=\xi^*G\xi'`$ is an inner product, and $`\|\xi\|^2_G=\xi^*G\xi\ge0`$ is real: the real part in the [Weyl squared norm](../definitions/grh_weyl_norm_sq.md) is the whole value. The same holds for $`G_0`$. In particular both matrices are invertible.

We first prove five auxiliary claims, all short facts used only here.

*Claim 1 (kernel polynomial of an evaluation vector).* For every commutative ring $`R`$, row family $`m`$, multiplicities $`\mu`$ and array $`y`$ over $`R`$: $`\mathrm{poly}_\mu(b^{m,\mu}(y))=K^{m,\mu}_y`$.

*Proof.* Let $`\mathcal A=\mathbb Z[U_{s,c}]`$ and let $`\mathcal K=f^+_\mu(U^{\mathsf T}X)\in\mathcal A[X]`$ be the universal kernel used in the definition of the Gram matrix. (i) $`\mathcal K`$ lies in the module $`\nabla_{\mathcal A,m,\mu}`$ of [Borel semi-invariants](../definitions/grh_nabla_fam.md) in the variables $`X`$. Indeed, the substitution $`X_\tau\mapsto X_\tau\beta_\tau`$ with $`\beta_\tau`$ upper triangular replaces the leading $`h\times h`$ block of $`U_\tau^{\mathsf T}X_\tau`$ by that block times $`(\beta_\tau)_{< h,< h}`$, because $`(X\beta)_{\cdot,j}=\sum_{k\le j}X_{\cdot,k}\beta_{k,j}`$. So each leading minor gets the factor $`\prod_{k< h}\beta_{\tau,k,k}`$, and the total factor is $`\prod_{(\tau,k)}\beta_{\tau,k,k}^{\ell(\tau,k)}`$ with $`\ell(\tau,k)=\sum_{k< h<|m_\tau|}\mu(\tau,h)`$. (ii) By the [coordinate expansion of Borel semi-invariants](grh_sum_coords_nabla_basis.md) over $`\mathcal A`$, $`\mathcal K=\sum_ic_i\,b_i(X)`$ with $`c_i=s_{\mathcal A}(\mathcal K)(i)\in\mathcal A`$. (iii) The swap $`U\leftrightarrow X`$ fixes $`\mathcal K`$, since $`X_\tau^{\mathsf T}U_\tau=(U_\tau^{\mathsf T}X_\tau)^{\mathsf T}`$ and a leading minor of a matrix equals that of its transpose. So $`\mathcal K`$ is also Borel semi-invariant of weight $`\ell`$ in $`U`$. Thus $`\sum_ic_i(U\beta)b_i(X)=\sum_i\bigl(\prod\beta_{\tau,k,k}^{\ell(\tau,k)}\bigr)c_i(U)b_i(X)`$. The $`b_i`$ are linearly independent over every commutative coefficient ring (the chosen sets are [standard tableau sets](../definitions/grh_is_std_tableau_set.md)), here over $`\mathbb Z[\beta][U]`$. So each $`c_i`$ lies in $`\nabla_{\mathbb Z,m,\mu}`$ in the variables $`U`$. (iv) A second application of the coordinate expansion, over $`\mathbb Z`$, gives $`c_i=\sum_js_{\mathbb Z}(c_i)(j)\,b_j(U)=\sum_j(G_{m,\mu})_{ij}b_j(U)`$, by the definition of the Gram matrix. (v) Specializing $`U\mapsto y`$ along $`\mathbb Z\to R`$ gives $`K^{m,\mu}_y=\sum_i(G_{m,\mu}b^{m,\mu}(y))_ib_i=\mathrm{poly}_\mu(b^{m,\mu}(y))`$. $`\square`$

*Claim 2 (Schur translates of an evaluation vector at a permutation array span).* Let $`m`$ be a row family, $`\mu`$ multiplicities, $`e_\tau\colon m_\tau\to\{0,\ldots,|m_\tau|-1\}`$ bijections, and $`\Lambda\colon\mathbb C^{I_{m,\mu}}\to\mathbb C^J`$ linear with $`J`$ finite. If $`\Lambda\bigl(S_\mu(h)\,b^{m,\mu}(\delta_e)\bigr)=0`$ for every family $`h`$ of invertible complex matrices, then $`\Lambda=0`$.

*Proof.* Let $`y`$ be an array with $`\Delta^{\mathbf 1}_m(y)\ne0`$, where $`\Delta^{\mathbf 1}_m`$ is the [product of block determinants](../definitions/grh_det_pow_2.md) with all exponents $`1`$. The [square part](../definitions/grh_square_part.md) $`y^\square_\tau(b,a)=y((\tau,b),e_\tau(a))`$ is obtained from the matrix of $`\Delta^{\mathbf 1}_m`$ at $`\tau`$ by reindexing rows and columns along bijections. So $`\det y^\square_\tau=\pm`$ the $`\tau`$-factor of $`\Delta^{\mathbf 1}_m(y)`$, which is nonzero, and $`y^\square`$ is invertible. By [the Schur matrix of the square part](grh_schur_square_part_mul_vec.md), $`b^{m,\mu}(y)=S_\mu(y^\square)b^{m,\mu}(\delta_e)`$, so $`\Lambda(b^{m,\mu}(y))=0`$. Then [Weyl evaluations with nonzero determinant product determine linear maps](grh_ext_weyl_eval.md) (over $`\mathbb C`$, entry set $`\mathbb C`$, exponents $`\mathbf 1`$, compared with the zero map) gives $`\Lambda=0`$. $`\square`$

*Claim 3 (Zariski density of unitary tuples).* Let $`P`$ be a complex polynomial in the entries of a family $`Z=(Z_\tau)_\tau`$ of complex $`n_\tau\times n_\tau`$ matrices. If $`P(g)=0`$ whenever $`g_\tau^*g_\tau=1`$ for all $`\tau`$, then $`P=0`$.

*Proof.* Put $`F(Z)=P\bigl((\exp Z_\tau)_\tau\bigr)`$, an entire function of the entries of $`Z`$. If every $`Z_\tau`$ is skew-Hermitian, every $`\exp Z_\tau`$ is unitary, so $`F`$ vanishes on the real subspace $`\mathfrak u`$ of skew-Hermitian families. Every complex matrix is $`M=X+iY`$ with $`X=(M-M^*)/2`$ and $`Y=(M+M^*)/(2i)`$ both skew-Hermitian. Also $`\mathfrak u\cap i\mathfrak u=0`$, since a matrix that is both Hermitian and skew-Hermitian is zero. So a real basis of $`\mathfrak u`$ is a complex basis of the whole matrix space, and in the corresponding complex coordinates $`w`$, $`\mathfrak u`$ is the real points $`w\in\mathbb R^d`$. An entire function vanishing on $`\mathbb R^d`$ vanishes identically: its complex partial derivatives at $`0`$ equal the real ones along $`\mathbb R^d`$, which all vanish, and an entire function is the sum of its Taylor series. Hence $`F=0`$, that is, $`P`$ vanishes on $`\exp`$ of every family. Since $`\exp(\log M)=M`$ for $`\|M-1\|<1`$, with $`\log M=\sum_{k\ge1}(-1)^{k+1}(M-1)^k/k`$, the polynomial $`P`$ vanishes on a neighbourhood of the identity family. A polynomial vanishing on a nonempty open set is zero, because its Taylor coefficients at an interior point vanish. $`\square`$

*Claim 4 (polynomial dependence).* For every complex matrix $`T`$ with rows indexed by $`I_{n,\kappa_0}`$ and columns by $`I_{N,\kappa}`$, each entry of $`TS(g)-\delta(g)U(g)T`$ is $`P(g)`$ for one complex polynomial $`P`$ in the entries of $`g`$, the same for all families $`g`$.

*Proof.* Let $`\mathfrak A=\mathbb C[t_{\tau,a,b}]`$ and let $`\mathfrak g_\tau=(t_{\tau,a,b})_{a,b\in n_\tau}`$ be the generic family. Evaluation $`\varphi_g\colon\mathfrak A\to\mathbb C`$ at $`g`$ sends $`\mathrm{diag}(\mathfrak g_\tau,1)`$ to $`\mathrm{diag}(g_\tau,1)`$ and $`\det\mathfrak g_\tau`$ to $`\det g_\tau`$. By [Schur matrices commute with extension of coefficients](grh_schur_map.md) (with equal row families, so the rank hypotheses hold), $`S(g)=\varphi_g\bigl(S^{\mathfrak A}_\kappa(\mathrm{diag}(\mathfrak g,1))\bigr)`$ and $`U(g)=\varphi_g\bigl(S^{\mathfrak A}_{\kappa_0}(\mathfrak g)\bigr)`$ entrywise. So the entries of $`TS(g)-\delta(g)U(g)T`$ are $`\varphi_g`$ of fixed elements of $`\mathfrak A`$. $`\square`$

*Claim 5 (a cyclic vector for the lower triangular block matrices).* Let $`E=E^{\top}`$, $`E_\tau\colon N_\tau\to\{0,\ldots,r_\tau\}`$, be the bijection with $`E_\tau(\iota_\tau(*))=r_\tau`$ and $`E_\tau(\iota_\tau(a))=p_\tau(a)`$. Let $`u_\tau`$ be the $`N_\tau\times N_\tau`$ matrix with $`u_\tau(a,c)=1`$ if $`a=\iota_\tau(*)`$ or $`a=c`$, and $`u_\tau(a,c)=0`$ otherwise. Put $`v=S_\kappa(u)\,b^{N,\kappa}(\delta_E)`$. Call a family $`g`$ of complex $`n_\tau\times n_\tau`$ matrices *$`p`$-lower triangular* if $`g_\tau(b,a)=0`$ whenever $`p_\tau(b)< p_\tau(a)`$. If $`\nu\in\mathbb C^{I_{N,\kappa}}`$ satisfies $`\nu^{\mathsf T}S(g)v=0`$ for every $`p`$-lower triangular $`g`$, then $`\nu=0`$.

*Proof.* (a) By [the Schur action on Weyl evaluations with vanishing determinant exponents](grh_schur_mul_vec_weyl_eval_of_det_exp_zero.md), applied with both row families equal to $`N`$ (so the rank hypotheses hold and the Schur determinant exponent vanishes), $`S_\kappa(M)b^{N,\kappa}(y)=b^{N,\kappa}(My)`$ for every family $`M`$ of $`N_\tau\times N_\tau`$ matrices and every array $`y`$, where $`(My)((\tau,b),q)=\sum_aM_\tau(b,a)y((\tau,a),q)`$. Put $`F_\nu(M)=\nu^{\mathsf T}b^{N,\kappa}(M\delta_E)`$, a polynomial in the entries of $`M`$. Then $`v=b^{N,\kappa}(u\delta_E)`$ and $`\nu^{\mathsf T}S(g)v=F_\nu(\mathrm{diag}(g,1)\,u)`$.

(b) Call $`\beta`$ *$`E`$-upper* if $`\beta_\tau(a,c)=0`$ whenever $`E_\tau(a)>E_\tau(c)`$. For such $`\beta`$ put $`t_\tau(k,q)=\beta_\tau(E_\tau^{-1}k,E_\tau^{-1}q)`$ for $`k,q\le r_\tau`$, an upper triangular matrix. For $`q\le r_\tau`$ we have $`(\beta\delta_E)((\tau,a),q)=\beta_\tau(a,E_\tau^{-1}q)=\sum_{k\le q}\delta_E((\tau,a),k)\,t_\tau(k,q)`$. Hence, for $`h\le r_\tau`$, the first $`h`$ columns of $`M\beta\delta_E`$ in block $`\tau`$ are the first $`h`$ columns of $`M\delta_E`$ times the upper triangular matrix $`(t_\tau)_{< h,< h}`$. Every factor of $`b_i`$ is an $`h\times h`$ minor in the columns $`0,\ldots,h-1`$ of one block, with $`h<|N_\tau|=r_\tau+1`$. So
```math
b_i(M\beta\delta_E)=\theta(\beta)\,b_i(M\delta_E),\qquad \theta(\beta)=\prod_{\tau}\prod_{h\le r_\tau}\Bigl(\prod_{k< h}t_\tau(k,k)\Bigr)^{\kappa(\tau,h)},
```
and $`F_\nu(M\beta)=\theta(\beta)F_\nu(M)`$. By (a) and the hypothesis, $`F_\nu(\mathrm{diag}(g,1)u\beta)=0`$ for every $`p`$-lower triangular $`g`$ and every $`E`$-upper $`\beta`$.

(c) Fix $`\tau`$ and list $`N_\tau`$ in the order of $`E_\tau`$: position $`k< r_\tau`$ is $`\iota_\tau(p_\tau^{-1}k)`$ and position $`r_\tau`$ is $`\iota_\tau(*)`$. In these coordinates we have $`\mathrm{diag}(g_\tau,1)=\begin{pmatrix}\tilde g&0\\0&1\end{pmatrix}`$ with $`\tilde g(k,l)=g_\tau(p_\tau^{-1}k,p_\tau^{-1}l)`$, and $`g`$ is $`p`$-lower triangular exactly when every $`\tilde g`$ is lower triangular. Also $`u_\tau=\begin{pmatrix}1&0\\ \mathbb 1^{\mathsf T}&1\end{pmatrix}`$ with $`\mathbb 1`$ the all-ones column, and $`\beta_\tau`$ is $`E`$-upper exactly when $`\beta_\tau=\begin{pmatrix}\beta_{11}&\beta_{12}\\0&\beta_{22}\end{pmatrix}`$ with $`\beta_{11}`$ upper triangular. Then
```math
\mathrm{diag}(g_\tau,1)\,u_\tau\,\beta_\tau=\begin{pmatrix}\tilde g\beta_{11}&\tilde g\beta_{12}\\ \mathbb 1^{\mathsf T}\beta_{11}&\mathbb 1^{\mathsf T}\beta_{12}+\beta_{22}\end{pmatrix}.
```
Let $`\Omega_\tau`$ be the set of $`M_\tau=\begin{pmatrix}A&x\\y^{\mathsf T}&z\end{pmatrix}`$ such that all leading principal minors of $`A`$ are nonzero and all entries of $`w=U_0^{-\mathsf T}y`$ are nonzero. Here, since all leading principal minors of $`A`$ are nonzero, Gaussian elimination without row exchanges gives a factorization $`A=L_0U_0`$ with $`L_0`$ unit lower triangular and $`U_0`$ upper triangular and invertible. The entries of $`L_0`$ and $`U_0`$ are rational functions of $`A`$ whose denominators are products of these minors. So $`w`$ depends continuously on $`M_\tau`$ on the open set where the minors are nonzero, and $`\Omega_\tau`$ is open. It contains $`\begin{pmatrix}1&0\\ \mathbb 1^{\mathsf T}&0\end{pmatrix}`$, where $`L_0=U_0=1`$ and $`w=\mathbb 1`$. For $`M_\tau\in\Omega_\tau`$ let $`D=\mathrm{diag}(w)`$ and take $`\tilde g=L_0D^{-1}`$, $`\beta_{11}=DU_0`$, $`\beta_{12}=\tilde g^{-1}x`$ and $`\beta_{22}=z-\mathbb 1^{\mathsf T}\beta_{12}`$. Then $`\tilde g\beta_{11}=A`$, $`\mathbb 1^{\mathsf T}\beta_{11}=w^{\mathsf T}U_0=(U_0^{\mathsf T}w)^{\mathsf T}=y^{\mathsf T}`$, $`\tilde g\beta_{12}=x`$ and $`\mathbb 1^{\mathsf T}\beta_{12}+\beta_{22}=z`$. So $`M_\tau=\mathrm{diag}(g_\tau,1)u_\tau\beta_\tau`$. (If $`r_\tau=0`$, then $`\Omega_\tau`$ is all $`1\times1`$ matrices and $`M_\tau=u_\tau\cdot(z)`$.) By (b), $`F_\nu`$ vanishes on the nonempty open set $`\prod_\tau\Omega_\tau`$, so $`F_\nu`$ is the zero polynomial.

(d) For every family $`h`$ of invertible matrices, (a) gives $`\nu^{\mathsf T}S_\kappa(h)b^{N,\kappa}(\delta_E)=F_\nu(h)=0`$. Claim 2, with $`m=N`$, $`\mu=\kappa`$, $`e=E`$ and $`\Lambda=\nu^{\mathsf T}`$, gives $`\nu=0`$. $`\square`$

**Step 1: the integral data.** Let $`f_\tau(a)=p_\tau(a)-1`$ if $`p_\tau(a)>0`$ and $`f_\tau(a)=r_\tau-1`$ if $`p_\tau(a)=0`$. This is a bijection onto $`\{0,\ldots,r_\tau-1\}`$ with $`p_\tau(a)\le f_\tau(a)+1`$. Put $`\gamma^+(\tau,h)=\gamma(\tau,h+1)`$. The hypotheses give $`\kappa'(\tau,i)=0`$ for $`i< q`$ and $`\kappa_0(\tau,h)=\kappa'(\tau,h)+\gamma^+(\tau,h)`$ for $`0< h< r_\tau`$. So [the bounded integral multiplier for a product of two Weyl kernels](grh_exists_smul_weyl_kernel_mul_eq_to_poly.md), applied with $`\gamma^+`$ in place of $`\gamma`$, gives an integer $`c>0`$ and $`\eta\colon I_{n,\kappa_0}\to\mathbb Z`$ such that
```math
c\,K^{n,\gamma^+}_{\delta_f}K^{n,\kappa'}_{\delta_p}=\mathrm{poly}_{\kappa_0}(\eta),\qquad c\le(L^L)^3\ \text{whenever}\ \sum_\tau\sum_{q\le h< r_\tau}h\,\kappa_0(\tau,h)\le L.
```
[The integral branching matrix from an integral Weyl kernel identity](grh_exists_int_branching_of_weyl_kernel.md) then gives an integer matrix $`B`$ with rows $`I_{n,\kappa_0}`$ and columns $`I_{N,\gamma+\kappa'}=I_{N,\kappa}`$ with the following two properties. First,
```math
\mathbf b^{\mathbb C,N,\kappa}(A^{\mathsf T}x_0)=c\,H,\qquad H=K^{N,\gamma}_{\delta_{E^0}}K^{N,\kappa'}_{\delta_{E^\top}},\qquad A:=B_{\mathbb C},\qquad\text{(I)}
```
where $`E^0`$ numbers the added row $`0`$ and the row $`\iota_\tau(a)`$ by $`p_\tau(a)+1`$, and $`E^\top=E`$ is as in Claim 5. Second, for every field $`R`$ of characteristic zero, every family $`g`$ of square matrices and every $`s\colon\Phi\to R`$,
```math
B_RS_\kappa\bigl(\mathrm{diag}(g,s)\bigr)=\Bigl(\prod_\tau s_\tau^{d_\tau}\det(g_\tau)^{\kappa'(\tau,r_\tau)}\Bigr)S_{\kappa_0}(g)B_R,\qquad d_\tau=\lambda_{|N|,\gamma}(\tau,0).\qquad\text{(II)}
```
We take this $`B`$.

**Step 2: conclusion 1.** Let $`R`$, $`g`$, $`s`$ and $`x`$ be as in conclusion 1. Reindexing rows and columns along the same bijection $`\iota_\tau`$ does not change determinants, so $`\det x_\tau=\det\mathrm{diag}(g_\tau,s_\tau)=\det(g_\tau)\,s_\tau`$. By the definition of the [Weyl representation](../definitions/grh_weyl_rep.md) and (II),
```math
B_R\rho^N_{\kappa,e}(x)=\prod_\tau(\det g_\tau\, s_\tau)^{e(\tau)}\cdot\prod_\tau s_\tau^{d_\tau}\det(g_\tau)^{\kappa'(\tau,r_\tau)}\,S_{\kappa_0}(g)B_R=\Bigl(\prod_\tau s_\tau^{d_\tau+e(\tau)}\Bigr)\prod_\tau\det(g_\tau)^{e_0(\tau)}S_{\kappa_0}(g)B_R ,
```
using $`e_0(\tau)=e(\tau)+\kappa'(\tau,r_\tau)`$ and the exponent laws in the unit group $`R^\times`$. The last expression is $`\bigl(\prod_\tau s_\tau^{d_\tau+e(\tau)}\bigr)\rho^n_{\kappa_0,e_0}(g)B_R`$.

**Step 3: the adjoint intertwines.** By (II) over $`\mathbb C`$ with $`s=1`$,
```math
A\,S(g)=\delta(g)\,U(g)\,A\qquad\text{for every family }g\text{ of complex square matrices.}\qquad\text{(III)}
```
Put $`C=G^{-1}A^{\mathsf T}G_0`$. Since $`A`$, $`G`$ and $`G_0`$ are real and $`G,G_0`$ are symmetric, $`C^*=G_0AG^{-1}`$. Apply (III) to $`g^{\mathsf T}=(g_\tau^{\mathsf T})_\tau`$ and transpose, using $`\mathrm{diag}(g_\tau^{\mathsf T},1)=\mathrm{diag}(g_\tau,1)^{\mathsf T}`$ and $`\delta(g^{\mathsf T})=\delta(g)`$:
```math
S_\kappa\bigl(\mathrm{diag}(g,1)^{\mathsf T}\bigr)^{\mathsf T}A^{\mathsf T}=\delta(g)\,A^{\mathsf T}\,S_{\kappa_0}(g^{\mathsf T})^{\mathsf T}.
```
By [adjointness of Schur matrices for the Weyl Gram form](grh_weyl_gram_mul_schur.md), $`S_\kappa(\mathrm{diag}(g,1)^{\mathsf T})^{\mathsf T}=GS(g)G^{-1}`$ and $`S_{\kappa_0}(g^{\mathsf T})^{\mathsf T}=G_0U(g)G_0^{-1}`$. Multiplying by $`G^{-1}`$ on the left and by $`G_0`$ on the right gives
```math
S(g)\,C=\delta(g)\,C\,U(g)\qquad\text{for every family }g.\qquad\text{(IV)}
```

**Step 4: Schur's lemma and the norm of $`A`$.** For unitary $`g`$ we have $`\delta(g)\ne0`$, and by (III) and (IV),
```math
\delta(g)\,(AC)\,U(g)=A\,S(g)\,C=\delta(g)\,U(g)\,(AC).
```
So $`AC`$ commutes with $`U(g)`$ for all unitary families $`g`$. By [Schur's lemma for tuples of unitary matrices](grh_scalar_of_commute_schur.md), $`AC=\vartheta\cdot1`$ for some $`\vartheta\in\mathbb C`$. For every $`z\in\mathbb C^{I_{n,\kappa_0}}`$,
```math
\|Cz\|^2_G=z^*C^*GCz=z^*G_0AG^{-1}GCz=\vartheta\,z^*G_0z=\vartheta\,\|z\|^2_{G_0}.
```
By [the Weyl evaluation at a permutation array has squared Gram norm one](grh_weyl_norm_sq_weyl_eval_perm_array.md), $`\|u_0\|^2_{G_0}=1`$. So $`\vartheta=\|Cu_0\|^2_G`$ is real and nonnegative. Now let $`\xi\in\mathbb C^{I_{N,\kappa}}`$. Then $`\langle CA\xi,\xi\rangle_G=\xi^*A^{\mathsf T}G_0AG^{-1}G\xi=\|A\xi\|^2_{G_0}`$ and $`\|CA\xi\|^2_G=\vartheta\|A\xi\|^2_{G_0}`$. The Cauchy–Schwarz inequality for the inner product $`\langle\cdot,\cdot\rangle_G`$ gives
```math
\|A\xi\|^4_{G_0}\le\vartheta\,\|A\xi\|^2_{G_0}\,\|\xi\|^2_G .
```
If $`\|A\xi\|^2_{G_0}>0`$, divide by it; otherwise the next inequality holds trivially. So $`\|A\xi\|^2_{G_0}\le\vartheta\|\xi\|^2_G`$.

**Step 5: $`\vartheta\le c^2`$ and conclusion 2.** By [the Gram formula for the polynomial map](grh_nabla_combination_weyl_gram_over_mul_vec.md) and (I),
```math
\mathrm{poly}_{\kappa}(Cu_0)=\mathbf b^{\mathbb C,N,\kappa}(GCu_0)=\mathbf b^{\mathbb C,N,\kappa}(A^{\mathsf T}G_0u_0)=\mathbf b^{\mathbb C,N,\kappa}(A^{\mathsf T}x_0)=c\,H.
```
By Claim 1, $`H=\mathrm{poly}_\gamma(b^{N,\gamma}(\delta_{E^0}))\cdot\mathrm{poly}_{\kappa'}(b^{N,\kappa'}(\delta_{E^\top}))`$. So, with $`\kappa=\gamma+\kappa'`$,
```math
\mathrm{poly}_{\gamma+\kappa'}(Cu_0)=\mathrm{poly}_\gamma\bigl(c\,b^{N,\gamma}(\delta_{E^0})\bigr)\cdot\mathrm{poly}_{\kappa'}\bigl(b^{N,\kappa'}(\delta_{E^\top})\bigr).
```
By [submultiplicativity of the Weyl squared norm](grh_weyl_norm_sq_le_mul_of_to_poly_eq.md), [scaling of the Weyl squared norm](grh_weyl_norm_sq_smul.md), and the norm-one property of evaluations at the permutation arrays $`\delta_{E^0},\delta_{E^\top}`$ (both $`E^0_\tau,E^\top_\tau`$ are bijections onto $`\{0,\ldots,|N_\tau|-1\}`$),
```math
\vartheta=\|Cu_0\|^2_G\le|c|^2\,\|b^{N,\gamma}(\delta_{E^0})\|^2\,\|b^{N,\kappa'}(\delta_{E^\top})\|^2=c^2 .
```
If $`\sum_\tau\sum_{q\le h< r_\tau}h\kappa_0(\tau,h)\le L`$, then $`0< c\le(L^L)^3`$, so $`c^2\le((L^L)^3)^2=(L^L)^6`$. With Step 4, $`\|B_{\mathbb C}\xi\|^2_{G_{n,\kappa_0}}\le(L^L)^6\|\xi\|^2_{G_{N,\kappa}}`$.

**Step 6: a functional that is injective on intertwiners.** Let $`\mathcal D`$ be the complex vector space of matrices $`F`$ (rows $`I_{n,\kappa_0}`$, columns $`I_{N,\kappa}`$) with $`FS(g)=\delta(g)U(g)F`$ for every family $`g`$ of complex square matrices. Let $`v`$ be the vector of Claim 5. We show: if $`F\in\mathcal D`$ and $`x_0^{\mathsf T}Fv=0`$, then $`F=0`$.

First, for every $`p`$-lower triangular $`g`$, $`x_0^{\mathsf T}U(g)=\chi(g)x_0^{\mathsf T}`$ with $`\chi(g)=\prod_\tau\prod_{a\in n_\tau}g_\tau(a,a)^{\lambda_{r,\kappa_0}(\tau,p_\tau(a))}`$. Indeed, by [the Schur multiplication criterion](grh_vec_mul_schur_eq_iff.md) with both row families equal to $`n`$ (Schur determinant exponent $`0`$, determinant factor $`1`$), this identity is equivalent to $`\mathbf b^{\mathbb C,n,\kappa_0}(x_0)(gY)=\chi(g)\,\mathbf b^{\mathbb C,n,\kappa_0}(x_0)`$, where $`f\mapsto f(gY)`$ is the [row substitution](../definitions/grh_row_subst.md). Now $`\mathbf b(x_0)=\mathbf b(G_0u_0)=\mathrm{poly}_{\kappa_0}(u_0)=K^{n,\kappa_0}_{\delta_p}`$, by the Gram formula and Claim 1. The required identity is then [the triangular row substitution on a Weyl kernel at a permutation array](grh_row_subst_weyl_kernel_perm_array.md) with $`e=p`$; its hypothesis, $`g_\tau^{\mathsf T}(a,b)=0`$ whenever $`p_\tau(b)< p_\tau(a)`$, is $`p`$-lower triangularity.

Hence, for $`p`$-lower triangular $`g`$,
```math
(x_0^{\mathsf T}F)\,S(g)\,v=\delta(g)\,x_0^{\mathsf T}U(g)Fv=\delta(g)\chi(g)\,x_0^{\mathsf T}Fv=0,
```
and Claim 5 with $`\nu=F^{\mathsf T}x_0`$ gives $`x_0^{\mathsf T}F=0`$. Now let $`g`$ be a family of invertible matrices. From $`F\in\mathcal D`$ at $`g^{\mathsf T}`$ we get $`\delta(g)\,x_0^{\mathsf T}U(g^{\mathsf T})F=x_0^{\mathsf T}FS(g^{\mathsf T})=0`$, and $`\delta(g)\ne0`$. Transposing and using $`U(g^{\mathsf T})^{\mathsf T}G_0=G_0U(g)`$ (adjointness of Schur matrices) and $`x_0=G_0u_0`$ gives $`F^{\mathsf T}G_0U(g)u_0=0`$. Claim 2, with $`m=n`$, $`\mu=\kappa_0`$, $`e=p`$ and $`\Lambda=F^{\mathsf T}G_0`$, gives $`F^{\mathsf T}G_0=0`$. Since $`G_0`$ is invertible, $`F=0`$.

**Step 7: conclusion 3.** First, $`A\in\mathcal D`$ by (III). Next, $`A\ne0`$: each factor of $`H`$ is a nonzero polynomial, since it evaluates to $`1`$ at its own permutation array ([the Weyl kernel evaluates to one on its defining permutation array](grh_eval_weyl_kernel_perm_array.md)). The complex polynomial ring is a domain and $`c\ne0`$, so $`cH\ne0`$, and by (I) $`A^{\mathsf T}x_0\ne0`$. By Step 6, $`x_0^{\mathsf T}Av\ne0`$.

Let $`T`$ satisfy the hypothesis in the definition of [spanning the branching maps](../definitions/grh_spans_branching_maps.md). Let $`g`$ be a unitary family, and let $`x`$ be as in that hypothesis, with underlying matrices $`\mathrm{diag}(g_\tau,1)`$. Then $`\det x_\tau=\det g_\tau\ne0`$, and
```math
\rho^N_{\kappa,e}(x)=\prod_\tau\det(g_\tau)^{e(\tau)}S(g),\qquad\rho^n_{\kappa_0,e_0}(g)=\prod_\tau\det(g_\tau)^{e(\tau)}\,\delta(g)\,U(g).
```
Cancelling $`\prod_\tau\det(g_\tau)^{e(\tau)}`$ gives $`TS(g)=\delta(g)U(g)T`$ for every unitary family $`g`$. By Claim 4, each entry of $`TS(g)-\delta(g)U(g)T`$ is a polynomial in $`g`$ vanishing on all unitary families, so by Claim 3 it vanishes for every family $`g`$. Thus $`T\in\mathcal D`$. Put $`a=(x_0^{\mathsf T}Tv)/(x_0^{\mathsf T}Av)`$. Then $`T-aA\in\mathcal D`$ and $`x_0^{\mathsf T}(T-aA)v=0`$, so Step 6 gives $`T=aA=aB_{\mathbb C}`$. This proves conclusion 3. $`\blacksquare`$

## Formalization

```lean
lemma exists_branching_matrix κ₀ q (e e₀ : Φ → ℤ) (k : γ + κ' = κ) (h₀ : ∀ τ,
  ∀ h ∈ Ioo 0 (rankAt n τ), κ₀ τ h = κ' τ h + γ τ (h + 1)) (hq : ∀ τ, ∀ i < q, κ' τ i = 0) (h₁ :
  ∀ τ, e₀ τ = e τ + κ' τ (rankAt n τ)) : ∃ br : Matrix (WeylIndexFam n κ₀) (WeylIndexFam N κ) ℤ,
  (∀ R [Field R] [CharZero R] g (s : Φ → Rˣ) x, (∀ τ, (x τ).1 = blockScalar ι
  (g · |>.1) (s · |>.1) τ) → br.map (@Int.cast R _) * weylRep κ e x = (∏ τ,
  s τ ^ (diagramWeight (rankAt N) γ (τ, 0) + e τ)) • (weylRep κ₀ e₀ g * br.map (@Int.cast R _))) ∧
  (∀ L, ∑ τ, ∑ h ∈ Ico q (rankAt n τ), h * κ₀ τ h ≤ L → ∀ ξ, weylNormSq (br.map (↑) *ᵥ ξ) ≤
  ((L ^ L) ^ 3) ^ 2 * weylNormSq ξ) ∧ SpansBranchingMaps ι e₀ e (br.map (↑)) :=
```
