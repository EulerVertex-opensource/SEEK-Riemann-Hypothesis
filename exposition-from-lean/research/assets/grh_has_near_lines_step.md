---
type: lemma
title: "One unfolding step moves the lattice lines by at most one step above Q"
status: draft
source:
  kind: note
depends_on: [grh_exists_splitting_const_term, grh_grade_of_string_reversal, grh_zero_term_fin_spec, grh_zero_term_fin_support, grh_omega_integrated, grh_space_omega_u3f1, grh_fin_coord_hom_at_point, grh_gram_x_fin, grh_on_hom_snd, grh_j_inv_eq_graded_gram, grh_gap_exists_is_primitive_matrix_mul, grh_is_valuation_pair_ohat]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_grading_2, grh_const_term_at_t, grh_integrated, grh_fin_heis_op, grh_std_lattice_2, grh_string_map, grh_grade_of, grh_graded_gram, grh_string_reversal, grh_space_hom, grh_hom_at_point, grh_hom_heis_op, grh_fin_coord, grh_mat_to_vec, grh_splitting, grh_k_adelic, grh_zero_term_fin, grh_splitting_zero_term, grh_space_omega, grh_space_u3f1, grh_g_mat, grh_twisted_pair_weil, grh_pair_weil, grh_grading_const_term, grh_space_theta, grh_semichar, grh_fin_vec_2, grh_is_valuation_pair]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Grading.HasNearLines.step"
  module: "New.Seesaw.LinesStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/LinesStep.lean"
  lines: "57-94"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md) and a [Weil datum](../definitions/grh_weil_data.md), whose finite idele is $`\alpha\in\mathbb A_{E,f}^\times`$. Let $`\iota,\iota',X,X'`$ be finite sets, $`\varepsilon\colon\iota\to\mathbb Z^\times`$, $`\varepsilon'\colon\iota'\to\mathbb Z^\times`$, $`s,s'\in\mathbb N`$ and $`N\in E`$. Let $`V,V'`$ be [spaces](../definitions/grh_space_2.md) for $`(E,\iota,\varepsilon)`$ and $`(E,\iota',\varepsilon')`$ with finite frames $`x_{V,f}`$, $`x_{V',f}`$, let $`Y`$ be a [grading](../definitions/grh_grading_2.md) of $`V`$ with parameters $`(N,X,s)`$, bijection $`e`$ and constant $`c_Y\in E`$, and let $`Y'`$ be a grading of $`V'`$ with parameters $`(N,X',s')`$ and bijection $`e'`$.

*Conventions.* For a finite place $`w`$ of $`E`$ let $`\mathrm{ord}_w`$ be the additive valuation of $`E_w`$ normalized so that a uniformizer has order $`1`$, and for $`u\in\mathbb A_{E,f}^\times`$ put $`\mathrm{ord}_w(u)=\mathrm{ord}_w(u_w)`$. The bar denotes the involution of $`\mathbb A_{E,f}`$ induced by CM conjugation, and $`\bar w`$ the conjugate place. For $`y\in G_f(E,\iota)`$, an *adapted basis of $`Y`$ at $`y`$&#8203;* is a pair $`(B,\beta)`$ with $`B\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$ and $`\beta\colon\{0,\dots,s-1\}\to\mathbb A_{E,f}^\times`$ such that

- $`B`$ is block triangular for the flag order $`o`$ of $`e`$: $`B_{pq}=0`$ whenever $`o(q)< o(p)`$, where $`o(e(b))=4b+1`$ for a string index $`b`$ and $`o(e(z))=2s`$ for $`z\in X`$;
- $`B^{-1}x_{V,f}\,y\in\mathrm{GL}_\iota(\widehat{\mathcal O}_E)`$;
- $`B_{e(b),e(b)}=\beta_b`$ for every string index $`b`$.

For $`a\in\mathbb A_{E,f}^\times`$, a finite set $`Q`$ of finite places and $`n,k\in\mathbb N`$, say that *$`Y`$ has near lines $`(a,Q,n,k)`$ at $`y`$&#8203;* if there is an adapted basis $`(B,\beta)`$ of $`Y`$ at $`y`$ such that for every string index $`b`$ and every finite place $`w`$,

```math
\bigl|\mathrm{ord}_w(\beta_b)-\mathrm{ord}_w\bigl((a/\bar a)^n c_b\bigr)\bigr|\le\begin{cases}k,&w\in Q\text{ or }\bar w\in Q,\\0,&\text{otherwise,}\end{cases}
```

where $`c_b=1`$ if $`s`$ is odd, $`c_b=a^{-1}`$ if $`s`$ is even and $`2b< s`$, and $`c_b=\bar a`$ otherwise. The same notions are used for $`Y'`$.

