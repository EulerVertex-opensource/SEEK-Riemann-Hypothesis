---
type: lemma
title: "For clean data only graph Lagrangians carry nonzero zero terms of the doubled datum"
status: draft
source:
  kind: note
depends_on: [grh_zero_term_rho_k_adelic, grh_space_omega_u3f1, grh_rho_box_prod, grh_std_form_sum, grh_mat_preserves_std_form, grh_mul_coord_matrix_ne_zero, grh_name_eq_zero_of_invariant]
uses_definitions: [grh_weil_data, grh_space_2, grh_space_hom, grh_space_sum, grh_space_neg, grh_norm_neg_one_idele, grh_std_map, grh_box_prod, grh_splitting, grh_std_space_2, grh_splitting_zero_term, grh_space_theta, grh_aut_char, grh_pair_weil, grh_is_clean, grh_to_adele_2, grh_std_form_2, grh_k_adelic, grh_dual_frame, grh_coord_matrix, grh_g_mat, grh_space_omega, grh_space_u3f1, grh_vec_to_mat, grh_name, grh_is_schwartz_bruhat_2, grh_u_of, grh_mat_to_vec]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_graph_eq_of_zeroTerm_ne_zero"
  module: "Lib.SiegelWeil.RallisInner.SharpData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/RallisInner/SharpData.lean"
  lines: "115-139"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,m`$ be finite index sets with sign functions $`s\colon n\to\mathbb Z^\times`$ and $`t\colon m\to\mathbb Z^\times`$, and let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,m,t)`$. Write $`U(J_S)(E)=\{\delta\in\mathrm{GL}_n(E):\delta^*J_S\delta=J_S\}`$.

**The doubled space.** Let $`S^-`$ be the [negation](../definitions/grh_space_neg.md) of $`S`$ (Gram matrix $`-J_S`$, signs $`-s`$, frame $`\varepsilon_{\mathbb A}x_S`$ with $`\varepsilon_{\mathbb A}`$ the [chosen idele with finite part of norm](../definitions/grh_norm_neg_one_idele.md) $`-1`$) and let $`D=S\oplus S^-`$ be the [direct sum](../definitions/grh_space_sum.md), indexed by $`n\sqcup n`$, with Gram matrix $`J_D=\mathrm{diag}(J_S,-J_S)`$. Let $`\boxtimes\colon\mathcal S(\mathrm{Hom}(S,T))\times\mathcal S(\mathrm{Hom}(S^-,T))\to\mathcal S(\mathrm{Hom}(D,T))`$ be the [box product](../definitions/grh_box_prod.md) for the sign-compatible bijection $`(m\times n)\sqcup(m\times n)\to m\times(n\sqcup n)`$ sending the copy of $`(i,j)`$ in the $`k`$-th summand to $`(i,\iota_k(j))`$. Let $`N\colon\mathcal S(\mathrm{Hom}(S,T))\to\mathcal S(\mathrm{Hom}(S^-,T))`$, $`(N\varphi)(X)=\overline{\varphi(\varepsilon_{\mathbb A}^{-1}X)}`$, be the negation transport (the [semilinear transport](../definitions/grh_std_map.md) for complex conjugation along multiplication of the adelic coordinates by $`\varepsilon_{\mathbb A}^{-1}`$), and let $`c_{S,T}`$ be the number of modulus one fixed, by a choice, among those provided by [the conjugation property of the negation transport](grh_exists_theta_neg_source.md). The *doubled datum* of $`f',f\in\mathcal S(\mathrm{Hom}(S,T))`$ is $`\Delta(f',f)=f\boxtimes(c_{S,T}\,Nf')`$.

