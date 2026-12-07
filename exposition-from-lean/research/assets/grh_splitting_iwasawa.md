---
type: lemma
title: "Iwasawa decomposition along a splitting"
status: draft
source:
  kind: note
depends_on: [grh_gap_exists_is_primitive_matrix_mul, grh_is_valuation_pair_ohat, grh_exists_orthonormal_ud4, grh_exists_i_c0, grh_exists_eq_radical_elt_mul_levi]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_k_adelic, grh_i_adelic, grh_splitting_levi, grh_g_of_mat, grh_to_adele_2, grh_std_form_2, grh_g, grh_g_mat, grh_mk_adelic_gl, grh_is_valuation_pair, grh_stably_unram]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.Splitting.iwasawa"
  module: "Lib.SiegelWeil.SingularForms.AdaptedHom"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/SingularForms/AdaptedHom.lean"
  lines: "65-79"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md) and a [Weil datum](../definitions/grh_weil_data.md) with distinguished element $`\jmath`$. Let $`n,n_0,p`$ be finite index sets with signs $`s,s_0`$, let $`W,W_0`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) of these signs, and let $`H\in\mathrm{Spl}_p(W,W_0)`$ be a [splitting](../definitions/grh_splitting.md). Write $`G=G(E,s)`$, $`\mathrm{mat}(g)`$ for the adelic matrix of $`g\in G`$, $`\tilde k`$ for the [adelic isotropic frame](../definitions/grh_k_adelic.md) of $`H`$, $`\tilde\iota`$ for its [adelic embedding](../definitions/grh_i_adelic.md), $`J_{s,\mathbb A},J_{s_0,\mathbb A}`$ for the [standard forms](../definitions/grh_std_form_2.md), $`C_i=J_{s_0,\mathbb A}\tilde\iota^*J_{s,\mathbb A}`$ and $`C_l=\tilde k^*J_{s,\mathbb A}`$, $`m_H\colon\mathrm{GL}_p(\mathbb A_E)\times G(E,s_0)\to G`$ for the [Levi homomorphism](../definitions/grh_splitting_levi.md), and $`\iota`$ for the [diagonal embedding](../definitions/grh_to_adele_2.md). For $`c\in\mathrm{Mat}_{n_0\times p}(\mathbb A_E)`$ and $`z\in\mathrm{Mat}_{p\times p}(\mathbb A_E)`$ let $`\mathsf n_H(c,z)\in G`$ be the [element with matrix](../definitions/grh_g_of_mat.md)

```math
1-\tilde\iota\,c\,C_l+\tilde k\,c^*J_{s_0,\mathbb A}\,C_i-\tilde k\,\iota(\tfrac12)\Bigl(\iota(\jmath^{-1})(z+z^*)+c^*J_{s_0,\mathbb A}\,c\Bigr)C_l .
```

