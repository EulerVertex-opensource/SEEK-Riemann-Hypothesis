---
type: lemma
title: "Exchange of theta integrals for complementary ranks"
status: draft
source:
  kind: note
depends_on: [grh_exists_equal_rank_theta_ratio_value, grh_exchange_of_partners, grh_l_value_prod_int_pos, grh_lift_fn_single, grh_split_tame_char_reads_at, grh_local_char_apply_of_is_unit, grh_is_unit_iff_residue_at_ne_zero, grh_modulus_residue_reduction, grh_reduction_surjective, grh_is_ortho_integral_hyp_space, grh_weil_model_complete_schwartz_bruhat, grh_adele_of_local_eval_places, grh_eval_places_mem_o]
uses_definitions: [grh_is_rapid_datum, grh_is_tame_for, grh_pair_theta, grh_split_tame_char, grh_l_value_prod_int, grh_modulus_lift_fn, grh_rank_twist, grh_l_value_prod, grh_is_partner, grh_theta_integral, grh_mod_datum, grh_remove_planes, grh_vec_to_mat, grh_lift_integral_fn, grh_is_schwartz_bruhat_2, grh_mat_to_vec, grh_char_of_tame_part, grh_weil_data, grh_space_quot_measure, grh_name, grh_integrated, grh_local_datum, grh_split_tame_char_chi, grh_eval_places, grh_modulus_places, grh_modulus_residue, grh_neg_count, grh_residue_at_2, grh_is_base_adapted, grh_formalization_conventions, grh_af, grh_aut_char, grh_equal_rank_theta_ratio, grh_hyp_sum, grh_modulus_reduction, grh_proj_on, grh_reads_at_2, grh_semilocal_field, grh_theta_large, grh_box_indicator]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exchange_theorem"
  module: "New.Exchange.ExchangeTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/ExchangeTheorem.lean"
  lines: "16-46"
  statement_hash: "20e2446a55a5"
  proof_hash: "e3f206f869f7"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and with Weil data $`\mathcal W_E`$. Let $`n,a,b`$ be finite index sets with sign functions $`s,t,t'`$ valued in $`\{1,-1\}`$, and let $`W,V,V'`$ be the corresponding framed Hermitian spaces over $`E`$. A framed space has a rational Gram matrix and an invertible adelic frame in which the Gram matrix is the indicated diagonal sign matrix at every infinite place and the identity at the finite places. Fix a bijection $`\sigma\colon b\sqcup a\to n`$. Write $`N=|n|`$, $`A=|a|`$, $`B=|b|`$, and write $`q,q_V,q_{V'}`$ for the numbers of negative signs in $`s,t,t'`$. Assume $`q=q_V+q_{V'}`$. Let $`e\in\mathbb N`$ satisfy $`A=B+2e`$, and assume $`2q+2\le N`$. Let $`\mu\colon\mathrm{Inf}(E)\to\mathbb Z`$ satisfy $`N\le 2\mu(\tau)+2q`$ for every infinite place $`\tau`$.

Let $`\mathcal F(S,T)`$ denote the archimedean Fock space for $`\mathrm{Hom}(S,T)`$. Its complex coordinates are indexed by the infinite places and by pairs of target and source indices. The sign $`\epsilon`$ of each coordinate is the product of the target and source signs. On the resulting coordinate space $`\mathbb C^I`$, the Fock space consists of integrable functions $`f`$ satisfying

```math
f(z)=\int_{\mathbb C^I} f(y)\exp\!\bigl(i\mathrm{Im}(z^*\mathrm{diag}(\epsilon)y)\bigr)\exp\!\left(-\frac{\sum_{j\in I}|z_j-y_j|^2}{2}\right)\,d\lambda_I(y)
```

for every $`z`$, where $`d\lambda_I`$ is Lebesgue measure divided by $`\pi^{|I|}`$. A datum $`f`$ is rapid if $`\int(1+\|y\|_\infty)^j|f(y)|\,d\lambda_I(y)<\infty`$ for every $`j\in\mathbb N`$.

