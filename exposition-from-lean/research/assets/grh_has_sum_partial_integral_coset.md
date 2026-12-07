---
type: lemma
title: "Coset decomposition of a partial integral of a Weil matrix coefficient vacuum at A"
status: draft
source:
  kind: note
depends_on: [grh_mem_local_level, grh_kf_le_local_level, grh_on_hom_at_place_mem, grh_omega_proj_on, grh_pair_weil_apply, grh_on_hom_fin, grh_on_hom_snd, grh_det_snd, grh_data_inner_proj_on, grh_proj_on_omega, grh_fin_multiplier_inv, lib_bochner_integral_basic]
uses_definitions: [grh_weil_data, grh_space_2, grh_space_hom, grh_aut_char, grh_proj_on, grh_weil_matrix_coeff, grh_pair_weil, grh_local_level, grh_supported_on, grh_vacuum_coeff, grh_fin_multiplier, grh_g, grh_gl_multiplier, grh_saturating_elem, grh_chi_fin, grh_space_omega, grh_data_inner, grh_pair_char, grh_hom_signs]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "hasSum_partialIntegral_coset"
  module: "Lib.SiegelWeil.RallisInner.SharpData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/RallisInner/SharpData.lean"
  lines: "208-227"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,m`$ be finite index sets with sign functions $`s:n\to\mathbb Z^\times`$ and $`s':m\to\mathbb Z^\times`$, let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,m,s')`$, write $`G_S=G_\infty(E,s)\times G_f(E,n)`$ with the Haar measure $`\mu_{G_S}`$ (Cayley-chart Haar measures at the infinite places, mass one on the integral subgroup of $`G_f(E,n)`$), and put $`V=\mathrm{Hom}(S,T)`$, the [Hom space](../definitions/grh_space_hom.md). For a set $`A`$ of finite places and $`\Phi:G_S\to\mathbb C`$ write

```math
\mathcal P_A(\Phi)=\int_{\{g\in G_S:\ g_f\in K_A\}}\Phi(g)\,d\mu_{G_S}(g),
```

where $`K_A`$ is the [local level subgroup](../definitions/grh_local_level.md) at $`A`$; elements $`u\in G_f(E,n)`$ act on $`G_S`$ through $`(1,u)`$.

Let $`A,B,D`$ be sets of finite places, $`\iota`$ an index set, $`b`$ an [automorphic character](../definitions/grh_aut_char.md), $`f\in\mathcal S(V)`$ and $`c:G_S\to\mathbb C`$. Let $`(t_i)_{i\in\iota}`$ be elements of the subgroup $`G_{f,A}`$ of [elements supported](../definitions/grh_supported_on.md) on $`A\cup\overline A`$. Assume:

1. $`P^A_Vf=f`$ for the [finite-place averaging operator](../definitions/grh_proj_on.md);
2. the function $`g\mapsto c^b_f(g)\,c(g)`$ is $`\mu_{G_S}`$-integrable, where $`c^b_f=c^b_{f,f}`$ is the [Weil matrix coefficient](../definitions/grh_weil_matrix_coeff.md) $`g\mapsto\langle f,\omega_{1,b}(g,1)f\rangle_V`$ of the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md);
3. $`G_{f,A}\le K_B`$;
4. $`K_D=K_A\cap K_B`$;
5. for every $`g\in G_f(E,n)`$ there is a unique $`i\in\iota`$ with $`t_i^{-1}g\in K_A`$.

Then the family

```math
\Bigl(c^{\mathrm{vac}}_{|m|,b}(t_i)\,\mathcal P_D\bigl(g\mapsto c^b_f(g)\,c((1,t_i)g)\bigr)\Bigr)_{i\in\iota}
```

has sum $`\mathcal P_B(g\mapsto c^b_f(g)\,c(g))`$, in the sense that its finite subsums converge to this value along the directed set of finite subsets of $`\iota`$. Here $`c^{\mathrm{vac}}_{|m|,b}(u)=(b(\det_f u)\,\Delta_f(u)^{|m|})^{-1}`$ is the [vacuum coefficient](../definitions/grh_vacuum_coeff.md), with $`\Delta_f`$ the [finite multiplier](../definitions/grh_fin_multiplier.md) and $`0^{-1}=0`$.

## Proof

**Notation.** Write $`G=G_S=G_\infty\times G_f`$ with $`G_f=G_f(E,n)`$ (the [adelic unitary group](../definitions/grh_g.md)), $`\mu=\mu_{G_S}`$, and $`\widehat{\mathcal O}=\widehat{\mathcal O}_E`$. For a set $`X`$ of finite places put $`C_X=\{g\in G:g_f\in K_X\}=G_\infty\times K_X`$, so that $`\mathcal P_X(\Phi)=\int_{C_X}\Phi\,d\mu`$, a Bochner set integral, equal to $`0`$ when $`\Phi`$ is not integrable on $`C_X`$. Write $`R(g)=\omega_{1,b}(g,1)`$, so $`W:=c^b_f`$ is $`W(g)=\langle f,R(g)f\rangle_V`$, with the [pairing](../definitions/grh_data_inner.md) conjugate-linear in the first slot and linear in the second. For $`i\in\iota`$ write $`u_i=t_i\in G_{f,A}\subseteq G_f`$ and $`a_i=(1,u_i)\in G`$. Write $`P=P^A_V`$ and $`\omega_V`$ for the [Weil representation](../definitions/grh_space_omega.md) of $`V`$, $`\rho_{\mathrm{Hom}}`$ for the action on the Hom space, $`X\mapsto hXg^{-1}`$, and $`\rho=c^{\mathrm{vac}}_{|m|,b}`$. Basic facts on the Bochner integral (linearity, $`\|\int F\|\le\int\|F\|`$, dominated convergence) are taken from [the Bochner integral](../library/diestel_uhl_vector_measures/assets/lib_bochner_integral_basic.md).

**Claim 1 (the sets $`C_X`$, $`u K_D`$).** For every set $`X`$ of finite places, $`K_X`$ is an open subgroup of $`G_f`$. Consequently each $`u_iK_D`$ is a nonempty open subset of $`G_f`$, and $`a_iC_D=G_\infty\times u_iK_D`$ is a measurable subset of $`G`$.

*Proof.* Let $`K_0=\{g\in G_f:\text{all entries of }g\text{ lie in }\widehat{\mathcal O}\}`$. This is the integral subgroup: if $`g\in G_f`$ has entries in $`\widehat{\mathcal O}`$, then $`g^{-1}=g^*`$ also has, because the adelic conjugation maps $`\widehat{\mathcal O}`$ onto itself (it maps $`\mathcal O_w`$ onto $`\mathcal O_{\bar w}`$). The subring $`\widehat{\mathcal O}=\prod_w\mathcal O_w`$ is open in $`\mathbb A_{E,f}`$ (it is a basic open set of the restricted product topology), and $`G_f`$ carries the subspace topology of $`\mathrm{GL}_n(\mathbb A_{E,f})`$, for which $`g\mapsto g\in\mathrm{Mat}_n(\mathbb A_{E,f})`$ is continuous. Hence $`K_0`$, the preimage of the open set $`\mathrm{Mat}_n(\widehat{\mathcal O})`$, is open in $`G_f`$. By [the integral subgroup lies in every local level](grh_kf_le_local_level.md), $`K_0\le K_X`$. So $`K_X=\bigcup_{\ell\in K_X}\ell K_0`$ is a union of left translates of an open set, and left translation is a homeomorphism of the topological group $`G_f`$; thus $`K_X`$ is open. Then $`u_iK_D`$ is open, and it contains $`u_i`$ since $`1\in K_D`$. Finally $`a_iC_D=\{(x,u_iy):x\in G_\infty,\ y\in K_D\}=G_\infty\times u_iK_D`$, a measurable rectangle ($`u_iK_D`$ is open, hence Borel, in $`G_f`$). $`\square`$

**Claim 2 (partition).** The sets $`a_iC_D`$ ($`i\in\iota`$) are pairwise disjoint and their union is $`C_B`$.

*Proof.* Recall $`K_D=K_A\cap K_B`$ (hypothesis 4) and $`u_i\in G_{f,A}\le K_B`$ (hypothesis 3).
- *Inclusion.* If $`g\in C_D`$ then $`(a_ig)_f=u_ig_f`$ with $`u_i\in K_B`$ and $`g_f\in K_D\le K_B`$, so $`u_ig_f\in K_B`$ and $`a_ig\in C_B`$.
- *Covering.* Let $`x\in C_B`$. By hypothesis 5 applied to $`x_f`$ there is $`i`$ with $`u_i^{-1}x_f\in K_A`$. Also $`u_i^{-1}x_f\in K_B`$, since $`u_i,x_f\in K_B`$. Hence $`u_i^{-1}x_f\in K_D`$, i.e. $`a_i^{-1}x\in C_D`$ and $`x=a_i(a_i^{-1}x)\in a_iC_D`$.
- *Disjointness.* If $`x\in a_iC_D\cap a_jC_D`$, then $`u_i^{-1}x_f`$ and $`u_j^{-1}x_f`$ lie in $`K_D\le K_A`$. Uniqueness in hypothesis 5 for $`x_f`$ gives $`i=j`$. $`\square`$

**Claim 3 ($`\iota`$ is countable).** By Claim 2 (projected to $`G_f`$: if $`y\in u_iK_D\cap u_jK_D`$ then $`(1,y)\in a_iC_D\cap a_jC_D`$), the sets $`u_iK_D`$ are pairwise disjoint; by Claim 1 they are nonempty and open. The group $`G_f`$ is second countable ([its definition](../definitions/grh_g.md)); fix a countable base $`(O_k)_k`$. For each $`i`$ choose $`k(i)`$ with $`\varnothing\ne O_{k(i)}\subseteq u_iK_D`$. If $`k(i)=k(j)`$, the nonempty set $`O_{k(i)}`$ lies in $`u_iK_D\cap u_jK_D`$, so $`i=j`$. Thus $`i\mapsto k(i)`$ is injective and $`\iota`$ is countable.

**Claim 4 (countable additivity).** Let $`h=W\cdot c`$, integrable on $`G`$ by hypothesis 2. Then $`\bigl(\int_{a_iC_D}h\,d\mu\bigr)_{i\in\iota}`$ has sum $`\int_{C_B}h\,d\mu`$.

*Proof.* Put $`s_i=a_iC_D`$ (measurable, Claim 1) and $`s_F=\bigcup_{i\in F}s_i`$ for finite $`F\subseteq\iota`$. Since the $`s_i`$ are disjoint, $`\mathbf 1_{s_F}=\sum_{i\in F}\mathbf 1_{s_i}`$, so by linearity $`\sum_{i\in F}\int_{s_i}h=\int_{s_F}h`$. Since $`s_F\subseteq C_B`$ (Claim 2),
```math
\Bigl|\int_{C_B}h-\sum_{i\in F}\int_{s_i}h\Bigr|=\Bigl|\int\mathbf 1_{C_B\setminus s_F}h\Bigr|\le\int_{C_B\setminus s_F}|h|\,d\mu .
```
If $`\iota`$ is finite, take $`F=\iota`$: then $`C_B\setminus s_\iota=\varnothing`$ and the finite sum equals $`\int_{C_B}h`$. Otherwise enumerate $`\iota=\{i_1,i_2,\dots\}`$ (Claim 3) and let $`F_N=\{i_1,\dots,i_N\}`$. The functions $`\mathbf 1_{C_B\setminus s_{F_N}}|h|`$ are dominated by the integrable $`|h|`$ and tend to $`0`$ pointwise, since every point of $`C_B`$ lies in some $`s_{i_k}`$ (Claim 2). By dominated convergence, $`\int_{C_B\setminus s_{F_N}}|h|\to0`$. Given $`\varepsilon>0`$ choose $`N`$ with this integral $`<\varepsilon`$; for every finite $`F\supseteq F_N`$ we have $`C_B\setminus s_F\subseteq C_B\setminus s_{F_N}`$, so the displayed error is $`<\varepsilon`$. This is convergence along the finite subsets of $`\iota`$. $`\square`$

**Claim 5 (change of variables).** For each $`i`$, $`\int_{a_iC_D}h\,d\mu=\int_{C_D}h(a_ig)\,d\mu(g)`$.

*Proof.* Left translation $`L=L_{a_i}\colon g\mapsto a_ig`$ is a measurable bijection of $`G`$ with measurable inverse $`L_{a_i^{-1}}`$, and it preserves $`\mu`$ because $`\mu`$ is a (left) Haar measure. Hence the image of $`\mu|_{C_D}`$ under $`L`$ is $`\mu|_{L(C_D)}=\mu|_{a_iC_D}`$, and the transfer formula $`\int\varphi\,d(L_*\nu)=\int\varphi\circ L\,d\nu`$ (valid for integrability and for the value) gives the claim. In particular $`g\mapsto h(a_ig)`$ is integrable on $`C_D`$. $`\square`$

**Claim 6 (the vector $`v=R(g)f`$ is $`P`$-fixed).** Let $`g\in C_D`$ and $`v=R(g)f`$. Then $`Pv=v`$.

*Proof.* Put $`q=\rho_{\mathrm{Hom}}(g,1)`$. Since $`g_f\in K_D\le K_A`$, [membership in a local level](grh_mem_local_level.md) gives $`(g_f)_w\in K_w`$ for all $`w\in A`$; also $`1_w=I\in K_w`$. By [integrality of the Hom action at a place](grh_on_hom_at_place_mem.md), $`(q_f)_w\in K_w`$ for all $`w\in A`$. Hence [the Weil operators commute with the averaging operator](grh_omega_proj_on.md): $`\omega_V(q)Pf=P\omega_V(q)f`$. By [the formula for the twisted Weil representation](grh_pair_weil_apply.md) (characters $`1`$ and $`b`$; the trivial character contributes $`1`$), $`v=\beta\,\omega_V(q)f`$ with $`\beta=b(\det g)^{-1}`$. Since $`P`$ is complex linear and $`Pf=f`$ (hypothesis 1),
```math
Pv=\beta\,P\omega_V(q)f=\beta\,\omega_V(q)Pf=\beta\,\omega_V(q)f=v. \qquad\square
```

**Claim 7 (the element $`k`$).** Fix $`i`$, write $`u=u_i`$, $`a=a_i`$. Then $`\rho_{\mathrm{Hom}}(a,1)=(1,k)`$ with $`k\in G_f(E,m\times n)`$ whose underlying matrix is $`I_m\otimes(u^{-1})^{\mathsf T}`$; $`k_w=I`$ for every finite $`w\notin A\cup\overline A`$; and the underlying matrix of $`k^{-1}`$ is $`I_m\otimes u^{\mathsf T}`$.

*Proof.* [The Hom action of finite elements](grh_on_hom_fin.md), applied to $`g=u`$ and $`h=1`$, gives $`\rho_{\mathrm{Hom}}(a,1)=(1,k)`$ with $`k`$ its finite component. By [the finite component of the Hom action](grh_on_hom_snd.md), its matrix is $`1\otimes(u^{-1})^{\mathsf T}=I_m\otimes(u^{-1})^{\mathsf T}`$. Evaluation at a finite place $`w`$ is a ring homomorphism $`\mathbb A_{E,f}\to E_w`$; applied entrywise it commutes with Kronecker products, transposes and matrix inverses. If $`w\notin A\cup\overline A`$, then $`u_w=I`$ because $`u\in G_{f,A}`$ ([definition](../definitions/grh_supported_on.md)), so $`k_w=I_m\otimes((u_w)^{-1})^{\mathsf T}=I`$. Since $`\rho_{\mathrm{Hom}}`$ and the projection to the finite component are homomorphisms, $`k^{-1}`$ is the finite component of $`\rho_{\mathrm{Hom}}(a^{-1},1)`$ with $`a^{-1}=(1,u^{-1})`$, and the same formula gives the matrix $`I_m\otimes((u^{-1})^{-1})^{\mathsf T}=I_m\otimes u^{\mathsf T}`$. $`\square`$

**Claim 8 (multiplier facts).** Let $`\Lambda`$ be a finite index set. Say that $`w\in\mathrm{GL}_\Lambda(\mathbb A_{E,f})`$ *saturates* $`M\in\mathrm{GL}_\Lambda(\mathbb A_{E,f})`$ if $`w`$ and $`Mw`$ have entries in $`\widehat{\mathcal O}`$ and $`w^{-1}=\ell+m'M`$ for some matrices $`\ell,m'`$ with entries in $`\widehat{\mathcal O}`$; the [chosen saturating matrix](../definitions/grh_saturating_elem.md) $`u_M`$ saturates $`M`$, and the [multiplier](../definitions/grh_gl_multiplier.md) is $`\Delta_{\mathrm{GL}}(M)=\chi_f(\det u_M)`$ with $`\chi_f`$ the [normalized character](../definitions/grh_chi_fin.md), a multiplicative map.

(a) *If $`w`$ saturates $`M`$, then $`\Delta_{\mathrm{GL}}(M)=\chi_f(\det w)`$.* Let $`w,w'`$ both saturate $`M`$, with $`w^{-1}=\ell+m'M`$, $`w'^{-1}=\ell'+m''M`$. Then $`w^{-1}w'=\ell w'+m'(Mw')`$ and $`w'^{-1}w=\ell'w+m''(Mw)`$ have entries in $`\widehat{\mathcal O}`$. So $`e=w^{-1}w'`$ and $`e^{-1}`$ are integral; $`\det e,\det e^{-1}\in\widehat{\mathcal O}`$ with product $`1`$, so $`\det e\in\widehat{\mathcal O}^\times`$. For $`\varepsilon\in\widehat{\mathcal O}^\times`$, $`|\widetilde\varepsilon|_{\mathbb A}=\prod_w|\varepsilon_w|_w=1`$, and by the Weil datum $`\upsilon(\widetilde\varepsilon)=\prod_{v\mid\infty}\widetilde\varepsilon_v/|\widetilde\varepsilon_v|=1`$ (the archimedean components are $`1`$); so $`\chi_f(\varepsilon)=1`$. Hence $`\chi_f(\det w')=\chi_f(\det w)\chi_f(\det e)=\chi_f(\det w)`$. Taking $`w'=u_M`$ proves (a).

