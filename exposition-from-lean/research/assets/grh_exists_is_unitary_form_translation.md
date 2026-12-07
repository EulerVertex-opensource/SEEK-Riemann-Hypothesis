---
type: lemma
title: "Right translation on algebraic modular forms is unitary for some invariant inner product"
status: draft
source:
  kind: note
depends_on: [grh_weyl_gram_pos_def, grh_schur_conj_transpose_weyl_gram_schur, grh_smooth_pairing_form_translation, lib_finite_class_number_definite_groups]
uses_definitions: [grh_space_2, grh_space_forms, grh_weyl_index, grh_weight_rep, grh_emb_fin, grh_space_gamma_f, grh_conj_weyl_rep, grh_weyl_rep, grh_schur_2, grh_weyl_gram, grh_weyl_gram_over, grh_weyl_index_fam, grh_gram_form, grh_class_sum, grh_class_integral, grh_has_finite_type, grh_smooth_pairing, lib_unitary_group_hermitian_adelic]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.exists_isUnitary_formTranslation"
  module: "Lib.Adelic.CuspForms.FormRepresentation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/FormRepresentation.lean"
  lines: "15-24"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and let $`n`$ be a finite index set. Let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of signature identically $`+1`$: $`J`$ is an $`n\times n`$ matrix over $`E`$ and $`x\in\mathrm{GL}_n(\mathbb A_E)`$ satisfies $`x^*Jx=I_n`$ over the adeles. Let $`\kappa=(\kappa_1,\kappa_2)`$ be a weight, where $`\kappa_1`$ assigns a function $`\mathbb N\to\mathbb N`$ to each infinite place and $`\kappa_2`$ assigns an integer to each infinite place. Let $`W=\mathcal A_\kappa(V)`$ be the complex [space of algebraic modular forms](../definitions/grh_space_forms.md) of weight $`\kappa`$: functions $`\phi`$ on $`G_f=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=I_n\}`$ with values in the functions $`I_{n,\kappa_1}\to\mathbb C`$, where $`I_{n,\kappa_1}`$ is the [index set of standard fillings](../definitions/grh_weyl_index.md), with open right stabilizer and with $`\phi((x^{-1}\gamma x)_f\,g)=\rho^V_{\kappa_1,\kappa_2}(\gamma)\phi(g)`$ for $`\gamma\in U(J)(E)`$ and $`g\in G_f`$. Here $`\rho^V_{\kappa_1,\kappa_2}`$ is the [weight representation](../definitions/grh_weight_rep.md) and $`\gamma\mapsto(x^{-1}\gamma x)_f`$ is the [finite component of the rational embedding](../definitions/grh_emb_fin.md). Let $`R_{V,\kappa}`$ be the right-translation representation of $`G_f`$ on $`W`$, $`(R_{V,\kappa}(a)\phi)(g)=\phi(ga)`$.

Then there exists a map $`B\colon W\times W\to\mathbb C`$, conjugate-linear in its first variable and complex-linear in its second, such that

```math
B(\phi,\phi)>0\quad\text{for every }\phi\in W\setminus\{0\},
\qquad
B(R_{V,\kappa}(a)\phi,R_{V,\kappa}(a)\phi')=B(\phi,\phi')\quad\text{for all }a\in G_f,\ \phi,\phi'\in W.
```

Here $`B(\phi,\phi)>0`$ means that $`B(\phi,\phi)`$ is a positive real number.

## Proof