Given a rapid $`v\in\mathcal F(V',W)`$, there exist a real constant $`C`$ and a rapid $`x\in\mathcal F(W,V)`$ with the following property. For every nonzero ideal $`\mathfrak m\subseteq\mathcal O_E`$ coprime to its conjugate, every continuous circle-valued character $`\nu`$ of the norm-one ideles trivial on rational points, and every multiplicative character $`\chi\colon R\to\mathbb C`$ of $`R=\mathcal O_E/\mathfrak m`$, assume that $`(\mathfrak m,\nu,\mu,\chi)`$ satisfies the tameness condition. Explicitly, the set $`P`$ of finite places dividing $`\mathfrak m`$ is nonempty and there are residue-field characters $`\psi_w`$ nontrivial exactly at $`w\in P`$ such that

```math
\nu(u)=\prod_{\tau\in\mathrm{Inf}(E)} u_\tau^{\mu(\tau)}\prod_{w\in P}\psi_w(\overline{u_w}),\qquad
\chi(r)=\prod_{w\in P}\psi_w(r\bmod w).
```

The formula for $`\nu`$ applies to every norm-one idele $`u`$ with integral finite part. The formula for $`\chi`$ applies to every $`r\in R`$, with multiplicative characters taking value zero on nonunits.

Set $`\gamma=\nu^{-1}\upsilon_{U(1)}^{\lfloor N/2\rfloor}`$, where $`\upsilon_{U(1)}`$ is the restriction of the given splitting character to the norm-one ideles. There is a single $`c\in\mathbb C\setminus\{0\}`$ for this tame triple such that

```math
|c|^2=C\,\mathcal L(P,\nu,e),\qquad
\mathcal L(P,\nu,e)=\left(\prod_{w\in P}\#k_w\right)^{e^2}\prod_{j=1}^{e}|L^P(j,\nu)|^2.
```

Here $`k_w`$ is the residue field at $`w`$, and $`L^P`$ is the partial Hecke $`L`$-function of $`z\mapsto\nu(z/\bar z)`$ with factors at $`P\cup\bar P`$ omitted. It uses the project's Euler-product extension from real $`s_0>1`$, with the right-hand limit at $`1`$ when it exists. For $`e=0`$ the value of $`\mathcal L`$ is $`1`$.

For $`k\in\mathrm{GL}_n(R)`$, let $`X_k`$ be the rows of $`k^{-1}`$ indexed by the image of $`a`$ under $`\sigma`$, and let $`Y_k`$ be the columns of $`k`$ indexed by the image of $`b`$. For every pair of functions $`\Phi\colon\mathrm{Mat}_{a\times n}(R)\to\mathbb C`$ and $`\Psi\colon\mathrm{Mat}_{n\times b}(R)\to\mathbb C`$ such that $`\Phi`$ vanishes off the $`X_k`$, $`\Psi`$ vanishes off the $`Y_k`$, and $`\Phi(X_k)=\chi(\det k)\Psi(Y_k)`$ for every $`k\in\mathrm{GL}_n(R)`$, one has, for every $`g\in G_W`$,

```math
\int_{G_V}\theta^{W,V}_{\gamma,1}\bigl(D_{W,V}(\mathfrak m,\Phi,x)\bigr)(g,h)\,d\mu_V(h)
=c\int_{G_{V'}}\theta^{V',W}_{\gamma,\gamma}\bigl(D_{V',W}(\mathfrak m,\Psi,v)\bigr)(h,g)\,d\mu_{V'}(h).
```

Here $`G_S`$ is the adelic unitary group in the frame of $`S`$, and $`\mu_S`$ is the Haar measure on $`G_S`$ weighted by the chosen cutoff for its rational subgroup. The integrals are Bochner integrals, defined to be zero for a nonintegrable integrand. The kernel $`\theta^{S,T}_{\alpha,\beta}`$ is the pair theta function, obtained by applying the theta functional of $`\mathrm{Hom}(S,T)`$ after the pair Weil action with multiplier $`\alpha(\det h)\beta(\det g)^{-1}`$ at $`(g,h)\in G_S\times G_T`$. The datum $`D_{S,T}(\mathfrak m,F,u)`$ is the modular datum. It names the finite lift of $`F`$ on the vacuum via the naming map $`\mathcal N_P`$ at $`P`$, then applies the integrated representation with archimedean datum $`u`$. The finite lift evaluates $`F`$ after entrywise reduction modulo $`\mathfrak m`$ on matrices integral at all places in $`P`$ and is zero otherwise.