(b) *$`\Delta_{\mathrm{GL}}(I_m\otimes M)=\Delta_{\mathrm{GL}}(M)^{|m|}`$.* The map $`F(X)=I_m\otimes X`$, with entries $`F(X)_{(i,j),(k,l)}=\delta_{ik}X_{jl}`$, is additive, sends $`I`$ to $`I`$, and is multiplicative: $`\sum_{(p,q)}\delta_{ip}X_{jq}\delta_{pk}Y_{ql}=\delta_{ik}(XY)_{jl}`$. It maps integral matrices to integral matrices. If $`w`$ saturates $`M`$, then $`F(w)`$ is invertible with inverse $`F(w^{-1})=F(\ell)+F(m')F(M)`$, $`F(w)`$ and $`F(M)F(w)=F(Mw)`$ are integral; so $`F(w)`$ saturates $`F(M)`$ (which is invertible with inverse $`F(M^{-1})`$). After ordering $`m\times\Lambda`$ by the first coordinate, $`F(w)`$ is block diagonal with $`|m|`$ blocks equal to $`w`$, so $`\det F(w)=(\det w)^{|m|}`$ (also when $`m=\varnothing`$, both sides being $`1`$). By (a) twice and multiplicativity, $`\Delta_{\mathrm{GL}}(F(M))=\chi_f(\det w)^{|m|}=\Delta_{\mathrm{GL}}(M)^{|m|}`$.