Let $`a\in\mathbb A_{E,f}^\times`$, let $`Q`$ be a finite set of finite places, let $`m,m',k\in\mathbb N`$, let $`x\in G(E,\varepsilon)`$ and $`x'\in G(E,\varepsilon')`$ with finite components $`x_f,x'_f`$, let $`\mu=(\mu_L)_L`$ be a family, indexed by finite sets $`L`$, of continuous circle-valued characters of the norm-one ideles of $`E`$ trivial on the rational norm-one elements, let $`H=\mathrm{Hom}(V,V')`$, let $`t`$ be a vector of the archimedean model of $`H`$, let $`f\in\mathcal S(H)`$, and let $`b\in\mathbb A_{E,f}^\times`$. Assume:

1. $`Y`$ has near lines $`(a,Q,m,k)`$ at $`x_f`$;
2. $`m=m'`$ if $`s`$ is odd and $`m=m'+1`$ if $`s`$ is even;
3. $`s'+1=s`$;
4. $`v_w(c_Y)=v_w\bigl((a\bar a)_w\bigr)`$ for every finite place $`w`$, with $`v_w`$ the multiplicative valuation;
5. $`C^{\mathsf T}_{Y,Y'}(x,x')\ne0`$, where $`C^{\mathsf T}_{Y,Y'}`$ is the [constant term at the string map](../definitions/grh_const_term_at_t.md) for the characters $`\mu`$ and the datum $`I_H(t)(f)`$, with $`I_H`$ the [integrated Heisenberg action](../definitions/grh_integrated.md);
6. $`\mathrm{ord}_w(b)\le\mathrm{ord}_w\bigl(\overline{\alpha/a}\bigr)+[w\in Q]`$ for every finite place $`w`$, where $`[w\in Q]`$ is $`1`$ if $`w\in Q`$ and $`0`$ otherwise;
7. $`\varrho_f(by)f=f`$ for every $`y`$ in the [standard lattice](../definitions/grh_std_lattice_2.md) $`\widehat{\mathcal O}_E^{\,\iota'\times\iota}`$, where $`\varrho_f`$ is the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) of $`H`$;
8. every adapted basis $`(B',\beta')`$ of $`Y'`$ at $`x'_f`$ satisfies $`\mathrm{ord}_w(\beta'_b)+\mathrm{ord}_{\bar w}(\beta'_{s'-1-b})\ge0`$ for every string index $`b`$ of $`Y'`$ and every finite place $`w`$.

Then $`Y'`$ has near lines $`(a,Q,m',k+1)`$ at $`x'_f`$.

## Proof

**Notation.** Write $`A=\mathbb A_{E,f}`$ and $`R=\widehat{\mathcal O}_E\subseteq A`$. For a matrix $`M`$ over $`A`$, $`M^*`$ is its conjugate transpose, taken with the involution $`u\mapsto\bar u`$ of $`A`$. Since $`R`$ is stable under the involution, matrices with entries in $`R`$ (called *integral*) are closed under sums, products and $`{}^*`$. $`\mathrm{GL}_n(R)`$ is the set of invertible matrices over $`A`$ for which both the matrix and its inverse are integral. For $`u,v\in A^\times`$ and a finite place $`w`$ we have $`\mathrm{ord}_w(uv)=\mathrm{ord}_w u+\mathrm{ord}_w v`$, and $`\mathrm{ord}_w(\bar u)=\mathrm{ord}_{\bar w}(u)`$, because the involution restricts to an isomorphism of valued fields $`E_{\bar w}\to E_w`$. Moreover $`u\in R`$ if and only if $`\mathrm{ord}_w(u)\ge0`$ for all $`w`$. Every element of $`E^\times`$ lies in $`A^\times`$. Write $`[\,\cdot\,]`$ for the indicator of a condition, and put $`\delta(w)=[w\in Q\text{ or }\bar w\in Q]`$, so that $`\delta(\bar w)=\delta(w)`$.

Let $`e,e'`$ be the bijections of $`Y,Y'`$, let $`o,o'`$ be their flag orders, and write $`\mathrm{gr}=\mathrm{gr}_Y`$ and $`\mathrm{gr}'=\mathrm{gr}_{Y'}`$ for their [grades](../definitions/grh_grade_of.md). Thus $`\mathrm{gr}`$ is $`0`$ on $`e(X)`$ and $`\mathrm{gr}(e(a))=s-1-2a`$, and similarly for $`\mathrm{gr}'`$ with $`s'`$. Let $`\mathsf T=\mathsf T_{Y,Y'}`$ be the [string map](../definitions/grh_string_map.md). Its only possibly nonzero entries are $`\mathsf T_{e'(a),e(a)}=t_a`$ for $`a<\min(s,s')`$, where $`t_a=u_av_a\in E`$ with

```math
u_a=\begin{cases}1,&(s\text{ odd}\iff 2a+1< s),\\ c_Y,&\text{otherwise},\end{cases}\qquad v_a=\begin{cases}-N,&2a+1=s,\\ 1,&\text{otherwise}.\end{cases}
```

