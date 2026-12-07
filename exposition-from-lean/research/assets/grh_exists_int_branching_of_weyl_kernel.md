---
type: lemma
title: "An integral branching matrix from an integral Weyl kernel identity"
status: draft
source:
  kind: note
depends_on: [grh_gap_to_poly_schur, grh_fits_ranks_refl, grh_schur_det_exp_self, grh_map_nabla_basis, grh_sum_coords_nabla_basis, grh_is_std_tableau_set_epsilon, grh_eval_to_poly, grh_weyl_gram_is_symm, grh_schur_mul_vec_weyl_eval_of_det_exp_zero, grh_ext_weyl_eval, grh_fock_pairing_to_poly_nabla_basis]
uses_definitions: [grh_weyl_index_fam, grh_row_pos, grh_perm_array, grh_weyl_kernel, grh_to_poly, grh_nabla_combination, grh_weyl_gram_over, grh_weyl_eval, grh_schur_2, grh_block_scalar, grh_diagram_weight, grh_highest_poly, grh_weyl_gram, grh_nabla_basis, grh_row_subst, grh_det_pow_2, grh_square_part, grh_nabla_fam, grh_nabla_2, grh_borel_mul, grh_is_std_tableau_set, grh_tableau_poly, grh_std_tableau, grh_minor_2, grh_rank_at, grh_hook_number, grh_fits_ranks, grh_schur_det_exp, lib_fischer_pairing]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "PolyRep.exists_int_branching_of_weylKernel"
  module: "Lib.GLn.Branching.Branching"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/Branching/Branching.lean"
  lines: "172-222"
---

## Statement

Let $`\Phi`$ be a finite set. For each $`\tau\in\Phi`$ let $`n_\tau`$ and $`N_\tau`$ be finite sets with a bijection $`\iota_\tau\colon n_\tau\sqcup\{*\}\to N_\tau`$, and put $`r_\tau=|n_\tau|`$, so that $`|N_\tau|=r_\tau+1`$. Let $`p_\tau=\mathrm{num}_\tau\colon n_\tau\to\{0,\ldots,r_\tau-1\}`$ be the [fixed numbering of rows](../definitions/grh_row_pos.md). Define two further bijections:

- $`f_\tau\colon n_\tau\to\{0,\ldots,r_\tau-1\}`$, $`f_\tau(a)=p_\tau(a)-1`$ if $`p_\tau(a)>0`$ and $`f_\tau(a)=r_\tau-1`$ if $`p_\tau(a)=0`$ (the inverse cyclic rotation applied to $`p_\tau`$);
- $`E^0_\tau,E^{\top}_\tau\colon N_\tau\to\{0,\ldots,r_\tau\}`$, with $`E^0_\tau(\iota_\tau(*))=0`$ and $`E^0_\tau(\iota_\tau(a))=p_\tau(a)+1`$, and with $`E^{\top}_\tau(\iota_\tau(*))=r_\tau`$ and $`E^{\top}_\tau(\iota_\tau(a))=p_\tau(a)`$, for $`a\in n_\tau`$.

For a row family $`m`$, multiplicities $`\mu\colon\Phi\to(\mathbb N\to\mathbb N)`$, a commutative ring $`R`$ and an array $`y`$, write $`I_{m,\mu}`$ for the [Weyl index set](../definitions/grh_weyl_index_fam.md), $`\delta_e`$ for the [indicator array](../definitions/grh_perm_array.md) of a family of bijections $`e`$, $`f^+_\mu(y^{\mathsf T}X)`$ for the [Weyl kernel](../definitions/grh_weyl_kernel.md), $`b^{m,\mu}(y)`$ for the [Weyl evaluation vector](../definitions/grh_weyl_eval.md), $`\mathbf b^{R,m,\mu}`$ for the [linear combination of the indexed products of minors](../definitions/grh_nabla_combination.md), $`G_{m,\mu}`$ for the [Weyl Gram matrix](../definitions/grh_weyl_gram_over.md) over $`R`$, $`\mathrm{poly}_\mu`$ for the [map from Weyl coordinates to polynomials](../definitions/grh_to_poly.md), $`S_\mu(z)`$ for the [Schur matrix](../definitions/grh_schur_2.md), $`\mathrm{diag}(g_\tau,s_\tau)`$ for the [block diagonal matrix with a scalar block](../definitions/grh_block_scalar.md) reindexed along $`\iota_\tau`$, and $`\lambda_{|N|,\gamma}`$ for the [diagram weight](../definitions/grh_diagram_weight.md).

Let $`\kappa_0,\gamma,\kappa'\colon\Phi\to(\mathbb N\to\mathbb N)`$, put $`\gamma^+(\tau,h)=\gamma(\tau,h+1)`$, and let $`c\in\mathbb Z`$ and $`\eta\colon I_{n,\kappa_0}\to\mathbb Z`$ satisfy, in the integer polynomial ring on the rows of $`n`$,

```math
c\,f^+_{\gamma^+}(\delta_f^{\mathsf T}X)\,f^+_{\kappa'}(\delta_p^{\mathsf T}X)=\mathrm{poly}_{\kappa_0}(\eta).
```

Put $`H=f^+_{\gamma}(\delta_{E^0}^{\mathsf T}X)\,f^+_{\kappa'}(\delta_{E^{\top}}^{\mathsf T}X)`$, a complex polynomial on the rows of $`N`$, and $`x_0=G_{n,\kappa_0}\,b^{n,\kappa_0}(\delta_p)\in\mathbb C^{I_{n,\kappa_0}}`$. Then there is an integer matrix $`B`$ with rows indexed by $`I_{n,\kappa_0}`$ and columns indexed by $`I_{N,\gamma+\kappa'}`$, with entrywise image $`B_R`$ in a ring $`R`$, such that:

1. $`\mathbf b^{\mathbb C,N,\gamma+\kappa'}\bigl(B_{\mathbb C}^{\mathsf T}x_0\bigr)=c\,H`$;
2. for every field $`R`$ of characteristic zero, every family $`g=(g_\tau)_\tau`$ of $`n_\tau\times n_\tau`$ matrices over $`R`$ (not necessarily invertible) and every $`s\colon\Phi\to R`$,

```math
B_R\,S_{\gamma+\kappa'}\bigl((\mathrm{diag}(g_\tau,s_\tau))_\tau\bigr)=\left(\prod_{\tau\in\Phi}s_\tau^{\lambda_{|N|,\gamma}(\tau,0)}\det(g_\tau)^{\kappa'(\tau,r_\tau)}\right)S_{\kappa_0}(g)\,B_R .
```

## Proof

Throughout, empty sums are $`0`$, and empty products and determinants of $`0\times0`$ matrices are $`1`$. Commutative rings are unital, and ring homomorphisms preserve $`1`$.

**Step 0 (notation).** Write $`q_\tau=p_\tau^{-1}\colon\{0,\ldots,r_\tau-1\}\to n_\tau`$ for the inverse of the [fixed numbering](../definitions/grh_row_pos.md), and abbreviate $`\iota_\tau(*)`$ as $`\iota*`$ and $`\iota_\tau(q_\tau(i))`$ as $`\iota q(i)`$ when $`\tau`$ is clear. Since $`|N_\tau|=r_\tau+1`$, the [diagram weight](../definitions/grh_diagram_weight.md) gives

```math
\ell_\tau:=\lambda_{|N|,\gamma}(\tau,0)=\sum_{h=1}^{r_\tau}\gamma(\tau,h),\qquad \lambda:=\lambda_{|N|,\gamma+\kappa'},\qquad \lambda(\tau,i)=\sum_{i< h\le r_\tau}\bigl(\gamma(\tau,h)+\kappa'(\tau,h)\bigr).
```

Put $`d_\tau=\kappa'(\tau,r_\tau)`$ and $`\Delta(g)=\prod_\tau\det(g_\tau)^{d_\tau}`$ for a family $`g`$ of $`n_\tau\times n_\tau`$ matrices.

For a commutative ring $`A`$, let $`P^n_A=A[X_{(\tau,a),j}]`$ and $`P^N_A=A[Y_{(\tau,c),j}]`$ be the polynomial rings on the rows of $`n`$ and of $`N`$ (columns $`j\in\mathbb N`$). Let $`\mathbf X`$ and $`\mathbf Y`$ denote the generic arrays of these variables. For an array $`x`$ on the rows of $`n`$ with values in a commutative ring and a tuple $`(a_0,\ldots,a_{h-1})`$ of elements of $`n_\tau`$, write

```math
[a_0,\ldots,a_{h-1}](x)=\det\bigl(x((\tau,a_s),t)\bigr)_{0\le s,t< h}
```

for the minor on these rows and the first $`h`$ columns; the same notation is used for rows of $`N`$. For a polynomial $`P`$ and an array $`x`$, $`P(x)`$ is the evaluation. For a family $`g`$ of $`n_\tau\times n_\tau`$ matrices over $`A`$ and $`P\in P^n_A`$, $`P(g^{\mathsf T}\mathbf X)`$ is the [row substitution](../definitions/grh_row_subst.md) by $`(g_\tau^{\mathsf T})_\tau`$, which sends $`X_{(\tau,b),j}`$ to $`\sum_{a}g_\tau(a,b)X_{(\tau,a),j}`$. Equivalently, it evaluates $`P`$ at the array $`g^{\mathsf T}\mathbf X`$ with these entries.

Let $`D_A=\Delta^d_n\in P^n_A`$ be the [product of powers of block determinants](../definitions/grh_det_pow_2.md). Its fixed enumeration is $`q_\tau`$, so $`D_A=\prod_\tau[q_\tau(0),\ldots,q_\tau(r_\tau-1)](\mathbf X)^{d_\tau}`$. Define the $`A`$-linear map

```math
L_A\colon A^{I_{n,\kappa_0}}\to P^n_A,\qquad L_A(\theta)=\mathrm{poly}_{\kappa_0}(\theta)\,D_A .
```

**Step 1 (explicit forms and change of coefficients).** Let $`m`$ be a row family with $`R_\tau=|m_\tau|`$, let $`e_\tau\colon m_\tau\to\{0,\ldots,R_\tau-1\}`$ be bijections, and let $`\mu\colon\Phi\to(\mathbb N\to\mathbb N)`$. In the [Weyl kernel](../definitions/grh_weyl_kernel.md) at the [indicator array](../definitions/grh_perm_array.md) $`\delta_e`$, the substituted entry is $`(\delta_{e,\tau}^{\mathsf T}\mathbf X_\tau)_{i,j}=\sum_a\delta_e((\tau,a),i)X_{(\tau,a),j}=X_{(\tau,e_\tau^{-1}(i)),j}`$ for $`i< R_\tau`$. Hence

```math
f^+_\mu(\delta_e^{\mathsf T}\mathbf X)=\prod_\tau\prod_{h< R_\tau}[e_\tau^{-1}(0),\ldots,e_\tau^{-1}(h-1)](\mathbf X)^{\mu(\tau,h)} .
```