(c) *$`\Delta_{\mathrm{GL}}(\bar M)=\overline{\Delta_{\mathrm{GL}}(M)}`$, where $`\bar M`$ is the entrywise adelic conjugate.* Adelic conjugation is a ring automorphism of $`\mathbb A_{E,f}`$ mapping $`\widehat{\mathcal O}`$ onto itself, so if $`w`$ saturates $`M`$ then $`\bar w`$ saturates $`\bar M`$ (with $`\bar w^{-1}=\bar\ell+\bar m'\bar M`$), and $`\det\bar w=\overline{\det w}`$. For a finite idele $`x`$, $`\widetilde{\bar x}=\overline{\widetilde x}`$; conjugation permutes the places preserving normalized absolute values, so $`|\overline{\widetilde x}|_{\mathbb A}=|\widetilde x|_{\mathbb A}`$; and the Weil datum gives $`\upsilon(\overline{\widetilde x})=\upsilon(\widetilde x)^{-1}=\overline{\upsilon(\widetilde x)}`$ as $`|\upsilon|=1`$. Hence $`\chi_f(\bar x)=\overline{\chi_f(x)}`$, the factor $`|\widetilde x|_{\mathbb A}^{-1/2}`$ being real. By (a), $`\Delta_{\mathrm{GL}}(\bar M)=\chi_f(\overline{\det w})=\overline{\chi_f(\det w)}=\overline{\Delta_{\mathrm{GL}}(M)}`$.