**Notation and conventions.** Write $`\Phi`$ for the set of infinite places of $`E`$, $`\iota_\tau\colon E\to\mathbb C`$ for the chosen embedding at $`\tau\in\Phi`$, and $`\iota_f\colon E\to\mathbb A_{E,f}`$ for the finite diagonal embedding; all are applied entrywise to matrices. The involution on $`\mathbb A_E`$ is complex conjugation at each infinite component and the extension of the CM involution $`a\mapsto\bar a`$ on $`\mathbb A_{E,f}`$. Since $`E`$ is CM, $`\iota_\tau(\bar a)=\overline{\iota_\tau(a)}`$, and $`\iota_f(\bar a)=\overline{\iota_f(a)}`$; hence $`\iota_\tau(M^*)=\iota_\tau(M)^*`$ and $`\iota_f(M^*)=\iota_f(M)^*`$ for matrices $`M`$ over $`E`$. Write $`x_\tau\in\mathrm{GL}_n(\mathbb C)`$ and $`x_f\in\mathrm{GL}_n(\mathbb A_{E,f})`$ for the components of $`x`$, so that $`x_\tau^*\iota_\tau(J)x_\tau=I_n`$ for every $`\tau`$ and $`x_f^*\iota_f(J)x_f=I_n`$. Put $`W_\kappa=\mathbb C^{I_{n,\kappa_1}}`$ (the coefficient space; $`W`$ keeps its meaning $`\mathcal A_\kappa(V)`$ from the statement), $`\rho=\rho^V_{\kappa_1,\kappa_2}`$, $`\Gamma=\Gamma_{V,f}`$ for the [image](../definitions/grh_space_gamma_f.md) of $`U(J)(E)`$ in $`G_f`$ under $`\gamma\mapsto(x^{-1}\gamma x)_f=x_f^{-1}\iota_f(\gamma)x_f`$, and $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$. Let $`G=G_{n,\kappa_1}`$ be the integer [Weyl Gram matrix](../definitions/grh_weyl_gram.md) for the constant family $`\tau\mapsto n`$, cast to $`\mathbb C`$ ([over a ring](../definitions/grh_weyl_gram_over.md)), and write $`\langle\xi,\eta\rangle_G=\xi^*G\eta`$ for the [Gram form](../definitions/grh_gram_form.md) on $`W_\kappa`$. It is conjugate-linear in $`\xi`$ and linear in $`\eta`$. For a function $`f`$ on $`G_f`$ let $`\mathrm{Stab}_R(f)=\{k\in G_f:f(gk)=f(g)\ \forall g\}`$, a subgroup. For subgroups $`L\le G_f`$ write $`\Sigma_L f`$ for the [class sum](../definitions/grh_class_sum.md) over $`\Gamma\backslash G_f/L`$, and $`\int f\,dg_{K_0}`$ for the [class integral](../definitions/grh_class_integral.md) at level $`K_0`$. Topological facts used repeatedly: in a topological group, an open subgroup is closed (its complement is a union of open cosets), and a subgroup containing an open subgroup is open (it is a union of cosets of that subgroup).

**Claim 1 (invariance of the Gram form).** For $`\gamma\in U(J)(E)`$ and $`\xi,\eta\in W_\kappa`$, $`\langle\rho(\gamma)\xi,\rho(\gamma)\eta\rangle_G=\langle\xi,\eta\rangle_G`$.

*Proof.* Fix $`\tau`$ and put $`u_\tau=x_\tau^{-1}\iota_\tau(\gamma)x_\tau`$. From $`x_\tau^*\iota_\tau(J)x_\tau=I_n`$ we get $`\iota_\tau(J)=(x_\tau x_\tau^*)^{-1}=(x_\tau^{-1})^*x_\tau^{-1}`$, hence

```math
u_\tau^*u_\tau=x_\tau^*\iota_\tau(\gamma)^*(x_\tau^{-1})^*x_\tau^{-1}\iota_\tau(\gamma)x_\tau=x_\tau^*\iota_\tau(\gamma^*J\gamma)x_\tau=x_\tau^*\iota_\tau(J)x_\tau=I_n .
```

