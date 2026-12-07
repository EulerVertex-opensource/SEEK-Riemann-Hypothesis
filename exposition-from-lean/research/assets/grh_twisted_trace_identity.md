---
type: lemma
title: "Twisted trace identity for prime-degree CM base change"
status: draft
source:
  kind: note
depends_on: [grh_exists_twisted_weight_rep_trace, grh_is_sample_total_twisted_trace, grh_exists_global_root, grh_is_root_quotient_map, grh_twisted_norm_eq_mul, grh_hasse_principle_coboundary, grh_std_space_emb_fin, grh_exists_unique_is_root_quotient, grh_is_root_quotient_conj, grh_gap_mul_eq_of_double_count, grh_mem_range_fin_adele_incl_iff]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_is_step, grh_twisted_norm, grh_is_matching_pair, grh_norm_ker, grh_std_space_2, grh_weyl_index, grh_weight_rep, grh_is_sample_total, grh_is_root_quotient, grh_af, grh_kf]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "twisted_trace_identity"
  module: "Lib.GaloisRep.BaseChange.BaseChangeEigenchar"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/BaseChangeEigenchar.lean"
  lines: "33-116"
  statement_hash: "48f8060399ed"
  proof_hash: "f4f5edd036a2"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place. Let $`E'`$ be a field with an $`E`$-algebra structure and a compatible CM type. Compatibility means that a complex embedding of $`E'`$ is the chosen embedding at its infinite place if and only if its restriction to $`E`$ is the chosen embedding at the place below. Let $`n`$ be a finite indexing set, let $`\mu:(\mathbb A_{E,f})^\times\to\mathbb C^\times`$ be a group homomorphism, and let $`\sigma\in\mathrm{Gal}(E'/E)`$ satisfy $`\sigma\ne 1`$.

Assume that $`(E',\mu)`$ is a [step](../definitions/grh_is_step.md) over $`E`$. Thus $`E`$ contains a primitive $`5040`$th root of unity, $`E'/E`$ is Galois of prime degree $`p=[E':E]`$, and some $`c_0\in\mathcal O_{E'}`$ has $`\mathrm{Tr}_{E'/E}(c_0)=1`$. The kernel of $`\mu`$ is open, $`\mu`$ is trivial on principal finite ideles, and for every $`z\in(\mathbb A_{E,f})^\times`$,
```math
\mu(z\bar z)=1\quad\Longleftrightarrow\quad z\in E^\times N_{E'/E}\bigl((\mathbb A_{E',f})^\times\bigr),
```
where $`E^\times`$ is embedded diagonally and the norm is the algebra norm on finite ideles.

Write $`R=\mathbb A_{E',f}`$, $`G=G_f(E,n)`$, and $`G'=G_f(E',n)`$. These finite adelic unitary groups consist of invertible matrices satisfying $`g^\dagger g=1`$, with $`\dagger`$ denoting conjugate transpose for the CM involution. Let $`b:G\to G'`$ be entrywise finite adelic base change. Let $`\alpha`$ be the ring automorphism of $`R`$ induced by $`\sigma`$, and let $`\theta`$ be its entrywise action $`g\mapsto{}^{\sigma}g`$ on $`G'`$. For an automorphism $`\eta`$ of a group, write $`\mathrm{N}_{\eta,p}(x)=x\eta(x)\cdots\eta^{p-1}(x)`$ for the [twisted norm](../definitions/grh_twisted_norm.md), with the factors in this order.

Let $`\kappa`$ be a weight on $`E`$. Its data are a function $`\mathbb N\to\mathbb N`$ of column multiplicities and an integer determinant exponent at each infinite place. Write $`\kappa'`$ for the weight on $`E'`$ obtained by pulling back both functions on infinite places. Let $`K,L`$ be subgroups of $`G'`$ satisfying $`L\le K\le K_0(E',n)`$, where $`K_0(E',n)`$ is the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), the stabilizer of the standard integral lattice. Assume that $`L`$ is open and $`\theta^{-1}(L)=L`$. Assume also that for every $`s\in K`$ with $`\mathrm{N}_{\theta,p}(s)=1`$, there is $`k\in K`$ with $`\theta(k)=s^{-1}k`$.

