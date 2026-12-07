---
type: lemma
title: "Integrability of the theta-kernel terms for a named rapid datum"
status: draft
source:
  kind: note
depends_on: [grh_exists_norm_name_le, grh_vac_elem_mem_finite_part, grh_space_height_pos, grh_exists_short_isotropic, grh_coord_matrix_mul_ne_zero, grh_vec_at_point_hom, grh_u3f1_apply, grh_apply_vec_at_point_add, grh_gap_theta_term_rat_embed_mul, grh_gap_tsum_enorm_mixed_term_le, grh_exists_rat_norm_le_height, lib_haar_measure_uniqueness, lib_adelic_finite_volume, grh_is_haar_measure_haar_u]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_aut_char, grh_g, grh_is_schwartz_bruhat_2, grh_is_rapid_datum, grh_coord_matrix, grh_vec_to_mat, grh_space_hom, grh_integrated, grh_name, grh_vac_elem, grh_space_theta, grh_pair_weil, grh_space_quot_measure, grh_theta_term, grh_splitting_zero_term, grh_heis_rep, grh_adelic_heis, grh_std_add_char, grh_raw_theta, grh_pair_theta_ker, grh_theta_kernel, grh_space_gamma, grh_rat_embed, grh_space_height, grh_space_move, grh_mat_to_vec, grh_rat_map, grh_vec_at_point, grh_space_finite_part, grh_weighted_norm, grh_fock_space, grh_is_cutoff, grh_k_adelic, grh_std_form_2, grh_haar_u, grh_formalization_conventions]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.Splitting.hasIntegrableTerms_integrated_name"
  module: "Lib.Weil.DualPair.FourierCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/FourierCoefficient.lean"
  lines: "111-132"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding at each infinite place](../definitions/grh_cm_type_2.md), equipped with [Weil data](../definitions/grh_weil_data.md). Let $`S`$, $`S_0`$ and $`T`$ be [Hermitian spaces with chosen adelic points](../definitions/grh_space_2.md) for $`(E,n,s)`$, $`(E,n_0,s_0)`$ and $`(E,n',s')`$, let $`D\in\mathrm{Spl}_p(S,S_0)`$ be a [splitting](../definitions/grh_splitting.md) with matrices $`k,l\in\mathrm{Mat}_{n\times p}(E)`$ (isotropic frames satisfying $`l^*J_Sk=I_p`$, where $`J_S`$ is the Gram matrix of $`S`$) and $`i\in\mathrm{Mat}_{n\times n_0}(E)`$, and let $`a,b\in\widehat{[U(1)]}`$ be [characters of the norm-one adeles](../definitions/grh_aut_char.md). Let $`P`$ be a set of finite places of $`E`$ disjoint from its conjugate, let $`\Psi\colon(\mathbb A_{E,f})^{n'\times n}\to\mathbb C`$ be [Schwartz–Bruhat above](../definitions/grh_is_schwartz_bruhat_2.md) $`P`$, let $`v`$ be a [rapid](../definitions/grh_is_rapid_datum.md) element of the archimedean vacuum model of the [Hom space](../definitions/grh_space_hom.md) $`H=\mathrm{Hom}(S,T)`$, and let $`\phi\colon\mathbb A_{E,f}\to R`$ be a ring homomorphism to a nontrivial commutative ring $`R`$. Let $`g\in G(E,s)`$ (the [adelic unitary group](../definitions/grh_g.md)) be such that for every $`y`$ with $`\Psi(y)\ne0`$, the transpose of the matrix obtained by applying $`\phi`$ entrywise to

```math
Y\,\bigl(g^{-1}\widetilde{(k\mid i)}\bigr)_f
```

has a left inverse over $`R`$. Here $`Y`$ is $`y`$ read as an $`n'\times n`$ matrix ([matrix of a function on index pairs](../definitions/grh_vec_to_mat.md)), $`g^{-1}\widetilde{(k\mid i)}`$ is the [coordinate matrix](../definitions/grh_coord_matrix.md) of the matrix with column blocks $`k`$ and $`i`$, and the subscript $`f`$ takes finite components. Put