**Lagrangians and zero terms.** A Lagrangian of $`D`$ is an $`E`$-subspace $`L\subseteq E^{n\sqcup n}`$ such that $`y\in L`$ if and only if $`x^*J_Dy=0`$ for all $`x\in L`$. For such $`L`$ let $`Z_L\colon\mathcal S(\mathrm{Hom}(D,T))\to\mathbb C`$ be the zero term along $`L`$: with $`P_L=(k_L,l_L)`$ the complete splitting of $`D`$ indexed by $`\{1,\dots,r_L\}`$ whose Lagrangian (column span of $`k_L`$) is $`L`$, fixed by a choice, $`Z_L=\theta_{\mathrm{Hom}(I_\varnothing,T)}\circ Z_{P_L^T}`$, where $`P_L^T`$ is the [splitting](../definitions/grh_splitting.md) of $`\mathrm{Hom}(D,T)`$ relative to $`\mathrm{Hom}(I_\varnothing,T)`$ (with $`I_\varnothing`$ the [standard space](../definitions/grh_std_space_2.md) on the empty index set) with matrices $`J_T^{-1}\otimes(k_L^*J_D)^{\mathsf T}`$, $`1\otimes(l_L^*J_D)^{\mathsf T}`$ and the empty matrix, $`Z_{P_L^T}`$ is its [zero-term operator](../definitions/grh_splitting_zero_term.md), and $`\theta_{\mathrm{Hom}(I_\varnothing,T)}`$ is the [theta functional](../definitions/grh_space_theta.md). For $`\delta\in U(J_S)(E)`$ the graph

```math
L_\delta=\{(\delta v,-v):v\in E^n\}
```

is the Lagrangian of the complete splitting $`k_\delta=\begin{pmatrix}\delta\\-1\end{pmatrix}`$, $`l_\delta=\begin{pmatrix}\delta\\1\end{pmatrix}\tfrac12J_S^{-1}`$ of $`D`$.

Let $`a,b`$ be [automorphic characters](../definitions/grh_aut_char.md) of the norm-one adeles, let $`\omega_{a,b}`$ be the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) of the pair $`(S,T)`$, and let $`f\in\mathcal S(\mathrm{Hom}(S,T))`$ be [clean](../definitions/grh_is_clean.md). Let $`g\in G(E,s)`$, $`f'\in\mathcal S(\mathrm{Hom}(S,T))`$, and let $`L`$ be a Lagrangian of $`D`$ with

```math
Z_L\Bigl(\Delta\bigl(f',\,\omega_{a,b}(g,1)f\bigr)\Bigr)\ne0.
```

Then there is $`\delta\in U(J_S)(E)`$ with $`L_{\delta^{-1}}=L`$, that is, $`L=\{(\delta^{-1}v,-v):v\in E^n\}`$.

## Proof

**Conventions.** For a matrix $`M`$ over $`E`$ write $`M_{\mathbb A}`$ for its entrywise image under the [diagonal embedding](../definitions/grh_to_adele_2.md) $`\iota\colon E\to\mathbb A_E`$. The map $`\iota`$ is an injective ring homomorphism compatible with the involutions: at an infinite place $`w`$ the chosen embedding $`\Phi_w`$ satisfies $`\Phi_w(\bar a)=\overline{\Phi_w(a)}`$, because complex conjugation on a CM field commutes with every complex embedding, and on the finite adeles the involution is by definition the one induced from $`E`$. Hence $`(MM')_{\mathbb A}=M_{\mathbb A}M'_{\mathbb A}`$ for any compatible matrix $`M'`$, $`(M^*)_{\mathbb A}=(M_{\mathbb A})^*`$, and $`(M^{-1})_{\mathbb A}=(M_{\mathbb A})^{-1}`$ for invertible $`M`$. For a sign function $`r`$ write $`\varepsilon_r=J_{r,\mathbb A}`$ for the [standard form](../definitions/grh_std_form_2.md); it is diagonal with entries $`\pm1`$, so $`\varepsilon_r^*=\varepsilon_r`$ and $`\varepsilon_r^2=1`$. Kronecker products have entries $`(A\otimes B)_{(i,j),(k,l)}=A_{ik}B_{jl}`$, and for a matrix $`M`$ indexed by $`a\times b`$ we write $`\mathrm{vec}(M)`$ for the vector with $`\mathrm{vec}(M)_{(i,j)}=M_{ij}`$; its inverse is the [matrix of a vector](../definitions/grh_vec_to_mat.md) $`\mathrm{vec}^{-1}`$. Put $`J=J_S`$ and $`\gamma=\mathrm{mat}(g)`$, the [adelic matrix](../definitions/grh_g_mat.md) of $`g`$, so that $`\mathrm{mat}(g^{-1})=\gamma^{-1}`$.

