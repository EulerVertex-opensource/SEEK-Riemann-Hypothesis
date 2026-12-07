---
type: lemma
title: "A dual datum cutting the Weil matrix coefficient down to the elements integral at a finite set"
status: draft
source:
  kind: note
depends_on: [grh_fin_heis_op_proj_on, grh_data_inner_rho, grh_fin_heis_op_comm, grh_data_inner_proj_on, grh_proj_on_omega, grh_fin_multiplier_ne_zero, grh_omega_proj_on, grh_on_hom_fin, grh_on_hom_snd, grh_on_hom_at_place_mem, grh_forall_psi0_mul_eq_one_iff, grh_star_norm_neg_one_mul_self]
uses_definitions: [grh_weil_data, grh_space_2, grh_space_hom, grh_aut_char, grh_proj_on, grh_weil_matrix_coeff, grh_pair_weil, grh_data_inner, grh_local_level, grh_fin_heis_op, grh_semichar, grh_fin_vec_2, grh_space_u3f1, grh_space_omega, grh_weil_rep, grh_std_lattice_psi0, grh_fin_multiplier, grh_norm_neg_one, grh_std_lattice_2, grh_af, grh_u_of, grh_uniformizer_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_dual_datum"
  module: "Lib.SiegelWeil.RallisInner.SharpData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/RallisInner/SharpData.lean"
  lines: "245-278"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,m`$ be finite index sets with sign functions $`s:n\to\mathbb Z^\times`$ and $`t:m\to\mathbb Z^\times`$, let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,m,t)`$, write $`G_S=G_\infty(E,s)\times G_f(E,n)`$ for the adelic unitary group of $`S`$, and put $`V=\mathrm{Hom}(S,T)`$, the [Hom space](../definitions/grh_space_hom.md), with adelic vacuum model $`\mathcal S(V)`$. Let $`b`$ be an [automorphic character](../definitions/grh_aut_char.md) of the norm-one adeles of $`E`$, and assume $`2|n|<|m|`$.

Let $`A`$ be a finite set of finite places of $`E`$ and let $`f\in\mathcal S(V)`$ satisfy $`P^A_Vf=f`$, where $`P^A_V`$ is the [finite-place averaging operator](../definitions/grh_proj_on.md). Then there is $`f'\in\mathcal S(V)`$ such that for every $`g=(g_\infty,g_f)\in G_S`$

```math
c^b_{f,f'}(g)=\begin{cases}c^b_{f,f}(g),&g_f\in K_A,\\ 0,&g_f\notin K_A.\end{cases}
```

Here $`c^b_{f,f'}(g)=\langle f',\omega_{1,b}(g,1)f\rangle_V`$ is the [Weil matrix coefficient](../definitions/grh_weil_matrix_coeff.md) for the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) $`\omega_{1,b}`$ and the [pairing](../definitions/grh_data_inner.md) on $`\mathcal S(V)`$, and $`K_A`$ is the [local level subgroup](../definitions/grh_local_level.md) of the elements of $`G_f(E,n)`$ whose component at every $`w\in A`$ lies in $`\mathrm{GL}_n(\mathcal O_w)`$.

## Proof

**Notation.** The Hom space $`V`$ has index set $`m\times n`$, and we identify finite adelic vectors indexed by $`m\times n`$ with $`m\times n`$ matrices over $`\mathbb A_{E,f}`$. Write:

- $`P=P^A_V`$, $`C=A\cup\bar A`$, and $`e=e_C\in\mathbb A_{E,f}`$ for the idempotent with component $`1`$ on $`C`$ and $`0`$ elsewhere;
- $`\widehat{\mathcal O}=\widehat{\mathcal O}_E`$, and $`L=\widehat{\mathcal O}^{\,m\times n}`$ for the [standard lattice](../definitions/grh_std_lattice_2.md);
- $`T_x=\varrho_f(x)`$ for the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) at $`x\in\mathbb A_{E,f}^{m\times n}`$, so $`T_x=\mathrm{sc}(x)\,\varrho_V(\lambda_f(x))`$ with the [semicharacter](../definitions/grh_semichar.md) $`\mathrm{sc}`$ and the [finite vector](../definitions/grh_fin_vec_2.md) $`\lambda_f(x)=(0,\alpha x)`$;
- $`\omega_V`$ for the [adelic Weil representation](../definitions/grh_space_omega.md) of $`G(E,t\otimes s)`$ on $`\mathcal S(V)`$, $`\langle\cdot,\cdot\rangle`$ for the [pairing](../definitions/grh_data_inner.md), and $`\psi_0`$ for the [additive character of the Weil datum](../definitions/grh_std_lattice_psi0.md);
- $`v_w`$ for the multiplicative valuation on $`E_w`$, with $`\mathcal O_w=\{x:v_w(x)\le1\}`$, and $`E_{r,i}`$ for the matrix with a single entry $`1`$ at $`(r,i)`$.