## Proof

The bijection gives $`N=A+B=2(B+e)`$, so $`N`$ is even. Put $`k_0=N/2-q`$. The rank inequality gives $`k_0\ge1`$, and the weight inequality gives $`k_0\le\mu(\tau)`$ at every infinite place. Apply [Lemma A.472](grh_exists_equal_rank_theta_ratio_value.md) with $`W,\mu,k_0`$. For $`X=\mathbb H_{\{*\}}\perp W`$, it supplies a rapid $`z\in\mathcal F(X,X)`$ and a real $`C_0\ne0`$ such that the equal-rank theta ratio of $`z`$ in [Definition A.470](../definitions/grh_equal_rank_theta_ratio.md) is $`C_0`$ for every split tame character of weight $`\mu`$.

In the tautological splitting of $`X`$ over $`W`$ ([The tautological splitting of the sum of hyperbolic planes and a pointed Hermitian space](../definitions/grh_remove_planes.md)), the isotropic inclusions $`l,k`$ are the first and second hyperbolic coordinate inclusions, and $`i`$ is the inclusion of $`W`$. By [Definition A.280](../definitions/grh_hyp_sum.md), the frame of $`X`$ is $`x_X=\mathrm{diag}(x_H,x_W)`$, where $`x_H`$ is the hyperbolic frame. The joined matrix in [Definition A.279](../definitions/grh_is_base_adapted.md) is

```math
[\,x_X^{-1}l_{\mathbb A}\mid x_X^{-1}k_{\mathbb A}\mid x_X^{-1}i_{\mathbb A}x_W\,]
=\mathrm{diag}(x_H^{-1},I_n).
```

At each infinite place, $`x_H^{-1}=2^{-1/2}\begin{pmatrix}1&1\\-1&1\end{pmatrix}`$ has orthonormal columns. Its finite adelic block is

```math
x_{H,f}^{-1}=\begin{pmatrix}\bar\epsilon&1\\\bar\kappa\epsilon&-\bar\kappa\end{pmatrix},
```

where $`\epsilon`$ is the image of the integral trace-one element and $`\kappa`$ is the chosen integral unit of norm $`-1`$. Conjugation preserves integrality, so all finite entries of the joined matrix are integral. Thus the splitting is base-adapted.

Apply [Lemma A.471](grh_exchange_of_partners.md) with its spaces $`(W,X,V,U)`$ taken to be $`(W,W,V,V')`$, its $`H`$ taken to be the present $`X`$, its plane index set taken to be the singleton, and its rapid data taken to be $`z,v`$. The negative-sign identity is $`1+q=1+q_V+q_{V'}`$, and $`N`$ is even. The lemma gives a real $`D`$ and a rapid $`x\in\mathcal F(W,V)`$ before any character is chosen. For each split tame character $`\mathfrak c`$ of weight $`\mu`$ it gives a scalar $`c`$ satisfying

```math
D|c|^2=\Pi_{\mathfrak c}(A-N/2)\,R_{\mathfrak c}(z),
```

where $`\Pi_{\mathfrak c}`$ is the integer-indexed $`L`$-value product ratio of [Definition A.232](../definitions/grh_l_value_prod_int.md) and $`R_{\mathfrak c}(z)`$ is the ratio in the exchange lemma. The same $`c`$ gives the exchange identity for every local partner pair with locally constant second function.

To identify this ratio, let $`S`$ be the support of $`\mathfrak c`$, let $`p_S`$ denote evaluation at $`S`$, and write $`j=(\{*\}\sqcup\{*\})\sqcup n`$ for the frame index set of $`X`$. Put $`k_X=|j|/2=N/2+1`$ and $`\delta=\nu_{\mathfrak c}^{-1}\upsilon_{U(1)}^{k_X}`$, where $`\nu_{\mathfrak c}`$ is the norm-one character of $`\mathfrak c`$. [Lemmas A.472](grh_exists_equal_rank_theta_ratio_value.md) and [A.471](grh_exchange_of_partners.md) use the same standard column datum $`\Phi_{\mathfrak c}`$ at $`I_j`$, as in [Definition A.470](../definitions/grh_equal_rank_theta_ratio.md). It equals $`\chi_{\mathfrak c}(\det M)^{-1}`$ on $`\mathrm{GL}_j(\prod_{w\in S}\mathcal O_{E_w})`$ and is zero elsewhere.