From the definitions of $`f`$, $`E^0`$ and $`E^\top`$ in the statement:
- $`(E^0_\tau)^{-1}(0)=\iota*`$ and $`(E^0_\tau)^{-1}(i)=\iota q(i-1)`$ for $`1\le i\le r_\tau`$;
- $`(E^\top_\tau)^{-1}(i)=\iota q(i)`$ for $`i< r_\tau`$;
- $`f_\tau^{-1}(i)=q_\tau(i+1)`$ for $`i\le r_\tau-2`$.

On $`N`$ the heights are $`h\le r_\tau`$. On $`n`$ they are $`h\le r_\tau-1`$, so $`f^{-1}_\tau`$ is only used at $`i\le r_\tau-2`$. Dropping the height-$`0`$ factors, which equal $`1`$, we get:

```math
H=F(\mathbf Y),\qquad F(u):=\prod_{\tau}\prod_{h=1}^{r_\tau}[\iota*,\iota q(0),\ldots,\iota q(h-2)](u)^{\gamma(\tau,h)}\,[\iota q(0),\ldots,\iota q(h-1)](u)^{\kappa'(\tau,h)},
\qquad\text{(1.1)}
```

```math
Q:=f^+_{\gamma^+}(\delta_f^{\mathsf T}\mathbf X)\,f^+_{\kappa'}(\delta_p^{\mathsf T}\mathbf X)=\prod_\tau\prod_{h=1}^{r_\tau-1}[q(1),\ldots,q(h)](\mathbf X)^{\gamma(\tau,h+1)}\,[q(0),\ldots,q(h-1)](\mathbf X)^{\kappa'(\tau,h)} .
\qquad\text{(1.2)}
```

Here $`F(u)`$ makes sense for every array $`u`$ on the rows of $`N`$ over any commutative ring, and is given by a polynomial with integer coefficients.

For an array $`x`$ on the rows of $`n`$, let $`x^\square_\tau`$ be its [square part](../definitions/grh_square_part.md) for the numbering $`p`$, $`x^\square_\tau(b,a)=x((\tau,b),p_\tau(a))`$. Let $`z(x)=(\mathrm{diag}((x^\square_\tau)^{\mathsf T},1))_\tau`$ be the [block diagonal matrix with a scalar block](../definitions/grh_block_scalar.md) reindexed along $`\iota_\tau`$. For an array $`u`$ on the rows of $`N`$, let $`z(x)u`$ be the array with $`(z(x)u)((\tau,c),j)=\sum_{c'}z(x)_\tau(c,c')u((\tau,c'),j)`$, that is,

```math
(z(x)u)((\tau,\iota a),j)=\sum_{b\in n_\tau}x((\tau,b),p_\tau(a))\,u((\tau,\iota b),j),\qquad (z(x)u)((\tau,\iota*),j)=u((\tau,\iota*),j).
```

Define $`K_A(x,u)=F(z(x)u)`$. For $`x=\mathbf X`$ this is an element $`K_A(\mathbf X,u)\in P^n_A`$; for both arrays generic, $`K(\mathbf X,\mathbf Y)\in\mathbb Z[\mathbf X,\mathbf Y]`$.

(1.3) *Change of coefficients.* Let $`\varphi\colon A\to A'`$ be a ring homomorphism, extended to polynomials. Then $`\varphi(L_A(\theta))=L_{A'}(\varphi\circ\theta)`$: the Gram matrix $`G_{n,\kappa_0}`$ is an integer matrix, $`\varphi(b_i^{A})=b_i^{A'}`$ by [change of coefficients for the tableau basis](../assets/grh_map_nabla_basis.md), and $`D_A`$ has integer coefficients. Likewise $`\varphi(K_A(x,u))=K_{A'}(\varphi x,\varphi u)`$, because $`F`$ has integer coefficients. The same holds for any ring homomorphism out of a polynomial ring that evaluates variables, since such a map is a coefficient map followed by an evaluation.

**Step 2 (equivariance of $`L`$).** *Claim.* Let $`S`$ be an integral domain of characteristic zero, $`g`$ a family of $`n_\tau\times n_\tau`$ matrices over $`S`$, and $`\theta\in S^{I_{n,\kappa_0}}`$. Then

```math
L_S\bigl(\Delta(g)\,S_{\kappa_0}(g)\theta\bigr)=L_S(\theta)(g^{\mathsf T}\mathbf X).
```

*Proof.* The family $`n`$ [fits itself](../assets/grh_fits_ranks_refl.md), and the [Schur determinant exponent](../assets/grh_schur_det_exp_self.md) of $`(n,n)`$ vanishes, so the determinant factor $`\Delta^0_n`$ is $`1`$. The result on [the polynomial of a Schur-transformed vector](../assets/grh_gap_to_poly_schur.md), with $`n'=n`$ and $`z=g`$, gives $`\mathrm{poly}_{\kappa_0}(S_{\kappa_0}(g)\theta)=\mathrm{poly}_{\kappa_0}(\theta)(g^{\mathsf T}\mathbf X)`$.