By the [definition](../definitions/grh_pair_weil.md) of $`\omega_{1,b}`$, for $`g\in G_S`$ we have $`\omega_{1,b}(g,1)=b(\det g)^{-1}\,\omega_V(\rho_{\mathrm{Hom}}(g,1))`$, where $`\rho_{\mathrm{Hom}}(g,h)`$ acts on matrices by $`X\mapsto hXg^{-1}`$.

**Claim 0 (adelic conventions).**

- A finite adele $`x`$ lies in $`\widehat{\mathcal O}`$ iff $`v_w(x_w)\le1`$ for every finite place $`w`$.
- Write $`\bar w`$ for the conjugate place: its prime ideal is the image under complex conjugation $`c`$ of that of $`w`$. Then $`|c(x)|_w=|x|_{\bar w}`$ on $`E`$, so $`c`$ extends to an isometric isomorphism $`c_w\colon E_{\bar w}\to E_w`$. The conjugation on $`\mathbb A_{E,f}`$ is $`(\bar x)_w=c_w(x_{\bar w})`$.
- Hence $`v_w((\bar x)_w)=v_{\bar w}(x_{\bar w})`$, and $`\widehat{\mathcal O}`$ is stable under conjugation.
- $`C`$ is closed under $`w\mapsto\bar w`$ and $`e`$ has components in $`\{0,1\}`$, so $`\bar e=e`$. Also $`e^2=e`$.
- $`C`$ is finite, since $`A`$ is finite and $`w\mapsto\bar w`$ is a bijection.

*Proof.* The first point is the definition of $`\widehat{\mathcal O}`$. The other points are the standard description of the extension of $`c`$ to the completions, applied coordinatewise. $`\square`$

**Claim 1 (three operator facts).**

(a) For all $`x\in\mathbb A_{E,f}^{m\times n}`$ and $`u,u'\in\mathcal S(V)`$: $`\langle T_xu,T_xu'\rangle=\langle u,u'\rangle`$.

(b) For all $`q\in G(E,t\otimes s)`$ and $`x\in\mathbb A_{E,f}^{m\times n}`$: $`\omega_V(q)\,T_x=T_{q_fx}\,\omega_V(q)`$.

(c) $`\psi_0(o)=1`$ for every $`o\in\widehat{\mathcal O}`$.

*Proof of (a).* The value $`\mathrm{sc}(x)`$ is a value of the circle-valued character $`\psi_f`$, so $`|\mathrm{sc}(x)|=1`$. The pairing is conjugate-linear in the first slot, so $`\langle T_xu,T_xu'\rangle=|\mathrm{sc}(x)|^2\langle\varrho_V(\lambda_f(x))u,\varrho_V(\lambda_f(x))u'\rangle`$. By [unitarity of Heisenberg operators](grh_data_inner_rho.md) this equals $`\langle u,u'\rangle`$.

*Proof of (b).* We use the [adelic Weil representation](../definitions/grh_space_omega.md) formula $`\omega_V(q)v=\Delta(q)\int_Wv(y)\,\rho(q\cdot y)\,\varphi^\circ_V\,d\mu(y)`$, where $`\varphi^\circ_V`$ is the vacuum vector of $`\mathcal S(V)`$. Here:

- $`\rho=\varrho_V`$, with $`(\rho(a)u)(x)=\beta(a,x)u(x-a)`$;
- $`\beta`$ is multiplicative in each variable, with $`\beta(x,x)=1`$;
- $`\mu`$ is an additive Haar measure;
- $`q`$ acts additively on $`W=\mathbb A_E^{m\times n}`$ by adelic matrix multiplication and preserves $`\beta`$.