```math
F=I_H(v)\bigl(\mathcal N_P(\Psi)\,\varphi^\circ_H\bigr)\in\mathcal S(H),
```

with $`I_H`$ the [integrated archimedean action](../definitions/grh_integrated.md), $`\mathcal N_P`$ the [naming map](../definitions/grh_name.md) and $`\varphi^\circ_H`$ the [vacuum element](../definitions/grh_vac_elem.md). Then

```math
\int^{-}\sum_{x\in\mathrm{Mat}_{n'\times p}(E)}\Bigl|\theta\Bigl(\bigl(\omega_{a,b}(g,h)F\bigr)\bigl[x_T^{-1}x_{\mathbb A}\bigr]\Bigr)\Bigr|\,d\mu_T(h)<\infty,
```

where $`\omega_{a,b}`$ is the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) on $`\mathcal S(H)`$, $`\mu_T`$ is the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) for $`T`$, $`x_S`$, $`x_{S_0}`$ and $`x_T`$ are the chosen adelic points of $`S`$, $`S_0`$ and $`T`$, subscript $`\mathbb A`$ denotes entrywise diagonal embedding into $`\mathbb A_E`$, and $`G\mapsto G[z]`$ is the source term of $`D`$ along an adelic $`n'\times p`$ matrix $`z`$: the zero term of the splitting induced by $`D`$ on $`\mathrm{Hom}(S,T)`$ over $`\mathrm{Hom}(S_0,T)`$, applied to $`\varrho_H(\mathrm{vec}W)G`$, where $`W\in\mathrm{Mat}_{n'\times n}(\mathbb A_E)`$ is uniquely determined by $`W(x_S^{-1}k_{\mathbb A})=z`$, $`W(x_S^{-1}l_{\mathbb A})=0`$ and $`W(x_S^{-1}i_{\mathbb A}x_{S_0})=0`$ (explicitly, $`W=z\tilde k^\vee`$ with $`\tilde k^\vee=(x_S^{-1}l_{\mathbb A})^*J_{s,\mathbb A}=l_{\mathbb A}^*(J_S)_{\mathbb A}x_S`$, where $`J_{s,\mathbb A}`$ is the [standard form](../definitions/grh_std_form_2.md)); $`\theta`$ is the [theta functional](../definitions/grh_space_theta.md) of $`\mathrm{Hom}(S_0,T)`$.

## Proof

**Notation.** Put $`H=\mathrm{Hom}(S,T)`$ and $`H_0=\mathrm{Hom}(S_0,T)`$, and let $`D_H`$ be the splitting of $`H`$ over $`H_0`$ induced by $`D`$, indexed by $`n'\times p`$. Subscripts $`\mathbb A`$ denote the entrywise diagonal adelic embedding $`\iota`$; we drop them when no confusion arises. As in the definition of the [theta kernel term](../definitions/grh_theta_term.md), let $`\tilde\ell=x_S^{-1}l_{\mathbb A}`$ and $`\tilde k^\vee=\tilde\ell^{\,*}J_{s,\mathbb A}`$, where $`l`$ is the isotropic frame of $`D`$ satisfying $`l^*J_Sk=I_p`$. For $`G\in\mathcal S(H)`$ and an adelic $`n'\times p`$ matrix $`Y`$ the source term is $`G[Y]=Z_{D_H}\bigl(\varrho_H(\mathrm{vec}(Y\tilde k^\vee))G\bigr)`$, with $`Z_{D_H}`$ the [zero term](../definitions/grh_splitting_zero_term.md). For $`f\in\mathcal S(H)`$, $`x\in\mathrm{Mat}_{n'\times p}(E)`$ and $`h\in G(E,s')`$ put

```math
\theta_f(x,h)=\theta_{H_0}\bigl((\omega_{a,b}(g,h)f)[x_T^{-1}x_{\mathbb A}]\bigr),
```

which is the theta kernel term $`\theta^D(x;g,h)`$ for $`T,a,b,f`$. We must show $`\int^-\sum_x|\theta_F(x,h)|\,d\mu_T(h)<\infty`$.