Under the row substitution, the matrix $`(X_{(\tau,q(s)),t})_{s,t< r_\tau}`$ becomes $`\bigl(\sum_{s'}g_\tau(q(s'),q(s))X_{(\tau,q(s')),t}\bigr)_{s,t}=\hat g_\tau^{\mathsf T}M_\tau`$. Here $`\hat g_\tau(s',s)=g_\tau(q(s'),q(s))`$ and $`M_\tau(s',t)=X_{(\tau,q(s')),t}`$. Since $`\det\hat g_\tau=\det g_\tau`$ (simultaneous reindexing of rows and columns), we get $`D_S(g^{\mathsf T}\mathbf X)=\Delta(g)D_S`$. The row substitution is a ring homomorphism, so $`L_S(\theta)(g^{\mathsf T}\mathbf X)=\mathrm{poly}_{\kappa_0}(S_{\kappa_0}(g)\theta)\Delta(g)D_S=L_S(\Delta(g)S_{\kappa_0}(g)\theta)`$ by linearity. $`\square`$

**Step 3 (Borel law and scaling of the added row).** Let $`A`$ be a commutative ring, $`u`$ an array on the rows of $`N`$ over $`A`$, and $`\beta\colon\Phi\times\mathbb N\times\mathbb N\to A`$. Put $`(u\beta)((\tau,c),j)=\sum_{i\le j}u((\tau,c),i)\,\beta(\tau,i,j)`$; this is the [row-coloured Borel product](../definitions/grh_borel_mul.md) for the colouring $`(\tau,c)\mapsto\tau`$.

(3a) For rows $`c_0,\ldots,c_{h-1}`$ of $`N_\tau`$, $`[c_0,\ldots,c_{h-1}](u\beta)=[c_0,\ldots,c_{h-1}](u)\prod_{i< h}\beta(\tau,i,i)`$. Indeed, the matrix has entries $`\sum_{i\le t}u((\tau,c_s),i)\beta(\tau,i,t)`$ for $`s,t< h`$. Only $`i< h`$ occur, so the matrix is $`U_hB_h`$ with $`U_h=(u((\tau,c_s),i))_{s,i< h}`$ and $`B_h(i,t)=\beta(\tau,i,t)`$ for $`i\le t`$, $`0`$ otherwise. The matrix $`B_h`$ is upper triangular, so $`\det(U_hB_h)=\det U_h\prod_{i< h}\beta(\tau,i,i)`$.

(3b) By (1.1) and (3a), every factor of $`F`$ of height $`h`$ in block $`\tau`$ is multiplied by $`\prod_{i< h}\beta(\tau,i,i)`$, raised to $`\gamma(\tau,h)`$ or $`\kappa'(\tau,h)`$. The total exponent of $`\beta(\tau,i,i)`$ is $`\sum_{i< h\le r_\tau}(\gamma+\kappa')(\tau,h)=\lambda(\tau,i)`$, and $`\lambda(\tau,i)=0`$ for $`i\ge r_\tau`$. Hence $`F(u\beta)=\bigl(\prod_{(\tau,i)}\beta(\tau,i,i)^{\lambda(\tau,i)}\bigr)F(u)`$, a finite product.

(3c) Row operations commute with column operations: both $`z(x)(u\beta)`$ and $`(z(x)u)\beta`$ have entry $`\sum_{c'}\sum_{i\le j}z(x)_\tau(c,c')u((\tau,c'),i)\beta(\tau,i,j)`$ at $`((\tau,c),j)`$. Hence for every array $`x`$ on the rows of $`n`$ over $`A`$,

```math
K_A(x,u\beta)=\Bigl(\prod_{(\tau,i)}\beta(\tau,i,i)^{\lambda(\tau,i)}\Bigr)K_A(x,u).
\qquad\text{(3.1)}
```

(3d) Apply (3.1) over $`A=\mathbb Z[\mathbf X][\beta][\mathbf Y]`$, with $`x=\mathbf X`$, $`u=\mathbf Y`$ and $`\beta`$ independent variables. This is exactly the defining identity of the [module of Borel semi-invariants](../definitions/grh_nabla_2.md) of weight $`\lambda`$. Hence $`K(\mathbf X,\mathbf Y)`$, and with it $`cK(\mathbf X,\mathbf Y)`$, lies in $`\nabla_{\mathbb Z[\mathbf X],N,\gamma+\kappa'}`$ ([notation](../definitions/grh_nabla_fam.md)) as a polynomial in $`\mathbf Y`$ over $`\mathbb Z[\mathbf X]`$.

(3e) For $`s\colon\Phi\to A`$, let $`u^s`$ be $`u`$ with each row $`(\tau,\iota*)`$ multiplied by $`s_\tau`$. In (1.1), each $`\gamma`$-factor of height $`h\ge1`$ contains the row $`\iota*`$ exactly once and is linear in it. The $`\kappa'`$-factors do not contain it. Hence $`F(u^s)=\bigl(\prod_\tau s_\tau^{\ell_\tau}\bigr)F(u)`$.

**Step 4 (an added row with a single entry).** *Claim.* Let $`T`$ be an integral domain of characteristic zero, and let $`u`$ be an array on the rows of $`N`$ over $`T`$ with $`u((\tau,\iota*),j)=0`$ for all $`\tau`$ and $`j\ge1`$. Put $`a_\tau=u((\tau,\iota*),0)`$, let $`U_\tau`$ be the $`n_\tau\times n_\tau`$ matrix $`U_\tau(b,a)=u((\tau,\iota b),p_\tau(a))`$, and let $`\eta_T`$ be the image of $`\eta`$ in $`T`$. Then

```math
c\,K_T(\mathbf X,u)=L_T(\theta_u),\qquad \theta_u=\Bigl(\prod_\tau a_\tau^{\ell_\tau}\Bigr)\Delta(U)\,S_{\kappa_0}(U)\,\eta_T .
```