By hypothesis 3, $`s=s'+1`$, so $`\min(s,s')=s'`$.

**Claim 1 (flag-triangular matrices).** Let $`\lambda`$ be a finite set, let $`\theta\colon\lambda\to\mathbb N`$, and let $`B\in\mathrm{GL}_\lambda(A)`$ satisfy $`B_{pq}=0`$ whenever $`\theta(q)<\theta(p)`$. Then $`(B^{-1})_{pq}=0`$ whenever $`\theta(q)<\theta(p)`$. If moreover $`p`$ is the only index with the value $`\theta(p)`$, then $`B_{pp}(B^{-1})_{pp}=1`$.

*Proof.* Fix a field $`F`$ and let $`\mathcal T(F)`$ be the set of $`\lambda\times\lambda`$ matrices over $`F`$ with the same vanishing property. It is an $`F`$-subspace containing $`1`$, and it is closed under products. Indeed, if $`M,M'\in\mathcal T(F)`$ and $`\theta(q)<\theta(p)`$, then in $`\sum_rM_{pr}M'_{rq}`$ every term vanishes, since either $`\theta(r)<\theta(p)`$ or $`\theta(q)<\theta(r)`$. For a finite place $`w`$, the component $`B_w\in\mathrm{GL}_\lambda(E_w)`$ lies in $`\mathcal T(E_w)`$. Left multiplication by $`B_w`$ is an injective linear endomorphism of the finite-dimensional space $`\mathcal T(E_w)`$, hence surjective. So $`B_wC=1`$ for some $`C\in\mathcal T(E_w)`$, and then $`C=B_w^{-1}`$. The $`w`$-component of $`(B^{-1})_{pq}`$ is $`(B_w^{-1})_{pq}`$, and an element of $`A`$ vanishes if all its components do. This proves the first assertion. For the second, take a nonzero term $`B_{pr}(B^{-1})_{rp}`$ of $`(BB^{-1})_{pp}`$. It needs $`\theta(p)\le\theta(r)`$ and, by the first assertion, $`\theta(r)\le\theta(p)`$, so $`r=p`$. Hence $`1=B_{pp}(B^{-1})_{pp}`$. $`\square`$

The flag order $`o`$ takes the value $`4b+1`$ at $`e(b)`$ and $`2s`$ on $`e(X)`$. The odd values $`4b+1`$ are pairwise distinct and differ from the even value $`2s`$, so each string index $`e(b)`$ is alone in its level, and the same holds for $`o'`$. By Claim 1, an adapted basis $`(B,\beta)`$ of $`Y`$ at any point therefore satisfies $`(B^{-1})_{e(b),e(b)}=\beta_b^{-1}`$, and $`B^{-1}`$ is again $`o`$-triangular. The same holds for $`Y'`$.

**Claim 2 (an adapted basis of $`Y'`$ at $`x'_f`$).** There is an adapted basis $`(B',\gamma')`$ of $`Y'`$ at $`x'_f`$.

*Proof.* Put $`P_{x'}=x_{V',f}x'_f\in\mathrm{GL}_{\iota'}(A)`$. By [the valuation-pair property of the integral finite adeles](grh_is_valuation_pair_ohat.md), $`R\subseteq A`$ is a [valuation pair](../definitions/grh_is_valuation_pair.md). The matrix $`P_{x'}^{-1}`$ has the left inverse $`P_{x'}`$. By [the existence of block triangular primitive changes of basis](grh_gap_exists_is_primitive_matrix_mul.md) with weight $`o'`$, there is $`B'\in\mathrm{GL}_{\iota'}(A)`$ with $`B'_{pq}=0`$ whenever $`o'(q)< o'(p)`$, such that $`P:=P_{x'}^{-1}B'`$ is integral and has an integral left inverse $`L`$. Since $`P`$ and $`L`$ are square matrices over a commutative ring, $`LP=1`$ gives $`\det L\det P=1`$, and hence $`PL=1`$. Thus $`P\in\mathrm{GL}_{\iota'}(R)`$, and so $`B'^{-1}P_{x'}=P^{-1}\in\mathrm{GL}_{\iota'}(R)`$. Put $`\gamma'_i=B'_{e'(i),e'(i)}`$. This is a unit by Claim 1, so $`(B',\gamma')`$ is an adapted basis of $`Y'`$ at $`x'_f`$. $`\square`$

Fix the adapted basis $`(B,\gamma)`$ of $`Y`$ at $`x_f`$ given by hypothesis 1, and the basis $`(B',\gamma')`$ of Claim 2. Put $`P_x=x_{V,f}x_f`$, so that $`B^{-1}P_x\in\mathrm{GL}_\iota(R)`$ and $`B'^{-1}P_{x'}\in\mathrm{GL}_{\iota'}(R)`$. Recall that $`x_f`$ and $`x'_f`$ are unitary for the identity form, as finite components of elements of $`G(E,\varepsilon)`$ and $`G(E,\varepsilon')`$: $`x_f^*x_f=1`$ and $`x_f'^*x'_f=1`$. We shall show that $`(B',\gamma')`$ witnesses that $`Y'`$ has near lines $`(a,Q,m',k+1)`$ at $`x'_f`$. For $`0\le i< s'`$ put $`j=s-1-i=s'-i`$. This is a string index of $`Y`$.