*Semilocal structure at $`S`$ and at $`P`$.* Let $`T`$ be a nonempty finite set of finite places; we use $`T=S`$ here and $`T=P`$ below. Put $`F_T=\prod_{w\in T}E_w`$ and $`O_T=\prod_{w\in T}\mathcal O_{E_w}`$, give $`F_T`$ the product of the additive Haar measures normalized by $`\mathrm{vol}(\mathcal O_{E_w})=1`$, and let $`\varpi_T=(\varpi_w)_{w\in T}`$ be the tuple of local uniformizers. Then $`F_T`$ is a semilocal field in the sense of the [Semilocal field structure](../definitions/grh_semilocal_field.md). It is a finite product of local fields, hence a locally compact Polish commutative topological ring; the product measure is a Borel additive Haar measure; $`O_T`$ is a compact open subring of measure $`1`$; and $`\varpi_T`$ is a unit of $`F_T`$ lying in $`O_T`$ with $`\varpi_T^n\to0`$, since $`|\varpi_w|_w<1`$ at each of the finitely many coordinates. For the valuation-pair axiom let $`a,b\in F_T`$. In each $`E_w`$ the cyclic $`\mathcal O_{E_w}`$-submodules are totally ordered: if $`x=0`$ then $`\mathcal O_{E_w}x\subseteq\mathcal O_{E_w}y`$, and if $`x,y\ne0`$ with $`|x|_w\le|y|_w`$ then $`x/y\in\mathcal O_{E_w}`$, so $`x\in\mathcal O_{E_w}y`$. Put $`e_w=0`$ if $`b_w\in\mathcal O_{E_w}a_w`$ and $`e_w=1`$ otherwise; in the second case $`a_w\in\mathcal O_{E_w}b_w`$. Then $`e=(e_w)_{w\in T}\in O_T`$ satisfies $`e^2=e`$, and the $`w`$-coordinate of $`a-e(a-b)`$ is $`a_w`$ when $`e_w=0`$ and $`b_w`$ when $`e_w=1`$, in either case a generator of the larger of $`\mathcal O_{E_w}a_w`$ and $`\mathcal O_{E_w}b_w`$. Since $`O_T`$ acts coordinatewise, $`O_Ta+O_Tb\subseteq O_T\bigl(a-e(a-b)\bigr)`$. Hence $`O_T\subseteq F_T`$ is a valuation pair, and $`F_T`$ with $`O_T`$, the normalized product measure and $`\varpi_T`$ is a semilocal field.

The reading map for the large theta integral ([Theta integral with the same source-rank twist in both characters](../definitions/grh_theta_large.md)) is $`p_S`$. Both constructions therefore use the finite adelic function $`q_{\mathfrak c}(M)=\Phi_{\mathfrak c}(p_S(M))`$, with $`p_S`$ applied entrywise ([Local datum in the adelic Weil model of a Hom space](../definitions/grh_local_datum.md)). On $`Y=\mathrm{Hom}(X,X)`$, both apply $`\mathcal N_S(q_{\mathfrak c})`$ to the same vacuum $`\varphi_Y^\circ`$. Let $`b_{\mathfrak c}=G_S q_{\mathfrak c}`$, where $`G_S`$ is the fixed generalized inverse of the Schrödinger combination map $`C_S^{\mathrm{Sch}}`$. By [The naming map from finite adelic functions to operators on the Weil model](../definitions/grh_name.md), the resulting vector in both constructions is

```math
\sum_{t\in\mathrm{supp}(b_{\mathfrak c})}
b_{\mathfrak c}(t)\,\varrho_Y\bigl(\lambda_f(e_{S\cup\bar S}t)\bigr)P_Y^S\varphi_Y^\circ.
```