(d) *For $`u\in G_f`$ and $`k`$ as in Claim 7, $`\Delta_f(k^{-1})=\Delta_f(u)^{|m|}`$.* From $`u^*u=I`$ we get $`u^{-1}=u^*=\bar u^{\mathsf T}`$, i.e. $`u^{\mathsf T}=\overline{u^{-1}}`$. By Claim 7, (b), (c), and [the finite multiplier of an inverse](grh_fin_multiplier_inv.md) (applied to $`u`$, noting that $`u^{-1}\in G_f`$ has underlying matrix $`u^{-1}`$):
```math
\Delta_f(k^{-1})=\Delta_{\mathrm{GL}}(I_m\otimes\overline{u^{-1}})=\Delta_{\mathrm{GL}}(\overline{u^{-1}})^{|m|}=\overline{\Delta_f(u^{-1})}^{\,|m|}=\overline{\overline{\Delta_f(u)}}^{\,|m|}=\Delta_f(u)^{|m|}. \qquad\square
```

**Claim 9 (determinants).** For $`u\in G_f`$ and $`a=(1,u)\in G`$, $`\det a=\det_f(u)`$ as norm-one adeles.

*Proof.* Both are determinants of adelic matrices with identity archimedean components and finite component $`u`$ ($`\det_f(u)`$ is by [definition](../definitions/grh_vacuum_coeff.md) the determinant of $`(1,u)`$ in the all-positive sign model). The determinant over $`\mathbb A_E=\prod_{v\mid\infty}\mathbb C\times\mathbb A_{E,f}`$ is computed componentwise, since the projections are ring homomorphisms; so both archimedean parts are $`\det I=1`$, and both finite parts are $`\det u`$ by [the finite part of the determinant](grh_det_snd.md). $`\square`$