**Claim 3 (key integrality).** For every $`0\le i< s'`$,

```math
u_i\,\bar b\,\alpha^{-1}\,\gamma_i'^{-1}\,\bar\gamma_j^{-1}\in R .
```

*Proof.* *Step 3.1 (the splitting).* Let $`H=\mathrm{Hom}(V,V')`$ be the [Hom space](../definitions/grh_space_hom.md) with index set $`I=\iota'\times\iota`$, Gram matrix $`J_H=J_{V'}\otimes(J_V^{-1})^{\mathsf T}`$, frame $`x_H=x_{V'}\otimes(x_V^{-1})^{\mathsf T}`$ and signs $`\varepsilon'\otimes\varepsilon`$. By hypothesis 3, $`Y'`$ has string length $`s'=\max(s-1,0)`$. By [string reversal negates the grade](grh_grade_of_string_reversal.md), $`d:=\mathrm{gr}'`$ satisfies $`d(\mathrm{rev}_{Y'}(p))=-d(p)`$. So [the splitting of the Hom space along positive degrees](grh_exists_splitting_const_term.md) applies with this $`d`$. It gives a space $`U`$ and a [splitting](../definitions/grh_splitting.md) $`D\in\mathrm{Spl}_P(H,U)`$ with $`P=\{(p,q)\in I:\mathrm{gr}'(p)-\mathrm{gr}(q)>0\}`$, whose isotropic frame $`k`$ is the coordinate inclusion of $`P`$. It satisfies

```math
J_H^{-1}k\,(k^\dagger J_H)=\Delta_-\qquad\text{over }E, \qquad\text{(E1)}
```

where $`\Delta_-`$ is the diagonal projector onto the indices $`(p,q)`$ with $`\mathrm{gr}'(p)-\mathrm{gr}(q)<0`$. For every $`\varphi\in\mathcal S(H)`$ and every adelic matrix $`w`$ it also gives

```math
C_{Y,\mathrm{gr}'}(\varphi;w)=\theta_U\bigl(Z_D(\varrho_{V\to V'}(w)\varphi)\bigr). \qquad\text{(E2)}
```

*Step 3.2 (nonvanishing of a finite zero term).* Let $`g=\rho_{\mathrm{Hom}}(x,x')\in G(E,\varepsilon'\otimes\varepsilon)`$. By [the finite matrix of the Hom action](grh_on_hom_snd.md), $`g_f=x'_f\otimes(x_f^{-1})^{\mathsf T}`$. Since $`g_f`$ is the finite component of an element of $`G(E,\varepsilon'\otimes\varepsilon)`$, it satisfies $`g_f^*g_f=1`$, and hence also $`g_fg_f^*=1`$. Put $`h=(1,g_f)\in G(E,\varepsilon'\otimes\varepsilon)`$ and $`F=\omega_H(h)f`$, and let $`y_{\mathsf T}=\mathrm{vec}_{V,V'}(\mathsf T)`$ be the [frame coordinates](../definitions/grh_hom_at_point.md) of $`\mathsf T`$. By the definition of the [constant term at the string map](../definitions/grh_const_term_at_t.md), $`C^{\mathsf T}_{Y,Y'}(x,x')=C_{Y,\mathrm{gr}'}(\omega_{\mu}(x,x')I_H(t)f;\mathsf T)`$, with $`C_{Y,\mathrm{gr}'}`$ the [constant term along maps of positive degree](../definitions/grh_grading_const_term.md). By the definition of the [twisted pair Weil representation](../definitions/grh_twisted_pair_weil.md), $`\omega_\mu(x,x')=\chi\,\omega_H(g)`$ for a complex scalar $`\chi`$. By [the equivariance of the integrated action](grh_omega_integrated.md), $`\omega_H(g)I_H(t)f=I_H(t')F`$ for some archimedean vector $`t'`$. Since $`\varrho_{V\to V'}(\mathsf T)=\varrho_H(y_{\mathsf T})`$, (E2) gives

```math
C^{\mathsf T}_{Y,Y'}(x,x')=\chi\,\theta_U\bigl(Z_D(\varrho_H(y_{\mathsf T})I_H(t')F)\bigr).
```