We use the following facts. The [Hom space](../definitions/grh_space_hom.md) $`H`$ has frame $`x_H=x_T\otimes(x_S^{-1})^{\mathsf T}`$ and Gram matrix $`J_T\otimes(J_S^{-1})^{\mathsf T}`$, and its standard form is $`\mathrm{diag}_{(\alpha,\eta)\in n'\times n}(s'(\alpha)s(\eta))`$ at each infinite place and the identity at the finite places. With the Kronecker rule $`(A\otimes B)\mathrm{vec}(M)=\mathrm{vec}(AMB^{\mathsf T})`$, we get $`x_H^{-1}\mathrm{vec}(M)=\mathrm{vec}(x_T^{-1}Mx_S)`$ for every adelic $`n'\times n`$ matrix $`M`$. For rational $`M`$ this is [the adelic coordinates in the Hom space](grh_vec_at_point_hom.md). The frames of $`D_H`$ are $`k_H=J_T^{-1}\otimes(k^*J_S)^{\mathsf T}`$ and $`l_H=1\otimes(l^*J_S)^{\mathsf T}`$. So $`k_H\mathrm{vec}(r)=\mathrm{vec}(J_T^{-1}rk^*J_S)`$ and $`l_H\mathrm{vec}(r)=\mathrm{vec}(rl^*J_S)`$. Their adelic versions are $`\tilde k_H=x_H^{-1}(k_H)_{\mathbb A}`$ and $`\tilde\ell_H=x_H^{-1}(l_H)_{\mathbb A}`$. From $`x_T^*J_Tx_T=J_{s'}`$, $`x_S^*J_Sx_S=J_s`$ and $`J_s^2=1`$ we get

```math
(x_T^{-1})^*J_{s'}x_T^{-1}=J_T,\qquad x_SJ_sx_S^*=J_S^{-1},\qquad l^*J_Sx_S=(x_S^{-1}l)^*(x_S^*J_Sx_S)=\tilde k^\vee .\qquad\text{(0)}
```

Finally, the [standard additive character](../definitions/grh_std_add_char.md) $`\psi_E`$ is trivial on $`\iota(E)`$. For $`a\in E`$ we have $`\psi_f(\iota_f(a))=\exp(2\pi i\mathrm{Tr}_{E/\mathbb Q}a)`$, taking $`a`$ itself in the definition of $`\psi_f`$. Also $`\sum_{w\mid\infty}2\mathrm{Re}\Phi_w(a)=\sum_w(\Phi_w(a)+\overline{\Phi_w(a)})=\mathrm{Tr}_{E/\mathbb Q}a`$, because $`E`$ is totally imaginary and the $`\Phi_w,\overline{\Phi_w}`$ run through all embeddings. So $`\psi_E(\iota(a))=1`$.

**Claim 1 (source terms are mixed terms).** For $`\xi\in\mathrm{Mat}_{n'\times p}(E)`$ and $`G\in\mathcal S(H)`$, $`G[x_T^{-1}\xi_{\mathbb A}]=Z_{D_H}\bigl(\varrho_H(\tilde\ell_H\iota(\mathrm{vec}\xi))G\bigr)`$. The right side is the mixed term of $`D_H`$ at $`\iota(\mathrm{vec}\xi)`$ in the notation of [the summability of rational mixed terms](grh_gap_tsum_enorm_mixed_term_le.md).

*Proof.* We have $`\tilde\ell_H\mathrm{vec}(\xi_{\mathbb A})=x_H^{-1}\mathrm{vec}(\xi l^*J_S)=\mathrm{vec}(x_T^{-1}\xi l^*J_Sx_S)=\mathrm{vec}(x_T^{-1}\xi\tilde k^\vee)`$ by (0). So both sides are $`Z_{D_H}`$ applied to the same vector. $`\square`$

**Claim 2 (polynomial bound).** There are $`C_1\in\mathbb R`$ and $`B\in\mathbb N`$ such that for all $`f\in\mathcal S(H)`$ and $`h\in G(E,s')`$,

```math
\sum_{x\in\mathrm{Mat}_{n'\times p}(E)}|\theta_f(x,h)|\le|C_1|\,\|f\|\mathrm{ht}_T(h)^B\qquad\text{(sum in }[0,\infty]).
```