**Claim 1 (Kronecker products).** Over a commutative ring, (a) $`(A\otimes B)(C\otimes D)=(AC)\otimes(BD)`$ whenever the products are defined, and (b) $`(A\otimes B^{\mathsf T})\mathrm{vec}(M)=\mathrm{vec}(AMB)`$ for $`A\in\mathrm{Mat}_{a\times b}`$, $`M\in\mathrm{Mat}_{b\times c}`$, $`B\in\mathrm{Mat}_{c\times d}`$.

*Proof.* (a) The $`((i,j),(k',l'))`$ entry of the left side is $`\sum_{k,l}A_{ik}B_{jl}C_{kk'}D_{ll'}=(AC)_{ik'}(BD)_{jl'}`$. (b) The $`(i,j)`$ entry of the left side is $`\sum_{k,l}A_{ik}(B^{\mathsf T})_{jl}M_{kl}=\sum_{k,l}A_{ik}M_{kl}B_{lj}=(AMB)_{ij}`$. $`\square`$

**Claim 2 (Gram matrices).** Let $`(J_V,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of signs $`r`$. Then $`J_V`$ is invertible over $`E`$, $`x^{-1}(J_V^{-1})_{\mathbb A}=\varepsilon_rx^*`$, and $`(J_V)_{\mathbb A}\,x=(x^{-1})^*\varepsilon_r`$.

*Proof.* Multiplying the Gram condition $`x^*(J_V)_{\mathbb A}x=\varepsilon_r`$ on the left by $`\varepsilon_r`$ gives $`(\varepsilon_rx^*)(J_V)_{\mathbb A}x=1`$, hence $`\varepsilon_rx^*(J_V)_{\mathbb A}=x^{-1}`$ and $`(x\varepsilon_rx^*)(J_V)_{\mathbb A}=1`$. A square matrix over a commutative ring with a left inverse is invertible, so $`\iota(\det J_V)=\det (J_V)_{\mathbb A}`$ is a unit of $`\mathbb A_E`$; in particular $`\det J_V\ne0`$ and $`J_V`$ is invertible, with $`((J_V)^{-1})_{\mathbb A}=(J_V)_{\mathbb A}^{-1}`$. Multiplying $`\varepsilon_rx^*(J_V)_{\mathbb A}=x^{-1}`$ on the right by $`(J_V)_{\mathbb A}^{-1}`$ gives the second identity, and multiplying the Gram condition on the left by $`(x^*)^{-1}=(x^{-1})^*`$ gives the third. $`\square`$

**Step 0 (set-up).** By the definitions of the [direct sum](../definitions/grh_space_sum.md) and the [negation](../definitions/grh_space_neg.md), $`D`$ has Gram matrix $`J_D=\mathrm{diag}(J,-J)`$, frame $`x_D=\mathrm{diag}(x_S,\varepsilon_{\mathbb A}x_S)`$ with $`x_D^{-1}=\mathrm{diag}(x_S^{-1},(\varepsilon_{\mathbb A}x_S)^{-1})`$, and signs $`s\sqcup(-s)`$; by [the block form of the standard form](grh_std_form_sum.md), $`\varepsilon_{s\sqcup(-s)}=\mathrm{diag}(\varepsilon_s,\varepsilon_{-s})`$. Write $`\varepsilon_D=\varepsilon_{s\sqcup(-s)}`$.

Let $`P_L=(k,l)`$ be the chosen complete splitting of $`D`$ indexed by $`\{1,\dots,r\}`$, $`r=r_L`$, whose $`k`$-columns span $`L`$. It is a [splitting](../definitions/grh_splitting.md) of $`D`$ relative to $`I_\varnothing`$, so its third matrix is empty and

```math
k^*J_Dk=0,\qquad l^*J_Dk=1_r,\qquad |n\sqcup n|=0+2r .
```

Thus $`r=|n|`$. Write $`k=\begin{pmatrix}K\\K'\end{pmatrix}`$ with $`K,K'\in\mathrm{Mat}_{n\times r}(E)`$. Then $`k^*J_Dk=K^*JK-K'^*JK'`$, so

```math
K^*JK=K'^*JK'. \qquad\text{(0.1)}
```

Put $`V=\mathrm{Hom}(S,T)`$ (index set $`m\times n`$) and $`H=\mathrm{Hom}(D,T)`$ (index set $`m\times(n\sqcup n)`$), the [Hom spaces](../definitions/grh_space_hom.md). By definition $`Z_L=\theta_{\mathrm{Hom}(I_\varnothing,T)}\circ Z_{P_L^T}`$, where $`P_L^T`$ is the splitting of $`H`$ relative to $`\mathrm{Hom}(I_\varnothing,T)`$ indexed by $`m\times\{1,\dots,r\}`$ whose first matrix is $`k_T=J_T^{-1}\otimes(k^*J_D)^{\mathsf T}`$.

**Step 1 (the isotropic frame of $`P_L^T`$ in adelic coordinates).** Put

```math
X=\varepsilon_tx_T^*\in\mathrm{GL}_m(\mathbb A_E),\qquad \Lambda=(x_D^{-1}k_{\mathbb A})^*\varepsilon_D\in\mathrm{Mat}_{r\times(n\sqcup n)}(\mathbb A_E).
```

By the [dual frame](../definitions/grh_dual_frame.md), $`X`$ is the inverse of the dual frame $`x_T^\vee=(x_T^{-1})^*\varepsilon_t`$; in particular $`X`$ is invertible. We claim that the [isotropic frame in standard coordinates](../definitions/grh_k_adelic.md) of $`P_L^T`$ is $`\tilde k_T=X\otimes\Lambda^{\mathsf T}`$. Indeed, the frame of $`H`$ has inverse $`x_H^{-1}=x_T^{-1}\otimes x_D^{\mathsf T}`$, so by Claim 1(a)

```math
\tilde k_T=x_H^{-1}(k_T)_{\mathbb A}=\bigl(x_T^{-1}\otimes x_D^{\mathsf T}\bigr)\bigl((J_T^{-1})_{\mathbb A}\otimes(k_{\mathbb A}^*(J_D)_{\mathbb A})^{\mathsf T}\bigr)=\bigl(x_T^{-1}(J_T^{-1})_{\mathbb A}\bigr)\otimes\bigl(k_{\mathbb A}^*(J_D)_{\mathbb A}x_D\bigr)^{\mathsf T}.
```

Claim 2 for $`T`$ gives $`x_T^{-1}(J_T^{-1})_{\mathbb A}=\varepsilon_tx_T^*=X`$, and Claim 2 for $`D`$ gives $`k_{\mathbb A}^*(J_D)_{\mathbb A}x_D=k_{\mathbb A}^*(x_D^{-1})^*\varepsilon_D=(x_D^{-1}k_{\mathbb A})^*\varepsilon_D=\Lambda`$.

**Step 2 (invariance of $`Z_L`$).** For every $`Z'\in\mathrm{Mat}_{m\times r}(\mathbb A_E)`$ and $`\Phi\in\mathcal S(H)`$,