Let $`h_\tau=\overline{u_\tau}`$ (entrywise conjugate). Then $`h_\tau^*h_\tau=\overline{u_\tau^*u_\tau}=I_n`$, so $`|\det h_\tau|^2=\det(h_\tau^*h_\tau)=1`$. By the definitions of the [weight representation](../definitions/grh_weight_rep.md), the [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md) and the [Weyl representation](../definitions/grh_weyl_rep.md), $`\rho(\gamma)v=c\,S(h)v`$ for all $`v\in W_\kappa`$, where $`h=(h_\tau)_\tau`$, $`S=S_{\kappa_1}`$ is the [Schur matrix](../definitions/grh_schur_2.md) with equal source and target row sets $`n`$, and $`c=\prod_\tau\det(h_\tau)^{\kappa_2(\tau)}`$, so $`|c|=1`$. Apply [the Weyl Gram identity for rectangular Schur matrices](grh_schur_conj_transpose_weyl_gram_schur.md) with $`n_\tau=n'_\tau=n`$ and $`\kappa=\kappa_1`$. Then $`r_\tau=r'_\tau`$, so the condition on $`\kappa`$ is vacuous and $`d_\tau=0`$. With $`w=z=h`$ it gives

```math
S(h)^*\,G\,S(h)=\Bigl(\prod_\tau\det(h_\tau^*h_\tau)^0\Bigr)G\,S\bigl((h_\tau^*h_\tau)_\tau\bigr)=G\,S\bigl((I_n)_\tau\bigr)=G .
```

Here $`S((I_n)_\tau)=1`$ because the Weyl representation is a monoid homomorphism: $`\rho_{\kappa_1,\kappa_2}(1)=1`$, and its determinant factor at $`1`$ is $`1`$. Therefore $`\langle\rho(\gamma)\xi,\rho(\gamma)\eta\rangle_G=\bar c c\,\xi^*S(h)^*GS(h)\eta=|c|^2\xi^*G\eta=\langle\xi,\eta\rangle_G`$. $`\square`$

**Claim 2 (positivity of the Gram form).** For every $`\xi\in W_\kappa`$, $`\langle\xi,\xi\rangle_G`$ is a nonnegative real number, and it is strictly positive if $`\xi\ne0`$.

*Proof.* For $`\xi\ne0`$ this is [positive definiteness of the Weyl Gram matrix](grh_weyl_gram_pos_def.md), applied to the index set $`I_{n,\kappa_1}`$ of [families of chosen standard tableaux](../definitions/grh_weyl_index_fam.md) for the constant family $`\tau\mapsto n`$. For $`\xi=0`$ the value is $`0`$. $`\square`$

**Claim 3 (finite type).** Let $`K\le K_0`$ be an open subgroup of $`G_f`$. Then $`K`$ is compact, the index $`[K_0:K]`$ is finite and at least $`1`$, the double coset set $`\Gamma\backslash G_f/K`$ is finite, and $`\Gamma\cap gKg^{-1}`$ is finite for every $`g\in G_f`$. In other words, $`(\Gamma,K)`$ is [of finite type](../definitions/grh_has_finite_type.md).

*Proof.* (a) *$`J`$ is Hermitian and invertible.* From $`x_f^*\iota_f(J)x_f=I_n`$ we get $`\iota_f(J)=(x_fx_f^*)^{-1}`$, which is invertible and satisfies $`((x_fx_f^*)^{-1})^*=(x_fx_f^*)^{-1}`$. Hence $`\iota_f(J^*)=\iota_f(J)^*=\iota_f(J)`$, and $`J^*=J`$ because $`\iota_f`$ is injective. Also $`\iota_f(\det J)=\det\iota_f(J)`$ is a unit, so $`\det J\ne0`$.