*Proof.* Let $`w=z(\mathbf X)u`$, an array over $`P^n_T`$. Its row $`(\tau,\iota*)`$ is $`(a_\tau,0,0,\ldots)`$, and $`w((\tau,\iota a),j)=\sum_bX_{(\tau,b),p(a)}u((\tau,\iota b),j)`$. Let $`z'`$ be the array on the rows of $`n`$ over $`P^n_T`$ with

```math
z'((\tau,a'),i)=\sum_{b}u((\tau,\iota b),p(a'))X_{(\tau,b),i}=\sum_bU_\tau(b,a')X_{(\tau,b),i},
```

so that $`P(z')=P(U^{\mathsf T}\mathbf X)`$ for $`P\in P^n_T`$.

(i) For $`1\le h\le r_\tau`$, $`[\iota q(0),\ldots,\iota q(h-1)](w)=[q(0),\ldots,q(h-1)](z')`$. The $`(s,t)`$ entry of the first matrix is $`w((\tau,\iota q(s)),t)=\sum_bX_{(\tau,b),s}u((\tau,\iota b),t)`$. The $`(t,s)`$ entry of the second is $`z'((\tau,q(t)),s)=\sum_bu((\tau,\iota b),t)X_{(\tau,b),s}`$. So the matrices are transposes of each other.

(ii) For $`1\le h\le r_\tau`$, $`[\iota*,\iota q(0),\ldots,\iota q(h-2)](w)=a_\tau\,[q(1),\ldots,q(h-1)](z')`$. The first row of the left matrix is $`(a_\tau,0,\ldots,0)`$. Laplace expansion along it gives $`a_\tau\det\bigl(w((\tau,\iota q(s)),t+1)\bigr)_{s,t< h-1}`$, with entries $`\sum_bX_{(\tau,b),s}u((\tau,\iota b),t+1)`$. The $`(t,s)`$ entry of the right matrix is $`z'((\tau,q(t+1)),s)=\sum_bu((\tau,\iota b),t+1)X_{(\tau,b),s}`$, which is the transpose. For $`h=1`$ both minors are empty and the identity reads $`w((\tau,\iota*),0)=a_\tau`$.

Insert (i) and (ii) into (1.1). In the $`\gamma`$-factors, shift $`h\mapsto h+1`$. The $`\kappa'`$-factor of height $`h=r_\tau`$ is $`[q(0),\ldots,q(r_\tau-1)](z')^{d_\tau}`$. Comparing with (1.2) and with $`D_T`$ gives

```math
K_T(\mathbf X,u)=F(w)=\Bigl(\prod_\tau a_\tau^{\ell_\tau}\Bigr)Q(z')\,D_T(z').
```

When $`r_\tau=0`$, block $`\tau`$ contributes no factors on either side. Now apply to the hypothesis the ring homomorphism $`\mathbb Z[\mathbf X]\to P^n_T`$, $`P\mapsto P(z')`$, which is the coefficient map followed by the row substitution by $`U^{\mathsf T}`$. By (1.3) this gives $`cQ(z')=\mathrm{poly}_{\kappa_0}(\eta_T)(U^{\mathsf T}\mathbf X)`$, and also $`D_T(z')=D_T(U^{\mathsf T}\mathbf X)`$. Since the row substitution is multiplicative,

```math
c\,K_T(\mathbf X,u)=\Bigl(\prod_\tau a_\tau^{\ell_\tau}\Bigr)L_T(\eta_T)(U^{\mathsf T}\mathbf X)=\Bigl(\prod_\tau a_\tau^{\ell_\tau}\Bigr)L_T\bigl(\Delta(U)S_{\kappa_0}(U)\eta_T\bigr)=L_T(\theta_u)
```

by Step 2 applied over $`T`$. $`\square`$

**Step 5 (the $`\mathbf Y`$-coefficients of $`cK`$ lie in the image of $`L_{\mathbb Z}`$).** Let $`\mathcal A=\{L_{\mathbb Z}(v):v\in\mathbb Z^{I_{n,\kappa_0}}\}`$, an additive subgroup of $`\mathbb Z[\mathbf X]`$. *Claim.* Write $`cK(\mathbf X,\mathbf Y)=\sum_\alpha k_\alpha\mathbf Y^\alpha`$ with $`k_\alpha\in\mathbb Z[\mathbf X]`$. Then every $`k_\alpha`$ lies in $`\mathcal A`$.

*Proof.* Let $`T=\mathbb Z[\mathbf Y]`$, an integral domain of characteristic zero, and $`t_\tau=Y_{(\tau,\iota*),0}`$. Define $`\bar U\colon\Phi\times\mathbb N\times\mathbb N\to T`$ by:
- $`\bar U(\tau,j,j)=t_\tau`$ for all $`j`$;
- $`\bar U(\tau,0,j)=-Y_{(\tau,\iota*),j}`$ for $`j\ge1`$;
- $`\bar U(\tau,i,j)=0`$ in all other cases.

The array $`u=\mathbf Y\bar U`$ of Step 3 satisfies $`u((\tau,\iota*),0)=t_\tau^2`$. For $`j\ge1`$, $`u((\tau,\iota*),j)=t_\tau(-Y_{(\tau,\iota*),j})+Y_{(\tau,\iota*),j}t_\tau=0`$, because the terms with $`0< i< j`$ vanish. By (3.1) over $`\mathbb Z[\mathbf X,\mathbf Y]`$,