*Proof.* Apply [the operator-norm bound at a rational translate](grh_exists_rat_norm_le_height.md) to the [theta kernel](../definitions/grh_pair_theta_ker.md) $`\mathcal K^{S,T}_{a,b}`$ on the Banach space $`\mathcal S(H)`$, whose representation is $`\omega_{a,b}`$, with $`g_0=g`$. Let $`B=a_0`$ be the resulting threshold exponent. For each $`h`$ there is $`\gamma'\in\Gamma_T`$ with $`\|\omega_{a,b}(g,\gamma'h)\|\le2^B\mathrm{ht}_T(h)^B`$. Write $`\gamma'=x_T^{-1}\gamma_0x_T`$ with $`\gamma_0\in U(J_T)(E)`$, the [rational embedding](../definitions/grh_rat_embed.md). By [covariance of the theta kernel term](grh_gap_theta_term_rat_embed_mul.md), $`\theta_f(x,h)=\theta_f(\gamma_0x,\gamma'h)`$. By Claim 1 and $`|\theta_{H_0}(G)|\le\|\theta_{H_0}\|\,\|G\|`$,

```math
|\theta_f(\gamma_0x,\gamma'h)|\le\|\theta_{H_0}\|\,\bigl\|Z_{D_H}\bigl(\varrho_H(\tilde\ell_H\iota(\mathrm{vec}(\gamma_0x)))f'\bigr)\bigr\|,\qquad f'=\omega_{a,b}(g,\gamma'h)f.
```

The map $`x\mapsto\gamma_0x`$ is injective on $`\mathrm{Mat}_{n'\times p}(E)`$, and the terms are nonnegative. So the sum over $`x`$ is at most $`\|\theta_{H_0}\|\sum_{\xi}\|Z_{D_H}(\varrho_H(\tilde\ell_H\iota(\mathrm{vec}\xi))f')\|`$, where $`\xi`$ runs over $`\mathrm{Mat}_{n'\times p}(E)\cong E^{n'\times p}`$. By [the summability of rational mixed terms](grh_gap_tsum_enorm_mixed_term_le.md) for $`D_H`$, this is at most $`\|\theta_{H_0}\|M\|f'\|\le\|\theta_{H_0}\|M2^B\mathrm{ht}_T(h)^B\|f\|`$, with $`M\ge0`$ independent of $`f'`$. Take $`C_1=\|\theta_{H_0}\|M2^B`$. $`\square`$

**Claim 3 (clearing denominators).** There is a nonzero $`d_0\in\mathbb N`$ such that every entry of $`d_0\bigl(g^{-1}\widetilde{(k\mid i)}\bigr)_f`$ lies in $`\widehat{\mathcal O}_E`$.

*Proof.* Take a finite adele $`\alpha`$. Its components are integral outside a finite set $`\Sigma`$ of places. For $`v\in\Sigma`$ some positive integer $`N_v`$ has $`N_v\alpha_v`$ integral, because $`E_v=\mathcal O_v[1/p_v]`$, where $`p_v`$ is the rational prime below $`v`$. Then $`N_\alpha=\prod_{v\in\Sigma}N_v`$ has $`N_\alpha\alpha\in\widehat{\mathcal O}_E`$. The matrix has finitely many entries, since $`n`$, $`p`$ and $`n_0`$ are finite. Let $`d_0`$ be the product of the $`N_\alpha`$ over its entries. $`\square`$

Put $`q=p\sqcup n_0`$ and $`c=d_0(k\mid i)\in\mathrm{Mat}_{n\times q}(E)`$.

**Claim 4 (invariance).** Let $`x\in\mathrm{Mat}_{n'\times p}(E)`$ and $`z\in\mathrm{Mat}_{n'\times q}(E)`$. Put $`Q=zc^*J_S`$ and $`u=\mathrm{vec}(x_T^{-1}Q_{\mathbb A}x_S)`$; this is the vector $`\mathrm{vec}`$ of the [adelic matrix](../definitions/grh_rat_map.md) of $`Q`$ in the frames of $`T`$ and $`S`$. Then for every $`G\in\mathcal S(H)`$,

