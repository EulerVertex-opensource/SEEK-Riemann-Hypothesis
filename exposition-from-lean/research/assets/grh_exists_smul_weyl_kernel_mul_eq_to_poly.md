---
type: lemma
title: "A bounded integral multiplier for a product of two Weyl kernels"
status: draft
source:
  kind: note
depends_on: [grh_hook_number_le, grh_sum_coords_nabla_basis, grh_ext_weyl_eval, grh_weyl_gram_mul_fock_pairing, grh_fock_pairing_to_poly_nabla_basis, grh_to_poly_weyl_eval, grh_eval_to_poly, grh_map_nabla_basis_eq_mul_weyl_eval, grh_sum_tableau_weight_le, grh_eval_weyl_kernel_perm_array, grh_diagram_weight_apply, grh_nabla_combination_weyl_gram_over_mul_vec, grh_row_subst_weyl_kernel_perm_array, grh_schur_diagonal]
uses_definitions: [grh_weyl_index_fam, grh_row_pos, grh_perm_array, grh_weyl_kernel, grh_to_poly, grh_highest_poly, grh_hook_number, lib_fischer_pairing, grh_nabla_fam, grh_nabla_2, grh_diagram_weight, grh_tableau_weight, grh_tableau_poly, grh_nabla_basis, grh_nabla_combination, grh_weyl_eval, grh_weyl_gram, grh_rank_at]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "PolyRep.exists_smul_weylKernel_mul_eq_toPoly"
  module: "Lib.GLn.Branching.BranchingVector"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/Branching/BranchingVector.lean"
  lines: "168-201"
---

## Statement

Let $`\Phi`$ be a finite set and, for each $`\tau\in\Phi`$, let $`n_\tau`$ be a finite set with $`r_\tau=|n_\tau|`$. Let $`p_\tau=\mathrm{num}_\tau\colon n_\tau\to\{0,\ldots,r_\tau-1\}`$ be the [fixed numbering of rows](../definitions/grh_row_pos.md). Let $`\gamma,\kappa',\kappa_0\colon\Phi\to(\mathbb N\to\mathbb N)`$ and $`q\in\mathbb N`$. For each $`\tau`$ let $`f_\tau\colon n_\tau\to\{0,\ldots,r_\tau-1\}`$ be a bijection with $`p_\tau(a)\le f_\tau(a)+1`$ for every $`a\in n_\tau`$. Assume that for every $`\tau`$:

- $`\kappa'(\tau,i)=0`$ for every $`i< q`$;
- $`\kappa_0(\tau,h)=\kappa'(\tau,h)+\gamma(\tau,h)`$ for every $`0< h< r_\tau`$.

Work in the integer polynomial ring $`\mathbb Z[X_{(\tau,a),j}\mid\tau\in\Phi,\ a\in n_\tau,\ j\in\mathbb N]`$. For a family of bijections $`e`$, let $`\delta_e`$ be its [indicator array](../definitions/grh_perm_array.md), and for $`\mu\colon\Phi\to(\mathbb N\to\mathbb N)`$ let $`K_\mu(e)`$ be the [Weyl kernel](../definitions/grh_weyl_kernel.md) over $`\mathbb Z`$. Let $`\mathrm{poly}_{\kappa_0}\colon\mathbb Z^{I_{n,\kappa_0}}\to\mathbb Z[X]`$ be the [map from Weyl coordinates to polynomials](../definitions/grh_to_poly.md), where $`I_{n,\kappa_0}`$ is the [Weyl index set](../definitions/grh_weyl_index_fam.md).

Then there is an integer $`c>0`$ such that

```math
c\le (L^L)^3\qquad\text{for every }L\in\mathbb N\text{ with }\sum_{\tau\in\Phi}\ \sum_{q\le h< r_\tau}h\,\kappa_0(\tau,h)\le L,
```

with $`0^0=1`$, and there is an integer vector $`\eta\colon I_{n,\kappa_0}\to\mathbb Z`$ such that

```math
c\,K_\gamma(f)\,K_{\kappa'}(p)=\mathrm{poly}_{\kappa_0}(\eta).
```

## Proof

**Notation.** All polynomials have integer coefficients and live in $`\mathbb Z[X]=\mathbb Z[X_{(\tau,a),j}\mid\tau\in\Phi,\ a\in n_\tau,\ j\in\mathbb N]`$. For $`\lambda\colon\Phi\to(\mathbb N\to\mathbb N)`$ we use the following notation:

- $`I_\lambda=I_{n,\lambda}`$ is the [Weyl index set](../definitions/grh_weyl_index_fam.md).
- $`b_{\lambda,k}=b_k^{\mathbb Z,n,\lambda}`$ ($`k\in I_\lambda`$) is the [blockwise product of tableau minors](../definitions/grh_nabla_basis.md).
- $`b_\lambda(y)=(b_{\lambda,k}(y))_k`$ is the [Weyl evaluation vector](../definitions/grh_weyl_eval.md) at an integer array $`y`$.
- $`L_\lambda(u)=\sum_ku_kb_{\lambda,k}`$ is the [linear combination map](../definitions/grh_nabla_combination.md).
- $`G_\lambda=G_{n,\lambda}`$ is the [Weyl Gram matrix](../definitions/grh_weyl_gram.md). By definition $`\mathrm{poly}_\lambda(\xi)=L_\lambda(G_\lambda\xi)`$.
- $`H_\lambda=H_{\lambda,r}`$ is the [hook number](../definitions/grh_hook_number.md) for the ranks $`r_\tau=|n_\tau|`$.
- $`\lambda_{r,\lambda}(\tau,i)=\sum_{i< h< r_\tau}\lambda(\tau,h)`$ is the [diagram weight](../definitions/grh_diagram_weight.md), and $`\mathrm{wt}_k(\tau,a)`$ is the [tableau weight](../definitions/grh_tableau_weight.md) of $`k\in I_\lambda`$.
- For a family $`e`$ of bijections $`e_\tau\colon n_\tau\to\{0,\ldots,r_\tau-1\}`$, write $`K_\lambda(e)=f^+_\lambda(\delta_e^{\mathsf T}X)`$.
- $`\langle\cdot,\cdot\rangle`$ is the [Fock pairing](../library/bargmann_hilbert_space_analytic/definitions/lib_fischer_pairing.md) over $`\mathbb Z`$. It is symmetric and bilinear, and $`\langle Q,Q'\rangle=\sum_dd!\,[X^d]Q\,[X^d]Q'`$.

Kronecker products use ordered pairs of indices: $`(A\otimes B)_{(i,j),(i',j')}=A_{ii'}B_{jj'}`$ and $`(u\otimes w)_{(i,j)}=u_iw_j`$. Hence $`(A\otimes B)(u\otimes w)=Au\otimes Bw`$ and $`(u\otimes w)^{\mathsf T}(u'\otimes w')=(u^{\mathsf T}u')(w^{\mathsf T}w')`$. The target polynomial is

```math
\Pi=K_\gamma(f)\,K_{\kappa'}(p).
```

**Step 1 (splitting $`\kappa_0`$).** For $`\tau\in\Phi`$ and $`h\in\mathbb N`$ put $`\beta(\tau,h)=\gamma(\tau,h)`$ if $`0< h<\min(q,r_\tau)`$, and $`\beta(\tau,h)=0`$ otherwise. If $`0< h<\min(q,r_\tau)`$, then $`0< h< r_\tau`$ and $`h< q`$, so $`\kappa_0(\tau,h)=\kappa'(\tau,h)+\gamma(\tau,h)=\gamma(\tau,h)`$. Hence $`\beta\le\kappa_0`$ pointwise, and $`\alpha=\kappa_0-\beta`$ (pointwise difference in $`\mathbb N`$) satisfies $`\kappa_0=\beta+\alpha`$, with

```math
\alpha(\tau,h)=0\ \text{ if }0< h<\min(q,r_\tau),\qquad \alpha(\tau,h)=\kappa_0(\tau,h)\ \text{ otherwise}. \qquad\text{(A)}
```

Also $`\beta\le\gamma`$ pointwise. We take $`c=H_\alpha`$.

**Claim 1 (hook numbers are positive).** $`H_\lambda\ge1`$ for every $`\lambda`$. *Proof.* Let $`E=f^+_{\lambda,r}`$ be the [highest polynomial](../definitions/grh_highest_poly.md). By the Leibniz formula, a leading minor $`\det(y_{(\tau,s),i})_{s,i< h}`$ equals $`\sum_\pi\mathrm{sgn}(\pi)\prod_{s< h}y_{(\tau,s),\pi(s)}`$. Distinct permutations give distinct monomials, since $`\pi`$ can be read off from the monomial. So the monomial $`\prod_sy_{(\tau,s),s}`$ has coefficient $`1`$, and the minor is nonzero (for $`h=0`$ it equals $`1`$). Since $`\mathbb Z[y]`$ is an integral domain, $`E\ne0`$. Writing $`E=\sum_dc_dy^d`$, we get $`H_\lambda=\sum_{c_d\ne0}c_d^2\,d!\ge1`$. $`\square`$

**Step 2 (the bound on $`c`$).** Fix $`\tau`$. In $`\sum_{0\le h< r_\tau}h\,\alpha(\tau,h)`$, the terms with $`h< q`$ vanish: either $`h=0`$, or $`0< h<\min(q,r_\tau)`$ and $`\alpha(\tau,h)=0`$ by (A). For $`q\le h< r_\tau`$ we have $`\alpha(\tau,h)=\kappa_0(\tau,h)`$ by (A). Hence