First, for all $`a_1,a_2\in W`$, $`\rho(a_1+a_2)=\beta(a_2,a_1)\rho(a_1)\rho(a_2)`$. Indeed, $`(\rho(a_1)\rho(a_2)u)(x)=\beta(a_1,x)\beta(a_2,x-a_1)u(x-a_1-a_2)=\beta(a_2,a_1)^{-1}\beta(a_1+a_2,x)u(x-a_1-a_2)`$.

Second, $`\beta(a,y)\beta(y,a)=1`$, by expanding $`1=\beta(a+y,a+y)`$.

Third, for every $`a_1\in W`$, $`\rho(-a_1)\rho(a_1)=\beta(a_1,-a_1)\rho(0)=\mathrm{id}`$, so each $`\rho(a_1)`$ is a bounded invertible operator.

Now fix $`a\in W`$. Substitute $`y=y'+a`$, which preserves $`\mu`$:
```math
\omega_V(q)\rho(a)v=\Delta(q)\int_W\beta(a,y'+a)v(y')\,\rho(q\cdot y'+q\cdot a)\,\varphi^\circ_V\,d\mu(y').
```
We have $`\beta(a,y'+a)=\beta(a,y')`$ and $`\rho(q\cdot a+q\cdot y')=\beta(q\cdot y',q\cdot a)\rho(q\cdot a)\rho(q\cdot y')=\beta(y',a)\rho(q\cdot a)\rho(q\cdot y')`$. Since $`\beta(a,y')\beta(y',a)=1`$, the integrand is $`\rho(q\cdot a)`$ applied to $`v(y')\rho(q\cdot y')\,\varphi^\circ_V`$. A bounded invertible operator preserves Bochner integrability and commutes with the Bochner integral, so $`\omega_V(q)\rho(a)=\rho(q\cdot a)\omega_V(q)`$.

Apply this with $`a=\lambda_f(x)`$. The infinite component of $`\lambda_f(x)`$ is $`0`$ and $`\alpha`$ is a scalar, so $`q\cdot\lambda_f(x)=(0,q_f\alpha x)=\lambda_f(q_fx)`$. Since $`q_f^*q_f=1`$, we have $`(q_fx)^*(q_fx)=x^*x`$, hence $`\mathrm{sc}(q_fx)=\mathrm{sc}(x)`$. Multiplying by this scalar gives (b).

*Proof of (c).* Apply the [annihilator characterization](grh_forall_psi0_mul_eq_one_iff.md) to $`z=o\in\widehat{\mathcal O}`$ and $`u=1\in\widehat{\mathcal O}`$. $`\square`$

**Claim 2 (integral isotropic frame).** There are $`X\in\mathrm{Mat}_{m\times n}(\widehat{\mathcal O})`$ and an injection $`u\colon n\to m`$ such that $`Q=XX^*\in\mathrm{Mat}_m(\widehat{\mathcal O})`$ satisfies
```math
Q^*=Q,\qquad Q^2=0,\qquad Q_{u(k),u(l)}=\delta_{kl}\quad(k,l\in n).
```

*Proof.* Since $`2|n|<|m|`$, there is an injection $`\iota\colon n\sqcup n\to m`$. Let $`\varepsilon\in\widehat{\mathcal O}`$ be the [chosen element of norm](../definitions/grh_norm_neg_one.md) $`-1`$; the Weil data contain a primitive $`5040`$th root of unity, so it is defined. By [its norm identity](grh_star_norm_neg_one_mul_self.md), $`\bar\varepsilon\varepsilon=-1`$.

Let column $`k`$ of $`X`$ have entry $`1`$ in row $`\iota(\mathrm{inl}\,k)`$, entry $`\varepsilon`$ in row $`\iota(\mathrm{inr}\,k)`$, and $`0`$ elsewhere. Put $`u(k)=\iota(\mathrm{inl}\,k)`$. By injectivity of $`\iota`$:

- columns $`k\ne l`$ have disjoint supports, so $`(X^*X)_{kl}=0`$;
- $`(X^*X)_{kk}=1+\bar\varepsilon\varepsilon=0`$;
- row $`u(k)`$ of $`X`$ is the $`k`$-th coordinate row.

Thus $`X^*X=0`$. Moreover $`Q^*=Q`$, and $`Q^2=X(X^*X)X^*=0`$. The entry $`Q_{u(k),u(l)}=\sum_{k'}X_{u(k),k'}\overline{X_{u(l),k'}}`$ equals $`\sum_{k'}\delta_{kk'}\delta_{lk'}=\delta_{kl}`$. The entries of $`Q`$ are integral by Claim 0. $`\square`$

