---
type: lemma
title: "Submultiplicativity of the Weyl squared norm under products of polynomials"
status: draft
source:
  kind: note
depends_on: [grh_ext_weyl_eval, grh_sum_coords_nabla_basis, grh_eval_to_poly, grh_to_poly_weyl_eval, grh_weyl_gram_pos_def, grh_coe_weyl_norm_sq, lib_simultaneous_unitary_diagonalization_normal, grh_weyl_norm_sq_nonneg]
uses_definitions: [grh_weyl_index_fam, grh_to_poly, grh_weyl_norm_sq, grh_nabla_basis, grh_weyl_eval, grh_nabla_combination, grh_nabla_fam, grh_diagram_weight, grh_tableau_poly, grh_weyl_gram, grh_weyl_kernel, grh_det_pow_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "weylNormSq_le_mul_of_toPoly_eq"
  module: "Lib.GLn.Branching.BranchingVector"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/Branching/BranchingVector.lean"
  lines: "127-134"
---

## Statement

Let $`\Phi`$ be a finite set, let $`n=(n_\tau)_{\tau\in\Phi}`$ be a family of finite sets, and let $`\kappa,\kappa'\colon\Phi\to(\mathbb N\to\mathbb N)`$, with $`\kappa+\kappa'`$ taken pointwise. For $`\mu\in\{\kappa,\kappa',\kappa+\kappa'\}`$ write $`I_{n,\mu}`$ for the [Weyl index set](../definitions/grh_weyl_index_fam.md), $`\mathrm{poly}_\mu\colon\mathbb C^{I_{n,\mu}}\to\mathbb C[X_{(\tau,a),j}\mid\tau\in\Phi,\ a\in n_\tau,\ j\in\mathbb N]`$ for the [map from Weyl coordinates to polynomials](../definitions/grh_to_poly.md) over $`\mathbb C`$, and $`\|\cdot\|^2_{G_{n,\mu}}`$ for the [Weyl squared norm](../definitions/grh_weyl_norm_sq.md). Let $`\xi\in\mathbb C^{I_{n,\kappa}}`$, $`\eta\in\mathbb C^{I_{n,\kappa'}}`$ and $`\zeta\in\mathbb C^{I_{n,\kappa+\kappa'}}`$ satisfy

```math
\mathrm{poly}_{\kappa+\kappa'}(\zeta)=\mathrm{poly}_{\kappa}(\xi)\,\mathrm{poly}_{\kappa'}(\eta).
```

Then

```math
\|\zeta\|^2_{G_{n,\kappa+\kappa'}}\le\|\xi\|^2_{G_{n,\kappa}}\,\|\eta\|^2_{G_{n,\kappa'}}.
```

## Proof

**Notation.** Put $`\mu=\kappa+\kappa'`$, $`r_\tau=|n_\tau|`$, and $`S=\bigsqcup_{\tau\in\Phi}n_\tau`$. For $`\lambda\in\{\kappa,\kappa',\mu\}`$ write $`I_\lambda=I_{n,\lambda}`$. Over a coefficient ring $`A`$ (fixed by context) write $`b_{\lambda,i}=b_i^{A,n,\lambda}`$, $`i\in I_\lambda`$, for the [blockwise product of tableau minors](../definitions/grh_nabla_basis.md). For an array $`y\colon S\times\mathbb N\to A`$ write $`b_\lambda(y)=(b_{\lambda,i}(y))_{i\in I_\lambda}`$ for the [Weyl evaluation vector](../definitions/grh_weyl_eval.md). Write $`G_\lambda`$ for the [Weyl Gram matrix](../definitions/grh_weyl_gram.md) $`G_{n,\lambda}`$, also for its entrywise image in any ring. By the [definition](../definitions/grh_to_poly.md) of $`\mathrm{poly}`$, over $`\mathbb C`$,

```math
\mathrm{poly}_\lambda(v)=\sum_{i\in I_\lambda}(G_\lambda v)_i\,b_{\lambda,i}\qquad(v\in\mathbb C^{I_\lambda}). \qquad\text{(0)}
```

Kronecker products use ordered pairs of indices: $`(U\otimes V)_{(p,q),(p',q')}=U_{pp'}V_{qq'}`$ and $`(u\otimes v)_{(p,q)}=u_pv_q`$. We use the rules $`(U\otimes V)(u\otimes v)=Uu\otimes Vv`$, $`(U\otimes V)(U'\otimes V')=UU'\otimes VV'`$, $`(U\otimes V)^*=U^*\otimes V^*`$, and $`(u\otimes v)^{\mathsf T}(u'\otimes v')=(u^{\mathsf T}u')(v^{\mathsf T}v')`$. Each follows by expanding the finite sums. Here $`^*`$ is the conjugate transpose and $`^{\mathsf T}`$ the transpose.

**Claim 1 (extension principle and linear independence over $`\mathbb C`$).** Let $`\lambda`$ be any multiplicity function.
(a) If $`L,L'\colon\mathbb C^{I_\lambda}\to M`$ are $`\mathbb C`$-linear maps into a free $`\mathbb C`$-module $`M`$ and $`L(b_\lambda(y))=L'(b_\lambda(y))`$ for every array $`y\colon S\times\mathbb N\to\mathbb C`$, then $`L=L'`$.
(b) If $`d\in\mathbb C^{I_\lambda}`$ and $`\sum_kd_kb_{\lambda,k}=0`$ in $`\mathbb C[X]`$, then $`d=0`$.

*Proof.* (a) Apply the result that [Weyl evaluations with nonzero determinant product determine linear maps](grh_ext_weyl_eval.md). Take $`R=\mathbb C`$, the infinite subset $`s=\mathbb C`$, and the exponent $`e=0`$. Then the [product of block determinant powers](../definitions/grh_det_pow_2.md) $`\Delta^0_n`$ is a product of zeroth powers, so it equals $`1`$, and $`\Delta^0_n(y)=1\ne0`$ for every $`y`$. The hypothesis of that result is therefore our assumption, and it gives $`L=L'`$. (b) Let $`\ell(v)=\sum_kd_kv_k`$. Since evaluation $`\mathrm{ev}_y`$ at $`y`$ is a ring homomorphism, $`\ell(b_\lambda(y))=\mathrm{ev}_y\bigl(\sum_kd_kb_{\lambda,k}\bigr)=0`$ for every $`y`$. By (a) with $`L'=0`$ and $`M=\mathbb C`$ we get $`\ell=0`$, and evaluating at the standard basis vector $`\mathbf e_k`$ gives $`d_k=0`$. $`\square`$

**Claim 2 (products are semi-invariant).** Over $`\mathbb Z`$, for every $`p\in I_\kappa`$ and $`q\in I_{\kappa'}`$, the product $`b_{\kappa,p}b_{\kappa',q}`$ lies in the [module of Borel semi-invariants](../definitions/grh_nabla_fam.md) $`\nabla_{\mathbb Z,n,\mu}`$.

*Proof.* By the definition of $`b`$, the product $`f=b_{\kappa,p}b_{\kappa',q}`$ is a product over $`\tau\in\Phi`$ and $`0\le h< r_\tau`$ of $`\kappa_\tau(h)+\kappa'_\tau(h)=\mu_\tau(h)`$ minors of height $`h`$ in block $`\tau`$. Each such minor has the form $`\det(y_{(\tau,t_a),c})_{0\le a,c< h}`$ for some rows $`t_0,\dots,t_{h-1}\in n_\tau`$. Apply the Borel substitution $`y_{(\tau,t),c}\mapsto\sum_{i\le c}y_{(\tau,t),i}\beta_{\tau,i,c}`$, where the colour of the row $`(\tau,t)`$ is $`\tau`$. It is a ring homomorphism, so it acts factor by factor. The $`(a,c)`$ entry of the minor becomes $`\sum_{i\le c}y_{(\tau,t_a),i}\beta_{\tau,i,c}`$. Since $`c< h`$, only indices $`i< h`$ occur, so the substituted $`h\times h`$ matrix is $`Y_hB_h`$. Here $`Y_h=(y_{(\tau,t_a),i})_{a,i< h}`$, and $`B_h`$ is the upper triangular matrix with entries $`\beta_{\tau,i,c}`$ for $`i\le c`$ and $`0`$ for $`i>c`$, where $`i,c< h`$. Hence the minor is multiplied by $`\det B_h=\prod_{i< h}\beta_{\tau,i,i}`$. Multiplying over all factors, $`f`$ is multiplied by $`\prod_{\tau,i}\beta_{\tau,i,i}^{\ell(\tau,i)}`$ with

```math
\ell(\tau,i)=\sum_{h< r_\tau}\mu_\tau(h)\,[i< h]=\sum_{i< h< r_\tau}\mu_\tau(h).
```

This is the [diagram weight](../definitions/grh_diagram_weight.md) of $`\mu`$, which is the weight in the definition of $`\nabla_{\mathbb Z,n,\mu}`$. Factors with exponent $`0`$ equal $`1`$, so the product over all $`(\tau,i)`$ equals the product over the support of $`\ell`$. Hence $`f\in\nabla_{\mathbb Z,n,\mu}`$. $`\square`$

**Claim 3 (the comultiplication matrix).** Let $`s_\mu`$ be the chosen section of the [linear combination map](../definitions/grh_nabla_combination.md) $`c\mapsto\sum_kc_kb_{\mu,k}`$ from $`\mathbb Z^{I_\mu}`$ to $`\mathbb Z[X]`$. Define the integer matrix $`C`$, with rows indexed by $`I_\kappa\times I_{\kappa'}`$ and columns by $`I_\mu`$, by $`C_{(p,q),k}=s_\mu(b_{\kappa,p}b_{\kappa',q})(k)`$. We use the same letter for its entrywise image in $`\mathbb C`$. Then in $`\mathbb C[X]`$, and for every array $`y\colon S\times\mathbb N\to\mathbb C`$,

```math
\sum_{k\in I_\mu}C_{(p,q),k}\,b_{\mu,k}=b_{\kappa,p}\,b_{\kappa',q}, \qquad\text{(1)}
```

```math
C\,b_\mu(y)=b_\kappa(y)\otimes b_{\kappa'}(y). \qquad\text{(2)}
```

*Proof.* By Claim 2 and the [coordinate formula for semi-invariants](grh_sum_coords_nabla_basis.md), applied over $`\mathbb Z`$ with weight $`\mu`$, identity (1) holds in $`\mathbb Z[X]`$ with all $`b`$ taken over $`\mathbb Z`$. The coefficient map $`\mathbb Z[X]\to\mathbb C[X]`$ is a ring homomorphism fixing every variable. So it sends each determinant over $`\mathbb Z`$ to the same determinant over $`\mathbb C`$, hence sends $`b^{\mathbb Z,n,\lambda}_i`$ to $`b^{\mathbb C,n,\lambda}_i`$, and (1) follows over $`\mathbb C`$. Applying the ring homomorphism $`\mathrm{ev}_y`$ to (1) gives $`\sum_kC_{(p,q),k}b_{\mu,k}(y)=b_{\kappa,p}(y)b_{\kappa',q}(y)`$ for every $`(p,q)`$, which is (2). $`\square`$

**Claim 4 (the coefficient identity).** Put $`B=G_\kappa\otimes G_{\kappa'}`$ over $`\mathbb C`$ and $`y=\xi\otimes\eta\in\mathbb C^{I_\kappa\times I_{\kappa'}}`$. Then

```math
C^{\mathsf T}By=G_\mu\zeta. \qquad\text{(3)}
```

*Proof.* Put $`a=G_\kappa\xi`$ and $`c=G_{\kappa'}\eta`$; then $`By=a\otimes c`$. By (0), (1), and the hypothesis,

```math
\sum_{k}(G_\mu\zeta)_k\,b_{\mu,k}=\mathrm{poly}_\kappa(\xi)\mathrm{poly}_{\kappa'}(\eta)=\sum_{p,q}a_pc_q\,b_{\kappa,p}b_{\kappa',q}=\sum_k\Bigl(\sum_{p,q}a_pc_q\,C_{(p,q),k}\Bigr)b_{\mu,k}=\sum_k\bigl(C^{\mathsf T}(a\otimes c)\bigr)_k\,b_{\mu,k}.
```

By Claim 1(b) with $`\lambda=\mu`$, the coefficients agree: $`G_\mu\zeta=C^{\mathsf T}(a\otimes c)=C^{\mathsf T}By`$. $`\square`$

**Claim 5 (isometry).** Over $`\mathbb C`$,

```math
C^{\mathsf T}BC=G_\mu. \qquad\text{(4)}
```

*Proof.* Let $`\lambda`$ be a multiplicity function and $`x,y\colon S\times\mathbb N\to\mathbb C`$ arrays. By [evaluation of the Gram polynomial](grh_eval_to_poly.md), applied to the vector $`b_\lambda(y)`$ and the point $`x`$, and by the result that [the Gram polynomial of a Weyl evaluation vector is the Weyl kernel](grh_to_poly_weyl_eval.md),

```math
b_\lambda(x)^{\mathsf T}G_\lambda\,b_\lambda(y)=\mathrm{ev}_x\bigl(\mathrm{poly}_\lambda(b_\lambda(y))\bigr)=\mathrm{ev}_x f^+_\lambda(y^{\mathsf T}X). \qquad\text{(5)}
```

By the product formula defining the [Weyl kernel](../definitions/grh_weyl_kernel.md), $`f^+_\lambda(y^{\mathsf T}X)=\prod_\tau\prod_{h< r_\tau}D_{\tau,h}^{\lambda_\tau(h)}`$. Here $`D_{\tau,h}=\det\bigl(((Y_\tau^{\mathsf T}X_\tau)_{i,j})_{i,j< h}\bigr)`$ does not depend on $`\lambda`$. Since $`\mu_\tau(h)=\kappa_\tau(h)+\kappa'_\tau(h)`$, we get $`f^+_\mu(y^{\mathsf T}X)=f^+_\kappa(y^{\mathsf T}X)\,f^+_{\kappa'}(y^{\mathsf T}X)`$. Put $`Q=C^{\mathsf T}BC`$. Using (2) at $`x`$ and at $`y`$, the Kronecker rules, (5) three times, and the fact that $`\mathrm{ev}_x`$ is multiplicative,

```math
\begin{aligned}
b_\mu(x)^{\mathsf T}Q\,b_\mu(y)&=\bigl(b_\kappa(x)\otimes b_{\kappa'}(x)\bigr)^{\mathsf T}\bigl(G_\kappa b_\kappa(y)\otimes G_{\kappa'}b_{\kappa'}(y)\bigr)\\
&=\bigl(b_\kappa(x)^{\mathsf T}G_\kappa b_\kappa(y)\bigr)\bigl(b_{\kappa'}(x)^{\mathsf T}G_{\kappa'}b_{\kappa'}(y)\bigr)
=\mathrm{ev}_xf^+_\mu(y^{\mathsf T}X)=b_\mu(x)^{\mathsf T}G_\mu\,b_\mu(y).
\end{aligned}
```

Fix $`y`$. The linear forms $`v\mapsto v^{\mathsf T}Qb_\mu(y)`$ and $`v\mapsto v^{\mathsf T}G_\mu b_\mu(y)`$ on $`\mathbb C^{I_\mu}`$ agree at every $`b_\mu(x)`$. By Claim 1(a) with $`M=\mathbb C`$ they are equal; evaluating at the basis vectors gives $`Qb_\mu(y)=G_\mu b_\mu(y)`$. This holds for every $`y`$, so the linear maps $`v\mapsto Qv`$ and $`v\mapsto G_\mu v`$ into the free module $`\mathbb C^{I_\mu}`$ agree at every $`b_\mu(y)`$. By Claim 1(a) again, $`Q=G_\mu`$. $`\square`$

**Claim 6 ($`B`$ is Hermitian positive semidefinite).** $`B^*=B`$, and $`w^*Bw\ge0`$ for every $`w\in\mathbb C^{I_\kappa\times I_{\kappa'}}`$.

*Proof.* By [positive definiteness of the Weyl Gram matrix](grh_weyl_gram_pos_def.md), $`G_\kappa`$ and $`G_{\kappa'}`$ are Hermitian, with $`v^*G_\lambda v>0`$ for $`v\ne0`$. We show that a Hermitian matrix $`G`$ with this property, indexed by a finite set $`I`$, can be written $`G=R^*R`$. If $`I=\varnothing`$, take $`R`$ empty. Otherwise enumerate $`I`$. Since $`GG^*=G^2=G^*G`$, the one-element family $`\{G\}`$ consists of pairwise commuting normal matrices. By [simultaneous unitary diagonalization of commuting normal matrices](../library/horn_matrix_analysis/assets/lib_simultaneous_unitary_diagonalization_normal.md) there is a unitary $`U`$ with $`U^*GU=\Lambda`$ diagonal. Each diagonal entry is $`\Lambda_{ii}=u_i^*Gu_i`$ with $`u_i=U\mathbf e_i\ne0`$, so $`\Lambda_{ii}>0`$. With $`\Lambda^{1/2}=\mathrm{diag}(\Lambda_{ii}^{1/2})`$ and $`R=\Lambda^{1/2}U^*`$, we get $`R^*R=U\Lambda U^*=G`$. Writing $`G_\kappa=R^*R`$ and $`G_{\kappa'}=R'^*R'`$, the Kronecker rules give

```math
B=(R^*R)\otimes(R'^*R')=(R^*\otimes R'^*)(R\otimes R')=(R\otimes R')^*(R\otimes R').
```

Hence $`B^*=B`$ and $`w^*Bw=\|(R\otimes R')w\|^2\ge0`$. $`\square`$

**Conclusion.** The entries of $`C`$ are images of integers, hence real, so $`C^*=C^{\mathsf T}`$. Put $`x=C\zeta`$ and, as in Claim 4, $`y=\xi\otimes\eta`$. Write $`N_\zeta=\|\zeta\|^2_{G_{n,\mu}}`$, $`N_\xi=\|\xi\|^2_{G_{n,\kappa}}`$, and $`N_\eta=\|\eta\|^2_{G_{n,\kappa'}}`$. These are real numbers, and by the result that [the squared Weyl norm equals the complex Gram quadratic form](grh_coe_weyl_norm_sq.md) they equal $`\zeta^*G_\mu\zeta`$, $`\xi^*G_\kappa\xi`$, and $`\eta^*G_{\kappa'}\eta`$ in $`\mathbb C`$. By (4) and by (3),

```math
x^*Bx=\zeta^*C^{\mathsf T}BC\zeta=\zeta^*G_\mu\zeta=N_\zeta,\qquad x^*By=\zeta^*C^{\mathsf T}By=\zeta^*G_\mu\zeta=N_\zeta.
```

Since $`B^*=B`$ (Claim 6), $`y^*Bx=\overline{x^*B^*y}=\overline{x^*By}=N_\zeta`$. Expanding the double sum,

```math
y^*By=\sum_{p,p',q,q'}\overline{\xi_p\eta_q}\,(G_\kappa)_{pp'}(G_{\kappa'})_{qq'}\,\xi_{p'}\eta_{q'}=(\xi^*G_\kappa\xi)(\eta^*G_{\kappa'}\eta)=N_\xi N_\eta.
```

By Claim 6 applied to $`w=y-x`$,

```math
0\le(y-x)^*B(y-x)=y^*By-y^*Bx-x^*By+x^*Bx=N_\xi N_\eta-N_\zeta-N_\zeta+N_\zeta=N_\xi N_\eta-N_\zeta.
```

Hence $`\|\zeta\|^2_{G_{n,\kappa+\kappa'}}\le\|\xi\|^2_{G_{n,\kappa}}\,\|\eta\|^2_{G_{n,\kappa'}}`$. $`\square`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/Branching/BranchingVector.lean#L127-L134)

```lean
lemma _root_.weylNormSq_le_mul_of_toPoly_eq {ξ η ζ} (h : toPoly n (κ + κ') ζ = toPoly n κ ξ * toPoly
  n κ' η) : weylNormSq ζ ≤ weylNormSq ξ * weylNormSq η :=
```