```math
Z_L\bigl(\varrho_H(\mathrm{vec}(XZ'\Lambda))\Phi\bigr)=Z_L(\Phi),
```

where $`\varrho_H`$ are the [Heisenberg operators](../definitions/grh_space_u3f1.md) of $`H`$. Indeed, by Claim 1(b) and Step 1, $`\mathrm{vec}(XZ'\Lambda)=(X\otimes\Lambda^{\mathsf T})\mathrm{vec}(Z')=\tilde k_T\mathrm{vec}(Z')`$. By [invariance of the zero term along the isotropic frame](grh_zero_term_rho_k_adelic.md), applied to the splitting $`P_L^T`$ and the vector $`\mathrm{vec}(Z')`$, $`Z_{P_L^T}(\varrho_H(\tilde k_T\mathrm{vec}(Z'))\Phi)=Z_{P_L^T}(\Phi)`$; applying $`\theta_{\mathrm{Hom}(I_\varnothing,T)}`$ gives the claim.

**Step 3 (reduction).** We show: if $`u\in E^r`$ satisfies $`K'u=0`$, then $`Ku=0`$ (Steps 4 and 5), and consequently $`u=0`$. The last implication: if $`Ku=0`$ and $`K'u=0`$ then $`ku=0`$, so $`u=1_ru=l^*J_D(ku)=0`$.