```math
\theta_{H_0}\bigl((\varrho_H(u)G)[x_T^{-1}x_{\mathbb A}]\bigr)=\theta_{H_0}\bigl(G[x_T^{-1}x_{\mathbb A}]\bigr).
```

*Proof.* Use the evaluation $`G(y)=\theta^{\mathrm{raw}}(\varrho(y)G)`$ of the [zero-term definition](../definitions/grh_splitting_zero_term.md). Then $`\theta_{H_0}(G')=G'(0)`$ for $`G'\in\mathcal S(H_0)`$, by the definition of the [theta functional](../definitions/grh_space_theta.md). The zero-term formula at $`0`$ gives $`\theta_{H_0}(Z_{D_H}G'')=\int_{Q_0}G''(\tilde k_Hr(\mathfrak q))\,d\mu_{Q_0}(\mathfrak q)`$ for $`G''\in\mathcal S(H)`$, where $`Q_0=\mathbb A_E^{n'\times p}/E^{n'\times p}`$. Put $`w=\mathrm{vec}(x_T^{-1}x_{\mathbb A}\tilde k^\vee)`$. It suffices to show $`(\varrho_H(w)\varrho_H(u)G)(y)=(\varrho_H(w)G)(y)`$ for every $`y=\tilde k_Hr`$ with $`r\in\mathbb A_E^{n'\times p}`$. Then the two integrands agree.

By [the pointwise Heisenberg formula](grh_u3f1_apply.md), applied twice, $`(\varrho_H(w)\varrho_H(u)G)(y)=\beta(y,w)\beta(y+w,u)G(y+w+u)`$. The vector $`u=x_H^{-1}\mathrm{vec}(Q)`$ consists of the adelic coordinates of the rational vector $`\mathrm{vec}(Q)`$ of $`H`$ ([Hom coordinates](grh_vec_at_point_hom.md)). So [quasi-periodicity](grh_apply_vec_at_point_add.md) gives $`\beta(u,y+w)G(u+y+w)=G(y+w)`$. Since $`|\beta|=1`$ and $`(\varrho_H(w)G)(y)=\beta(y,w)G(y+w)`$,

```math
(\varrho_H(w)\varrho_H(u)G)(y)=\beta(v,u)\,\overline{\beta(u,v)}\,(\varrho_H(w)G)(y),\qquad v=y+w.
```

We show $`\beta(v,u)=\beta(u,v)=1`$. By the computation in Claim 1 and the Kronecker rule, $`v=\mathrm{vec}(x_T^{-1}Mx_S)`$ with $`M=J_T^{-1}rk^*J_S+x\,l^*J_S`$. For $`U=x_T^{-1}Qx_S`$ and $`V=x_T^{-1}Mx_S`$, the sum defining the bicharacter of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) of $`H`$ is

```math
\sum_{(a,b)}\overline{U_{ab}}\,(J_{s'})_{aa}(J_s)_{bb}\,V_{ab}=\mathrm{tr}(U^*J_{s'}VJ_s)=\mathrm{tr}(Q^*J_TMx_SJ_sx_S^*)=\mathrm{tr}(Q^*J_TMJ_S^{-1}),
```

by cyclicity of the trace and (0). Substituting $`M`$ gives $`\mathrm{tr}(Q^*rk^*)+\mathrm{tr}(Q^*J_Txl^*)`$. The first term is $`\mathrm{tr}((Qk)^*r)=0`$. Indeed $`Qk=d_0z\begin{pmatrix}k^*J_Sk\\ i^*J_Sk\end{pmatrix}=0`$ by the [splitting](../definitions/grh_splitting.md) identities $`k^*J_Sk=0`$ and $`i^*J_Sk=0`$. The second term is $`\iota(t_0)`$ with $`t_0=\mathrm{tr}(Q^*J_Txl^*)\in E`$. Hence $`\beta(v,u)=\psi_E(\iota(jt_0/2))=1`$. The sum for $`\beta(u,v)`$ is $`\mathrm{tr}(V^*J_{s'}UJ_s)=\overline{\mathrm{tr}(U^*J_{s'}VJ_s)}=\iota(\bar t_0)`$, so $`\beta(u,v)=\psi_E(\iota(j\bar t_0/2))=1`$. $`\square`$