```math
K(\mathbf X,u)=\mathbf Y^\mu K(\mathbf X,\mathbf Y),\qquad \mathbf Y^\mu=\prod_\tau t_\tau^{m_\tau},\quad m_\tau=\sum_i\lambda(\tau,i).
```

By Step 4 over $`T`$, there is $`\theta\in T^{I_{n,\kappa_0}}`$ with $`c\mathbf Y^\mu K(\mathbf X,\mathbf Y)=L_T(\theta)`$. Write $`\theta=\sum_\alpha\mathbf Y^\alpha\theta_\alpha`$, a finite sum with $`\theta_\alpha\in\mathbb Z^{I_{n,\kappa_0}}`$. By linearity and (1.3), $`L_T(\theta)=\sum_\alpha\mathbf Y^\alpha L_{\mathbb Z}(\theta_\alpha)`$ in $`\mathbb Z[\mathbf X][\mathbf Y]`$. Comparing the coefficients of $`\mathbf Y^{\alpha+\mu}`$ gives $`k_\alpha=L_{\mathbb Z}(\theta_{\alpha+\mu})\in\mathcal A`$. $`\square`$

**Step 6 (linear independence over every ring).** *Claim.* For every commutative ring $`R'`$, the family $`(b_j^{R',N,\gamma+\kappa'})_{j\in I_{N,\gamma+\kappa'}}`$ of [blockwise products of tableau minors](../definitions/grh_nabla_basis.md) is linearly independent over $`R'`$.

*Proof.* Fix $`\tau`$. By [the chosen tableaux form a standard tableau set](../assets/grh_is_std_tableau_set_epsilon.md), condition 1 of the definition of a [standard tableau set](../definitions/grh_is_std_tableau_set.md) holds for $`(N_\tau,|N_\tau|,(\gamma+\kappa')(\tau,\cdot))`$. So the [tableau polynomials](../definitions/grh_tableau_poly.md) $`\Delta_T`$ of the chosen fillings $`T`$ are linearly independent over every commutative ring. Renaming $`Y_{c,b}\mapsto Y_{(\tau,c),b}`$ is an injective algebra homomorphism, so the block-$`\tau`$ factors $`v^\tau_T`$ of the $`b_j`$ are also linearly independent over every commutative ring, and they involve only variables of block $`\tau`$. Moreover $`b_j=\prod_\tau v^\tau_{j_\tau}`$ and $`I_{N,\gamma+\kappa'}=\prod_\tau\mathcal T^{\mathrm{std}}_\tau`$.

Enumerate $`\Phi=\{\tau_1,\ldots,\tau_k\}`$, and let $`A_{k'}`$ be the polynomial ring over $`R'`$ in the variables of blocks $`\tau_1,\ldots,\tau_{k'}`$. We show by induction on $`k'`$ that the products over the first $`k'`$ blocks are linearly independent over every $`R'`$. For $`k'=0`$ the family is $`\{1\}`$. For the step, write $`A_{k'}=A_{k'-1}[\text{variables of block }\tau_{k'}]`$. Suppose $`\sum_{i,T}c_{i,T}\,u_iv^{\tau_{k'}}_T=0`$, with $`u_i`$ the products over the first $`k'-1`$ blocks. Then $`\sum_T\bigl(\sum_ic_{i,T}u_i\bigr)v^{\tau_{k'}}_T=0`$ with coefficients in $`A_{k'-1}`$. The $`v^{\tau_{k'}}_T`$ are linearly independent over the ring $`A_{k'-1}`$, so $`\sum_ic_{i,T}u_i=0`$ for every $`T`$, and the induction hypothesis gives $`c_{i,T}=0`$. $`\square`$

**Step 7 (the matrix $`B`$).** By (3d) and the result on the [coordinate expansion of Borel semi-invariants](../assets/grh_sum_coords_nabla_basis.md) over the ring $`\mathbb Z[\mathbf X]`$, there are $`p_j\in\mathbb Z[\mathbf X]`$ with $`cK(\mathbf X,\mathbf Y)=\sum_jp_j\,b_j(\mathbf Y)`$; here $`b_j^{\mathbb Z[\mathbf X]}`$ is the image of $`b_j^{\mathbb Z}`$ by [change of coefficients](../assets/grh_map_nabla_basis.md). Write $`b_j^{\mathbb Z}=\sum_\delta c_{j\delta}\mathbf Y^\delta`$ with $`c_{j\delta}\in\mathbb Z`$. The coefficient of $`\mathbf Y^\delta`$ in $`cK`$ is $`\sum_jc_{j\delta}p_j`$, which lies in $`\mathcal A`$ by Step 5.

*Claim: $`p_j\in\mathcal A`$ for every $`j`$.* Let $`\mathcal Q=\mathbb Z[\mathbf X]/\mathcal A`$, an abelian group. Let $`R'=\mathbb Z\oplus\mathcal Q`$ with multiplication $`(m,q)(m',q')=(mm',mq'+m'q)`$, a commutative ring with $`1=(1,0)`$. In $`P^N_{R'}`$, the coefficient of $`\mathbf Y^\delta`$ in $`\sum_j(0,[p_j])\,b_j^{R'}`$ is

```math
\sum_j(0,[p_j])(c_{j\delta},0)=\Bigl(0,\Bigl[\sum_jc_{j\delta}p_j\Bigr]\Bigr)=0 .
```

So $`\sum_j(0,[p_j])b^{R'}_j=0`$, and Step 6 gives $`(0,[p_j])=0`$, that is, $`p_j\in\mathcal A`$. $`\square`$