Fix $`u\in E^r`$ with $`K'u=0`$ and put $`\xi=Ku\in E^n`$. By (0.1),

```math
\xi^*J\xi=u^*K^*JKu=u^*K'^*JK'u=(K'u)^*J(K'u)=0. \qquad\text{(3.1)}
```

The hypothesis that $`f`$ is [clean](../definitions/grh_is_clean.md) gives two cases.

**Step 4 (the definite case: $`s(i)=s(j)`$ for all $`i,j`$).** If $`n=\varnothing`$ then $`\xi=0`$. Otherwise all signs equal one value $`\sigma\in\{\pm1\}`$. Choose an infinite place $`w`$ of $`E`$, let $`x_w\in\mathrm{GL}_n(\mathbb C)`$ be the $`w`$-component of $`x_S`$ and $`J_w=\Phi_w(J)`$. The $`w`$-component of the Gram condition of $`S`$ is $`x_w^*J_wx_w=\sigma1_n`$. Put $`\eta=x_w^{-1}\Phi_w(\xi)\in\mathbb C^n`$. Then, using (3.1) and $`\Phi_w(\bar a)=\overline{\Phi_w(a)}`$,

```math
\sigma\sum_i|\eta_i|^2=\eta^*(x_w^*J_wx_w)\eta=\Phi_w(\xi)^*J_w\Phi_w(\xi)=\Phi_w(\xi^*J\xi)=0 .
```

Hence $`\eta=0`$, so $`\Phi_w(\xi)=x_w\eta=0`$, and since $`\Phi_w`$ is injective, $`\xi=0`$.

**Step 5 (the second case of cleanliness).** Now there are a set $`\mathfrak P`$ of finite places with $`\mathfrak P\cap\overline{\mathfrak P}=\varnothing`$, a function $`\Psi\colon\mathbb A_{E,f}^{m\times n}\to\mathbb C`$ that is [Schwartz–Bruhat above](../definitions/grh_is_schwartz_bruhat_2.md) $`\mathfrak P`$, a finite place $`w`$ such that $`\mathrm{vec}^{-1}(y)_w`$ has a left inverse over $`E_w`$ whenever $`\Psi(y)\ne0`$, and $`f_0\in\mathcal S(V)`$ with $`f=\mathcal N_{\mathfrak P}(\Psi)f_0`$, where $`\mathcal N_{\mathfrak P}`$ is the [naming map](../definitions/grh_name.md) of $`V`$. Suppose, for a contradiction, that $`\xi\ne0`$.

Let $`q=\{\star\}`$ be a one-point index set and regard $`u\in\mathrm{Mat}_{r\times q}(E)`$ and $`\xi\in\mathrm{Mat}_{n\times q}(E)`$ as column matrices. Put