**Claim 3 (the scalar $`z`$).** There is $`z\in\mathbb A_{E,f}`$ with $`\bar z=-z`$, $`ez=z`$, and $`v_w(z_w)>1`$ for every $`w\in C`$.

*Proof.* Let $`j\in E`$ be the element of the Weil data. It satisfies $`\bar j=-j`$, and $`j\ne0`$ since $`\mathrm{Im}\Phi_w(j)>0`$.

For $`w\in C`$, let $`p_w`$ be the rational prime below $`w`$. Then $`v_w(p_w)<1`$, so there is $`k_w\in\mathbb N`$ with $`v_w(p_w)^{k_w}< v_w(j)`$. Put $`N=\prod_{w\in C}p_w^{k_w}`$, a positive integer, using that $`C`$ is finite by Claim 0. Every rational integer has valuation at most $`1`$ at every place, so $`v_w(N)\le v_w(p_w)^{k_w}< v_w(j)`$ for $`w\in C`$.

Let $`z=e\cdot(j/N)`$, with $`j/N`$ embedded diagonally. Then $`ez=z`$ since $`e^2=e`$, and $`\bar z=\bar e\,(\bar j/N)=-z`$ by Claim 0. For $`w\in C`$, $`v_w(z_w)=v_w(j)/v_w(N)>1`$. $`\square`$

**Step 1 (construction of $`f'`$).** Put $`M=I_m+zQ\in\mathrm{Mat}_m(\mathbb A_{E,f})`$. By Claims 2 and 3, $`M^*=I_m+\bar zQ^*=I_m-zQ`$ and $`MM^*=I_m-z^2Q^2=I_m`$. Thus $`M\in G_f(E,m)`$. Also $`M_w=I_m`$ for $`w\notin C`$, since $`z_w=0`$ there.

Let $`\kappa=\rho_{\mathrm{Hom}}((1,1),(1,M))\in G(E,t\otimes s)`$. By [the description of the finite case](grh_on_hom_fin.md), $`\kappa=(1,\kappa_f)`$. By [the finite component formula](grh_on_hom_snd.md), $`\kappa_f=M\otimes I_n`$, which acts by $`Y\mapsto MY`$. In particular, $`(\kappa_f)_w=1`$ for $`w\notin C`$.

Put $`\Delta=\Delta_f(\kappa_f^{-1})`$, the [finite multiplier](../definitions/grh_fin_multiplier.md). By [nonvanishing of the finite multiplier](grh_fin_multiplier_ne_zero.md), $`\Delta\ne0`$. Define
```math
D=\sum_{k\in n}E_{u(k),k}\in L,\qquad a=eD,\qquad U=\omega_V(\kappa)(\Delta f)=\Delta\,\omega_V(\kappa)f,\qquad f'=T_aU.
```
These do not depend on $`g`$.

Now fix $`g=(g_\infty,g_f)\in G_S`$. Put
```math
p=\rho_{\mathrm{Hom}}(g,1),\qquad B=g_f^{-1}\in G_f(E,n),\qquad F=\omega_{1,b}(g,1)f=b(\det g)^{-1}\omega_V(p)f.
```
By [the finite component formula](grh_on_hom_snd.md), $`p_f=I_m\otimes(g_f^{-1})^{\mathsf T}`$, which acts by $`Y\mapsto YB`$. By definition, $`c^b_{f,f'}(g)=\langle T_aU,F\rangle`$ and $`c^b_{f,f}(g)=\langle f,F\rangle`$.

**Claim 4 (transported fixation).** Let $`q\in G(E,t\otimes s)`$, $`\lambda\in\mathbb C`$ and $`Y\in L`$. Then
```math
T_{e\,q_fY}(\lambda\,\omega_V(q)f)=\lambda\,\omega_V(q)f.
```

*Proof.* By [fixation by lattice Heisenberg operators](grh_fin_heis_op_proj_on.md) and $`Pf=f`$, we get $`T_{eY}f=T_{eY}Pf=Pf=f`$. The scalar $`e`$ commutes with the matrix $`q_f`$, so $`q_f(eY)=e\,q_fY`$. Claim 1(b) gives $`T_{e\,q_fY}\,\omega_V(q)f=\omega_V(q)T_{eY}f=\omega_V(q)f`$. Multiply by $`\lambda`$, using linearity of $`T`$. $`\square`$