(b) *The algebraic group.* Let $`F`$ be the maximal totally real subfield of $`E`$, and let $`\mathbf G=U(J)`$ be the [unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) of $`J`$, a linear algebraic group over $`F`$ (by (a)). Then $`\mathbf G(F)=U(J)(E)`$, and $`\mathbf G(\mathbb A_{F,f})=\{h\in\mathrm{GL}_n(\mathbb A_{E,f}):h^*\iota_f(J)h=\iota_f(J)\}`$ with the subspace topology, the diagonal embedding being $`\gamma\mapsto\iota_f(\gamma)`$. Moreover $`\mathbf G(F\otimes_{\mathbb Q}\mathbb R)=\prod_{\tau\in\Phi}U(J_\tau)`$, where $`J_\tau`$ is the image of $`J`$ under the identification $`E_\tau\cong\mathbb C`$. If this identification is $`\iota_\tau`$, then $`U(J_\tau)=x_\tau U(n)x_\tau^{-1}`$. Indeed, for $`g\in\mathrm{GL}_n(\mathbb C)`$ we have $`(x_\tau^{-1}gx_\tau)^*(x_\tau^{-1}gx_\tau)=x_\tau^*g^*\iota_\tau(J)gx_\tau`$, which equals $`I_n=x_\tau^*\iota_\tau(J)x_\tau`$ exactly when $`g^*\iota_\tau(J)g=\iota_\tau(J)`$. If the identification is the conjugate embedding, then $`U(J_\tau)`$ is the entrywise conjugate of this group. In either case $`U(J_\tau)`$ is compact, since $`U(n)`$ is compact. So $`\mathbf G(F\otimes\mathbb R)`$ is compact, as a finite product of compact groups.

(c) *Transport to $`G_f`$.* Define $`c_x(h)=x_f^{-1}hx_f`$. The computation in (b), done with $`x_f`$ and $`\iota_f(J)=(x_f^{-1})^*x_f^{-1}`$, shows that $`c_x`$ maps $`\mathbf G(\mathbb A_{F,f})`$ bijectively onto $`G_f=\{g:g^*g=I_n\}`$. It is a group isomorphism and a homeomorphism, because multiplication and inversion in $`\mathrm{GL}_n(\mathbb A_{E,f})`$ are continuous and both groups carry the subspace topology. Also $`c_x(\iota_f(\gamma))=(x^{-1}\gamma x)_f`$, so $`c_x(\mathbf G(F))=\Gamma`$.

(d) *Compactness and index.* By part 3 of the [definition of the unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), applied to $`J=I_n`$ (for which $`U(I_n)(\mathbb A_{F,f})=G_f`$), $`K_0`$ is a compact open subgroup of $`G_f`$. The open subgroup $`K`$ is closed, hence compact as a closed subset of $`K_0`$. The left cosets $`kK`$ ($`k\in K_0`$) are open, cover $`K_0`$, and are pairwise equal or disjoint. A finite subcover must contain every coset, since each coset is disjoint from all the others. So $`[K_0:K]`$ is finite, and it is at least $`1`$.

(e) *Finiteness.* $`K'=c_x^{-1}(K)`$ is a compact open subgroup of $`\mathbf G(\mathbb A_{F,f})`$. By [finite class numbers and finite stabilizers for definite groups](../library/borel_finiteness_properties/assets/lib_finite_class_number_definite_groups.md), part 1, $`\mathbf G(F)\backslash\mathbf G(\mathbb A_{F,f})/K'`$ is finite. By part 2, which applies since $`\mathbf G(F\otimes\mathbb R)`$ is compact by (b), $`\mathbf G(F)\cap g'K'g'^{-1}`$ is finite for every $`g'`$. The isomorphism $`c_x`$ induces a bijection $`\mathbf G(F)\backslash\mathbf G(\mathbb A_{F,f})/K'\to\Gamma\backslash G_f/K`$, and it maps $`\mathbf G(F)\cap g'K'g'^{-1}`$ onto $`\Gamma\cap c_x(g')Kc_x(g')^{-1}`$. Every $`g\in G_f`$ is some $`c_x(g')`$. $`\square`$

In particular, for such $`K`$ the finite-support sum in $`\Sigma_Kf`$ is an ordinary finite sum over $`\Gamma\backslash G_f/K`$. Every weight $`a_c=\#(\Gamma\cap g_cKg_c^{-1})`$ is a positive integer, since the group contains $`1`$.