Let $`K\subseteq G`$ be the subgroup of the $`g=(g_\infty,g_f)`$ such that, at every infinite place $`w`$, the component $`g_w\in U(\mathrm{diag}(s))(\mathbb C)`$ also satisfies $`g_w^*g_w=1`$, and such that $`g_f`$ has all entries in $`\widehat{\mathcal O}_E`$ (that is, $`g_f\in K_f=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$).

Let $`g\in G`$ and let $`\mathrm{wt}\colon p\to\mathbb N`$ be a weight function (the default is $`\mathrm{wt}=0`$). Then there are $`\kappa\in K`$ and $`b\in\mathrm{GL}_p(\mathbb A_E)`$ such that

1. $`b_{ij}=0`$ for all $`i,j\in p`$ with $`\mathrm{wt}(j)<\mathrm{wt}(i)`$;
2. $`\mathrm{mat}(g\kappa)\,\tilde k=\tilde k\,b`$;
3. there are $`c\in\mathrm{Mat}_{n_0\times p}(\mathbb A_E)`$, $`z\in\mathrm{Mat}_{p\times p}(\mathbb A_E)`$ and $`u\in G(E,s_0)`$ with $`g\kappa=\mathsf n_H(c,z)\,m_H(b,u)`$.

## Proof

**Conventions.** Write $`\mathbb A=\mathbb A_E=\bigl(\prod_{w\mid\infty}\mathbb C\bigr)\times\mathbb A_{E,f}`$ and $`\mathbb A_f=\mathbb A_{E,f}`$. For a matrix $`M`$ over $`\mathbb A`$ let $`M_w\in\mathrm{Mat}(\mathbb C)`$ be its component at the infinite place $`w`$ and $`M_f`$ its finite component. Both $`M\mapsto M_w`$ and $`M\mapsto M_f`$ are induced by ring homomorphisms, so they respect sums and products. Two adelic matrices are equal if and only if all their components agree. The involution of $`\mathbb A`$ is complex conjugation at the infinite components and the involution induced by CM conjugation on $`\mathbb A_f`$. Hence $`(M^*)_w=(M_w)^*`$ and $`(M^*)_f=(M_f)^*`$. Complex conjugation of the CM field $`E`$ commutes with every complex embedding, a standard property of CM fields. So the [diagonal embedding](../definitions/grh_to_adele_2.md) satisfies $`\iota(\bar a)=\overline{\iota(a)}`$, and $`\iota(B)^*=\iota(B^*)`$ for matrices $`B`$ over $`E`$. By the definition of the [standard form](../definitions/grh_std_form_2.md), $`(J_{s,\mathbb A})_w=\mathrm{diag}(s)`$ and $`(J_{s,\mathbb A})_f=1_n`$. By the definitions of $`G`$ [↗](../definitions/grh_g.md) and of [the adelic matrix](../definitions/grh_g_mat.md), for $`g=((g_w)_w,g_f)\in G`$ we have $`\mathrm{mat}(g)_w=g_w\in U(\mathrm{diag}(s))(\mathbb C)`$ and $`\mathrm{mat}(g)_f=g_f`$ with $`g_f^*g_f=1`$. Moreover $`\mathrm{mat}(gh)=\mathrm{mat}(g)\mathrm{mat}(h)`$.

Let $`\widehat{\mathcal O}=\widehat{\mathcal O}_E\subseteq\mathbb A_f`$. As a ring it is the product $`\prod_v\mathcal O_v`$ of the rings of integers of the completions $`E_v`$ over all finite places $`v`$ of $`E`$. The involution maps $`\widehat{\mathcal O}`$ onto itself, since conjugation carries $`\mathcal O_v`$ onto $`\mathcal O_{\bar v}`$. The image of $`\mathcal O_E`$ lies in $`\widehat{\mathcal O}`$. A matrix $`X`$ over $`\mathbb A_f`$ is *primitive* if its entries lie in $`\widehat{\mathcal O}`$ and it has a left inverse with entries in $`\widehat{\mathcal O}`$. A $`p\times p`$ matrix $`b`$ over a ring is *wt-triangular* if $`b_{ij}=0`$ whenever $`\mathrm{wt}(j)<\mathrm{wt}(i)`$. For a commutative ring $`S`$ with involution and $`A\in\mathrm{Mat}_n(S)`$, put $`U(A)=\{h\in\mathrm{GL}_n(S):h^*Ah=A\}`$, a group.

Write $`\tilde\ell=x^{-1}\iota(l)`$ and $`C_k=\tilde\ell^*J_{s,\mathbb A}`$, where $`(k,l,i)`$ are the matrices of the [splitting](../definitions/grh_splitting.md) $`H`$, and $`(J,x)`$ are the Gram matrix and adelic point of $`W`$ [↗](../definitions/grh_space_2.md). Thus $`\tilde k=x^{-1}\iota(k)`$, as in the definition of the [adelic isotropic frame](../definitions/grh_k_adelic.md).

**Claim 1 (frame facts).** $`\tilde k^*J_{s,\mathbb A}\tilde k=0`$ and $`C_k\tilde k=1_p`$. Consequently, for every infinite place $`w`$, $`\tilde k_w^*\mathrm{diag}(s)\tilde k_w=0`$ and $`(C_k)_w\tilde k_w=1_p`$. At the finite adeles, $`\tilde k_f^*\tilde k_f=0`$ and $`(C_k)_f\tilde k_f=1_p`$.

*Proof.* From $`x^*\iota(J)x=J_{s,\mathbb A}`$ and the invertibility of $`x`$ we get $`(x^{-1})^*J_{s,\mathbb A}x^{-1}=\iota(J)`$. Hence

```math
\tilde k^*J_{s,\mathbb A}\tilde k=\iota(k)^*(x^{-1})^*J_{s,\mathbb A}x^{-1}\iota(k)=\iota(k^*Jk)=0,\qquad C_k\tilde k=\iota(l)^*(x^{-1})^*J_{s,\mathbb A}x^{-1}\iota(k)=\iota(l^*Jk)=\iota(1_p)=1_p ,
```

by the splitting identities $`k^*Jk=0`$ and $`l^*Jk=1_p`$. Taking components gives the rest. $`\square`$

**Claim 2 (abstract reduction).** Let $`S`$ be a commutative ring with involution, $`A\in\mathrm{Mat}_n(S)`$, and $`K_0\in\mathrm{Mat}_{n\times p}(S)`$, $`C_0\in\mathrm{Mat}_{p\times n}(S)`$ with $`K_0^*AK_0=0`$ and $`C_0K_0=1_p`$. Let $`\mathcal P`$ be a property of $`n\times p`$ matrices over $`S`$ and $`\mathcal C`$ a set of $`n\times n`$ matrices over $`S`$. Assume:

- (hP) for every $`X\in\mathrm{Mat}_{n\times p}(S)`$ with a left inverse over $`S`$ there is a wt-triangular $`b\in\mathrm{GL}_p(S)`$ with $`\mathcal P(Xb)`$;
- (hW) whenever $`\mathcal P(X)`$, $`\mathcal P(Y)`$, $`X^*AX=0`$ and $`Y^*AY=0`$, there is $`\kappa\in\mathcal C`$ with $`\kappa X=Y`$.

Then for every $`u\in U(A)`$ there are $`\kappa\in\mathcal C`$ and a wt-triangular $`b\in\mathrm{GL}_p(S)`$ with $`u\kappa K_0=K_0b`$.

*Proof.* (2a) First we show that the wt-triangular elements of $`\mathrm{GL}_p(S)`$ form a subgroup. Let $`\mathcal T`$ be the set of wt-triangular $`p\times p`$ matrices. It contains $`1_p`$ and is closed under sums and scalar multiples. It is also closed under products: if $`\mathrm{wt}(j)<\mathrm{wt}(i)`$, then every term $`a_{im}c_{mj}`$ of $`(ac)_{ij}`$ vanishes, since either $`\mathrm{wt}(m)<\mathrm{wt}(i)`$, so $`a_{im}=0`$, or $`\mathrm{wt}(m)\ge\mathrm{wt}(i)>\mathrm{wt}(j)`$, so $`c_{mj}=0`$. If $`a\in\mathcal T`$ is invertible, then by the Cayley–Hamilton theorem over the commutative ring $`S`$, $`\mathrm{adj}(a)`$ is a polynomial in $`a`$ with coefficients in $`S`$. Hence $`a^{-1}=\det(a)^{-1}\mathrm{adj}(a)\in\mathcal T`$.

(2b) For $`h\in U(A)`$ put $`X_h=h^{-1}K_0`$. It has the left inverse $`C_0h`$, because $`C_0hh^{-1}K_0=C_0K_0=1_p`$. By (hP) choose a wt-triangular $`b_h\in\mathrm{GL}_p(S)`$ with $`\mathcal P(X_hb_h)`$. Since $`h^{-1}\in U(A)`$,

```math
(X_hb_h)^*A(X_hb_h)=b_h^*K_0^*\bigl((h^{-1})^*Ah^{-1}\bigr)K_0b_h=b_h^*(K_0^*AK_0)b_h=0 .
```

Apply (hW) to $`X=X_1b_1=K_0b_1`$ and $`Y=X_ub_u=u^{-1}K_0b_u`$. This gives $`\kappa\in\mathcal C`$ with $`\kappa K_0b_1=u^{-1}K_0b_u`$. Multiply on the left by $`u`$ and on the right by $`b_1^{-1}`$ to get $`u\kappa K_0=K_0b`$ with $`b=b_ub_1^{-1}`$. This $`b`$ is invertible and, by (2a), wt-triangular. $`\square`$

**Claim 3 (weighted Gram–Schmidt).** Let $`X\in\mathrm{Mat}_{n\times p}(\mathbb C)`$ have a left inverse. Then there is a wt-triangular $`b\in\mathrm{GL}_p(\mathbb C)`$ with $`(Xb)^*(Xb)=1_p`$.

*Proof.* Enumerate $`p=\{j_1,\dots,j_r\}`$ so that $`\mathrm{wt}(j_1)\le\dots\le\mathrm{wt}(j_r)`$. The columns $`x_{j_1},\dots,x_{j_r}`$ of $`X`$ are linearly independent, because $`X`$ has a left inverse. Gram–Schmidt orthonormalization in this order yields orthonormal vectors $`q_1,\dots,q_r`$ with $`q_t\in\mathrm{span}(x_{j_1},\dots,x_{j_t})`$ and a nonzero coefficient of $`x_{j_t}`$, so $`q_t=\sum_{m\le t}\beta_{mt}x_{j_m}`$ with $`\beta_{tt}\ne0`$. Define $`b_{j_mj_t}=\beta_{mt}`$ for $`m\le t`$ and $`b_{j_mj_t}=0`$ for $`m>t`$. In the enumeration, $`b`$ is upper triangular with nonzero diagonal, hence invertible. Column $`j_t`$ of $`Xb`$ is $`q_t`$, so $`(Xb)^*(Xb)=1_p`$. If $`\mathrm{wt}(j_t)<\mathrm{wt}(j_m)`$, then $`m>t`$ by the monotonicity of the enumeration, so $`b_{j_mj_t}=0`$. Thus $`b`$ is wt-triangular. $`\square`$

**Claim 4 (archimedean transitivity).** Let $`\Sigma=\mathrm{diag}(s)`$ and $`K_\Sigma=\{\kappa\in U(\Sigma)(\mathbb C):\kappa^*\kappa=1\}`$. Let $`X,Y\in\mathrm{Mat}_{n\times p}(\mathbb C)`$ satisfy $`X^*X=Y^*Y=1_p`$ and $`X^*\Sigma X=Y^*\Sigma Y=0`$. Then there is $`\kappa\in K_\Sigma`$ with $`\kappa X=Y`$.

*Proof.* Let $`n_\pm=\{i:s_i=\pm1\}`$, and write $`X_\pm`$, $`Y_\pm`$ for the rows of $`X`$, $`Y`$ indexed by $`n_\pm`$. Then $`X^*X=X_+^*X_++X_-^*X_-`$ and $`X^*\Sigma X=X_+^*X_+-X_-^*X_-`$, so $`X_+^*X_+=X_-^*X_-=\tfrac12 1_p`$, and likewise for $`Y`$. Thus the columns of $`\sqrt2X_+`$ and of $`\sqrt2Y_+`$ are orthonormal families of $`p`$ vectors in $`\mathbb C^{n_+}`$. Extend each to an orthonormal basis of $`\mathbb C^{n_+}`$. This gives unitary matrices $`U_X,U_Y`$ whose columns indexed by the first $`p`$ basis positions are those of $`\sqrt2X_+`$ and $`\sqrt2Y_+`$. Then $`\kappa_+=U_YU_X^{-1}`$ is unitary and $`\kappa_+X_+=Y_+`$, since $`U_X^{-1}\sqrt2X_+`$ and $`U_Y^{-1}\sqrt2Y_+`$ are the same coordinate inclusion. In the same way there is a unitary $`\kappa_-`$ on $`\mathbb C^{n_-}`$ with $`\kappa_-X_-=Y_-`$. Let $`\kappa`$ act as $`\kappa_\pm`$ on the coordinates $`n_\pm`$. Then $`\kappa^*\kappa=1`$, and $`\kappa`$ commutes with $`\Sigma`$, which is $`+1`$ on $`n_+`$ and $`-1`$ on $`n_-`$. Hence $`\kappa^*\Sigma\kappa=\Sigma\kappa^*\kappa=\Sigma`$, so $`\kappa\in K_\Sigma`$, and $`\kappa X=Y`$. $`\square`$

**Claim 5 (finite normalization).** Let $`X\in\mathrm{Mat}_{n\times p}(\mathbb A_f)`$ have a left inverse over $`\mathbb A_f`$. Then there is a wt-triangular $`b\in\mathrm{GL}_p(\mathbb A_f)`$ with $`Xb`$ primitive.

*Proof.* By [the valuation-pair lemma](grh_is_valuation_pair_ohat.md), $`\widehat{\mathcal O}\subseteq\mathbb A_f`$ is a [valuation pair](../definitions/grh_is_valuation_pair.md). So [the primitive-normalization lemma](grh_gap_exists_is_primitive_matrix_mul.md), with $`A=\mathbb A_f`$, $`R=\widehat{\mathcal O}`$, $`k=p`$ and the given $`\mathrm{wt}`$, gives exactly this. $`\square`$

**Claim 6 (finite transitivity on isotropic primitive frames).** Let $`X,Y\in\mathrm{Mat}_{n\times p}(\mathbb A_f)`$ be primitive with $`X^*X=Y^*Y=0`$. Then there is $`\kappa\in K_f`$ with $`\kappa X=Y`$.

*Proof.* (6a) *Completion.* Let $`P\in\mathrm{Mat}_{n\times m}(\widehat{\mathcal O})`$ have a left inverse $`L`$ over $`\widehat{\mathcal O}`$. Then $`|m|\le|n|`$. Moreover, for every finite set $`r`$ with $`|m|+|r|=|n|`$ there is $`V\in\mathrm{Mat}_{n\times r}(\widehat{\mathcal O})`$ such that $`[P\,|\,V]`$ (columns indexed by $`m\sqcup r`$) has a two-sided inverse with entries in $`\widehat{\mathcal O}`$. Indeed, take components $`P_v,L_v`$ in $`\prod_v\mathcal O_v`$, so $`L_vP_v=1`$. Reduce modulo the maximal ideal of $`\mathcal O_v`$ to the residue field $`k_v`$. Then $`\bar L_v\bar P_v=1`$, so the columns of $`\bar P_v`$ are linearly independent in $`k_v^n`$. This gives $`|m|\le|n|`$; there is at least one finite place. Extend these columns by vectors $`\bar c_t`$, $`t\in r`$, to a basis of $`k_v^n`$. Lift the $`\bar c_t`$ to columns over $`\mathcal O_v`$, forming $`V_v`$. After a fixed bijection $`m\sqcup r\cong n`$, the square matrix $`[P_v\,|\,V_v]`$ has determinant reducing to a nonzero element of $`k_v`$. So its determinant is a unit of $`\mathcal O_v`$, and by the adjugate formula its inverse has entries in $`\mathcal O_v`$. Put $`V=(V_v)_v`$. Then $`[P\,|\,V]`$ and the matrix of the componentwise inverses have entries in $`\prod_v\mathcal O_v=\widehat{\mathcal O}`$ and are mutually inverse.

(6b) *Hyperbolic partner.* Let $`X`$ be primitive with $`X^*X=0`$, and let $`L`$ be a left inverse over $`\widehat{\mathcal O}`$. By [the lemma](grh_exists_i_c0.md) on $`i`$ and $`\omega`$, which applies because $`E`$ is [stably unramified](../definitions/grh_stably_unram.md) as part of the [Weil datum](../definitions/grh_weil_data.md), there is $`\omega\in\mathcal O_E`$ with $`\omega+\bar\omega=1`$; we view it in $`\widehat{\mathcal O}`$. Put $`Z_0=L^*`$, with entries in $`\widehat{\mathcal O}`$, so $`Z_0^*X=LX=1_p`$ and $`X^*Z_0=1_p`$. Put $`\Sigma_0=Z_0^*Z_0`$, a Hermitian matrix. Fix a total order on $`p`$, and let $`T`$ be the $`p\times p`$ matrix with $`T_{ij}=(\Sigma_0)_{ij}`$ for $`i< j`$, $`T_{ii}=\omega(\Sigma_0)_{ii}`$, and $`T_{ij}=0`$ for $`i>j`$. Since $`\Sigma_0`$ is Hermitian, $`(\Sigma_0)_{ii}=\overline{(\Sigma_0)_{ii}}`$ and $`\overline{(\Sigma_0)_{ji}}=(\Sigma_0)_{ij}`$. Hence $`T+T^*=\Sigma_0`$: the diagonal entries are $`(\omega+\bar\omega)(\Sigma_0)_{ii}`$. Let $`Z=Z_0-XT`$, with entries in $`\widehat{\mathcal O}`$. Then

```math
Z^*X=Z_0^*X-T^*X^*X=1_p,\qquad X^*Z=1_p,\qquad Z^*Z=\Sigma_0-Z_0^*XT-T^*X^*Z_0+T^*X^*XT=\Sigma_0-T-T^*=0 .
```

(6c) *Orthonormal complement.* Let $`P=[X\,|\,Z]`$, with columns indexed by $`p\sqcup p`$. By (6b), $`P^*P=\mathsf H:=\begin{pmatrix}0&1_p\\1_p&0\end{pmatrix}`$, and $`\mathsf H^2=1`$, so $`\mathsf HP^*`$ is a left inverse of $`P`$ with entries in $`\widehat{\mathcal O}`$. By (6a), $`2|p|\le|n|`$. Fix once and for all a finite set $`r`$ with $`2|p|+|r|=|n|`$; it depends only on $`n`$ and $`p`$. Let $`V`$ be as in (6a), so $`Q_0=[X\,|\,Z\,|\,V]`$ is invertible over $`\widehat{\mathcal O}`$. Put $`V'=V-X(Z^*V)-Z(X^*V)`$. Using $`X^*X=Z^*Z=0`$ and $`X^*Z=Z^*X=1_p`$,

```math
X^*V'=X^*V-X^*Z\,X^*V=0,\qquad Z^*V'=Z^*V-Z^*X\,Z^*V=0 .
```

We have $`Q_1:=[X\,|\,Z\,|\,V']=Q_0\mathsf U`$, where $`\mathsf U`$ is the block matrix with identity diagonal blocks, $`(1,3)`$ block $`-Z^*V`$, $`(2,3)`$ block $`-X^*V`$, and all other blocks zero. The matrix $`\mathsf U`$ is invertible over $`\widehat{\mathcal O}`$; the inverse changes the signs of these two blocks. So $`Q_1`$ is invertible over $`\widehat{\mathcal O}`$. Its Gram matrix is block diagonal:

```math
Q_1^*Q_1=\begin{pmatrix}\mathsf H&0\\0&\Sigma'\end{pmatrix},\qquad \Sigma'=V'^*V' .
```

Since $`Q_1^*`$ has the inverse $`(Q_1^{-1})^*`$ with entries in $`\widehat{\mathcal O}`$, the matrix $`Q_1^*Q_1`$ has an inverse $`N`$ with entries in $`\widehat{\mathcal O}`$. The $`(r,r)`$ blocks of $`(Q_1^*Q_1)N=1`$ and $`N(Q_1^*Q_1)=1`$ give $`\Sigma'N_{rr}=N_{rr}\Sigma'=1_r`$, because the off-diagonal blocks of $`Q_1^*Q_1`$ vanish. So $`\Sigma'`$ is Hermitian, invertible over $`\mathbb A_f`$, and $`\Sigma'`$ and $`\Sigma'^{-1}`$ have entries in $`\widehat{\mathcal O}`$. By [the orthonormalization lemma](grh_exists_orthonormal_ud4.md) over $`\widehat{\mathcal O}`$ (with $`I=r`$; $`E`$ contains a primitive $`5040`$th root of unity), there is $`k_r\in\mathrm{GL}_r(\mathbb A_f)`$ with $`k_r`$ and $`k_r^{-1}`$ integral and $`k_r^*\Sigma'k_r=1_r`$. Put $`Q_X=Q_1\mathrm{diag}(1_p,1_p,k_r)=[X\,|\,Z\,|\,V'k_r]`$. It is invertible over $`\widehat{\mathcal O}`$, and

```math
Q_X^*Q_X=\begin{pmatrix}\mathsf H&0\\0&1_r\end{pmatrix}=:G_0 .
```

(6d) *Transitivity.* Apply (6b) and (6c) to $`Y`$ as well, with the same $`r`$, to get $`Q_Y`$ invertible over $`\widehat{\mathcal O}`$, with first block of columns $`Y`$ and $`Q_Y^*Q_Y=G_0`$. Put $`\kappa=Q_YQ_X^{-1}`$, an $`n\times n`$ matrix with entries in $`\widehat{\mathcal O}`$ and inverse $`Q_XQ_Y^{-1}`$. Then

```math
\kappa^*\kappa=(Q_X^{-1})^*G_0Q_X^{-1}=(Q_X^{-1})^*Q_X^*Q_XQ_X^{-1}=1_n .
```

So $`\kappa\in G_f`$, and $`\kappa\in K_f`$ since its entries lie in $`\widehat{\mathcal O}`$. Let $`\varepsilon`$ be the inclusion of the first block $`p`$ into $`p\sqcup p\sqcup r`$. Then $`X=Q_X\varepsilon`$ and $`Y=Q_Y\varepsilon`$, so $`\kappa X=Q_YQ_X^{-1}Q_X\varepsilon=Y`$. $`\square`$

**Assembly.** Let $`g=((g_w)_w,g_f)\in G`$.

*Infinite places.* Fix an infinite place $`w`$. Apply Claim 2 with $`S=\mathbb C`$ (complex conjugation), $`A=\mathrm{diag}(s)`$, $`K_0=\tilde k_w`$, $`C_0=(C_k)_w`$, $`\mathcal P(X)\colon X^*X=1_p`$, $`\mathcal C=K_{\mathrm{diag}(s)}`$ and $`u=g_w\in U(\mathrm{diag}(s))`$. The hypotheses $`K_0^*AK_0=0`$ and $`C_0K_0=1`$ hold by Claim 1, (hP) holds by Claim 3, and (hW) holds by Claim 4. This gives $`\kappa_w\in K_{\mathrm{diag}(s)}`$ and a wt-triangular $`b_w\in\mathrm{GL}_p(\mathbb C)`$ with $`g_w\kappa_w\tilde k_w=\tilde k_wb_w`$.

*Finite adeles.* Apply Claim 2 with $`S=\mathbb A_f`$, $`A=1_n`$, $`K_0=\tilde k_f`$, $`C_0=(C_k)_f`$, $`\mathcal P`$ = primitive, $`\mathcal C=K_f`$ and $`u=g_f\in U(1_n)`$. Here Claim 1, Claim 5 and Claim 6 supply the hypotheses. This gives $`\kappa_f\in K_f`$ and a wt-triangular $`b_f\in\mathrm{GL}_p(\mathbb A_f)`$ with $`g_f\kappa_f\tilde k_f=\tilde k_fb_f`$.

*Gluing.* Let $`\kappa=((\kappa_w)_w,\kappa_f)`$. It lies in $`G`$ because $`\kappa_w\in U(\mathrm{diag}(s))`$ and $`\kappa_f\in G_f`$, and it lies in $`K`$ because each $`\kappa_w`$ satisfies $`\kappa_w^*\kappa_w=1`$ and $`\kappa_f\in K_f`$. Let $`b`$ be the [adelic matrix with components](../definitions/grh_mk_adelic_gl.md) $`b_w`$ at the infinite places and $`b_f`$ at the finite adeles. Multiplication in $`\mathbb A`$ is componentwise, so the matrix with components $`b_w^{-1}`$ and $`b_f^{-1}`$ is a two-sided inverse, and $`b\in\mathrm{GL}_p(\mathbb A_E)`$.

1. If $`\mathrm{wt}(j)<\mathrm{wt}(i)`$, then $`(b_{ij})_w=(b_w)_{ij}=0`$ for all $`w`$ and $`(b_{ij})_f=(b_f)_{ij}=0`$, so $`b_{ij}=0`$.
2. We have $`\mathrm{mat}(g\kappa)\tilde k=\mathrm{mat}(g)\mathrm{mat}(\kappa)\tilde k`$. Its component at $`w`$ is $`g_w\kappa_w\tilde k_w=\tilde k_wb_w=(\tilde kb)_w`$, and its finite component is $`g_f\kappa_f\tilde k_f=\tilde k_fb_f=(\tilde kb)_f`$. Hence $`\mathrm{mat}(g\kappa)\tilde k=\tilde kb`$.
3. By item 2, [the radical-times-Levi factorization](grh_exists_eq_radical_elt_mul_levi.md), applied to the element $`g\kappa`$ and the matrix $`a=b`$, gives $`c\in\mathrm{Mat}_{n_0\times p}(\mathbb A_E)`$, $`e\in\mathrm{Mat}_{p\times p}(\mathbb A_E)`$, $`t\in\mathrm{GL}_p(\mathbb A_E)`$ and $`g_0\in G(E,s_0)`$ with $`g\kappa=\mathsf n_H(c,e)\,m_H(t,g_0)`$ and $`t=b`$ as matrices. There, $`\mathsf n_H(c,e)`$ is defined by the same formula as in the statement. An element of $`\mathrm{GL}_p(\mathbb A_E)`$ is determined by its matrix, so $`t=b`$, and $`g\kappa=\mathsf n_H(c,z)\,m_H(b,u)`$ with $`z=e`$ and $`u=g_0`$.

This proves the lemma. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/SingularForms/AdaptedHom.lean#L65-L79)

```lean
lemma iwasawa g (wt : p → ℕ := 0) : ∃ κ ∈ maxCompact E s, ∃ b, b.1.BlockTriangular wt ∧
    H.ActsOnFrame (g * κ) b.1 ∧ ∃ c z u, g * κ = H.radicalElt c z * H.levi (b, u) := by
```