Here $`e_{S\cup\bar S}`$ is the finite adelic idempotent of $`S\cup\bar S`$, and $`\lambda_f`$ inserts the finite vector scaled by the fixed finite idele of the Weil datum. The operator $`P_Y^S`$ ([Finite-place averaging operator](../definitions/grh_proj_on.md)) uses $`e_{S\cup\bar S}`$ in the finite Heisenberg operators integrated over the standard lattice. Thus the averaging and the subsequent translates use the same conjugate-place components, while $`q_{\mathfrak c}`$ reads the entries only at $`S`$. Both constructions apply the same integrated archimedean action against $`z`$ to this vector, giving $`D_{X,X}(z,\Phi_{\mathfrak c};p_S)`$ in the notation of [Lemma A.471](grh_exchange_of_partners.md).

Unfolding the large theta integral with source and target both $`X`$ gives

```math
\begin{aligned}
\theta_{\mathrm{large}}(X,X,\mathfrak c,z,\Phi_{\mathfrak c})(1)
&=\int_{G_X}\theta_{\delta,\delta}^{X,X}
 \bigl(D_{X,X}(z,\Phi_{\mathfrak c};p_S)\bigr)(1,h)\,d\mu_X^{\mathrm{quot}}(h)\\
&= I^{X,X}_{\delta,\delta}\bigl(D_{X,X}(z,\Phi_{\mathfrak c};p_S);1\bigr).
\end{aligned}
```

Both integrals use the prescribed Haar measure weighted by the same chosen cutoff for the framed rational subgroup of $`X`$ ([Definition A.155](../definitions/grh_space_quot_measure.md)), with the same zero value for a nonintegrable integrand ([Integral of the Theta Kernel in the Second Unitary Variable](../definitions/grh_theta_integral.md)). The ratios in [Lemmas A.471](grh_exchange_of_partners.md) and [A.472](grh_exists_equal_rank_theta_ratio_value.md) both divide the squared modulus of this value by $`\Pi_{\mathfrak c}(k_X)`$, since $`\lfloor|j|/2\rfloor=k_X`$. Hence $`R_{\mathfrak c}(z)=C_0`$.

Define $`C=C_0/D`$ when $`D\ne0`$ and $`C=0`$ when $`D=0`$.

Fix a tame triple and take its residue characters $`\psi_w`$, with the trivial characters off $`P`$. Coprimality gives $`P\cap\bar P=\varnothing`$. Tameness ([Definition A.231](../definitions/grh_is_tame_for.md)) supplies the nonempty support, the character formula, and triviality off that support. A norm-one idele with integral finite part has integral inverse because its inverse is its conjugate. Thus its finite components are units, and the trivial residue characters off $`P`$ contribute $`1`$. Together with $`\mu(\tau)\ge1`$, these data give a split tame character $`\mathfrak c`$ of support $`P`$ and norm-one character $`\nu`$ by [Definition A.201](../definitions/grh_split_tame_char.md). Since $`A-N/2=e\ge0`$, [Definition A.232](../definitions/grh_l_value_prod_int.md) gives $`\Pi_{\mathfrak c}(A-N/2)=\mathcal L(P,\nu,e)`$, including $`e=0`$. By [Lemma A.233](grh_l_value_prod_int_pos.md), this product is positive. The equation for $`D|c|^2`$ forces $`D\ne0`$ and $`c\ne0`$, and division gives $`|c|^2=C\,\mathcal L(P,\nu,e)`$. The choices of $`C,x`$ are already fixed, including when there are no tame triples.

Write $`F_P=\prod_{w\in P}E_w`$ and $`O_P=\prod_{w\in P}\mathcal O_{E_w}`$. Projection $`p_P\colon\mathbb A_{E,f}\to F_P`$ is a continuous unital ring homomorphism by the restricted-product topology of [Definition A.98](../definitions/grh_af.md). Define $`\rho\colon F_P\to\mathbb A_{E,f}`$ by extension by zero outside $`P`$. Its image lies in the open additive subgroup $`F_P\times\prod_{w\notin P}\mathcal O_{E_w}`$ with its product topology, so $`\rho`$ is continuous. It preserves addition and multiplication componentwise and carries $`O_P`$ into $`\widehat{\mathcal O}_E`$. It satisfies $`p_P\rho=\mathrm{id}`$ and $`\rho(p_P(y))=e_Py`$, where $`e_P`$ is the finite adele equal to $`1`$ on $`P`$ and $`0`$ elsewhere ([Restriction and extension by zero of finite adeles](grh_adele_of_local_eval_places.md)). Also, $`p_P(y)\in O_P`$ exactly when $`e_Py\in\widehat{\mathcal O}_E`$. Together with $`P\cap\bar P=\varnothing`$, these are the conditions for $`p_P`$ to read the components at $`P`$ ([Reading the finite adelic components at a set of places](../definitions/grh_reads_at_2.md)).