**Step 1 (a uniform bound for finite partial sums).** For $`j\in q`$, the coordinates of the column $`c_j`$ at the [moved space](../definitions/grh_space_move.md) $`S\cdot g`$ are $`(x_Sg)^{-1}c_j=d_0\,(g^{-1}\widetilde{(k\mid i)})_{\cdot j}`$, with finite part integral by Claim 3. Let $`y_0`$ be the maximum of $`0`$ and the Euclidean norms of the archimedean parts of these coordinate vectors. Every column of $`c`$ then lies in the lattice ball of $`S\cdot g`$ of radius $`y_0`$. The numbers $`C_1,B,d_0,y_0`$ depend only on $`g`$ and the fixed data.

Apply [the weighted Fock moment bound](grh_exists_norm_name_le.md) with the column index sets $`\{\star\}`$ and $`q`$, $`f_0=\varphi^\circ_H`$ (in the finite part by [the vacuum lies in the finite part](grh_vac_elem_mem_finite_part.md)), $`N=0`$, $`A=B`$, the constant $`|C_1|`$ as its $`Y`$, and $`Z=y_0`$. It gives a constant $`C_2`$.

Now fix $`h\in G(E,s')`$ and a finite set $`t\subseteq\mathrm{Mat}_{n'\times p}(E)`$. For $`x\in t`$ let $`u_x=\overline{\theta_F(x,h)}/|\theta_F(x,h)|`$ if $`\theta_F(x,h)\ne0`$, and $`u_x=1`$ otherwise. Thus $`|u_x|=1`$ and $`u_x\theta_F(x,h)=|\theta_F(x,h)|`$. Let $`\ell_t=\sum_{x\in t}u_x\,\theta_{H_0}\circ(\cdot)[x_T^{-1}x_{\mathbb A}]`$, a continuous complex-linear functional on $`\mathcal S(H)`$, and $`L=\ell_t\circ\omega_{a,b}(g,h)`$. Then $`L(f)=\sum_{x\in t}u_x\theta_f(x,h)`$. We use $`\rho=1`$ and $`H_h=\mathrm{ht}_T(h)`$, which is positive by [positivity of the height](grh_space_height_pos.md), and check the hypotheses of the moment bound.

- $`\|v\|_{(B)}<\infty`$, because $`v`$ is [rapid](../definitions/grh_is_rapid_datum.md); also $`1\le\rho`$ and $`0< H_h`$.
- For every $`f`$, by Claim 2, $`|L(f)|\le\sum_{x\in t}|\theta_f(x,h)|\le\sum_x|\theta_f(x,h)|\le|C_1|\,\|f\|(\rho H_h)^B`$.
- Suppose $`H_h>2`$. By [a short isotropic vector](grh_exists_short_isotropic.md) for $`T`$ at $`h`$ there is a nonzero $`X\in\mathrm{Mat}_{n'\times\{\star\}}(E)`$ with $`X^*J_TX=0`$, whose column lies in the lattice ball of $`T\cdot h`$ of radius $`2/H_h`$. Take the matrices $`X`$ and $`c`$ with radii $`2/H_h`$ and $`y_0`$. Then: (1) the lattice conditions hold, and $`(2/H_h)y_0=Z\rho(2/H_h)`$. (2) $`X^*J_TX=0`$. (3) For every $`z\in\mathrm{Mat}_{n'\times q}(E)`$ and $`f`$, Claim 4 applied to each $`x\in t`$ and linearity give $`\ell_t(\varrho_H(u)f)=\ell_t(f)`$. (4) The first alternative holds. Let $`\Psi(y)\ne0`$ and $`M_y=Y(g^{-1}\widetilde{(k\mid i)})_f\in\mathrm{Mat}_{n'\times q}(\mathbb A_{E,f})`$, with $`Y`$ the matrix of $`y`$. By hypothesis $`\phi(M_y)^{\mathsf T}`$ has a left inverse over $`R`$. So [nonvanishing with a coordinate matrix](grh_coord_matrix_mul_ne_zero.md), for $`T`$, $`h`$, the nonzero $`X`$ and the identity of $`\mathrm{GL}_q(\mathbb A_E)`$, gives $`((h^{-1}\widetilde X)_f)^*M_y\ne0`$. Since $`(g^{-1}\tilde c)_f=d_0(g^{-1}\widetilde{(k\mid i)})_f`$ and $`d_0`$ is a unit of the $`\mathbb Q`$-algebra $`\mathbb A_{E,f}`$, $`((h^{-1}\widetilde X)_f)^*\,Y\,(g^{-1}\tilde c)_f=d_0((h^{-1}\widetilde X)_f)^*M_y\ne0`$.