By [the finite zero-term identity](grh_zero_term_fin_spec.md), applied with $`V:=H`$, $`V_0:=U`$, $`y:=y_{\mathsf T}`$ and $`v:=t'`$, there is $`v_0`$ with $`Z_D(\varrho_H(y_{\mathsf T})I_H(t')F)=I_U(v_0)\bigl(Z^{\mathrm{fin}}_D(\varrho_f(c_f(y_{\mathsf T}))F)\bigr)`$. Here $`Z^{\mathrm{fin}}_D`$ is the [finite zero-term map](../definitions/grh_zero_term_fin.md) and $`c_f`$ the [finite coordinates](../definitions/grh_fin_coord.md). The maps $`\theta_U`$ and $`I_U(v_0)`$ are linear and the left side is nonzero by hypothesis 5. Hence

```math
Z^{\mathrm{fin}}_D\bigl(\varrho_f(c_f(y_{\mathsf T}))F\bigr)\ne0. \qquad\text{(N)}
```

*Step 3.3 (lattice invariance of $`F`$).* First, for every $`u\in A^I`$,

```math
\omega_H(h)\,\varrho_f(u)=\varrho_f(g_fu)\,\omega_H(h).
```

Indeed, $`\varrho_f(u)=\mathrm{sc}(u)\varrho_H(\lambda_f(u))`$, where the [vector](../definitions/grh_fin_vec_2.md) $`\lambda_f(u)`$ has archimedean component $`0`$ and finite component $`\alpha u`$. The [adelic matrix](../definitions/grh_g_mat.md) of $`h`$ is $`1`$ at the infinite places and $`g_f`$ at the finite places, and it acts componentwise, so $`h\lambda_f(u)=\lambda_f(g_fu)`$. By [the intertwining of Heisenberg operators by the Weil representation](grh_space_omega_u3f1.md), $`\omega_H(h)\varrho_H(\lambda_f(u))=\varrho_H(\lambda_f(g_fu))\omega_H(h)`$. Moreover the [semicharacter](../definitions/grh_semichar.md) satisfies $`\mathrm{sc}(g_fu)=\mathrm{sc}(u)`$, because $`(g_fu)^*(g_fu)=u^*g_f^*g_fu=u^*u`$. Multiplying by $`\mathrm{sc}(u)`$ and using the linearity of $`\omega_H(h)`$ gives the displayed identity. Now let $`z\in R^I`$. By hypothesis 7, $`\varrho_f(bz)f=f`$. Hence

```math
\varrho_f(bg_fz)F=\varrho_f(g_f(bz))\,\omega_H(h)f=\omega_H(h)\,\varrho_f(bz)f=F. \qquad\text{(Inv)}
```

*Step 3.4 (support).* Put $`M=bg_f`$ and $`M'=\bar b^{-1}g_f`$. Then $`MM'^*=b\,g_f\,b^{-1}g_f^*=g_fg_f^*=1`$, since the conjugate of $`\bar b^{-1}`$ is $`b^{-1}`$. From (N), $`MM'^*=1`$ and (Inv), [the support lemma for the finite zero term](grh_zero_term_fin_support.md), applied with $`V:=H`$, $`V_0:=U`$, $`p:=P`$, $`f:=F`$ and $`y:=c_f(y_{\mathsf T})`$, gives $`\ell\in R^I`$ with

```math
K^*\bigl(c_f(y_{\mathsf T})-M'\ell\bigr)=0,\qquad K=x_{H,f}^{-1}k, \qquad\text{(S)}
```

where $`K`$ is the finite component of the [adelic isotropic frame](../definitions/grh_k_adelic.md) $`\tilde k=x_H^{-1}k_{\mathbb A}`$, where $`k_{\mathbb A}`$ is the entrywise image of $`k`$ under the diagonal embedding $`E\hookrightarrow\mathbb A_E`$.

*Step 3.5 (negative-degree entries).* By [the frame identity at the finite places](grh_gram_x_fin.md) for $`H`$, $`x_{H,f}^*J_Hx_{H,f}=1`$. Hence $`J_H=(x_{H,f}^{-1})^*x_{H,f}^{-1}`$, so $`J_H^*=J_H`$ and $`x_{H,f}^{-1}=x_{H,f}^*J_H`$. Therefore $`K^*=(x_{H,f}^*J_Hk)^*=k^*J_Hx_{H,f}`$, and (S) says $`k^*J_H\,u=0`$, where

```math
u=x_{H,f}\,c_f(y_{\mathsf T})-x_{H,f}M'\ell .
```