**Claim 10 (translation of the coefficient).** For every $`i`$ and every $`g\in C_D`$, $`W(a_ig)=\rho(u_i)\,W(g)`$.

*Proof.* Write $`u=u_i`$, $`a=a_i`$, $`v=R(g)f`$, and $`k`$ as in Claim 7. Since $`\omega_{1,b}`$ is a monoid homomorphism and $`(ag,1)=(a,1)(g,1)`$, $`R(ag)f=R(a)v`$. By [the twisted Weil formula](grh_pair_weil_apply.md) and Claim 7, $`R(a)=b(\det a)^{-1}\,\omega_V(1,k)`$. Using linearity in the second slot, $`Pf=f`$, [self-adjointness of the averaging operator](grh_data_inner_proj_on.md), and [the averaging operator on supported Weil translates](grh_proj_on_omega.md) (applicable since $`k_w=I`$ off $`A\cup\overline A`$ by Claim 7 and $`Pv=v`$ by Claim 6):
```math
\begin{aligned}
W(ag)&=b(\det a)^{-1}\langle f,\omega_V(1,k)v\rangle_V=b(\det a)^{-1}\langle Pf,\omega_V(1,k)v\rangle_V\\
&=b(\det a)^{-1}\langle f,P\,\omega_V(1,k)v\rangle_V=b(\det a)^{-1}\,\Delta_f(k^{-1})^{-1}\langle f,v\rangle_V .
\end{aligned}
```
Here $`\langle f,v\rangle_V=W(g)`$. By Claim 9 and Claim 8(d), $`b(\det a)^{-1}\Delta_f(k^{-1})^{-1}=b(\det_fu)^{-1}(\Delta_f(u)^{|m|})^{-1}=(b(\det_fu)\Delta_f(u)^{|m|})^{-1}=\rho(u)`$, since the total inverse on $`\mathbb C`$ (with $`0^{-1}=0`$) is multiplicative. $`\square`$