**Claim 4 (forms give smooth invariant functions).** For $`\phi,\psi\in\mathcal A_\kappa(V)`$ put $`f_{\phi,\psi}(g)=\langle\phi(g),\psi(g)\rangle_G`$. Then $`f_{\phi,\psi}(\delta g)=f_{\phi,\psi}(g)`$ for all $`\delta\in\Gamma`$ and $`g\in G_f`$, and $`\mathrm{Stab}_R(f_{\phi,\psi})`$ is open.

*Proof.* Write $`\delta=(x^{-1}\gamma x)_f`$ with $`\gamma\in U(J)(E)`$. By the transformation law and Claim 1, $`f_{\phi,\psi}(\delta g)=\langle\rho(\gamma)\phi(g),\rho(\gamma)\psi(g)\rangle_G=f_{\phi,\psi}(g)`$. The subgroup $`\mathrm{Stab}_R(f_{\phi,\psi})`$ contains $`\mathrm{Stab}_R(\phi)\cap\mathrm{Stab}_R(\psi)`$, which is open as an intersection of two open subgroups. So it is open. $`\square`$

Call a function $`f\colon G_f\to\mathbb C`$ *smooth invariant* if it is left $`\Gamma`$-invariant and $`\mathrm{Stab}_R(f)`$ is open. For such $`f`$ and an open subgroup $`L\le\mathrm{Stab}_R(f)`$, the values $`f(g_c)`$ and $`a_c`$ do not depend on the representative of $`c\in\Gamma\backslash G_f/L`$. Indeed, if $`g'=\delta gl`$ with $`\delta\in\Gamma`$ and $`l\in L`$, then $`f(g')=f(g)`$, and $`\Gamma\cap g'Lg'^{-1}=\delta(\Gamma\cap gLg^{-1})\delta^{-1}`$.

**Claim 5 (class sums at two levels).** Let $`L\le H\le K_0`$ be open subgroups of $`G_f`$, and let $`f\colon G_f\to\mathbb C`$ be left $`\Gamma`$-invariant and right $`H`$-invariant. Then $`\Sigma_Lf=[H:L]\,\Sigma_Hf`$.

*Proof.* All sets below are finite by Claim 3. Let $`\pi\colon\Gamma\backslash G_f/L\to\Gamma\backslash G_f/H`$ be the surjection $`\Gamma gL\mapsto\Gamma gH`$. Fix $`d\in\Gamma\backslash G_f/H`$ with representative $`h`$, put $`\Gamma_d=\Gamma\cap hHh^{-1}`$ and $`X=\{hkL:k\in H\}`$, the set of left $`L`$-cosets contained in $`hH`$. Then $`|X|=[H:L]`$. The group $`\Gamma_d`$ acts on $`X`$ by left multiplication: for $`\delta\in\Gamma_d`$, $`\delta hkL=h(h^{-1}\delta h)kL`$ with $`h^{-1}\delta h\in H`$. The map $`X\to\pi^{-1}(d)`$, $`hkL\mapsto\Gamma hkL`$, is surjective: if $`\pi(\Gamma gL)=d`$, then $`g=\delta hk`$ with $`\delta\in\Gamma`$ and $`k\in H`$, so $`\Gamma gL=\Gamma hkL`$. Two points $`hkL,hk'L`$ have the same image iff $`hk'=\delta hkl`$ for some $`\delta\in\Gamma`$ and $`l\in L`$. Then $`\delta=hk'l^{-1}k^{-1}h^{-1}\in\Gamma_d`$, so this happens iff they lie in one $`\Gamma_d`$-orbit. Hence $`\pi^{-1}(d)`$ is in bijection with the $`\Gamma_d`$-orbits on $`X`$, the orbit of $`hkL`$ corresponding to $`\Gamma hkL`$. The stabilizer of $`hkL`$ in $`\Gamma_d`$ is $`\Gamma_d\cap(hk)L(hk)^{-1}=\Gamma\cap(hk)L(hk)^{-1}`$, because $`(hk)L(hk)^{-1}\subseteq hHh^{-1}`$. Its order is the weight $`a_c`$ of $`c=\Gamma hkL`$, by the independence of representatives. By orbit-stabilizer, an orbit $`O`$ with point $`y`$ has $`|O|=|\Gamma_d|/|\mathrm{Stab}(y)|`$, so