For matrices $`P_1\in\mathrm{Mat}_{\iota'}(A)`$, $`P_2\in\mathrm{Mat}_\iota(A)`$ and $`Z_0\in\mathrm{Mat}_{\iota'\times\iota}(A)`$, the [vectorization](../definitions/grh_mat_to_vec.md) satisfies $`(P_1\otimes P_2^{\mathsf T})\mathrm{vec}(Z_0)=\mathrm{vec}(P_1Z_0P_2)`$. Indeed, the $`(p,q)`$ entry of the left side is $`\sum_{p',q'}(P_1)_{pp'}(P_2)_{q'q}(Z_0)_{p'q'}=(P_1Z_0P_2)_{pq}`$. The finite frame is $`x_{H,f}=x_{V',f}\otimes(x_{V,f}^{-1})^{\mathsf T}`$. By [the finite coordinates of frame coordinates](grh_fin_coord_hom_at_point.md), $`c_f(y_{\mathsf T})=\mathrm{vec}(\alpha^{-1}x_{V',f}^{-1}\mathsf Tx_{V,f})`$, where $`\mathsf T`$ is rational and is viewed in $`A`$. Hence $`x_{H,f}c_f(y_{\mathsf T})=\mathrm{vec}(\alpha^{-1}\mathsf T)`$. Let $`L\in\mathrm{Mat}_{\iota'\times\iota}(R)`$ be the matrix with $`\mathrm{vec}(L)=\ell`$. By the mixed-product rule for Kronecker products,

```math
x_{H,f}g_f=(x_{V',f}x'_f)\otimes\bigl((x_{V,f}^{-1})^{\mathsf T}(x_f^{-1})^{\mathsf T}\bigr)=P_{x'}\otimes(P_x^{-1})^{\mathsf T}.
```

So $`x_{H,f}M'\ell=\bar b^{-1}\mathrm{vec}(W)`$ with $`W:=P_{x'}LP_x^{-1}`$, and $`u=\mathrm{vec}(\alpha^{-1}\mathsf T-\bar b^{-1}W)`$. Map (E1) entrywise into $`A`$ by the canonical ring map, which commutes with conjugation. This gives $`\Delta_-u=J_H^{-1}k(k^*J_Hu)=0`$. Multiplying by the unit $`\bar b`$, we obtain

```math
W_{pq}=\bar b\,\alpha^{-1}\,\mathsf T_{pq}\qquad\text{whenever }\mathrm{gr}'(p)<\mathrm{gr}(q). \qquad\text{(D)}
```

*Step 3.6 (integrality).* Put $`Z=B'^{-1}WJ_V^{-1}(B^{-1})^*`$, where $`J_V^{-1}`$ is the image in $`A`$ of the inverse Gram matrix. By [the frame identity at the finite places](grh_gram_x_fin.md) for $`V`$, $`x_{V,f}^*J_Vx_{V,f}=1`$. So $`J_V^{-1}=x_{V,f}x_{V,f}^*`$ and $`x_{V,f}^{-1}J_V^{-1}=x_{V,f}^*`$. With $`x_f^{-1}=x_f^*`$ this gives $`P_x^{-1}J_V^{-1}=x_f^*x_{V,f}^*=P_x^*`$. Hence

```math
Z=(B'^{-1}P_{x'})\,L\,(B^{-1}P_x)^*,
```

a product of integral matrices. So every entry of $`Z`$ lies in $`R`$.

*Step 3.7 (the entry at $`(e'(i),e(j))`$).* By [the inverse of the Gram matrix of a grading](grh_j_inv_eq_graded_gram.md), $`J_V^{-1}`$ is the [graded Gram matrix](../definitions/grh_graded_gram.md) with parameter $`N^{-1}`$. Its row $`q`$ has a single possibly nonzero entry, in column $`\mathrm{rev}(q)`$, where $`\mathrm{rev}=\mathrm{rev}_Y`$ is the [string reversal](../definitions/grh_string_reversal.md). Its value at $`(e(a),e(s-1-a))`$ is $`1`$ if $`a\ne s-1-a`$ and $`-N^{-1}`$ if $`a=s-1-a`$. Hence

```math
Z_{e'(i),e(j)}=\sum_{p\in\iota'}\sum_{q\in\iota}(B'^{-1})_{e'(i),p}\;W_{pq}\;(J_V^{-1})_{q,\mathrm{rev}q}\;\overline{(B^{-1})_{e(j),\mathrm{rev}q}} .
```

Consider a term in which both $`(B'^{-1})_{e'(i),p}\ne0`$ and $`(B^{-1})_{e(j),\mathrm{rev}q}\ne0`$. By Claim 1, $`o'(p)\ge o'(e'(i))=4i+1`$ and $`o(\mathrm{rev}q)\ge o(e(j))=4j+1`$.

- (i) $`\mathrm{gr}'(p)\le s'-1-2i`$. If $`p=e'(a)`$, then $`4a+1\ge4i+1`$, so $`a\ge i`$ and $`\mathrm{gr}'(p)=s'-1-2a\le s'-1-2i`$. If $`p\in e'(X')`$, then $`2s'\ge4i+1`$, so $`2i< s'`$ and $`\mathrm{gr}'(p)=0\le s'-1-2i`$.
- (ii) $`\mathrm{gr}(q)\ge s-1-2i`$. If $`\mathrm{rev}q=e(a)`$, then $`a\ge j=s-1-i`$ and $`q=e(s-1-a)`$, so $`\mathrm{gr}(q)=2a-(s-1)\ge s-1-2i`$. If $`\mathrm{rev}q\in e(X)`$, then $`q=\mathrm{rev}q`$ and $`2s\ge4(s-1-i)+1`$, so $`s\le2i+1`$ and $`\mathrm{gr}(q)=0\ge s-1-2i`$.