The moment bound yields $`|L(F)|\le C_2\|v\|_{(B)}=:K_0`$, with $`K_0`$ independent of $`h`$ and $`t`$. Hence

```math
\sum_{x\in t}|\theta_F(x,h)|=\sum_{x\in t}u_x\theta_F(x,h)=L(F)\le|L(F)|\le K_0 .
```

**Step 2 (the integrand is bounded).** A sum of nonnegative terms over the countable set $`\mathrm{Mat}_{n'\times p}(E)`$ is the supremum of its finite partial sums. So Step 1 gives $`\sum_x|\theta_F(x,h)|\le K_0`$ for every $`h\in G(E,s')`$.

**Step 3 (finiteness of $`\mu_T`$ and conclusion).** By the definition of the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md), $`\mu_T=\beta\,\mu_G`$, where $`\mu_G`$ is the product of the [Cayley-chart measures](../definitions/grh_haar_u.md) $`\mu_{D_{s'}}`$ on the factors $`U(D_{s'};\mathbb C)`$ at the infinite places and the Haar measure of $`U(I_{n'};\mathbb A_{E,f})`$ giving mass one to $`K_f`$, and $`\beta`$ is the chosen cutoff for counting measure on $`\Gamma_T`$ (when one exists). We first show that $`\mu_G`$ is a Haar measure.

*Claim 5 (the Cayley-chart measure is a Haar measure).* Let $`J=D_{s'}`$ and $`U=U(J;\mathbb C)`$, a closed subgroup of $`\mathrm{GL}_{n'}(\mathbb C)`$, hence a locally compact Hausdorff second-countable group. Then $`\mu_J`$ is a Haar measure on $`U`$.

*Proof.* Since $`s'\colon n'\to\{-1,1\}`$, the diagonal matrix $`J=D_{s'}`$ satisfies $`J^*=J`$ and $`J^2=I`$. On $`U`$ we have $`g^{-1}=Jg^*J`$, which is continuous in $`g\in M_{n'}(\mathbb C)`$, so the subspace topology on $`U`$ from $`\mathrm{GL}_{n'}(\mathbb C)`$ agrees with the topology induced by the inclusion $`U\hookrightarrow M_{n'}(\mathbb C)`$. Hence [the Cayley-chart measure is a left Haar measure on the unitary group of a Hermitian involution](grh_is_haar_measure_haar_u.md) applies to $`(n',J)`$ and shows that $`\mu_J`$ is finite on compact sets, positive on nonempty open sets (in particular nonzero, as $`1\in U`$), and left-invariant on Borel sets. On a second-countable locally compact Hausdorff space every Borel measure that is finite on compact sets is regular, hence Radon (Rudin, *Real and Complex Analysis*, 3rd ed., Theorem 2.18). So $`\mu_J`$ is a nonzero left-invariant Radon measure, that is, a Haar measure in the sense of [Existence and uniqueness of Haar measure](../library/deitmar_harmonic_analysis/assets/lib_haar_measure_uniqueness.md). $`\square`$

So $`\mu_G`$ is the product of Haar measures of finitely many second-countable locally compact groups (finitely many infinite places, and $`G_f`$ is second countable by the [definition](../definitions/grh_g.md) of $`G`$). On such a product the Borel $`\sigma`$-algebra is the product $`\sigma`$-algebra, the product measure is left invariant under the product group, nonzero, and finite on compacta (a compact set lies in the product of its compact projections). By the same regularity theorem it is a Haar measure on $`G(E,s')`$. In particular $`\mu_G`$ is left $`\Gamma_T`$-invariant.