```math
\sum_{c\in\pi^{-1}(d)}\frac1{a_c}=\sum_{O}\frac{|O|}{|\Gamma_d|}=\frac{|X|}{|\Gamma_d|}=\frac{[H:L]}{a_d}.
```

For $`c\in\pi^{-1}(d)`$ we have $`c\subseteq d`$, so $`f(g_c)=f(h)=f(g_d)`$ by left $`\Gamma`$- and right $`H`$-invariance. Summing over $`d`$,

```math
\Sigma_Lf=\sum_d\sum_{c\in\pi^{-1}(d)}\frac{f(g_c)}{a_c}=\sum_d f(g_d)\frac{[H:L]}{a_d}=[H:L]\,\Sigma_Hf. \qquad\square
```

**Claim 6 (class integral at a smaller level).** Let $`f`$ be smooth invariant, and let $`L\le\mathrm{Stab}_R(f)\cap K_0`$ be an open subgroup. Then $`\int f\,dg_{K_0}=[K_0:L]^{-1}\,\Sigma_Lf`$.

*Proof.* Put $`H=\mathrm{Stab}_R(f)\cap K_0`$, an open subgroup with $`L\le H\le K_0`$. By definition $`\int f\,dg_{K_0}=[K_0:H]^{-1}\Sigma_Hf`$, where the index is a positive integer by Claim 3. By Claim 5, $`\Sigma_Lf=[H:L]\Sigma_Hf`$, and $`[K_0:L]=[K_0:H][H:L]`$ (Lagrange, all indices finite). Hence $`[K_0:L]^{-1}\Sigma_Lf=[K_0:H]^{-1}\Sigma_Hf`$. $`\square`$

**Claim 7 (linearity of the class integral).** (i) For every $`f\colon G_f\to\mathbb C`$ and $`\beta\in\mathbb C`$, $`\int\beta f\,dg_{K_0}=\beta\int f\,dg_{K_0}`$. (ii) For smooth invariant $`f_1,f_2`$, $`\int(f_1+f_2)\,dg_{K_0}=\int f_1\,dg_{K_0}+\int f_2\,dg_{K_0}`$.

*Proof.* (i) If $`\beta=0`$, both sides are $`0`$, since every summand of the class integral of the zero function vanishes. If $`\beta\ne0`$, then $`\mathrm{Stab}_R(\beta f)=\mathrm{Stab}_R(f)`$. So the subgroup $`H`$, the index, the double cosets, their representatives and the weights are the same for $`\beta f`$ and $`f`$. The summands for $`\beta f`$ are $`\beta`$ times those for $`f`$ and have the same support. If the support is finite, the finite sum is multiplied by $`\beta`$; if it is infinite, both sums are $`0`$. (ii) $`f_1+f_2`$ is smooth invariant, and $`L=\mathrm{Stab}_R(f_1)\cap\mathrm{Stab}_R(f_2)\cap K_0`$ is an open subgroup contained in $`\mathrm{Stab}_R(f_i)\cap K_0`$ and in $`\mathrm{Stab}_R(f_1+f_2)\cap K_0`$. By Claim 6 the three class integrals equal $`[K_0:L]^{-1}`$ times the class sums at level $`L`$. The class sum at $`L`$ is a finite sum (Claim 3), hence additive in $`f`$. $`\square`$

**Construction of $`B`$.** For $`\phi,\psi\in\mathcal A_\kappa(V)`$ define

```math
B(\phi,\psi)=\int_{\Gamma\backslash G_f}f_{\phi,\psi}\,dg_{K_0},
```