**Step 2 (the value when $`g_f\in K_A`$).** Suppose $`g_f\in K_A`$, that is, $`(g_f)_w\in\mathrm{GL}_n(\mathcal O_w)`$ for all $`w\in A`$.

1. For $`w\in A`$, the second component of $`(g,1)`$ is $`1\in\mathrm{GL}_m(\mathcal O_w)`$. So by [integrality of the Hom action](grh_on_hom_at_place_mem.md), $`(p_f)_w`$ is integral at $`w`$.
2. By [commutation of the Weil action with the projection](grh_omega_proj_on.md), $`PF=b(\det g)^{-1}P\omega_V(p)f=b(\det g)^{-1}\omega_V(p)Pf=F`$.
3. By [fixation by lattice Heisenberg operators](grh_fin_heis_op_proj_on.md) with $`D\in L`$, $`T_aF=T_{eD}PF=PF=F`$. Hence, by Claim 1(a),

   $`\displaystyle \langle T_aU,F\rangle=\langle T_aU,T_aF\rangle=\langle U,F\rangle.`$

4. Since $`\kappa=(1,\kappa_f)`$, with $`\kappa_f`$ trivial outside $`C`$, and $`Pf=f`$, [the projection formula](grh_proj_on_omega.md) gives $`P(\omega_V(\kappa)f)=\Delta^{-1}f`$. The inverse is genuine because $`\Delta\ne0`$. Hence $`PU=\Delta\cdot\Delta^{-1}f=f`$.
5. By [self-adjointness](grh_data_inner_proj_on.md) of $`P`$,

   $`\displaystyle \langle U,F\rangle=\langle U,PF\rangle=\langle PU,F\rangle=\langle f,F\rangle=c^b_{f,f}(g).`$

Thus $`c^b_{f,f'}(g)=c^b_{f,f}(g)`$.

**Step 3 (a nonzero coefficient forces integrality of $`B`$ on $`C`$).** Suppose $`c:=\langle T_aU,F\rangle\ne0`$. We show that $`v_w(B_{ik}(w))\le1`$ for every $`w\in C`$ and all $`i,k\in n`$.

Suppose instead that $`v_w(B_{ik_0}(w))>1`$ for some $`w\in C`$ and some $`i,k_0`$. Since $`n`$ is finite and nonempty, choose $`l\in n`$ maximizing $`v_w(B_{il}(w))`$. Then $`v_w(B_{il}(w))\ge v_w(B_{ik_0}(w))>1`$.

Let $`\mu\in E_w`$ be whichever of $`z_w`$ and $`B_{il}(w)`$ has the larger valuation. Then
```math
v_w(\mu)=\max\{v_w(z_w),v_w(B_{il}(w))\}>1.
```
In particular $`\mu\ne0`$. Let $`\sigma\in\mathbb A_{E,f}`$ be the adele with component $`\mu^{-1}`$ at $`w`$ and $`0`$ elsewhere. By Claim 0, for every $`y\in\mathbb A_{E,f}`$,
```math
y\sigma\in\widehat{\mathcal O}\iff v_w(y_w)\le v_w(\mu).\qquad(*)
```

Fix $`d\in\widehat{\mathcal O}`$ and put $`Y=d\sigma E_{u(l),i}`$, an $`m\times n`$ matrix. The following are integral:

- $`YB`$. Its only nonzero row is row $`u(l)`$, with entries $`d\sigma B_{ik}`$. Since $`v_w(d_wB_{ik}(w))\le v_w(B_{il}(w))\le v_w(\mu)`$, these entries are integral by $`(*)`$.
- $`Y`$. Its entry is $`d\sigma`$, and $`v_w(d_w)\le1< v_w(\mu)`$.
- $`zY`$. Its entry is $`zd\sigma`$, and $`v_w(z_wd_w)\le v_w(z_w)\le v_w(\mu)`$.
- $`MY=Y+Q(zY)`$, since $`Q`$ is integral by Claim 2.

Put $`r=eMYB`$. Claim 4 with $`q=\kappa`$ (where $`\kappa_f(eYB)=eMYB`$), the integral matrix $`YB`$ and $`\lambda=\Delta`$ gives $`T_rU=U`$. Claim 4 with $`q=p`$ (where $`p_f(eMY)=eMYB`$), the integral matrix $`MY`$ and $`\lambda=b(\det g)^{-1}`$ gives $`T_rF=F`$.