```math
\sum_{\tau\in\Phi}\sum_{0\le h< r_\tau}h\,\alpha(\tau,h)=\sum_{\tau\in\Phi}\sum_{q\le h< r_\tau}h\,\kappa_0(\tau,h).
```

So if the right-hand side is at most $`L`$, the [factorial bound for the hook number](grh_hook_number_le.md), applied with $`\kappa=\alpha`$ and $`N=r`$, gives $`c=H_\alpha\le(L^L)^3`$. Claim 1 gives $`c>0`$.

**Claim 2 (kernels at permutation arrays).** For a family $`e`$ of bijections and any $`\lambda`$,

```math
K_\lambda(e)=\prod_{\tau\in\Phi}\prod_{0\le h< r_\tau}\bigl(D^e_{\tau,h}\bigr)^{\lambda(\tau,h)},\qquad D^e_{\tau,h}=\det\bigl(X_{(\tau,e_\tau^{-1}(s)),j}\bigr)_{0\le s,j< h}.
```

*Proof.* By the definition of the [Weyl kernel](../definitions/grh_weyl_kernel.md), the entry $`(s,j)`$ with $`s< r_\tau`$ of the substituted block is $`\sum_{a\in n_\tau}\delta_e((\tau,a),s)X_{(\tau,a),j}`$. By the definition of the [indicator array](../definitions/grh_perm_array.md), $`\delta_e((\tau,a),s)=1`$ exactly for $`a=e_\tau^{-1}(s)`$ and is $`0`$ otherwise. So the entry is $`X_{(\tau,e_\tau^{-1}(s)),j}`$. $`\square`$

Since $`\beta\le\gamma`$, Claim 2 gives

```math
K_\gamma(f)=K_\beta(f)\,F,\qquad F=\prod_{\tau}\prod_{h< r_\tau}\bigl(D^f_{\tau,h}\bigr)^{\gamma(\tau,h)-\beta(\tau,h)}\in\mathbb Z[X]. \qquad\text{(B)}
```

**Claim 3 (Borel semi-invariance).** Identify the variables $`y_{(\tau,a),j}`$ of the semi-invariance definitions with our $`X_{(\tau,a),j}`$. Write $`\nabla(\ell)`$ for the [Borel semi-invariants](../definitions/grh_nabla_2.md) of weight $`\ell`$ for the colouring $`(\tau,a)\mapsto\tau`$. Thus $`\nabla_{\mathbb Z,n,\lambda}=\nabla(\lambda_{r,\lambda})`$ by the definition of $`\nabla_{R,n,\kappa}`$ [↗](../definitions/grh_nabla_fam.md).

(a) Let $`\lambda`$ be given, and for each $`\tau`$ let $`T_\tau`$ be any filling with rows in $`n_\tau`$ and $`\lambda(\tau,h)`$ columns of height $`h`$ for each $`h< r_\tau`$. Then $`\Delta_T=\prod_\tau\Delta^{\iota_\tau}_{T_\tau}`$ ([tableau polynomials](../definitions/grh_tableau_poly.md), $`\iota_\tau(a)=(\tau,a)`$) lies in $`\nabla_{\mathbb Z,n,\lambda}`$.

(b) If $`g_1\in\nabla(\ell_1)`$ and $`g_2\in\nabla(\ell_2)`$, then $`g_1g_2\in\nabla(\ell_1+\ell_2)`$.

(c) $`\lambda_{r,\lambda+\mu}=\lambda_{r,\lambda}+\lambda_{r,\mu}`$ for all $`\lambda,\mu`$.

*Proof.* Let $`\sigma`$ be the substitution $`y_{(\tau,a),j}\mapsto\sum_{i\le j}y_{(\tau,a),i}t_{\tau,i,j}`$, a ring homomorphism into $`\mathbb Z[t][y]`$ with independent variables $`t_{\tau,i,j}`$.

(a) Take one factor of $`\Delta_T`$: a minor with rows $`(\tau,u_0),\ldots,(\tau,u_{h-1})`$ and columns $`0,\ldots,h-1`$, with matrix $`Z=(y_{(\tau,u_s),j})_{s,j< h}`$. Under $`\sigma`$, entry $`(s,j)`$ becomes $`\sum_{i\le j}y_{(\tau,u_s),i}t_{\tau,i,j}`$, and only $`i\le j< h`$ occurs. So $`\sigma`$ sends $`Z`$ to $`ZB`$, where $`B=(t_{\tau,i,j}[i\le j])_{i,j< h}`$ is upper triangular. Thus the minor is multiplied by $`\det B=\prod_{i< h}t_{\tau,i,i}`$. Multiplying over all columns of all $`T_\tau`$ gives $`\sigma(\Delta_T)=\prod_{\tau,i}t_{\tau,i,i}^{\ell(\tau,i)}\Delta_T`$ with

```math
\ell(\tau,i)=\sum_{h< r_\tau}\lambda(\tau,h)\,[i< h]=\lambda_{r,\lambda}(\tau,i).
```