Let $`W`$ and $`W'`$ be the spaces of algebraic modular forms on the [standard definite spaces](../definitions/grh_std_space_2.md) $`I_n`$ over $`E`$ and $`E'`$ at weights $`\kappa`$ and $`\kappa'`$, respectively. For either field, these are functions on its finite adelic unitary group with open right stabilizer, taking values in the complex coordinate space indexed by the weight's [Weyl index set](../definitions/grh_weyl_index.md) $`I_{n,\kappa}`$ and satisfying left equivariance under the rational unitary group for the [weight representation](../definitions/grh_weight_rep.md) $`\rho^{I_n}_{\kappa}`$. Write $`\pi=R_{I_n,\kappa}`$ and $`\pi'=R_{I_n,\kappa'}`$ for right translation, so that $`(\pi(g)F)(x)=F(xg)`$, and put $`L_0=b^{-1}(L)`$.

There exist $`c\in\mathbb C`$ with $`c\ne 0`$ and a complex-linear endomorphism $`t`$ of $`W'`$ such that, for every $`g\in G'`$ and $`\psi\in W'`$,
```math
t\bigl(\pi'(g)\psi\bigr)=\pi'(\theta(g))t(\psi).
```
The map $`t`$ preserves $`(W')^L`$. For every $`f:G\to\mathbb C`$ and $`\phi:G'\to\mathbb C`$ satisfying the matching condition below, and for every complex-linear $`T:W^{L_0}\to W^{L_0}`$ and $`T':(W')^L\to (W')^L`$ such that $`f`$ realizes $`T`$ for $`(\pi,L_0)`$ and $`\phi`$ realizes $`T'`$ for $`(\pi',L)`$, one has
```math
\mathrm{tr}\bigl(T'\circ t|_{(W')^L}\bigr)=c\,\mathrm{tr}(T).
```
Here $`t|_{(W')^L}`$ is the restriction of $`t`$, and the traces are traces of linear maps over $`\mathbb C`$. For a representation $`\varpi`$ of a group $`H`$ and a subgroup $`J`$, a function realizes an operator if there is an element $`a=\sum_g a_g[g]\in\mathbb C[H]`$ such that the function takes the value $`\sum_{u\in gJ}a_u`$ at every $`g\in H`$ and the operator agrees on every $`J`$-fixed vector with $`\sum_g a_g\varpi(g)`$.

The matching condition is that $`(f,\phi)`$ is a [matching pair](../definitions/grh_is_matching_pair.md) for the parameters $`\alpha,p,1,D,b,K`$, where $`D=\ker\bigl(\mu\circ N_{E'/E}:(\mathbb A_{E',f})^\times\to\mathbb C^\times\bigr)`$. It requires $`\phi(k^{-1}\delta\theta(k))=\phi(\delta)`$ for every $`k\in K`$ and $`\delta\in G'`$. For every $`P\in R[X]`$ fixed by applying $`\alpha`$ to its coefficients and occurring as the characteristic polynomial of an element of $`b(\mathrm{supp}f)\cup \mathrm{N}_{\theta,p}(\mathrm{supp}\phi)`$, it also requires a polynomial $`z\in R[X]`$ with the following properties. For each $`v\in G'`$ of characteristic polynomial $`P`$ and each $`m\in\mathbb N`$ and $`A\in M_m(R)`$ with $`P(A)=0`$, the determinant $`\det z(A)`$ belongs to the image of $`D`$ in $`R`$. For every such $`v`$,
```math
v\,\bigl((z\,\alpha(z)\cdots\alpha^{p-1}(z))(v)\bigr)^\dagger=(z\,\alpha(z)\cdots\alpha^{p-1}(z))(v).
```
Finally, for every such $`v`$ and every $`a\in G'`$ with $`a z(v)^\dagger=z(v)`$, both of the following hold. For every $`g\in G`$ with $`b(g)=v`$ and $`\mathrm{N}_{\theta,p}(a)=v`$, one has $`f(g)=\phi(a)`$. For every $`\delta\in G'`$ with $`\mathrm{N}_{\theta,p}(\delta)=v`$ and $`\phi(\delta)\ne 0`$, one has $`a^{-1}\delta\in K`$.

## Proof

Write $`\Gamma`$ and $`\Gamma'`$ for the rational unitary groups of the identity hermitian forms over $`E`$ and $`E'`$. Let $`i:\Gamma\to G`$ and $`e:\Gamma'\to G'`$ be their finite adelic embeddings, let $`j:\Gamma\to\Gamma'`$ be base change, and let $`\omega=\sigma_U`$ be the entrywise action of $`\sigma`$ on $`\Gamma'`$. Since the [finite-adelic embedding for the standard space is entrywise base change](grh_std_space_emb_fin.md), the finite adelic embeddings are entrywise scalar extension. Consequently $`ej=bi`$ and $`e\omega=\theta e`$. Scalar extension is injective on matrices for $`e`$ and $`j`$. The action $`\omega`$ fixes $`j(\Gamma)`$ and $`\theta`$ fixes $`b(G)`$ pointwise. Since $`E'/E`$ is Galois of prime degree $`p`$, its Galois group has order $`p`$ and is generated by $`\sigma\ne 1`$. If $`g\in\Gamma'`$ is fixed by $`\omega`$, each entry is fixed by every power of $`\sigma`$ and hence lies in the fixed field $`E`$. If $`g\in G'`$ is fixed by $`\theta`$, each entry is fixed by $`\alpha`$ and all its powers. These are the actions of all elements of $`\mathrm{Gal}(E'/E)`$ on the finite adeles, so [Galois descent for finite adeles](grh_mem_range_fin_adele_incl_iff.md) gives a preimage in $`\mathbb A_{E,f}`$ for each entry. In either case the descended matrix $`M`$ satisfies $`M^\dagger M=1`$ by injectivity of scalar extension and compatibility with the involution. Taking determinants shows $`M`$ is invertible over the source ring, so it belongs to the source unitary group. Thus $`\Gamma'^\omega=j(\Gamma)`$ and $`(G')^\theta=b(G)`$. The inverse of $`\theta`$ is the action of $`\sigma^{-1}`$, by the composition of induced maps on finite adeles and the fact that the identity embedding induces the identity, and it is continuous by continuity of the induced map on finite adeles and continuity of the entrywise homomorphism between unitary groups. Since $`\sigma^p=1`$, both actions have $`p`$th power equal to the identity. For either action $`\eta=\theta`$ or $`\omega`$, cancellation of successive factors gives
```math
\mathrm{N}_{\eta,p}(y^{-1}a\eta(y))=y^{-1}\mathrm{N}_{\eta,p}(a)y.
```
Also $`\mathrm{N}_{\theta,p}(e(a))=e(\mathrm{N}_{\omega,p}(a))`$, since monoid homomorphisms intertwine twisted norms.

Write $`\rho_0`$ and $`\rho`$ for the standard rational weight representations over $`E`$ and $`E'`$. By the [twisted trace of a base-changed weight representation](grh_exists_twisted_weight_rep_trace.md) there is an endomorphism $`S`$ of the coefficient space of $`\rho`$ satisfying $`S\rho(a)=\rho(\omega(a))S`$ for every $`a\in\Gamma'`$ and
```math
\mathrm{tr}(S\rho(a))=\mathrm{tr}(\rho_0(\gamma))\qquad\text{if }\mathrm{N}_{\omega,p}(a)=j(\gamma).
```
Put $`K_E=b^{-1}(K)`$. Since base change preserves and reflects integral subgroup membership, $`K_E\le K_0(E,n)`$, and by continuity of $`b`$, $`L_0`$ is open. Apply the description of the [twisted trace as a weighted sample sum on a definite unitary group](grh_is_sample_total_twisted_trace.md) over $`E`$ with levels $`L_0\le K_E`$ and identity twists on the adelic group, rational group, and coefficient space. Apply it over $`E'`$ with levels $`L\le K`$ and twists $`\theta,\omega,S`$. The equivariance $`e\omega=\theta e`$ and the relation for $`S`$ give the compatibility hypotheses in the second application. These applications give nonzero constants $`c_0,d_0`$ and, on the $`E'`$ side, the endomorphism $`t`$ of forms induced by
```math
(t\psi)(x)=S\bigl(\psi(\theta^{-1}(x))\bigr).
```
The trace result supplies preservation of the forms and of the $`L`$-fixed subspace. The intertwining relation can also be checked pointwise: both $`t\pi'(g)\psi`$ and $`\pi'(\theta(g))t\psi`$ at $`x`$ equal $`S(\psi(\theta^{-1}(x)g))`$. Thus $`t`$, its restriction, and the scalar $`d_0/c_0`$ are independent of the test functions and operators.

Fix a matching pair $`f,\phi`$ and operators $`T,T'`$ as in the statement. Use the sample spaces $`G\times\Gamma`$ and $`G'\times\Gamma'`$. The two functions in the sample-total identities are
```math
F(x,\gamma)=f(x^{-1}i(\gamma)x)\mathrm{tr}(\rho_0(\gamma)),\qquad F'(X,\delta)=\phi(X^{-1}e(\delta)\theta(X))\mathrm{tr}(\rho(\delta)S).
```
The relation $`M((x,\gamma),(y,\beta))`$ in the first identity consists of $`u\in\Gamma`$ with $`y^{-1}i(u)x\in K_E`$ and $`u^{-1}\beta u=\gamma`$. The relation $`M'((X,\delta),(Y,\epsilon))`$ in the second consists of $`a\in\Gamma'`$ with $`Y^{-1}e(a)X\in K`$ and $`a^{-1}\epsilon\omega(a)=\delta`$. The trace result shows that $`\mathrm{tr}(T)`$ is a [sample total](../definitions/grh_is_sample_total.md) of $`F`$ for $`M`$ with constant $`c_0`$, and that $`\mathrm{tr}(T'\circ t|_{(W')^L})`$ is a sample total of $`F'`$ for $`M'`$ with constant $`d_0`$.

For $`\nu\in\Gamma'`$ let $`P_\nu\in E'[X]`$ be its characteristic polynomial and let $`\widehat P_\nu`$ be its image in $`R[X]`$. Call $`P_\nu`$ eligible if it is fixed by $`\sigma`$ on coefficients and $`\widehat P_\nu`$ occurs in the characteristic-polynomial support condition in the statement. The characteristic polynomial of $`e(\nu)`$ is $`\widehat P_\nu`$, since characteristic polynomials commute with a change of coefficients. For each eligible polynomial $`P`$, fix a matching polynomial $`z_P`$. The coefficient invariance of $`P`$ implies that of $`\widehat P`$. Also fix a rational unitary matrix of characteristic polynomial $`P`$. With this matrix and its finite adelic image as the characteristic-polynomial witnesses, the [global polynomial correction for a unitary norm root](grh_exists_global_root.md) gives $`w_P\in E'[X]`$ and $`\lambda_P\in R[X]`$. Write
```math
Q_P=\widehat w_P\,z_P\,\alpha(\lambda_P),
```
where the hat denotes applying $`E'\to R`$ to coefficients. The conclusion of that result is that whenever the image of $`\mathrm{rad}(P)`$ annihilates $`v\in G'`$, $`Q_P(v)`$ is invertible and every root quotient of $`Q_P`$ at $`v`$ is a root quotient of $`\lambda_P`$ there. Here an element $`a`$ is a [root quotient](../definitions/grh_is_root_quotient.md) of a polynomial $`B`$ at $`v`$ if $`aB(v)^\dagger=B(v)`$.

For each $`\nu`$ with eligible $`P=P_\nu`$, the radical of $`P`$ annihilates $`\nu`$, since unitary matrices are normal and the radical of the characteristic polynomial of a normal matrix annihilates it. Its image therefore annihilates $`e(\nu)`$, since polynomial evaluation at a matrix commutes with a change of coefficients. The product $`Q_P(e(\nu))`$ is invertible, so each factor is invertible: the determinant of each factor is a unit because their product is a unit. In particular $`w_P(\nu)`$ is invertible because its determinant maps to a unit in the nonzero ring $`R`$ and $`E'`$ is a field. By [existence and uniqueness of the unitary root quotient](grh_exists_unique_is_root_quotient.md) we obtain unique elements $`A_\nu\in\Gamma'`$ and $`B_\nu,r_\nu\in G'`$ that are root quotients of $`w_P`$ at $`\nu`$ and of $`Q_P,z_P`$ at $`e(\nu)`$, respectively. Moreover $`B_\nu`$ is a root quotient of $`\lambda_P`$ at $`e(\nu)`$. For $`a\in\Gamma'`$ with $`a\nu a^{-1}=\nu'`$, the characteristic polynomial is unchanged. Since the polynomials were chosen by characteristic polynomial, the fact that [root quotients are preserved by unitary conjugation](grh_is_root_quotient_conj.md) and uniqueness give
```math
A_{\nu'}=a A_\nu a^{-1},\qquad B_{\nu'}=e(a)B_\nu e(a)^{-1}.
```
Taking $`a=\nu`$ shows that $`A_\nu`$ commutes with $`\nu`$ and $`B_\nu`$ commutes with $`e(\nu)`$.

Suppose $`P_\nu`$ is eligible and $`\delta\in\Gamma'`$ satisfies $`\delta\omega(\nu)=\nu\delta`$. Because scalar extension $`E'\to R`$ and $`\alpha`$ commute with CM conjugation, [preservation of the root quotient relation under a star-preserving ring homomorphism](grh_is_root_quotient_map.md) shows that $`e(A_\nu)`$ is a root quotient of $`\widehat w_P`$ at $`e(\nu)`$ and that $`\theta(B_\nu)`$ is a root quotient of $`\alpha(\lambda_P)`$ at $`\theta(e(\nu))`$. Since $`e(\nu)e(\delta)=e(\delta)\theta(e(\nu))`$, [preservation of root quotients under unitary conjugation](grh_is_root_quotient_conj.md) gives $`e(\delta)\theta(B_\nu)e(\delta)^{-1}`$ as a root quotient of $`\alpha(\lambda_P)`$ at $`e(\nu)`$.

Now put $`v=e(\nu)\in G'`$. Because $`v`$ is unitary, $`v^\dagger=v^{-1}`$ commutes with $`v`$, hence with every polynomial $`q_1(v)`$ for $`q_1\in R[X]`$; taking conjugate transposes gives $`q_1(v)^\dagger v=v\,q_1(v)^\dagger`$, so $`q_1(v)^\dagger`$ commutes with every polynomial $`q_2(v)`$ for $`q_2\in R[X]`$. Consequently, whenever $`a_1,a_2\in M_n(R)`$ are root quotients of $`q_1`$ and $`q_2`$ at $`v`$,
```math
(a_1a_2)(q_1q_2)(v)^\dagger
=a_1\bigl(a_2\,q_2(v)^\dagger\bigr)q_1(v)^\dagger
=a_1\,q_2(v)q_1(v)^\dagger
=a_1\,q_1(v)^\dagger q_2(v)
=q_1(v)q_2(v)
=(q_1q_2)(v),
```
so $`a_1a_2`$ is a root quotient of $`q_1q_2`$ at $`v`$. Applying this product rule twice at $`v=e(\nu)`$—first to $`e(A_\nu)`$ and $`e(\delta)\theta(B_\nu)e(\delta)^{-1}`$ for $`\widehat w_P`$ and $`\alpha(\lambda_P)`$, and then with $`r_\nu`$ for $`z_P`$—shows that $`e(A_\nu)e(\delta)\theta(B_\nu)e(\delta)^{-1}r_\nu\in G'`$ is a root quotient of $`\widehat w_P\,\alpha(\lambda_P)\,z_P=Q_P`$ at $`e(\nu)`$. Uniqueness of the unitary root quotient for $`Q_P`$ at $`e(\nu)`$ then yields
```math
B_\nu=e(A_\nu)e(\delta)\theta(B_\nu)e(\delta)^{-1}r_\nu,
\qquad r_\nu^{-1}e(\delta)=B_\nu^{-1}e(A_\nu\delta)\theta(B_\nu).
```
The norm-root condition for $`z_P`$ says that $`e(\nu)`$ is a root quotient for the polynomial norm of $`z_P`$ at $`e(\nu)`$. Using this condition, the semiconjugacy, and the invertibility of $`z_P(e(\nu))`$, the [twisted norm factorization from root quotient identities](grh_twisted_norm_eq_mul.md) gives
```math
e(\mathrm{N}_{\omega,p}(\delta))=e(\nu)\mathrm{N}_{\theta,p}(r_\nu^{-1}e(\delta))=e(\nu)B_\nu^{-1}\mathrm{N}_{\theta,p}(e(A_\nu\delta))B_\nu.
```
For any $`Y\in G'`$, conjugation also makes $`Y^{-1}r_\nu Y`$ a root quotient of $`z_P`$ at $`Y^{-1}e(\nu)Y`$. The two matching implications therefore apply at that matrix and root quotient. In particular, when $`\nu=j(\gamma)`$ is eligible we may take $`\delta=A_\nu^{-1}`$ in the preceding identities because $`\omega(\nu)=\nu`$ and $`A_\nu`$ commutes with $`\nu`$. They give
```math
\mathrm{N}_{\omega,p}(A_\nu^{-1})=\nu,\qquad r_\nu=e(A_\nu^{-1})\theta(B_\nu)^{-1}B_\nu.
```
The first equality uses injectivity of $`e`$.

Let $`\mathcal S\subseteq G\times\Gamma`$ consist of $`(x,\gamma)`$ for which $`P_{j(\gamma)}`$ is eligible. If $`F(x,\gamma)\ne 0`$, then $`x^{-1}i(\gamma)x`$ is in the support of $`f`$. Its image under $`b`$ is conjugate to $`e(j(\gamma))`$, so its characteristic polynomial is $`\widehat P_{j(\gamma)}`$. The rational polynomial is fixed by $`\sigma`$ because $`j(\gamma)`$ is fixed by $`\omega`$. Hence $`(x,\gamma)\in\mathcal S`$. On $`\mathcal S`$ define
```math
m(x,\gamma)=(B_\nu^{-1}b(x),A_\nu^{-1}),\qquad \nu=j(\gamma),
```
and extend $`m`$ arbitrarily off $`\mathcal S`$, for example by $`(1,1)`$. All the conditions of the double-counting lemma that use its values also require membership in $`\mathcal S`$.

To check the comparison of function values, fix $`(x,\gamma)\in\mathcal S`$, write $`m(x,\gamma)=(Y_0,\epsilon_0)`$, and suppose $`a\in M'((Y,\epsilon),(Y_0,\epsilon_0))`$. Then $`k=Y_0^{-1}e(a)Y\in K`$ and $`\epsilon=a^{-1}\epsilon_0\omega(a)`$. Substituting and using $`e\omega=\theta e`$ gives
```math
Y^{-1}e(\epsilon)\theta(Y)=k^{-1}\bigl(Y_0^{-1}e(\epsilon_0)\theta(Y_0)\bigr)\theta(k).
```
Twisted $`K`$-invariance removes the outer factors from the argument of $`\phi`$. The displayed formula for $`r_\nu`$ and $`\theta(b(x))=b(x)`$ give $`Y_0^{-1}e(\epsilon_0)\theta(Y_0)=Y_0^{-1}r_\nu Y_0`$. Its twisted norm, computed using the expression involving $`\epsilon_0`$, is $`Y_0^{-1}e(\nu)Y_0`$. Since $`B_\nu`$ commutes with $`e(\nu)`$, this norm is $`b(x^{-1}i(\gamma)x)`$. Matching at $`Y_0^{-1}e(\nu)Y_0`$ now gives $`\phi(Y^{-1}e(\epsilon)\theta(Y))=f(x^{-1}i(\gamma)x)`$. For the coefficient traces, the intertwining relation gives $`\rho(\epsilon)S=\rho(a)^{-1}\rho(\epsilon_0)S\rho(a)`$. Its trace is $`\mathrm{tr}(S\rho(\epsilon_0))`$ by cyclicity, which is $`\mathrm{tr}(\rho_0(\gamma))`$ because $`\mathrm{N}_{\omega,p}(\epsilon_0)=j(\gamma)`$. This proves $`F'(Y,\epsilon)=F(x,\gamma)`$.

It remains to construct the bijections required by the [double-counting lemma for sample totals](grh_gap_mul_eq_of_double_count.md). Fix $`(X,\delta)`$ with $`F'(X,\delta)\ne 0`$, and set $`\nu=\mathrm{N}_{\omega,p}(\delta)`$. The identity $`\delta\omega(\nu)=\nu\delta`$ follows by shifting the factors of the norm and using $`\omega^p=1`$. It implies that $`P_\nu`$ is fixed by $`\sigma`$. Since $`\phi(X^{-1}e(\delta)\theta(X))\ne 0`$ and the norm of its argument is $`X^{-1}e(\nu)X`$, the polynomial $`P_\nu`$ is eligible. The norm identity above, with $`\mathrm{N}_{\omega,p}(\delta)=\nu`$, implies $`\mathrm{N}_{\theta,p}(e(A_\nu\delta))=1`$ and hence $`\mathrm{N}_{\omega,p}(A_\nu\delta)=1`$. Matching for the norm $`X^{-1}e(\nu)X`$ and the root quotient $`X^{-1}r_\nu X`$ gives
```math
s_0=X^{-1}r_\nu^{-1}e(\delta)\theta(X)=(B_\nu X)^{-1}e(A_\nu\delta)\theta(B_\nu X)\in K.
```
This element has twisted norm one by the norm-conjugation formula. The hypothesis on $`K`$ provides $`k\in K`$ with $`\theta(k)=s_0^{-1}k`$. For $`U_0=B_\nu Xk`$ this means $`e(A_\nu\delta)=U_0\theta(U_0)^{-1}`$. Apply the [Hasse principle for coboundaries in the definite unitary group](grh_hasse_principle_coboundary.md) to this adelic coboundary and the rational norm-one element $`A_\nu\delta`$ to obtain $`g\in\Gamma'`$ with $`\omega(g)=(A_\nu\delta)^{-1}g`$.

The element $`e(g)^{-1}U_0`$ is fixed by $`\theta`$, since both $`e(g)`$ and $`U_0`$ are multiplied on the left by $`e(A_\nu\delta)^{-1}`$ under $`\theta`$. The element $`g^{-1}\nu g`$ is fixed by $`\omega`$, since
```math
\omega(g^{-1}\nu g)=g^{-1}(A_\nu\delta)\omega(\nu)(A_\nu\delta)^{-1}g=g^{-1}\nu g.
```
The last step uses $`\delta\omega(\nu)=\nu\delta`$ and commutation of $`A_\nu`$ with $`\nu`$. The fixed-point descriptions give $`y\in G`$ and $`\beta\in\Gamma`$ with $`b(y)=e(g)^{-1}U_0`$ and $`j(\beta)=g^{-1}\nu g`$.

For each $`(x,\gamma)`$ the required map is $`u\mapsto a=(g j(u))^{-1}`$. Suppose first that $`u\in M((x,\gamma),(y,\beta))`$. Put $`\nu_x=j(\gamma)`$. The equality $`u^{-1}\beta u=\gamma`$ gives $`a\nu a^{-1}=\nu_x`$, so $`(x,\gamma)\in\mathcal S`$ and the two root quotients transform by the conjugation formulas. Thus
```math
b(x)^{-1}B_{\nu_x}e(a)X=b(x)^{-1}e(j(u))^{-1}b(y)k^{-1}\in K.
```
Indeed, the first three factors form the image under $`b`$ of the inverse of $`y^{-1}i(u)x\in K_E`$. Also $`a^{-1}\omega(a)=A_\nu\delta`$ by the equation for $`g`$ and the fact that $`j(u)`$ is fixed. It follows that $`a^{-1}A_{\nu_x}^{-1}\omega(a)=\delta`$. These are precisely the two conditions for $`a\in M'((X,\delta),m(x,\gamma))`$. The map is injective by injectivity of $`j`$.

Conversely, suppose $`(x,\gamma)\in\mathcal S`$ and $`a\in M'((X,\delta),m(x,\gamma))`$. Taking the norm of $`\delta=a^{-1}A_{\nu_x}^{-1}\omega(a)`$ and using $`\mathrm{N}_{\omega,p}(A_{\nu_x}^{-1})=\nu_x`$ gives $`\nu=a^{-1}\nu_x a`$. Hence $`A_{\nu_x}=a A_\nu a^{-1}`$ and $`B_{\nu_x}=e(a)B_\nu e(a)^{-1}`$. The same twisted conjugacy equation now gives $`\omega(a)=a A_\nu\delta`$. Thus $`ag`$ is fixed by $`\omega`$, so $`(ag)^{-1}=j(u)`$ for some $`u\in\Gamma`$, giving $`a=(g j(u))^{-1}`$. The equality $`a\nu a^{-1}=\nu_x`$ yields $`u^{-1}\beta u=\gamma`$ by injectivity of $`j`$. The primed integrality condition, after substituting the formula for $`B_{\nu_x}`$ and the expression for $`b(y)`$, is $`b(x)^{-1}e(j(u))^{-1}b(y)k^{-1}\in K`$. Multiplication by $`k`$ and inversion give $`b(y^{-1}i(u)x)\in K`$, so $`y^{-1}i(u)x\in K_E`$. This proves surjectivity onto the set of $`a\in M'((X,\delta),m(x,\gamma))`$ with $`(x,\gamma)\in\mathcal S`$, for every $`(x,\gamma)`$.

The support inclusion, agreement of sample values, and bijections verify all three comparison hypotheses of the double-counting lemma. Applying it gives
```math
c_0\mathrm{tr}(T'\circ t|_{(W')^L})=d_0\mathrm{tr}(T).
```
Dividing by $`c_0\ne 0`$ gives the claimed identity with the nonzero scalar $`d_0/c_0`$ chosen before the functions and operators.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/BaseChangeEigenchar.lean#L33-L116)

```lean
/-- Twisted trace identity for a step E'/E: if norm-one elements of integral K are σ-coboundaries
and L ≤ K is open, σ-stable, there are c ≠ 0 and a σ-intertwiner t on base-changed forms with
tr(T't) = c tr T for operators of matching pairs (f, φ). -/
lemma twisted_trace_identity [Fintype n] {σ : Gal(E'/E)} (hσ : σ ≠ 1) [IsStep (E := E) E' μ] κ {K L}
    (hK : K ≤ Kf _ n) (hL : L ≤ K) (oL : L.IsOpen) (σL : L.comap (galoisGf σ) = L) (coh : ∀ s ∈ K,
  twistedNorm (galoisGf σ) (finrank E E') s = 1 → ∃ t ∈ K, galoisGf σ t = s⁻¹ * t) : ∃ c ≠ 0, ∃ t :
  End ℂ _, (∀ g ψ, t (formTranslation _ _ g ψ) = formTranslation _ _ (galoisGf σ g) (t ψ)) ∧ ∃ h,
  ∀ f φ, IsMatchingPair (adeleMap_star σ) (finrank E E') 1 (normKer _ μ) baseChangeGf K f φ →
  ∀ T T', IsOperatorOf ((stdSpace E n).formTranslation κ) (L.comap baseChangeGf) T f → IsOperatorOf
  ((stdSpace ..).formTranslation κ.baseChange) L T' φ → (T' * t.restrict h).trace ℂ _ =
  c * T.trace ℂ _ := by
  have w := exists_twisted_weightRep_trace (n := n) hσ κ
  extract_lets j ω ρ at w
  let e : U 1 →* Gf E' n := U.map (algebraMap E' _)
  have fσ g (h : galoisGf σ g = g) : ∃ k : Gf E n, _ ∧ baseChangeGf k = g :=
    mem_range_map _ (adeleMap_injective
    _) (by simp) _ (ext (adeleMap_galois_descent hσ congr($h.1.1 · ·) |>.choose_spec))
  have fτ g (h : ω g = g) : ∃ k, j k = g := (mem_range_map _ (by simp) (by simp) _
    (ext (galois_descent_prime hσ congr($h.1.1 · ·) |>.choose_spec))).imp (by tauto)
  let τ := by apply ω.toMulEquiv (mapEnd (map_star_CM ↑σ⁻¹)) <;> ext <;> simp [ω, U.map]
  let θ := by apply (galoisGf (n := n) σ).toMulEquiv (galoisGf σ⁻¹) <;> ext <;> simp [U.map] <;>
    erw [adeleMap_id]
  obtain ⟨⟨s, hs, w⟩, ij, X, ie, hτ, hj, fj, ι⟩ := w, (by simp +zetaDelta [baseChangeGf, U.map,
    DFunLike.ext_iff, Gf.val_ext_iff, Units.ext_iff, ← ext_iff] : Injective j ∧
    (stdSpace ..).embFin = e ∧ Injective e ∧ (∀ γ, e (ω γ) = galoisGf σ (e γ)) ∧ (∀ γ, e (j γ) =
    baseChangeGf ((stdSpace ..).embFin γ)) ∧
    (∀ γ, ω (j γ) = j γ) ∧ ∀ g : Gf E n, galoisGf σ (baseChangeGf g) = baseChangeGf g)
  obtain ⟨M, ⟨c, _, _, _, H⟩, d, _, t, R, H'⟩ := map_twistedNorm e hτ, isSampleTotal_twisted_trace _
    κ 1 continuous_id (fun _ ↦ baseChangeGf_mem_Kf.1 ∘ @hK _) (L.comap_mono hL)
    (continuous_baseChangeGf.1 _ oL) rfl 1 (by simp) 1 (by simp), (X ▸ isSampleTotal_twisted_trace
    (stdSpace ..) _ θ (continuous_map : Continuous (galoisGf σ⁻¹)) hK hL oL σL τ) hτ s hs
  refine ⟨d / c, by simp [*], _, by intros; ext; simp; erw [θ.left_inv'], R, fun f φ h _ _ a i ↦ ?_⟩
  field_simp
  have nc x δ := M _ δ ▸ @twistedNorm_conj _ _ _ (finrank E E') x (by exact Subtype.ext (
             adeleMap_pow_finrank_eq_one (σ := σ) ▸ (finrank ..).rec (by tauto) (by tauto) x : _ =
    x.1.map 1)) _
  let q (δ : U 1) := (δ.1 : GL n E').1.charpoly
  have cq δ : (e δ).1.1.charpoly = (q δ).map _ := charpoly_map ..
  let' C (P : E'[X]) := P.map (algebraMap _ (𝔸f E')) ∈ (_ : Set _) ∧ σ • P = P
  choose! z hz m using fun {P} (c : C P) ↦ h.2 _ (by exact c.1) (ext (by simpa using ext_iff.1 c.2))
  have fx {ν} δ (h : SemiconjBy δ (ω ν) ν) x a : C (q ν) := ⟨⟨x⁻¹ * e ν * x, a,
    by simpa [← cq] using! charpoly_units_conj x.1⁻¹ _⟩, by
    simpa [q, smul_eq_map, ← charpoly_map, ← mul_assoc] using! congr(q (δ⁻¹ * $h))⟩
  choose! _ _ W using fun P (⟨_, c, e⟩ : ∃ δ, C (q δ) ∧ δ.1.1.charpoly = P) ↦ e ▸
    exists_global_root (by simp [← IsGalois.card_aut_eq_finrank]) hσ c.2 (hz c) (cq _)
  choose W u _ V using fun {ν} h ↦ W (q ν) ⟨_, h, rfl⟩ _ ((mul_left_comm ..).trans (mul_comm ..))
    (e ν) (by erw [← map_aeval_matrix]; simp [q]) |> fun w ↦ And.intro w (by simpa using w.1)
  choose! A B hA hB uB using fun {ν} h ↦ exists_and_exists_comm.1 ⟨existsUnique_isRootQuotient
    (isUnit_of_mapMatrix _ ((aeval_algHom_apply (Algebra.ofId ..).mapMatrix ..).subst (@u ν h))),
    existsUnique_isRootQuotient (W h).1⟩
  have cj {ν ν'} g h (H : g * ν = ν' * g) := (by simp [q, ← mul_inv_eq_of_eq_mul H, -mul_assoc] :
    q ν = q ν') |> fun c ↦
    And.intro (c ▸ h) (And.intro ((hA (c ▸ h)).2 _ (c ▸ isRootQuotient_conj H.symm
    (hA h).1)).symm (uB (c ▸ h) _ (c ▸ isRootQuotient_conj (SemiconjBy.map H e).symm (hB h))).symm)
  have cm {ν} h := (cj ν h rfl).2.imp (Commute.inv_left ∘ mul_eq_of_eq_mul_inv) mul_eq_of_eq_mul_inv
  have Z {ν δ} h (hν : SemiconjBy δ (ω ν) ν) := have v := hτ ν ▸ (hν.map e).symm
    (existsUnique_isRootQuotient (V h)).elim (fun _ r _ ↦ eq_inv_mul_of_mul_eq (uB h (e _ * _ * _)
    (((isRootQuotient_map _ (hA h).1).mul (isRootQuotient_conj v
      (isRootQuotient_map _ ((W h).2 _ (hB h))))).mul r)) ▸ r) |> fun r ↦ And.intro (fun y ↦
      m h _ _ (by simp [cq, -mul_assoc]) (isRootQuotient_conj (mul_inv_cancel_right _
    y) ((one_smul ..).substr r))) ((M _ δ).trans ((IsRootQuotient.twistedNorm_eq_mul (by simpa using
      ((hz h).2 _ (cq ν)).2) v r (V h)).trans (congrArg _ (by simpa using nc _ (_ * δ)))))
  choose hz' nA using fun {γ} h ↦ (Z h ((fj γ).substr (cm h).1)).imp_right
    (@ie _ (j γ) <| ·.trans (by simp [twistedNorm]))
  refine (H a).mul_eq_of_double_count (B := U 1) (fun _ : _ × U 1 ↦
    φ (_ * galoisGf σ _) * (ρ _ * s).trace ℂ _) (H' i) (fun y ↦ ((@B (j y.2))⁻¹ * baseChangeGf y.1,
    (@A (j y.2))⁻¹)) (C <| q <| j ·.2) (fun x h ↦ fx 1 (by simp [fj]) (baseChangeGf x.1) (.inl ⟨_,
    left_ne_zero_of_mul h, by simp [hj]⟩)) (fun x c y g ⟨hk, b⟩ ↦
    congrArg₂ _ (.trans (by simp [← b, ι, hτ, τ]) ((h.1 _ hk _).trans ((hz' c ((@B (j
    x.2))⁻¹ * baseChangeGf x.1)).1 _ (by simp [← hj, (cm c).2]) (.trans (by simp
    [ι]) (nA c ▸ nc ..))).symm)) (by simp [τ, ← b, ← w _ _ (nA c), ← hs, (ρ g⁻¹).trace_mul_comm,
    s.trace_mul_comm, ← ρ.map_mul g])) fun (x, δ) ↦ (fun o ↦ ?_) ∘ left_ne_zero_of_mul
  let ν := twistedNorm ω (finrank E E') δ
  have v : δ * ω ν = ν * δ := ie (by
    simpa [ν, hτ, M, map_twistedNorm _ (congrFun rfl)] using congr(e δ * $(nc (e δ) δ)))
  have h := fx _ v x (.inr ⟨_, o, nc ..⟩)
  have l := @ie _ 1 (by simpa [inv_mul_eq_one] using left_eq_mul.1 (Z h v).2)
  choose k hk H using coh _ (((Z h v).1 _).2 _ (nc ..) o) (by simpa [l] using nc (_ * x) (@A ν * δ))
  obtain ⟨g, hg : ω _ = _⟩ := hasse_principle_coboundary hσ (@B ν * x * k) (by simp [H, e]) l
  obtain ⟨⟨y, -, ey⟩, γ, eγ⟩ := fσ (e g⁻¹ * @B ν * x * k) (by simp [← hτ, hg, H]),
    fτ (g⁻¹ * ν * g) (by simp [eq_inv_mul_of_mul_eq v, hg, ← (cm h).1.left_comm])
  use (y, γ), (g * j ·)⁻¹, (⟨fun a ⟨b, c⟩ ↦ (cj (g * j a)⁻¹ h (by simp [← c,
    eγ])).symm.imp_left (⟨by simpa [·, ey, hj] using inv_mem (mul_mem hk b), by simp [*, τ]⟩), by
    simp [ij.eq_iff], fun a ⟨⟨b, (c : _ * ω _ = δ)⟩, d⟩ ↦ have N : a⁻¹ * j ·.2 = ν * a⁻¹ := ie (by
    simp [ν, ← c, hτ, nc, M, nA d, -mul_assoc, -map_inv, e.map_inv a])
    (fτ (a * g)⁻¹ (by simp [hg, ← c, cj _ d N])).imp fun _ ha ↦ ⟨⟨by simpa [cj _ d N, ey, ← hj, ha]
      using (inv_mem (mul_mem b hk)), ij (by simp [ha, eγ, ← N])⟩, by simp [ha]⟩⟩)
```