**Conclusion.** Fix $`i`$ and write $`\Psi_i(g)=W(g)\,c((1,u_i)g)`$. By Claims 5 and 10, the integrands $`h(a_ig)=W(a_ig)c(a_ig)`$ and $`\rho(u_i)\Psi_i(g)`$ agree on $`C_D`$, so
```math
\int_{a_iC_D}h\,d\mu=\int_{C_D}\rho(u_i)\Psi_i\,d\mu=\rho(u_i)\int_{C_D}\Psi_i\,d\mu=\rho(u_i)\,\mathcal P_D(\Psi_i).
```
The middle equality holds unconditionally for the Bochner integral: if $`\rho(u_i)\ne0`$, $`\Psi_i`$ is integrable on $`C_D`$ iff $`\rho(u_i)\Psi_i`$ is and linearity applies; if $`\rho(u_i)=0`$ both sides are $`0`$. Substituting into Claim 4, the family $`\bigl(\rho(u_i)\,\mathcal P_D(\Psi_i)\bigr)_{i\in\iota}`$ has sum $`\int_{C_B}W\,c\,d\mu=\mathcal P_B(W\,c)`$, which is the assertion. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/RallisInner/SharpData.lean#L208-L227)

```lean
lemma hasSum_partialIntegral_coset B {D A ι b f c} (t : ι → supportedOn n A) (hf :
  projOn (S.hom T) A f = f) (hΦ : Integrable (weilMatrixCoeff b f * c)) (o : supportedOn n A ≤
  localLevel n B) (e : localLevel n D = localLevel n A ⊓ localLevel n B) (ht : ∀ g, ∃! γ, (t
  γ).1⁻¹ * g ∈ localLevel n A) : HasSum (fun γ ↦ vacuumCoeff (card m) b (t γ).1 * partialIntegral D
  (weilMatrixCoeff b f * (c <| (t γ).1 * ·))) (partialIntegral B (weilMatrixCoeff b f * c))
```