Factors with exponent $`0`$ equal $`1`$, so the product may be taken over the support.

(b) $`\sigma`$ is multiplicative, and $`\prod t^{\ell_1}\cdot\prod t^{\ell_2}=\prod t^{\ell_1+\ell_2}`$, where the supports satisfy $`\mathrm{supp}(\ell_1+\ell_2)=\mathrm{supp}\ell_1\cup\mathrm{supp}\ell_2`$ because the weights are natural numbers.

(c) This is immediate from the formula for the diagram weight. $`\square`$

Consequences:

- (i) $`b_{\lambda,k}\in\nabla_{\mathbb Z,n,\lambda}`$, by (a) applied to the fillings of $`k`$.
- (ii) $`K_\lambda(e)\in\nabla_{\mathbb Z,n,\lambda}`$. By Claim 2 it is $`\Delta_T`$ for the filling with $`\lambda(\tau,h)`$ columns of height $`h`$, each equal to $`(e_\tau^{-1}(0),\ldots,e_\tau^{-1}(h-1))`$.
- (iii) $`\Pi\in\nabla_{\mathbb Z,n,\kappa_0}`$. By (ii) and (b), $`\Pi\in\nabla(\lambda_{r,\gamma}+\lambda_{r,\kappa'})`$. Every $`h`$ in the sum $`\sum_{i< h< r_\tau}`$ satisfies $`0< h< r_\tau`$, so the hypothesis on $`\kappa_0`$ gives $`\lambda_{r,\gamma}(\tau,i)+\lambda_{r,\kappa'}(\tau,i)=\sum_{i< h< r_\tau}\kappa_0(\tau,h)=\lambda_{r,\kappa_0}(\tau,i)`$.
- (iv) $`b_{\beta,i}b_{\alpha,j}\in\nabla_{\mathbb Z,n,\kappa_0}`$ for $`i\in I_\beta`$ and $`j\in I_\alpha`$, by (i), (b), (c) and $`\kappa_0=\beta+\alpha`$.

**Claim 4 (row degrees).** Fix $`\tau\in\Phi`$ and $`a\in n_\tau`$. The row degree of a monomial $`X^d`$ is $`\deg_{\tau,a}(X^d)=\sum_jd((\tau,a),j)`$. A polynomial is *homogeneous of row degree $`D`$&#8203;* if all its monomials with nonzero coefficient have row degree $`D`$; the zero polynomial is homogeneous of every degree. Every polynomial splits uniquely as $`Q=\sum_DQ^{[D]}`$ into homogeneous components, by grouping monomials. The row degree is additive on monomials, so a product of homogeneous polynomials of degrees $`D_1,D_2`$ is homogeneous of degree $`D_1+D_2`$. By the Leibniz formula, a minor with rows $`(\tau',u_0),\ldots,(\tau',u_{h-1})`$ and columns $`0,\ldots,h-1`$ is $`\sum_\pi\mathrm{sgn}(\pi)\prod_sX_{(\tau',u_s),\pi(s)}`$, and every monomial in it has row degree $`\#\{s< h:(\tau',u_s)=(\tau,a)\}`$. Hence:

- (a) $`b_{\lambda,k}`$ is homogeneous of row degree $`\mathrm{wt}_k(\tau,a)`$. Blocks $`\tau'\ne\tau`$ contribute $`0`$, and block $`\tau`$ contributes $`\sum_{h,j}\#\{s:k_\tau(h,j,s)=a\}`$.
- (b) For a family $`e`$ of bijections, the rows of $`D^e_{\tau',h}`$ are distinct. So $`D^e_{\tau',h}`$ has row degree $`1`$ if $`\tau'=\tau`$ and $`e_\tau(a)< h`$, and $`0`$ otherwise. By Claim 2, $`K_\lambda(e)`$ is homogeneous of row degree $`\sum_{e_\tau(a)< h< r_\tau}\lambda(\tau,h)=\lambda_{r,\lambda}(\tau,e_\tau(a))`$.
- (c) $`\Pi`$ is homogeneous of row degree $`m(\tau,a)=\lambda_{r,\gamma}(\tau,f_\tau(a))+\lambda_{r,\kappa'}(\tau,p_\tau(a))`$.
- (d) If $`Q,Q'`$ are homogeneous of different row degrees, no monomial occurs in both, so $`\langle Q,Q'\rangle=0`$.

**Claim 5 (linear independence).** (a) Two $`\mathbb Z`$-linear maps $`\mathbb Z^{I_\lambda}\to M`$ into a free $`\mathbb Z`$-module that agree on $`b_\lambda(y)`$ for every integer array $`y`$ are equal. (b) The family $`(b_{\lambda,k})_{k\in I_\lambda}`$ is linearly independent over $`\mathbb Z`$. (c) If $`\sum_ku_kb_{\lambda,k}`$ is homogeneous of row degree $`D`$ for $`(\tau,a)`$, then $`u_k=0`$ whenever $`\mathrm{wt}_k(\tau,a)\ne D`$.