```math
Y=\gamma^{-1}x_S^{-1}\xi_{\mathbb A}\in\mathrm{Mat}_{n\times q}(\mathbb A_E),\qquad W=(x_S^{-1}\xi_{\mathbb A})^*\varepsilon_s\in\mathrm{Mat}_{q\times n}(\mathbb A_E);
```

$`Y`$ is the [coordinate matrix](../definitions/grh_coord_matrix.md) $`g^{-1}\tilde\xi`$ of $`\xi`$.

*(5a) $`Y^*\varepsilon_s\gamma^{-1}=W`$.* By [preservation of the standard form](grh_mat_preserves_std_form.md), $`\gamma^*\varepsilon_s\gamma=\varepsilon_s`$; multiplying on the left by $`(\gamma^{-1})^*`$ and on the right by $`\gamma^{-1}`$ gives $`(\gamma^{-1})^*\varepsilon_s\gamma^{-1}=\varepsilon_s`$. Hence $`Y^*\varepsilon_s\gamma^{-1}=(x_S^{-1}\xi_{\mathbb A})^*(\gamma^{-1})^*\varepsilon_s\gamma^{-1}=(x_S^{-1}\xi_{\mathbb A})^*\varepsilon_s=W`$.

*(5b) $`u_{\mathbb A}^*\Lambda=[\,W\mid0\,]`$,* the matrix indexed by $`q\times(n\sqcup n)`$ whose block on the first copy of $`n`$ is $`W`$ and whose block on the second copy is $`0`$. Indeed $`ku=\begin{pmatrix}\xi\\K'u\end{pmatrix}=\begin{pmatrix}\xi\\0\end{pmatrix}`$, so by Step 0

```math
u_{\mathbb A}^*\Lambda=\bigl(x_D^{-1}(ku)_{\mathbb A}\bigr)^*\varepsilon_D=\begin{pmatrix}x_S^{-1}\xi_{\mathbb A}\\0\end{pmatrix}^*\mathrm{diag}(\varepsilon_s,\varepsilon_{-s})=[\,(x_S^{-1}\xi_{\mathbb A})^*\varepsilon_s\mid0\,]=[\,W\mid0\,].
```

*(5c) The intertwining.* Write $`\omega=\omega_{a,b}(g,1)`$, $`\varphi_2=c_{S,T}Nf'\in\mathcal S(\mathrm{Hom}(S^-,T))`$, $`F(\varphi)=\Delta(f',\omega\varphi)=(\omega\varphi)\boxtimes\varphi_2`$ and $`\ell=Z_L\circ F`$. Since $`\omega`$, $`\psi\mapsto\psi\boxtimes\varphi_2`$ and $`Z_L`$ are continuous and complex-linear, so is $`\ell\colon\mathcal S(V)\to\mathbb C`$. We claim that for every $`Z\in\mathrm{Mat}_{m\times q}(\mathbb A_E)`$ and $`\varphi\in\mathcal S(V)`$,

```math
F\bigl(\varrho_V(\mathrm{vec}(XZY^*\varepsilon_s))\varphi\bigr)=\varrho_H\bigl(\mathrm{vec}(XZu_{\mathbb A}^*\Lambda)\bigr)F(\varphi). \qquad\text{(5.1)}
```

By the definition of the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md), $`\omega=\chi\,\omega_V(h)`$ with the scalar $`\chi=a(\det1)b(\det g)^{-1}`$ and $`h=\rho_{\mathrm{Hom}}(g,1)`$, whose adelic matrix is $`1\otimes(\gamma^{-1})^{\mathsf T}`$; here $`\omega_V`$ is the [Weil representation](../definitions/grh_space_omega.md) of $`V`$. By Claim 1(b), $`(1\otimes(\gamma^{-1})^{\mathsf T})\mathrm{vec}(M)=\mathrm{vec}(M\gamma^{-1})`$. By [the commutation of the Weil and Heisenberg operators](grh_space_omega_u3f1.md) and linearity of $`\varrho_V`$, for $`M=XZY^*\varepsilon_s`$,