By Claim 1(a) and [the commutation rule](grh_fin_heis_op_comm.md) $`T_rT_aU=\psi_0(\bar a\cdot r)\,T_aT_rU`$, where $`\bar a\cdot r=\sum_{(s,k)}\overline{a_{s,k}}\,r_{s,k}`$, we get
```math
c=\langle T_aU,F\rangle=\langle T_rT_aU,T_rF\rangle=\langle\psi_0(\bar a\cdot r)T_aT_rU,F\rangle=\overline{\psi_0(\bar a\cdot r)}\,\langle T_aU,F\rangle=\overline{\psi_0(\bar a\cdot r)}\,c.
```
Since $`c\ne0`$, this gives $`\psi_0(\bar a\cdot r)=1`$.

Now compute $`\bar a\cdot r`$. The entries of $`D`$ are $`0`$ or $`1`$ and $`\bar e=e`$, so $`\bar a=eD`$. Hence
```math
\bar a\cdot r=\sum_{k\in n}e\,r_{u(k),k}=e\sum_{k\in n}(MYB)_{u(k),k}.
```
Only row $`u(l)`$ of $`YB`$ is nonzero, so $`(MYB)_{u(k),k}=M_{u(k),u(l)}\,d\sigma B_{ik}`$. By Claim 2, $`M_{u(k),u(l)}=\delta_{kl}+zQ_{u(k),u(l)}=(1+z)\delta_{kl}`$. Therefore
```math
\bar a\cdot r=e(1+z)B_{il}\sigma d=eB_{il}\sigma d+ezB_{il}\sigma d.
```
The first term is integral: its only nonzero component is at $`w`$, where $`e_w=1`$ and $`v_w(B_{il}(w)d_w)\le v_w(\mu)`$. So its $`\psi_0`$-value is $`1`$ by Claim 1(c). Since $`\psi_0`$ is additive, $`\psi_0(ezB_{il}\sigma\,d)=1`$.

This holds for every $`d\in\widehat{\mathcal O}`$. So [the annihilator characterization](grh_forall_psi0_mul_eq_one_iff.md) gives $`ezB_{il}\sigma\in\widehat{\mathcal O}`$. But its component at $`w`$ has valuation
```math
\frac{v_w(z_w)\,v_w(B_{il}(w))}{\max\{v_w(z_w),v_w(B_{il}(w))\}}=\min\{v_w(z_w),v_w(B_{il}(w))\}>1,
```
by Claim 3 and the choice of $`l`$. This is a contradiction, so $`B(w)`$ is integral for every $`w\in C`$.

**Step 4 (conclusion).** Suppose again that $`c^b_{f,f'}(g)\ne0`$, and let $`w\in A`$. Both $`w`$ and $`\bar w`$ lie in $`C`$, so by Step 3, $`B(w)`$ and $`B(\bar w)`$ have integral entries.

Since $`g_f^*g_f=1`$, we have $`g_f=B^{-1}=B^*`$. Hence, by Claim 0,
```math
(g_f)_{ik}(w)=\bigl(\overline{B_{ki}}\bigr)_w=c_w\bigl(B_{ki}(\bar w)\bigr),\qquad v_w\bigl((g_f)_{ik}(w)\bigr)=v_{\bar w}\bigl(B_{ki}(\bar w)\bigr)\le1.
```
So $`(g_f)_w`$ and its inverse $`B(w)`$ both have entries in $`\mathcal O_w`$, that is, $`(g_f)_w\in\mathrm{GL}_n(\mathcal O_w)`$. This holds for every $`w\in A`$, so $`g_f\in K_A`$.

Contrapositively, $`c^b_{f,f'}(g)=0`$ whenever $`g_f\notin K_A`$. Together with Step 2, this gives the displayed formula for every $`g\in G_S`$. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/RallisInner/SharpData.lean#L245-L278)

```lean
lemma exists_dual_datum (h : 2 * card n < card m) {f A} (hf : projOn (S.hom T) A f = f) (hA :
  A.Finite) : ∃ f', ∀ g,
  weilMatrixCoeff b f f' g = if g.2 ∈ localLevel n A then weilMatrixCoeff b f f g else 0
```