the [smooth pairing](../definitions/grh_smooth_pairing.md) attached to the Gram form, with $`\sigma`$ complex conjugation. *Sesquilinearity.* Pointwise, $`f_{\phi+\phi',\psi}=f_{\phi,\psi}+f_{\phi',\psi}`$, $`f_{\phi,\psi+\psi'}=f_{\phi,\psi}+f_{\phi,\psi'}`$, $`f_{\beta\phi,\psi}=\bar\beta f_{\phi,\psi}`$ and $`f_{\phi,\beta\psi}=\beta f_{\phi,\psi}`$, since $`\langle\cdot,\cdot\rangle_G`$ is conjugate-linear in the first and linear in the second variable. All these functions are smooth invariant by Claim 4. So Claim 7 shows that $`B`$ is conjugate-linear in $`\phi`$ and complex-linear in $`\psi`$.

**Invariance.** The Gram form is additive and conjugate-semilinear in its first argument, complex-linear in its second, and $`\rho`$-invariant by Claim 1. So [the invariance of the smooth pairing under simultaneous right translation](grh_smooth_pairing_form_translation.md), applied with $`\sigma`$ complex conjugation and this pairing, gives $`B(R_{V,\kappa}(a)\phi,R_{V,\kappa}(a)\phi')=B(\phi,\phi')`$ for all $`a\in G_f`$ and $`\phi,\phi'\in\mathcal A_\kappa(V)`$.

**Positivity.** Let $`\phi\ne0`$. The zero element of $`\mathcal A_\kappa(V)`$ is the zero function, so there is $`g_0\in G_f`$ with $`\phi(g_0)\ne0`$. Put $`P=f_{\phi,\phi}`$. By Claim 2, $`P(g)\in\mathbb R_{\ge0}`$ for all $`g`$ and $`P(g_0)>0`$. Let $`H=\mathrm{Stab}_R(P)\cap K_0`$. It is an open subgroup by Claim 4, since $`K_0`$ is open (Claim 3(d)). By definition and by Claim 3,

```math
B(\phi,\phi)=\frac{1}{[K_0:H]}\sum_{c\in\Gamma\backslash G_f/H}\frac{P(g_c)}{a_c},
```

a finite sum with $`[K_0:H]`$ and all $`a_c`$ positive integers. Every summand is a nonnegative real number. Let $`c_0`$ be the double coset of $`g_0`$. Then $`g_{c_0}=\delta g_0k`$ with $`\delta\in\Gamma`$ and $`k\in H\subseteq\mathrm{Stab}_R(P)`$, so $`P(g_{c_0})=P(g_0)>0`$ by Claim 4. Hence the summand at $`c_0`$ is a positive real, the sum is a positive real, and $`B(\phi,\phi)`$ is a positive real number.

The form $`B`$ is therefore conjugate-linear in its first variable, complex-linear in its second, positive on $`\mathcal A_\kappa(V)\setminus\{0\}`$ and invariant under $`R_{V,\kappa}(a)`$ for every $`a\in G_f`$, as claimed. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/FormRepresentation.lean#L15-L24)

```lean
/-- The space of forms of weight κ on a positive definite V carries an inner product for which
right translation is unitary. -/
lemma exists_isUnitary_formTranslation : ∃ B, IsUnitary (V.formTranslation κ) B :=
  ⟨smoothPairing _ (gramForm_conjWeylRep ∘' _), fun φ h ↦ by
  obtain ⟨⟨l, o⟩, g, h⟩ := pairing_mem_smoothInvariants (fun _ ↦ gramForm_conjWeylRep _) φ φ,
    Function.ne_iff.1 (h ∘ Subtype.ext)
  refine smul_pos (by positivity [isCompact_Kf.relIndex_ne_zero o]) (classSum_pos (H :=
    .of_le inf_le_right (o.and isOpen_Kf)) ?_ ((apply_doubleCoset_out l inf_le_left g).trans_gt ?_))
    <;> simp [gramForm, weylGram_posDef.posSemidef, weylGram_posDef.dotProduct_mulVec_pos h],
  smoothPairing_formTranslation _⟩
```