*Proof.* (a) This is the result that [Weyl evaluations with nonzero determinant product determine linear maps](grh_ext_weyl_eval.md), applied with $`R=\mathbb Z`$, $`e=0`$ (so $`\Delta^0_n=1\ne0`$) and the infinite set $`s=\mathbb Z`$. (b) If $`\sum_kd_kb_{\lambda,k}=0`$, the maps $`v\mapsto\sum_kd_kv_k`$ and $`0`$ into $`\mathbb Z`$ agree at every $`b_\lambda(y)`$, so $`d=0`$ by (a). (c) By Claim 4(a), for $`D'\ne D`$ the degree-$`D'`$ component of $`\sum_ku_kb_{\lambda,k}`$ is $`\sum_{\mathrm{wt}_k(\tau,a)=D'}u_kb_{\lambda,k}`$, and this component is $`0`$. Now apply (b). $`\square`$

**Claim 6 (coordinates of $`H\Pi`$).** Put $`H=H_{\kappa_0}`$ and $`\zeta_k=\langle\Pi,b_{\kappa_0,k}\rangle\in\mathbb Z`$ for $`k\in I_{\kappa_0}`$. Then $`\mathrm{poly}_{\kappa_0}(\zeta)=H\,\Pi`$. *Proof.* By Claim 3(iii) and the [coordinate expansion of Borel semi-invariants](grh_sum_coords_nabla_basis.md), $`\Pi=\sum_l\vartheta_lb_{\kappa_0,l}`$ for an integer vector $`\vartheta`$. By bilinearity and symmetry, $`\zeta_k=\sum_l\langle b_{\kappa_0,k},b_{\kappa_0,l}\rangle\vartheta_l`$. By the identity [Gram matrix times Fock pairing matrix equals hook number times identity](grh_weyl_gram_mul_fock_pairing.md), $`\sum_k(G_{\kappa_0})_{ik}\langle b_{\kappa_0,k},b_{\kappa_0,l}\rangle=H\delta_{il}`$, so $`(G_{\kappa_0}\zeta)_i=H\vartheta_i`$. Hence $`\mathrm{poly}_{\kappa_0}(\zeta)=\sum_i(G_{\kappa_0}\zeta)_ib_{\kappa_0,i}=H\Pi`$. $`\square`$

**Claim 7.** If $`\zeta_k\ne0`$, then $`\mathrm{wt}_k(\tau,a)=m(\tau,a)`$ for every $`\tau`$ and $`a\in n_\tau`$. *Proof.* This follows from Claim 4(a), (c) and (d). $`\square`$

**Claim 8 (the comultiplication matrix).** For $`i\in I_\beta`$ and $`j\in I_\alpha`$, Claim 3(iv) and [the coordinate expansion](grh_sum_coords_nabla_basis.md) give integer coefficients $`C_{(i,j),k}`$, namely the chosen section of $`L_{\kappa_0}`$ applied to $`b_{\beta,i}b_{\alpha,j}`$, with

```math
\sum_{k\in I_{\kappa_0}}C_{(i,j),k}\,b_{\kappa_0,k}=b_{\beta,i}\,b_{\alpha,j}. \qquad\text{(C)}
```

The right side is homogeneous of row degree $`\mathrm{wt}_i(\tau,a)+\mathrm{wt}_j(\tau,a)`$ by Claim 4(a). So by Claim 5(c), $`C_{(i,j),k}\ne0`$ implies $`\mathrm{wt}_k(\tau,a)=\mathrm{wt}_i(\tau,a)+\mathrm{wt}_j(\tau,a)`$ for every $`\tau`$ and $`a`$.

**Claim 9 (evaluation and product formula).** Evaluating (C) at an integer array $`y`$ gives

```math
C\,b_{\kappa_0}(y)=b_\beta(y)\otimes b_\alpha(y). \qquad\text{(C1)}
```

For $`u\in\mathbb Z^{I_\beta}`$ and $`w\in\mathbb Z^{I_\alpha}`$, (C) gives

```math
L_{\kappa_0}\bigl(C^{\mathsf T}(u\otimes w)\bigr)=\sum_k\sum_{i,j}C_{(i,j),k}u_iw_j\,b_{\kappa_0,k}=\sum_{i,j}u_iw_j\,b_{\beta,i}b_{\alpha,j}=L_\beta(u)\,L_\alpha(w). \qquad\text{(C2)}
```

**Claim 10 (isometry).** $`C^{\mathsf T}(G_\beta\otimes G_\alpha)C=G_{\kappa_0}`$. *Proof.* Let $`\lambda`$ be any multiplicity function and $`x,y`$ integer arrays. By the [evaluation formula for Weyl polynomials](grh_eval_to_poly.md) with $`\xi=b_\lambda(y)`$, and by [the Gram polynomial of a Weyl evaluation vector](grh_to_poly_weyl_eval.md),