Choose $`v_j\in\mathbb Z^{I_{n,\kappa_0}}`$ with $`L_{\mathbb Z}(v_j)=p_j`$, and let $`B`$ be the integer matrix with rows indexed by $`I_{n,\kappa_0}`$, columns indexed by $`I_{N,\gamma+\kappa'}`$, and $`B_{ij}=v_j(i)`$. *Claim.* For every commutative ring $`T`$ and every array $`y`$ on the rows of $`N`$ over $`T`$,

```math
L_T\bigl(B_T\,b^{N,\gamma+\kappa'}(y)\bigr)=c\,K_T(\mathbf X,y)\quad\text{in }P^n_T .
\qquad\text{(7.1)}
```

*Proof.* Over $`\mathbb Z[\mathbf Y]`$, $`B\,b(\mathbf Y)=\sum_jb_j(\mathbf Y)v_j`$. The map $`L_{\mathbb Z[\mathbf Y]}`$ is $`\mathbb Z[\mathbf Y]`$-linear, and by (1.3) $`L_{\mathbb Z[\mathbf Y]}(v_j)=L_{\mathbb Z}(v_j)=p_j`$. Hence $`L_{\mathbb Z[\mathbf Y]}(B\,b(\mathbf Y))=\sum_jp_jb_j(\mathbf Y)=cK(\mathbf X,\mathbf Y)`$ in $`\mathbb Z[\mathbf X,\mathbf Y]`$. Now apply the ring homomorphism $`\mathbb Z[\mathbf X,\mathbf Y]\to P^n_T`$ with $`\mathbf X\mapsto\mathbf X`$ and $`\mathbf Y\mapsto y`$. By (1.3) it sends $`b(\mathbf Y)`$ to $`b(y)`$, $`B`$ to $`B_T`$, $`L`$ to $`L_T`$, and $`K(\mathbf X,\mathbf Y)`$ to $`K_T(\mathbf X,y)`$. $`\square`$

**Step 8 (conclusion 1).** Take $`T=P^N_{\mathbb C}`$ and $`y=\mathbf Y`$ in (7.1), so $`\xi:=B_{\mathbb C}\,b(\mathbf Y)\in T^{I_{n,\kappa_0}}`$ has $`\xi_i=\sum_jB_{ij}b_j^{\mathbb C}`$. Evaluate both sides of (7.1) at $`\mathbf X=\delta_p`$, a ring homomorphism $`P^n_T\to T`$. The square part of $`\delta_p`$ is $`\delta_p((\tau,b),p(a))=[p(b)=p(a)]=[a=b]`$, the identity. Hence $`D_T(\delta_p)=1`$, $`z(\delta_p)`$ is the identity family, and $`K_T(\delta_p,\mathbf Y)=F(\mathbf Y)=H`$ by (1.1). By [evaluation of a Weyl polynomial](../assets/grh_eval_to_poly.md) over $`T`$ and the [symmetry of the Gram matrix](../assets/grh_weyl_gram_is_symm.md),

```math
\mathrm{poly}_{\kappa_0}(\xi)(\delta_p)=b^{n,\kappa_0}(\delta_p)^{\mathsf T}G_{n,\kappa_0}\xi=\bigl(G_{n,\kappa_0}b^{n,\kappa_0}(\delta_p)\bigr)^{\mathsf T}B_{\mathbb C}\,b(\mathbf Y)=\sum_j\bigl(B_{\mathbb C}^{\mathsf T}x_0\bigr)_j\,b_j^{\mathbb C}=\mathbf b^{\mathbb C,N,\gamma+\kappa'}\bigl(B_{\mathbb C}^{\mathsf T}x_0\bigr).
```

So (7.1) evaluated at $`\delta_p`$ reads $`\mathbf b^{\mathbb C,N,\gamma+\kappa'}(B_{\mathbb C}^{\mathsf T}x_0)=cH`$.

**Step 9 (injectivity of $`L_R`$).** *Claim.* For an integral domain $`R`$ of characteristic zero, $`L_R`$ is injective.

*Proof.* Suppose $`L_R(\theta)=L_R(\theta')`$. The ring $`P^n_R`$ is a domain and $`D_R\ne0`$, since $`D_R(\delta_p)=1`$. Hence $`\mathrm{poly}_{\kappa_0}(\theta-\theta')=0`$. By the [Fock pairing with a standard minor product](../assets/grh_fock_pairing_to_poly_nabla_basis.md), for every $`k`$,

```math
0=\bigl\langle\mathrm{poly}_{\kappa_0}(\theta-\theta'),b_k\bigr\rangle_F=(H_{\kappa_0,|n|}\cdot1_R)(\theta-\theta')_k .
```

By definition, the [hook number](../definitions/grh_hook_number.md) is $`H_{\kappa_0,|n|}=\sum_{c_e\ne0}c_e^2\prod e(a,i)!`$, where $`f^+_{\kappa_0,|n|}=\sum_ec_ey^e\in\mathbb Z[y]`$ (see the [Fischer pairing](../library/bargmann_hilbert_space_analytic/definitions/lib_fischer_pairing.md)). Each factor $`\det(y_{(\tau,r),i})_{r,i< h}`$ of $`f^+`$ is a nonzero polynomial: the monomial $`\prod_{r< h}y_{(\tau,r),r}`$ comes only from the identity permutation and has coefficient $`1`$. Since $`\mathbb Z[y]`$ is a domain, $`f^+\ne0`$, so $`H_{\kappa_0,|n|}`$ is a positive integer. It is nonzero in $`R`$ because $`R`$ has characteristic zero. Therefore $`\theta=\theta'`$. $`\square`$