```math
\omega\bigl(\varrho_V(\mathrm{vec}M)\varphi\bigr)=\chi\,\varrho_V(\mathrm{vec}(M\gamma^{-1}))\,\omega_V(h)\varphi=\varrho_V(\mathrm{vec}(XZW))\,\omega\varphi,
```

using (5a) in the last step. Next, [the Heisenberg action on box products](grh_rho_box_prod.md), for the bijection $`(m\times n)\sqcup(m\times n)\to m\times(n\sqcup n)`$ of the box product and the vector $`\mathrm{vec}([\,XZW\mid0\,])`$, whose restrictions to the two summands are $`\mathrm{vec}(XZW)`$ and $`0`$, gives

```math
\varrho_H(\mathrm{vec}[\,XZW\mid0\,])(\psi\boxtimes\varphi_2)=\bigl(\varrho_V(\mathrm{vec}(XZW))\psi\bigr)\boxtimes\bigl(\varrho_{\mathrm{Hom}(S^-,T)}(0)\varphi_2\bigr)=\bigl(\varrho_V(\mathrm{vec}(XZW))\psi\bigr)\boxtimes\varphi_2,
```

because $`(\varrho(0)c)(x)=\beta(0,x)c(x)=c(x)`$, the bicharacter being $`1`$ at $`0`$. With $`\psi=\omega\varphi`$, and since $`[\,XZW\mid0\,]=XZ[\,W\mid0\,]=XZu_{\mathbb A}^*\Lambda`$ by (5b), this proves (5.1).

*(5d) Invariance of $`\ell`$.* Let $`z\in\mathbb A_E^{m\times q}`$ and $`\varphi\in\mathcal S(V)`$, and put $`Z=\mathrm{vec}^{-1}(z)`$. By Claim 1(b), $`(X\otimes(Y^*\varepsilon_s)^{\mathsf T})z=\mathrm{vec}(XZY^*\varepsilon_s)`$. By (5.1) and Step 2 with $`Z'=Zu_{\mathbb A}^*\in\mathrm{Mat}_{m\times r}(\mathbb A_E)`$,

```math
\ell\bigl(\varrho_V((X\otimes(Y^*\varepsilon_s)^{\mathsf T})z)\varphi\bigr)=Z_L\bigl(\varrho_H(\mathrm{vec}(XZ'\Lambda))F(\varphi)\bigr)=Z_L(F(\varphi))=\ell(\varphi).
```

*(5e) Nonvanishing.* Let $`y\in\mathbb A_{E,f}^{m\times n}`$ with $`\Psi(y)\ne0`$ and put $`M=\mathrm{vec}^{-1}(y)\in\mathrm{Mat}_{m\times n}(\mathbb A_{E,f})`$. Let $`\pi_w\colon\mathbb A_{E,f}\to E_w`$ be the projection to the $`w`$-component, a unital ring homomorphism to a field. By cleanliness, $`\pi_{w*}(M)=\mathrm{vec}^{-1}(y)_w`$ has a left inverse over $`E_w`$. Since $`\xi\ne0`$ and $`X\in\mathrm{GL}_m(\mathbb A_E)`$, [the nonvanishing of products with coordinate matrices](grh_mul_coord_matrix_ne_zero.md) (with $`p=m`$, $`c=\xi`$, $`R=E_w`$, $`\varphi=\pi_w`$) gives $`X_f^*\bigl(\mathrm{vec}^{-1}(y)\,Y_f\bigr)\ne0`$.

*(5f) Contradiction.* Steps (5d) and (5e) are the two hypotheses of [the vanishing of named data under an invariant functional](grh_name_eq_zero_of_invariant.md), for $`V=\mathrm{Hom}(S,T)`$, the place set $`\mathfrak P`$, the function $`\Psi`$, the matrices $`X\in\mathrm{Mat}_{m\times m}(\mathbb A_E)`$ and $`Y\in\mathrm{Mat}_{n\times q}(\mathbb A_E)`$, and the continuous linear functional $`\ell`$. Hence $`\ell(\mathcal N_{\mathfrak P}(\Psi)f_0)=0`$, that is,