Since $`s'-1-2i=s-2-2i< s-1-2i`$, every such term has $`\mathrm{gr}'(p)<\mathrm{gr}(q)`$. By (D), $`W_{pq}=\bar b\alpha^{-1}\mathsf T_{pq}`$ in every such term. Now $`\mathsf T_{pq}=0`$ unless $`p=e'(a)`$ and $`q=e(a)`$ with $`a< s'`$. In that case (i) gives $`a\ge i`$. Also $`\mathrm{rev}q=e(s-1-a)`$, and (ii) requires $`s-1-a\ge s-1-i`$, i.e. $`a\le i`$. So the only possibly nonzero term is $`p=e'(i)`$, $`q=e(i)`$, $`\mathrm{rev}q=e(j)`$. By Claim 1 and the remark after it,

```math
Z_{e'(i),e(j)}=\gamma_i'^{-1}\cdot\bar b\,\alpha^{-1}t_i\cdot(J_V^{-1})_{e(i),e(j)}\cdot\bar\gamma_j^{-1}.
```

Finally, $`i=j`$ holds exactly when $`2i+1=s`$, so $`t_i\,(J_V^{-1})_{e(i),e(j)}=u_iv_i\cdot(-N^{-1})=u_i`$ when $`2i+1=s`$, and $`t_i\,(J_V^{-1})_{e(i),e(j)}=u_i\cdot1=u_i`$ otherwise. Since $`Z_{e'(i),e(j)}\in R`$ by Step 3.6, the claim follows. $`\square`$

For a finite place $`w`$ put $`\lambda=\mathrm{ord}_w(a)`$ and $`\bar\lambda=\mathrm{ord}_{\bar w}(a)`$. Then $`\mathrm{ord}_w(\bar a)=\bar\lambda`$, $`\mathrm{ord}_{\bar w}(\bar a)=\lambda`$, and by hypothesis 4, $`\mathrm{ord}_w(c_Y)=\mathrm{ord}_w(a\bar a)=\lambda+\bar\lambda`$. Let $`c'_i`$ be the factor in the near-lines condition for $`Y'`$: $`c'_i=1`$ if $`s'`$ is odd, $`c'_i=a^{-1}`$ if $`s'`$ is even and $`2i< s'`$, and $`c'_i=\bar a`$ otherwise. Define

```math
z_i(w)=\mathrm{ord}_w\bigl((a/\bar a)^{m'}c'_i\bigr)=m'(\lambda-\bar\lambda)+\mathrm{ord}_w(c'_i).
```

**Claim 4 (upper bound).** For all $`0\le i< s'`$ and all finite $`w`$, $`\mathrm{ord}_w(\gamma'_i)\le z_i(w)+[\bar w\in Q]+k\,\delta(w)`$.

*Proof.* Claim 3 gives

```math
\mathrm{ord}_w(u_i)+\mathrm{ord}_{\bar w}(b)-\mathrm{ord}_w(\alpha)-\mathrm{ord}_w(\gamma'_i)-\mathrm{ord}_{\bar w}(\gamma_j)\ge0 .
```

Hypothesis 6 at $`\bar w`$ gives $`\mathrm{ord}_{\bar w}(b)\le\mathrm{ord}_{\bar w}(\overline{\alpha/a})+[\bar w\in Q]=\mathrm{ord}_w(\alpha)-\lambda+[\bar w\in Q]`$. Hypothesis 1 at the string index $`j`$ and the place $`\bar w`$, with $`\delta(\bar w)=\delta(w)`$, gives $`\mathrm{ord}_{\bar w}(\gamma_j)\ge m(\bar\lambda-\lambda)+\mathrm{ord}_{\bar w}(c_j)-k\delta(w)`$. Combining the three inequalities,

```math
\mathrm{ord}_w(\gamma'_i)\le\Phi+[\bar w\in Q]+k\delta(w),\qquad\Phi=\mathrm{ord}_w(u_i)-\lambda+m(\lambda-\bar\lambda)-\mathrm{ord}_{\bar w}(c_j).
```

It remains to check $`\Phi=z_i(w)`$, using hypothesis 2 and $`s=s'+1`$.