**Step 10 (conclusion 2).** Fix a field $`R`$ of characteristic zero, a family $`g`$ and $`s\colon\Phi\to R`$. Let $`\mathcal D=(\mathrm{diag}(g_\tau,s_\tau))_\tau`$ and $`\sigma=\prod_\tau s_\tau^{\ell_\tau}`$. Define $`R`$-linear maps $`R^{I_{N,\gamma+\kappa'}}\to R^{I_{n,\kappa_0}}`$ by

```math
\Lambda_1(v)=B_R\,S_{\gamma+\kappa'}(\mathcal D)\,v,\qquad\Lambda_2(v)=\sigma\,\Delta(g)\,S_{\kappa_0}(g)\,B_R\,v .
```

Fix an array $`y`$ on the rows of $`N`$ over $`R`$.

(a) The family $`N`$ fits itself and its Schur determinant exponent vanishes (as in Step 2). So the [Schur action on Weyl evaluations](../assets/grh_schur_mul_vec_weyl_eval_of_det_exp_zero.md) gives $`S_{\gamma+\kappa'}(\mathcal D)\,b(y)=b(\mathcal Dy)`$, where $`(\mathcal Dy)((\tau,c),j)=\sum_{c'}\mathcal D_\tau(c,c')y((\tau,c'),j)`$. By (7.1) with $`T=R`$, $`L_R(\Lambda_1b(y))=L_R(B_Rb(\mathcal Dy))=cK_R(\mathbf X,\mathcal Dy)`$.

(b) By linearity, Step 2 and (7.1), $`L_R(\Lambda_2b(y))=\sigma L_R(B_Rb(y))(g^{\mathsf T}\mathbf X)=\sigma c\,K_R(x',y)`$, where $`x'=g^{\mathsf T}\mathbf X`$ is the array $`x'((\tau,a),j)=\sum_bg_\tau(b,a)X_{(\tau,b),j}`$. Here we use that the row substitution evaluates the polynomial $`K_R(\mathbf X,y)`$ at $`x'`$.

(c) The square part of $`x'`$ is $`x'^\square_\tau(a,a')=\sum_bg_\tau(b,a)X_{(\tau,b),p(a')}=(g_\tau^{\mathsf T}\mathbf X^\square_\tau)(a,a')`$, so $`z(x')=(\mathrm{diag}((\mathbf X^\square_\tau)^{\mathsf T}g_\tau,1))_\tau`$. Block multiplication through $`\iota_\tau`$ gives

```math
z(\mathbf X)_\tau\mathcal D_\tau=\mathrm{diag}((\mathbf X^\square_\tau)^{\mathsf T}g_\tau,s_\tau)=\mathrm{diag}(1,s_\tau)\mathrm{diag}((\mathbf X^\square_\tau)^{\mathsf T}g_\tau,1).
```

So $`z(\mathbf X)(\mathcal Dy)=(z(x')y)^s`$, and (3e) gives $`K_R(\mathbf X,\mathcal Dy)=\sigma K_R(x',y)`$.

(d) By (a), (b) and (c), $`L_R(\Lambda_1b(y))=L_R(\Lambda_2b(y))`$. Step 9 then gives $`\Lambda_1b(y)=\Lambda_2b(y)`$ for every array $`y`$ over $`R`$.

(e) Apply the result that [Weyl evaluations determine linear maps](../assets/grh_ext_weyl_eval.md) with:
- the integral domain $`R`$, the row family $`N`$ and the multiplicities $`\gamma+\kappa'`$;
- the free module $`R^{I_{n,\kappa_0}}`$;
- the whole field, which is infinite in characteristic zero;
- the exponent $`e=0`$, for which $`\Delta^0_N=1\ne0`$.

It gives $`\Lambda_1=\Lambda_2`$. Applying both maps to the unit vectors gives

```math
B_R\,S_{\gamma+\kappa'}\bigl((\mathrm{diag}(g_\tau,s_\tau))_\tau\bigr)=\left(\prod_{\tau\in\Phi}s_\tau^{\lambda_{|N|,\gamma}(\tau,0)}\det(g_\tau)^{\kappa'(\tau,r_\tau)}\right)S_{\kappa_0}(g)\,B_R .
```

Together with Step 8, the integer matrix $`B`$ has both required properties. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/Branching/Branching.lean#L172-L222)

```lean
lemma PolyRep.exists_int_branching_of_weylKernel {c : ℤ} {η : _ → ℤ} (hη :
  c • (weylKernel n (γ · <| · + 1) (permArray fun τ a ↦
  (finRotate _).symm (rowPos n τ a)) * weylKernel n κ' (permArray (rowPos n))) = toPoly n κ₀ η) :
  ∃ B : Matrix _ _ ℤ, nablaCombination (γ + κ') ((weylGramOver *ᵥ weylEval n κ₀ (permArray
  (rowPos n))) ᵥ* B.map (↑)) = (c : ℂ) • branchVector ℂ ι γ κ' ∧ ∀ R [Field R] [CharZero R] g (s :
  _ → R), let b := B.map (@Int.cast R _); b * schur (γ + κ') (blockScalar ι g s) = (∏ τ, s τ ^
    diagramWeight (rankAt N) γ (τ, 0) * (g τ).det ^ κ' τ (rankAt n τ)) • (schur κ₀ g * b) :=
```