```math
b_\lambda(x)^{\mathsf T}G_\lambda\,b_\lambda(y)=\mathrm{ev}_x\mathrm{poly}_\lambda(b_\lambda(y))=\mathrm{ev}_xf^+_\lambda(y^{\mathsf T}X). \qquad\text{(D)}
```

By the product formula of the [Weyl kernel](../definitions/grh_weyl_kernel.md), the determinants do not depend on $`\lambda`$ and the exponents add, so $`f^+_\beta(y^{\mathsf T}X)f^+_\alpha(y^{\mathsf T}X)=f^+_{\kappa_0}(y^{\mathsf T}X)`$. With (C1) at $`x`$ and at $`y`$, then (D) three times,

```math
\begin{aligned}
b_{\kappa_0}(x)^{\mathsf T}C^{\mathsf T}(G_\beta\otimes G_\alpha)C\,b_{\kappa_0}(y)
&=\bigl(b_\beta(x)^{\mathsf T}G_\beta b_\beta(y)\bigr)\bigl(b_\alpha(x)^{\mathsf T}G_\alpha b_\alpha(y)\bigr)\\
&=\mathrm{ev}_xf^+_{\kappa_0}(y^{\mathsf T}X)=b_{\kappa_0}(x)^{\mathsf T}G_{\kappa_0}b_{\kappa_0}(y).
\end{aligned}
```

Write $`Q=C^{\mathsf T}(G_\beta\otimes G_\alpha)C`$. Fix $`y`$. The linear forms $`v\mapsto v^{\mathsf T}Qb_{\kappa_0}(y)`$ and $`v\mapsto v^{\mathsf T}G_{\kappa_0}b_{\kappa_0}(y)`$ agree at every $`b_{\kappa_0}(x)`$, so by Claim 5(a) $`Qb_{\kappa_0}(y)=G_{\kappa_0}b_{\kappa_0}(y)`$. Claim 5(a) again, now for $`v\mapsto Qv`$ and $`v\mapsto G_{\kappa_0}v`$ into $`\mathbb Z^{I_{\kappa_0}}`$, gives $`Q=G_{\kappa_0}`$. $`\square`$

**Claim 11 (integral left inverse).** There is an integer matrix $`M`$, with rows indexed by $`I_{\kappa_0}`$ and columns by $`I_\beta\times I_\alpha`$, such that $`MC=\mathrm{Id}`$. *Proof.* Let $`k\in I_{\kappa_0}`$. The filling $`k_\tau`$ has $`\kappa_0(\tau,h)=\beta(\tau,h)+\alpha(\tau,h)`$ columns of height $`h`$. Let $`k^{(1)}_\tau`$ consist of its first $`\beta(\tau,h)`$ columns at each height, $`k^{(1)}_\tau(h,j',s)=k_\tau(h,j',s)`$ for $`j'<\beta(\tau,h)`$. Let $`k^{(2)}_\tau`$ consist of the remaining ones, $`k^{(2)}_\tau(h,j',s)=k_\tau(h,\beta(\tau,h)+j',s)`$ for $`j'<\alpha(\tau,h)`$. Regrouping the minors gives $`b_{\kappa_0,k}=\Delta_{k^{(1)}}\Delta_{k^{(2)}}`$. By Claim 3(a), $`\Delta_{k^{(1)}}\in\nabla_{\mathbb Z,n,\beta}`$ and $`\Delta_{k^{(2)}}\in\nabla_{\mathbb Z,n,\alpha}`$. By [the coordinate expansion](grh_sum_coords_nabla_basis.md) there are integer vectors $`x^{(k)},z^{(k)}`$ with $`\Delta_{k^{(1)}}=\sum_ix^{(k)}_ib_{\beta,i}`$ and $`\Delta_{k^{(2)}}=\sum_jz^{(k)}_jb_{\alpha,j}`$. By (C),

```math
b_{\kappa_0,k}=\sum_{i,j}x^{(k)}_iz^{(k)}_j\,b_{\beta,i}b_{\alpha,j}=\sum_{k'}\Bigl(\sum_{i,j}x^{(k)}_iz^{(k)}_jC_{(i,j),k'}\Bigr)b_{\kappa_0,k'}.
```

By Claim 5(b), $`\sum_{i,j}x^{(k)}_iz^{(k)}_jC_{(i,j),k'}=\delta_{kk'}`$. So $`M_{k,(i,j)}=x^{(k)}_iz^{(k)}_j`$ works. $`\square`$

**Claim 12 (weight inequality).** Put $`Y=C\zeta`$, indexed by $`I_\beta\times I_\alpha`$, and write $`Y_{ij}=Y_{(i,j)}`$. If $`Y_{ij}\ne0`$, then $`\lambda_{r,\beta}(\tau,f_\tau(a))\le\mathrm{wt}_i(\tau,a)`$ for every $`\tau`$ and $`a\in n_\tau`$.