Conjugation $`g\mapsto x_Tgx_T^{-1}`$ is a topological group isomorphism from $`G(E,s')`$ onto the adelic points of the unitary group $`U(J_T)`$, because $`x_T^*J_Tx_T=J_{s'}`$. Here $`U(J_T)`$ is a connected reductive group over the maximal totally real subfield $`E^+`$ of $`E`$, and the conjugation carries $`\Gamma_T`$ onto the rational points $`U(J_T)(E^+)`$ and $`\mu_G`$ onto a Haar measure. This group has no nontrivial $`E^+`$-rational characters, because they factor through the determinant into the anisotropic norm-one torus. By [finite volume of adelic quotients](../library/borel_finiteness_properties/assets/lib_adelic_finite_volume.md), $`\Gamma_T`$ is discrete and $`\Gamma_T\backslash G(E,s')`$ has finite volume for the quotient of $`\mu_G`$ by counting measure; any Haar measure may be used, since Haar measures differ by a positive scalar. Pick an open neighborhood $`V`$ of $`1`$ in $`G(E,s')`$ with $`VV^{-1}\cap\Gamma_T=\{1\}`$. Since $`G(E,s')`$ is second countable, the pairwise disjoint nonempty open sets $`\delta V`$ ($`\delta\in\Gamma_T`$) show that $`\Gamma_T`$ is countable, and countably many right translates $`Vg_1,Vg_2,\dots`$ cover $`G(E,s')`$. Each $`Vg_k`$ meets each orbit $`\Gamma_T g`$ in at most one point (if $`v_2g_k=\delta v_1g_k`$ with $`\delta\in\Gamma_T`$ and $`v_1,v_2\in V`$, then $`\delta=v_2v_1^{-1}\in\Gamma_T\cap VV^{-1}=\{1\}`$), so the disjoint Borel sets $`\mathcal D_k=(Vg_k)\setminus\bigcup_{j< k}\Gamma_TVg_j`$ have union a Borel fundamental domain $`\mathcal D`$ for the left action of $`\Gamma_T`$ on $`G(E,s')`$, whose indicator is a [cutoff](../definitions/grh_is_cutoff.md) for counting measure on $`\Gamma_T`$. So a cutoff exists, and by item 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md) the chosen function $`\beta`$ is a measurable cutoff: $`\sum_{\delta\in\Gamma_T}\beta(\delta g')=1`$ for all $`g'`$. Unfolding, using $`G(E,s')=\bigsqcup_{\delta}\delta\mathcal D`$, the left $`\Gamma_T`$-invariance of $`\mu_G`$, and Tonelli's theorem for the countable sum of nonnegative measurable functions,

```math
\mu_T(G(E,s'))=\int\beta\,d\mu_G=\sum_{\delta\in\Gamma_T}\int_{\mathcal D}\beta(\delta g')\,d\mu_G(g')=\int_{\mathcal D}\sum_{\delta\in\Gamma_T}\beta(\delta g')\,d\mu_G(g')=\mu_G(\mathcal D)=\mathrm{vol}(\Gamma_T\backslash G(E,s'))<\infty .
```

By monotonicity of the lower integral and Step 2,

```math
\int^{-}\sum_x|\theta_F(x,h)|\,d\mu_T(h)\le K_0\,\mu_T(G(E,s'))<\infty. \qquad\blacksquare
```

## Formalization

```lean
lemma hasIntegrableTerms_integrated_name {P} (hP : P.IsConjDisjoint) {Ψ} (hΨ : IsSchwartzBruhat P Ψ)
  {v R} [CommRing R] [Nontrivial R] (φ : _ →+* R) (hv : IsRapidDatum v) {g} (h : ∀ y, Ψ y ≠ 0 →
  HasLeftInv ((vecToMat y * (S.coordMatrix g (D.k.fromCols D.i)).map (·.2)).map φ)ᵀ) :
  D.HasIntegrableTerms T a b (integrated _ v (name _ P Ψ (vacElem _))) g :=
```