```math
Z_L\Bigl(\Delta\bigl(f',\omega_{a,b}(g,1)f\bigr)\Bigr)=\ell(f)=0,
```

contradicting the hypothesis. Therefore $`\xi=0`$.

**Step 6 (an inverse of $`K'`$).** By Steps 3 to 5, the linear map $`E^r\to E^n`$, $`u\mapsto K'u`$, is injective. As $`r=|n|`$, both spaces have the same finite dimension, so by rank–nullity it is bijective. Let $`B\in\mathrm{Mat}_{r\times n}(E)`$ be the matrix of its inverse; then $`K'B=1_n`$.

**Step 7 (the isometry).** Put $`d=-KB\in\mathrm{Mat}_n(E)`$. By (0.1),

```math
d^*Jd=B^*K^*JKB=B^*K'^*JK'B=(K'B)^*J(K'B)=J .
```

Since $`J`$ is invertible (Claim 2), taking determinants gives $`\overline{\det d}\,\det J\,\det d=\det J\ne0`$, so $`\det d\ne0`$; thus $`d`$ [defines an element](../definitions/grh_u_of.md) of $`U(J_S)(E)`$. Let $`\delta=d^{-1}\in U(J_S)(E)`$, so $`\delta^{-1}=d`$ and $`L_{\delta^{-1}}=\{(dv,-v):v\in E^n\}`$. From $`d^*Jd=J`$ we also get $`d^*J=Jd^{-1}`$.

**Step 8 ($`L_{\delta^{-1}}=L`$).** *Inclusion $`L_{\delta^{-1}}\subseteq L`$.* For $`v\in E^n`$, $`k(-Bv)=\begin{pmatrix}-KBv\\-K'Bv\end{pmatrix}=\begin{pmatrix}dv\\-v\end{pmatrix}`$, which lies in the column span $`L`$ of $`k`$.

*Inclusion $`L\subseteq L_{\delta^{-1}}`$.* Let $`y=(y_1,y_2)\in L`$. Since $`L`$ is a Lagrangian and $`L_{\delta^{-1}}\subseteq L`$, every $`x=(dv,-v)`$ satisfies $`x^*J_Dy=0`$. Now $`J_Dy=(Jy_1,-Jy_2)`$, so

```math
0=x^*J_Dy=v^*d^*Jy_1+v^*Jy_2=v^*\bigl(Jd^{-1}y_1+Jy_2\bigr)\qquad(v\in E^n).
```

Taking $`v`$ to run through the standard basis vectors gives $`Jd^{-1}y_1+Jy_2=0`$, and since $`J`$ is invertible, $`y_2=-d^{-1}y_1`$. Hence $`y=(d(-y_2),-(-y_2))\in L_{\delta^{-1}}`$ with $`v=-y_2`$.

Therefore $`L_{\delta^{-1}}=L`$, that is, $`L=\{(\delta^{-1}v,-v):v\in E^n\}`$ with $`\delta\in U(J_S)(E)`$. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/RallisInner/SharpData.lean#L115-L139)

```lean
lemma exists_graph_eq_of_zeroTerm_ne_zero {a b f g f'} (hf : IsClean f) L (h :
  Lagrangian.zeroTerm T L (doubleDatum f' (pairWeil S T a b (g, 1) f)) ≠ 0) :
  ∃ δ, (graphSplitting S δ⁻¹).lagrangian = L := by
```

The section variables supply `{E n m : Type} [Field E] [CMType E] [WeilData E] [Fintype n] [Fintype m] {s t} {S : Space E n s} {T : Space E m t}`. In the same file, `doubleDatum f' f = f ⊠ (c • negSource.map f')` with `c = (exists_theta_negSource S T).choose` (line 56), and `graphSplitting S δ` (line 65) has `k = fromRows δ (-1)`, so its Lagrangian is $`L_\delta`$.