*Proof.* Since $`Y_{ij}=\sum_kC_{(i,j),k}\zeta_k\ne0`$, some $`k`$ has $`C_{(i,j),k}\ne0`$ and $`\zeta_k\ne0`$. By Claims 7 and 8,

```math
\mathrm{wt}_i(\tau,a)+\mathrm{wt}_j(\tau,a)=m(\tau,a)\quad\text{for all }\tau,a. \qquad\text{(E)}
```

Fix $`\tau,a`$, put $`s=f_\tau(a)`$ and $`u=p_\tau(a)`$, and suppose $`\mathrm{wt}_i(\tau,a)<\lambda_{r,\beta}(\tau,s)`$. Then $`\lambda_{r,\beta}(\tau,s)>0`$, so some $`h`$ with $`s< h< r_\tau`$ has $`\beta(\tau,h)>0`$, which forces $`0< h<\min(q,r_\tau)`$. Hence $`s+1\le h< q`$, and by hypothesis $`u\le s+1`$. So $`s< q`$, $`u< q`$ and $`q\ge1`$. Now compute four diagram weights.

- $`\lambda_{r,\beta}(\tau,s)=\sum_{s< h<\min(q,r_\tau)}\gamma(\tau,h)`$, by the definition of $`\beta`$; every $`h>s`$ is positive.
- $`\lambda_{r,\gamma}(\tau,s)=\sum_{s< h<\min(q,r_\tau)}\gamma(\tau,h)+\sum_{q\le h< r_\tau}\gamma(\tau,h)`$, by splitting the range at $`q>s`$.
- $`\lambda_{r,\kappa'}(\tau,u)=\sum_{q\le h< r_\tau}\kappa'(\tau,h)`$, because $`\kappa'(\tau,h)=0`$ for $`h< q`$ and every $`h\ge q`$ exceeds $`u`$.
- $`\lambda_{r,\alpha}(\tau,0)=\sum_{0< h< r_\tau}\alpha(\tau,h)=\sum_{q\le h< r_\tau}\bigl(\kappa'(\tau,h)+\gamma(\tau,h)\bigr)`$. Here (A) kills the terms with $`0< h<\min(q,r_\tau)`$. For $`q\le h< r_\tau`$ we have $`h\ge1`$, so $`\alpha(\tau,h)=\kappa_0(\tau,h)=\kappa'(\tau,h)+\gamma(\tau,h)`$.

Therefore $`m(\tau,a)=\lambda_{r,\gamma}(\tau,s)+\lambda_{r,\kappa'}(\tau,u)=\lambda_{r,\beta}(\tau,s)+\lambda_{r,\alpha}(\tau,0)`$. The [tableau weight bound](grh_sum_tableau_weight_le.md), for the multiplicities $`\alpha`$, the family $`j`$ and the singleton $`A=\{a\}`$, gives $`\mathrm{wt}_j(\tau,a)\le\lambda_{r,\alpha}(\tau,0)`$. Adding this to the strict inequality gives $`\mathrm{wt}_i(\tau,a)+\mathrm{wt}_j(\tau,a)< m(\tau,a)`$, which contradicts (E). $`\square`$

**Claim 13 (factorization).** Let $`v=b_\beta(\delta_f)\in\mathbb Z^{I_\beta}`$ and $`a_j=\sum_k(G_\beta v)_kY_{kj}`$ for $`j\in I_\alpha`$. Then $`Y_{ij}=v_ia_j`$, that is, $`Y=v\otimes a`$.

*Proof.* Fix $`j`$ and define the $`\mathbb Z`$-linear form $`\varphi_j(Q)=\langle\mathrm{poly}_\beta(Y_{\bullet j}),Q\rangle`$ on $`\mathbb Z[X]`$, where $`Y_{\bullet j}=(Y_{kj})_{k\in I_\beta}`$. By [the Fock pairing with a standard minor product](grh_fock_pairing_to_poly_nabla_basis.md) (with $`R=\mathbb Z`$ and $`\kappa=\beta`$), $`\varphi_j(b_{\beta,i})=H_\beta Y_{ij}`$ for every $`i`$. So $`\varphi_j(b_{\beta,i})\ne0`$ implies $`Y_{ij}\ne0`$, and then the inequalities of Claim 12 hold. The [factorization of a linear form on a tableau minor product](grh_map_nabla_basis_eq_mul_weyl_eval.md) (with $`R=\mathbb Z`$, $`\kappa=\beta`$, $`e=f`$) therefore gives $`\varphi_j(b_{\beta,i})=\varphi_j(K_\beta(f))\,v_i`$. By [the Gram polynomial of a Weyl evaluation vector](grh_to_poly_weyl_eval.md), $`K_\beta(f)=\mathrm{poly}_\beta(v)=\sum_k(G_\beta v)_kb_{\beta,k}`$, so $`\varphi_j(K_\beta(f))=\sum_k(G_\beta v)_kH_\beta Y_{kj}=H_\beta a_j`$. Thus $`H_\beta Y_{ij}=H_\beta a_jv_i`$. Since $`H_\beta\ge1`$ by Claim 1, $`Y_{ij}=v_ia_j`$. $`\square`$