Let $`t_{\mathfrak m}`$ be the integral idele of [Definition A.266](../definitions/grh_modulus_reduction.md), so $`\ker\mathrm{red}_{\mathfrak m}=t_{\mathfrak m}\widehat{\mathcal O}_E`$ and $`(t_{\mathfrak m})_w=1`$ for $`w\notin P`$. For $`y\in\widehat{\mathcal O}_E`$, the difference $`y-e_Py`$ has zero components in $`P`$. Hence $`t_{\mathfrak m}^{-1}(y-e_Py)`$ is integral at every finite place, and $`\mathrm{red}_{\mathfrak m}(e_Py)=\mathrm{red}_{\mathfrak m}(y)`$. Define $`\pi_P=\mathrm{red}_{\mathfrak m}\circ\rho`$ on $`O_P`$. Both maps preserve addition and multiplication. Taking $`y=1`$ proves that $`\pi_P`$ is unital. Evaluation sends $`\widehat{\mathcal O}_E`$ into $`O_P`$ by [Lemma A.193](grh_eval_places_mem_o.md). On $`\widehat{\mathcal O}_E`$ we have $`\pi_P\circ p_P=\mathrm{red}_{\mathfrak m}`$, and [Lemma A.267](grh_reduction_surjective.md) gives surjectivity of $`\mathrm{red}_{\mathfrak m}`$ and hence of $`\pi_P`$.

For $`u\in O_P`$ and $`w\in P`$, [Lemma A.268](grh_modulus_residue_reduction.md) identifies the image of $`\pi_P(u)`$ in $`k_w`$ with the residue $`\mathrm{red}_w(u_w)`$. If $`\pi_P(u)`$ is a unit, these residues are all nonzero, so $`u\in O_P^\times`$ by [Lemma A.222](grh_is_unit_iff_residue_at_ne_zero.md). For $`u\in O_P^\times`$, let $`a(u)`$ be the idele with components $`u_w`$ at $`w\in P`$ and $`1`$ elsewhere, including at infinity. The idele $`a(u)/\overline{a(u)}`$ is norm one, has integral-unit finite part, and has archimedean components $`1`$. At each $`w\in P`$ its component is $`u_w`$ because $`\bar w\notin P`$, with conjugation on adeles as in [Continuous characters of the norm-one adeles trivial on diagonal field elements](../definitions/grh_aut_char.md). The local character formula of [Lemma A.471](grh_exchange_of_partners.md), the tameness formula of [Definition A.231](../definitions/grh_is_tame_for.md), and the residue comparison give

```math
\chi_{\mathfrak c}(u)
=\nu\!\left(a(u)/\overline{a(u)}\right)
=\prod_{w\in P}\psi_w(\mathrm{red}_w(u_w))
=\chi(\pi_P(u)).
```

Lift $`\Phi,\Psi`$ by applying $`\pi_P`$ entrywise on integral matrices and taking value zero on other matrices. Denote the lifts by $`\widetilde\Phi,\widetilde\Psi`$. For $`K\in\mathrm{GL}_n(O_P)`$, define $`X_K,Y_K`$ by the same row and column selections and reindexing along $`\sigma`$ as over $`R`$.

If $`\widetilde\Psi(Y)\ne0`$, then $`Y`$ is integral and reduces to $`Y_k`$ for some $`k\in\mathrm{GL}_n(R)`$. Use $`Y`$ in the columns indexed by $`b`$ under $`\sigma`$ and lift the remaining entries of $`k`$ by surjectivity of $`\pi_P`$. The resulting matrix $`M`$ reduces to $`k`$, so $`\pi_P(\det M)=\det k`$ is a unit. Since $`\pi_P`$ reflects units, $`M\in\mathrm{GL}_n(O_P)`$ and $`Y=Y_M`$.