- *$`s`$ odd.* Then $`m=m'`$, $`c_j=1`$, $`s'`$ is even, and $`2i+1< s\iff2i< s'`$. If $`2i< s'`$, then $`u_i=1`$ and $`\Phi=m'(\lambda-\bar\lambda)-\lambda`$, which equals $`z_i(w)`$ since $`c'_i=a^{-1}`$. If $`2i\ge s'`$, then $`u_i=c_Y`$ and $`\Phi=m'(\lambda-\bar\lambda)+\bar\lambda`$, which equals $`z_i(w)`$ since $`c'_i=\bar a`$.
- *$`s`$ even.* Then $`m=m'+1`$, $`s'`$ is odd, $`c'_i=1`$ and $`z_i(w)=m'(\lambda-\bar\lambda)`$. Here $`u_i=c_Y`$ exactly when $`2i+1< s`$. Also $`2j< s\iff s\le2i+1`$. If $`2i+1< s`$, then $`u_i=c_Y`$ and $`c_j=\bar a`$, so $`\Phi=(\lambda+\bar\lambda)-\lambda+m(\lambda-\bar\lambda)-\lambda=(m-1)(\lambda-\bar\lambda)`$. If $`2i+1\ge s`$, then $`u_i=1`$ and $`c_j=a^{-1}`$, so $`\Phi=-\lambda+m(\lambda-\bar\lambda)+\bar\lambda=(m-1)(\lambda-\bar\lambda)`$. $`\square`$

**Claim 5 (symmetry of the centres).** For $`0\le i< s'`$ put $`i^*=s'-1-i`$. Then $`z_{i^*}(\bar w)=-z_i(w)`$.

*Proof.* We have $`z_{i^*}(\bar w)=m'(\bar\lambda-\lambda)+\mathrm{ord}_{\bar w}(c'_{i^*})`$, so it suffices to show $`\mathrm{ord}_w(c'_i)+\mathrm{ord}_{\bar w}(c'_{i^*})=0`$. If $`s'`$ is odd, both terms are $`0`$. If $`s'`$ is even, then $`2i^*< s'\iff s'\le2i+1\iff s'\le2i`$, i.e. exactly when $`2i< s'`$ fails. If $`2i< s'`$, the two terms are $`\mathrm{ord}_w(a^{-1})=-\lambda`$ and $`\mathrm{ord}_{\bar w}(\bar a)=\lambda`$. Otherwise they are $`\mathrm{ord}_w(\bar a)=\bar\lambda`$ and $`\mathrm{ord}_{\bar w}(a^{-1})=-\bar\lambda`$. $`\square`$

**Claim 6 (lower bound).** For all $`0\le i< s'`$ and all finite $`w`$, $`\mathrm{ord}_w(\gamma'_i)\ge z_i(w)-[w\in Q]-k\,\delta(w)`$.

*Proof.* Hypothesis 8 applies to the adapted basis $`(B',\gamma')`$ and gives $`\mathrm{ord}_w(\gamma'_i)\ge-\mathrm{ord}_{\bar w}(\gamma'_{i^*})`$. Claim 4 at the index $`i^*`$ and the place $`\bar w`$ gives $`\mathrm{ord}_{\bar w}(\gamma'_{i^*})\le z_{i^*}(\bar w)+[w\in Q]+k\delta(w)`$. By Claim 5, $`z_{i^*}(\bar w)=-z_i(w)`$. $`\square`$

**Conclusion.** Let $`0\le i< s'`$ and let $`w`$ be a finite place. If $`w\in Q`$ or $`\bar w\in Q`$, Claims 4 and 6 give $`|\mathrm{ord}_w(\gamma'_i)-z_i(w)|\le k+1`$. Otherwise $`\delta(w)=[w\in Q]=[\bar w\in Q]=0`$, and the two claims give $`\mathrm{ord}_w(\gamma'_i)=z_i(w)`$. Since $`z_i(w)=\mathrm{ord}_w((a/\bar a)^{m'}c'_i)`$, the adapted basis $`(B',\gamma')`$ of $`Y'`$ at $`x'_f`$ witnesses that $`Y'`$ has near lines $`(a,Q,m',k+1)`$ at $`x'_f`$. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/LinesStep.lean#L57-L94)

```lean
lemma Grading.HasNearLines.step {Y' : Grading V' N X' s'} [WeilData E] {μ f a m m' Q k x x' t} (hx :
  Y.HasNearLines a Q m k x.2) (hm : m = m' + ite (Odd s) 0 1) (hs : s' + 1 = s) (ha : ∀ w, v ((Y.c :
  𝔸f E) w) = v ((a * star a.1) w)) (n : Y.constTermAtT Y' μ (integrated _ t f) x x' ≠ 0) b (hb :
  ∀ w, ideleLogVal (star (α / a)) w ≤ ideleLogVal b w + ite (w ∈ Q) 1 0) (hf : ∀ y ∈ stdLattice E _,
  finHeisOp _ (b.1 • y) f = f) (hg : ∀ {b β}, Y'.IsAdaptedAt x'.2 b β → ∀ i w, ideleLogVal (β i) w +
  ideleLogVal (β i.rev) (star w) ≤ 0) : Y'.HasNearLines a Q m' (k + 1) x'.2 :=
```

Here `ideleLogVal u w` is $`\log v_w(u_w)=-\mathrm{ord}_w(u)`$, which turns the Lean inequalities `hb` and `hg` into hypotheses 6 and 8.