**Step 3 (conclusion).**

- (i) By Claims 10 and 13, $`G_{\kappa_0}\zeta=C^{\mathsf T}(G_\beta\otimes G_\alpha)C\zeta=C^{\mathsf T}(G_\beta\otimes G_\alpha)(v\otimes a)=C^{\mathsf T}(G_\beta v\otimes G_\alpha a)`$.
- (ii) By Claim 6, (C2) and [the Gram polynomial of a Weyl evaluation vector](grh_to_poly_weyl_eval.md),

  $`\displaystyle H\,\Pi=\mathrm{poly}_{\kappa_0}(\zeta)=L_{\kappa_0}(G_{\kappa_0}\zeta)=L_\beta(G_\beta v)\,L_\alpha(G_\alpha a)=\mathrm{poly}_\beta(v)\mathrm{poly}_\alpha(a)=K_\beta(f)\mathrm{poly}_\alpha(a).`$

- (iii) By (B), $`\Pi=K_\beta(f)\,F\,K_{\kappa'}(p)`$, so $`K_\beta(f)\bigl(H\,F\,K_{\kappa'}(p)-\mathrm{poly}_\alpha(a)\bigr)=0`$. Since [the Weyl kernel evaluates to one on its defining permutation array](grh_eval_weyl_kernel_perm_array.md), $`K_\beta(f)(\delta_f)=1`$, so $`K_\beta(f)\ne0`$. As $`\mathbb Z[X]`$ is an integral domain,

  $`\displaystyle \mathrm{poly}_\alpha(a)=H\,F\,K_{\kappa'}(p).`$

- (iv) Put $`d_j=\langle F\,K_{\kappa'}(p),b_{\alpha,j}\rangle\in\mathbb Z`$ for $`j\in I_\alpha`$. By [the Fock pairing formula](grh_fock_pairing_to_poly_nabla_basis.md) with $`\kappa=\alpha`$ and $`\xi=a`$, $`\langle\mathrm{poly}_\alpha(a),b_{\alpha,j}\rangle=H_\alpha a_j=c\,a_j`$. By (iii) the same pairing equals $`H d_j`$. Hence $`c\,a=H\,d`$.
- (v) Let $`M`$ be as in Claim 11 and put $`\eta=M(v\otimes d)\in\mathbb Z^{I_{\kappa_0}}`$. Then

  $`\displaystyle H\eta=M(v\otimes Hd)=M(v\otimes c\,a)=c\,M(v\otimes a)=c\,MY=c\,MC\zeta=c\,\zeta.`$

- (vi) Since $`\mathrm{poly}_{\kappa_0}`$ is $`\mathbb Z`$-linear, Claim 6 gives $`H\mathrm{poly}_{\kappa_0}(\eta)=c\mathrm{poly}_{\kappa_0}(\zeta)=c\,H\,\Pi`$. Since $`\mathbb Z[X]`$ is torsion-free and $`H\ge1`$ (Claim 1), we get $`\mathrm{poly}_{\kappa_0}(\eta)=c\,\Pi`$, which is

```math
c\,f^+_\gamma(\delta_f^{\mathsf T}X)\,f^+_{\kappa'}(\delta_p^{\mathsf T}X)=\mathrm{poly}_{\kappa_0}(\eta).
```

Together with Step 2 ($`c>0`$ and $`c\le(L^L)^3`$ whenever $`\sum_\tau\sum_{q\le h< r_\tau}h\,\kappa_0(\tau,h)\le L`$), this proves the statement. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/Branching/BranchingVector.lean#L168-L201)

```lean
lemma exists_smul_weylKernel_mul_eq_toPoly {κ₀ q} (f : ∀ τ, _ ≃ Fin (rankAt n τ)) (p : ∀ τ a,
  (rowPos n τ a).1 ≤ f τ a + 1) (hq : ∀ τ, ∀ i < q, κ' τ i = 0) (h₀ : ∀ τ, ∀ h ∈ Ioo 0 (rankAt n τ),
  κ₀ τ h = (κ' + γ) τ h) : ∃ c : ℤ, 0 < c ∧
  (∀ L, ∑ τ, ∑ h ∈ Ico q (rankAt n τ), h * κ₀ τ h ≤ L → c ≤ (L ^ L) ^ 3) ∧ ∃ η, c • (weylKernel n γ
  (permArray f) * weylKernel n κ' (permArray (rowPos n)) : MatrixPoly _ ℤ) = toPoly n κ₀ η :=
```