If $`\widetilde\Phi(U)\ne0`$, then $`U`$ is integral and reduces to $`X_k`$ for some $`k\in\mathrm{GL}_n(R)`$. Use $`U^{\mathsf T}`$ in the columns indexed by $`a`$ under $`\sigma`$ and lift the remaining entries of $`(k^{-1})^{\mathsf T}`$. The resulting matrix $`M`$ is invertible by the same determinant argument. For $`K=(M^{-1})^{\mathsf T}`$, one has $`K^{-1}=M^{\mathsf T}`$ and $`X_K=U`$.

For $`K\in\mathrm{GL}_n(O_P)`$ let $`k=\pi_P(K)`$ entrywise. Since $`\pi_P`$ is a unital ring homomorphism, this reduction commutes with inversion of these matrices, block selection, and determinant. The partner identity over $`R`$ gives

```math
\widetilde\Phi(X_K)=\Phi(X_k)=\chi(\det k)\Psi(Y_k)
=\chi_{\mathfrak c}(\det K)\widetilde\Psi(Y_K).
```

The support conditions and this equality show that the lifts are partners over $`F_P`$.

The kernel of $`\pi_P`$ is $`\prod_{w\in P}(t_{\mathfrak m})_w\mathcal O_{E_w}`$, since $`\rho(u)\in t_{\mathfrak m}\widehat{\mathcal O}_E`$ exactly when $`u_w\in(t_{\mathfrak m})_w\mathcal O_{E_w}`$ for every $`w\in P`$. Each factor is open in $`E_w`$, so on integral matrices a lift is constant on the open cosets of the entrywise kernel. The integral matrix locus is clopen because each local integer ring is an open additive subgroup. The lift vanishes on its complement. In particular, $`\widetilde\Psi`$ is locally constant. For either residue-ring function $`f`$, the lift satisfies $`\widetilde f\circ p_P=\mathrm{infl}_{\mathfrak m}(f)`$ in matrix coordinates, where $`\mathrm{infl}_{\mathfrak m}`$ is the inflation of [Definition A.269](../definitions/grh_modulus_lift_fn.md). Both functions use the same integrality test, and in the integral branch both reduce $`e_Py=\rho(p_P(y))`$ entrywise. This also covers empty matrix index sets.

Apply the exchange identity of [Lemma A.471](grh_exchange_of_partners.md) to these partners. The local datum names the finite adelic pullback ([Local datum in the adelic Weil model of a Hom space](../definitions/grh_local_datum.md)), and the modular datum names the inflation ([Modulus datum on the Hermitian Hom space](../definitions/grh_mod_datum.md)). These functions coincide, and both constructions use the same naming map at $`P`$, vacuum, and integrated archimedean action. The data on the two sides are therefore $`D_{W,V}(\mathfrak m,\Phi,x)`$ and $`D_{V',W}(\mathfrak m,\Psi,v)`$. Since the rank is $`N`$ and the norm-one character is $`\nu`$, the twist is $`\gamma`$. Unfolding the theta integral ([Integral of the Theta Kernel in the Second Unitary Variable](../definitions/grh_theta_integral.md)) gives, for every $`g\in G_W`$,

```math
\int_{G_V}\theta^{W,V}_{\gamma,1}\bigl(D_{W,V}(\mathfrak m,\Phi,x)\bigr)(g,h)\,d\mu_V(h)
=c\int_{G_{V'}}\theta^{V',W}_{\gamma,\gamma}\bigl(D_{V',W}(\mathfrak m,\Psi,v)\bigr)(h,g)\,d\mu_{V'}(h).
```

The scalar $`c`$ came from the exchange lemma for the fixed tame triple, so it serves all $`\Phi,\Psi,g`$. The definitions use the same Bochner integral convention throughout.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/ExchangeTheorem.lean#L16-L46)

```lean
/-- Exchange theorem: let rk W = n = rk V + rk V′, rk V = rk V′ + 2e, q_W = q_V + q_{V′} negative
signs, n ≥ 2q_W + 2, μ ≥ n/2 − q_W, v rapid. Some C and rapid x give
∫_{[U(V)]}θ(x⊗Φ) = c∫_{[U(V′)]}θ(v⊗Ψ) for partners, c ≠ 0, |c|² = C·`lValueProd`, for each tame ν.

Exchange theorem for theta integrals of complementary rank. -/
lemma exchange_theorem σ (hs : negCount s = negCount t + negCount t') {e} (he : card a =
  card b + 2 * e) (hn : 2 * negCount s + 2 ≤ card n) {μ : _ → ℤ} (hμ : ∀ v,
  card n ≤ 2 * μ v + 2 * negCount s) {v} (hv : IsRapidDatum v) : ∃ C x, IsRapidDatum x ∧ ∀ 𝔪 ν χ,
  IsTameFor 𝔪 ν μ χ → let γ := rankTwist ν⁻¹ n; ∃ c ≠ 0, ‖c‖ ^ 2 = C * lValueProd 𝔪.places ν e
    ∧ ∀ Φ Ψ, IsPartner ⊤ σ χ Φ Ψ → ∀ g, thetaIntegral W V γ 1 (modDatum W V 𝔪 Φ x) g =
    c * ∫ h, pairTheta V' W γ γ (modDatum _ W 𝔪 Ψ v) (h, g) ∂V'.quotMeasure := by
  have ⟨_, r₀, C₀, _⟩ := exists_equalRankThetaRatio_value W μ (card n / 2 - negCount s) ?_ ?_
  have ⟨C, x, r, H⟩ := exchange_of_partners V' μ (removePlanes _ W) V σ r₀ hv ?_ ?_
  use C₀ / C, x, r, fun 𝔪 ν χ ⟨h, ψ, a₁, a₂, a₃⟩ ↦ ?_
  have o := 𝔪.places.toFinite.coe_toFinset
  let 𝔠 := SplitTameChar.mk ν ψ a₁ _ (by simpa using! h) (by simpa using! 𝔪.not_le_star) (o ▸ a₂) ?_
  obtain ⟨⟨c, hc, H⟩, l, _, m, _, ρ, _, k, k'⟩ := H 𝔠, lValueProdInt_pos 𝔠 e, o ▸ 𝔠.readsAt
  simp +arith [*, ← card_congr σ, Int.add_mul_ediv_left] at hc
  simp [lValueProdInt, lValueProd.eq_1 _ _ 0] at *
  use c, by grind [norm_zero], by grind, fun Φ Ψ P ↦ ?_
  let π := ((evalPlaces 𝔠.S).restrict _ _ evalPlaces_mem_O).liftOfRightInverse
    (⟨_, by simpa [← k', *] using m <| ρ ·⟩) (Subtype.ext <| k ·) ⟨𝔪.reduction, fun x hx ↦
    (𝔪.reduction_congr (y := 0) (congr($hx.1 ⟨·, o.ge ·⟩))).trans (map_zero _)⟩
  have e i u : modulusResidue _ (o.le i.2) (π u) = residueAt i u :=
    (modulusResidue_reduction ..).trans congr(⟦⟨$(k u) i, _⟩⟧)
  have d {n n' : Type} [Fintype n] [Fintype n'] Φ : 𝔪.liftFn (Φ ∘ @vecToMat n n' _) =
    (liftIntegralFn π Φ <| vecToMat <| evalPlaces
    _ ∘ ·) := by ext; erw [liftFn_apply, mk'_apply]; congr! <;> simp [vecToMat, m, ← k']; rfl
  simpa [modDatum, 𝔠, *] using! H _ _ (by simpa [Function.comp_def, *] using (d Ψ ▸
    isSchwartzBruhat_liftFn .. :).locally_constant.comp_continuous (f := (ρ ∘ matToVec ·)) (by
    fun_prop [matToVec])) (P.lift_of_reduction π ⟨fun u h ↦ isUnit_iff_residueAt_ne_zero.2
    (e · u ▸ (h.map _).ne_zero)⟩ (𝔪.reduction_surjective.forall.2 fun _ ↦
    ⟨_, liftOfRightInverse_comp_apply ..⟩) (by
    simp_intro .. [← finprod_comp_equiv (Set.equivOfEq o),
    a₃, charOfTamePart, ← e, 𝔠.localChar_apply_of_isUnit, finprod_eq_prod_of_fintype]; rfl))
  repeat grind [card_sum, card_congr σ, card_unit]
```
