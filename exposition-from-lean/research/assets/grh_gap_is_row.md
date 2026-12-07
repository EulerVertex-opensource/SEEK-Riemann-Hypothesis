---
type: lemma
title: "Labelled columns with apt labels and row-type jumps are rows"
status: draft
source:
  kind: note
depends_on: [grh_exists_inertia_eigenvalues, grh_tame_inertia, grh_exists_is_tame_exponent, grh_q_eq_g, grh_order_of_omega, grh_dvd_card_res_field_sub_one, grh_is_chosen_chosen_place, grh_g_pow_sub_one_dvd_chosen_group_order, lib_decomposition_group_onto_residue_automorphisms]
uses_definitions: [grh_the_prime, grh_padic_iso, grh_parameters_2, grh_data_2, grh_aux_pair_2, grh_data_twist, grh_is_apt, grh_is_labelled_column, grh_twisted_label, grh_is_row_type, grh_is_row_2, grh_places_above_g, grh_poly_kills_at, grh_is_finite_type_at, grh_is_labelled_at_2, grh_is_tame_exponent, grh_faithful_char, grh_char_name, grh_is_primitive_label, grh_ell_val, grh_crude_unit, grh_coeff_ring, grh_id_or_conj_inv, grh_tame_generator, grh_is_column, grh_chosen_group_order, grh_data_omega, grh_is_chosen, grh_conj_gal_2, grh_data_t, grh_parameters_m_omega]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsLabelledColumn.isRow"
  module: "New.Selmer.LabelledColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/LabelledColumns.lean"
  lines: "67-125"
---

## Statement

Let $`\ell`$ be the [fixed prime](../definitions/grh_the_prime.md) with the [chosen isomorphism](../definitions/grh_padic_iso.md) $`\iota_\ell\colon\mathbb C\simeq\overline{\mathbb Q}_\ell`$, let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$, with CM field $`E`$, and let $`r,n`$ be finite index sets. Let $`O`$ be an [auxiliary pair](../definitions/grh_aux_pair_2.md) for $`(E,r,n)`$, let $`\vartheta\in\mathrm{Twist}`$ be a [twist](../definitions/grh_data_twist.md), and let $`c=(c_i)`$ be labels such that $`O`$ and $`c`$ are [apt](../definitions/grh_is_apt.md) for $`\vartheta`$. Let $`k\in\mathbb N`$, let $`J`$ assign a finite multiset of integers to every embedding $`E\to\mathbb C`$, and let $`R\colon\mathrm{Gal}(\Omega/E)\to\mathrm{GL}_r(\overline{\mathbb Q}_\ell)`$ be a [labelled column](../definitions/grh_is_labelled_column.md) for $`O`$, the [twisted labels](../definitions/grh_twisted_label.md) $`\tilde c`$, $`k`$, $`J`$ and the empty set of places. If $`J`$ has [row type](../definitions/grh_is_row_type.md) $`(|r|,k)`$, then $`R`$ satisfies the [row conditions](../definitions/grh_is_row_2.md) for $`k`$ and $`J`$.

## Proof

**Notation.** Write $`\varrho=|r|`$, and let $`r_D`$, $`m_D`$, $`t_D=5r_D`$ ([the parameter](../definitions/grh_data_t.md) $`t`$) and $`s_D`$ be the rank, the number $`m`$, the parameter $`t`$ and the tower exponent of $`D`$. Put $`M=M_\omega(s_D)=(N_0d)^{s_D+6}`$ ([the residue-character order parameter](../definitions/grh_parameters_m_omega.md)). Let $`g_0,g_1`$ be the level primes of $`D`$. Let $`\mathcal T`$ be the set of [finite places above](../definitions/grh_places_above_g.md) $`g_0`$ or $`g_1`$, and $`\mathcal T'\subseteq\mathcal T`$ the subset of places whose prime ideal does not contain $`\ell`$. Write $`\|\cdot\|`$ for the norm of $`\overline{\mathbb Q}_\ell`$ and $`\mathcal O_\ell=\{x:\|x\|\le1\}`$ for its valuation ring. Every element of finite order of $`\overline{\mathbb Q}_\ell^\times`$ has norm $`1`$. For a valuation subring $`A`$ of $`\Omega`$ lying over a finite place $`v`$ and for $`n\in\mathbb N`$, we have $`v_A(n)\le1`$ because $`n\in\mathbb Z\subseteq A`$, and $`v_A(n)<1`$ if and only if $`n\in\mathfrak p_v`$. Hence

```math
v_A(n)=1\iff n\notin\mathfrak p_v .\qquad\text{(0.1)}
```

### Auxiliary claims

**Claim 1.** Let $`x,y\in\overline{\mathbb Q}_\ell`$ and $`N\in\mathbb N`$ with $`x^N=y^N=1`$ and $`x\ne y`$. Then $`\|N\|\le\|x-y\|`$.

*Proof.* If $`N=0`$ the left side is $`0`$. Let $`N\ge1`$. Then $`x\ne0`$, $`\|x\|=1`$, and $`\zeta=y/x`$ satisfies $`\zeta^N=1`$ and $`\zeta\ne1`$. Put $`\pi=1-\zeta\in\mathcal O_\ell`$. For each $`k`$ we have $`(1-\pi)^k=1-\pi w_k`$ with $`w_k\in\mathbb Z[\pi]\subseteq\mathcal O_\ell`$. Hence

```math
0=\frac{\zeta^N-1}{\zeta-1}=\sum_{k< N}\zeta^k=N-\pi\sum_{k< N}w_k ,
```

so $`\|N\|\le\|\pi\|`$. Finally $`\|x-y\|=\|x\|\,\|1-\zeta\|=\|\pi\|`$. $`\square`$

**Claim 2.** Let $`x\in\overline{\mathbb Q}_\ell`$ have finite order and let $`a,b\in\mathbb N`$ satisfy $`(x^a)^{\ell^u}\ne(x^b)^{\ell^u}`$ for every $`u\in\mathbb N`$. Then $`\|x^a-x^b\|=1`$.

*Proof.* Write the order of $`x`$ as $`\ell^uc`$ with $`\ell\nmid c`$. Put $`X=x^a`$ and $`Y=x^b`$. Both have norm $`1`$, so $`\|X-Y\|\le1`$. The elements $`X^{\ell^u}`$ and $`Y^{\ell^u}`$ are $`c`$-th roots of unity, and they are distinct by hypothesis. Claim 1 gives $`\|X^{\ell^u}-Y^{\ell^u}\|\ge\|c\|=1`$. Since $`X^{\ell^u}-Y^{\ell^u}=(X-Y)\sum_{i<\ell^u}X^iY^{\ell^u-1-i}`$ with the sum in $`\mathcal O_\ell`$, we get $`1\le\|X-Y\|`$. $`\square`$

**Claim 3.** Let $`n`$ be a finite index set and $`R'\colon\mathrm{Gal}(\Omega/E)\to\mathrm{GL}_n(\overline{\mathbb Q}_\ell)`$ a homomorphism. Let $`A`$ be a valuation subring of $`\Omega`$ with $`v_A(\ell)=1`$, let $`s\in I_A`$, and let $`P\in\overline{\mathbb Q}_\ell[X]`$ [annihilate](../definitions/grh_poly_kills_at.md) $`R'`$ at $`(A,s)`$. Then:

- (a) every eigenvalue of $`R'(s)`$ is a root of $`P`$;
- (b) if moreover $`R'`$ is [of finite type](../definitions/grh_is_finite_type_at.md) at $`A`$, then $`p(R'(s))=0`$ for every $`p\in\overline{\mathbb Q}_\ell[X]`$ that vanishes at every root of $`P`$.

*Proof.* Since $`v_A(\ell)=1`$, the first clause of annihilation gives $`P(R'(s))=0`$.

(a) If $`R'(s)z=\lambda z`$ with $`z\ne0`$, then $`0=P(R'(s))z=P(\lambda)z`$, so $`P(\lambda)=0`$.

(b) Finite type gives an identity neighbourhood $`U`$ with $`R'=1`$ on $`U\cap I_A`$. In the Krull topology $`U`$ contains $`\mathrm{Gal}(\Omega/L)`$ for some finite Galois extension $`L/E`$. With $`h=[L:E]\ge1`$, the image of $`s`$ in $`\mathrm{Gal}(L/E)`$ has order dividing $`h`$, so $`s^h\in\mathrm{Gal}(\Omega/L)\cap I_A`$ and therefore $`R'(s)^h=1`$. The minimal polynomial $`\mu`$ of $`R'(s)`$ divides $`X^h-1`$, which has distinct roots in characteristic $`0`$. So $`\mu=\prod_{\lambda\in\Lambda}(X-\lambda)`$ for a finite set $`\Lambda`$ of distinct eigenvalues of $`R'(s)`$. Each $`\lambda\in\Lambda`$ is a root of $`P`$ by (a), hence a root of $`p`$. Thus $`\mu\mid p`$ and $`p(R'(s))=0`$. $`\square`$

**Claim 4.** For a finite field $`\kappa`$ with algebraic closure $`\overline\kappa`$, the [chosen character](../definitions/grh_faithful_char.md) $`\omega_\kappa\colon\overline\kappa\to\mathbb C`$ is injective.

*Proof.* By definition it suffices to exhibit one injective multiplicative character. Let $`q=|\kappa|`$, and for $`n\ge1`$ let $`F_n\subseteq\overline\kappa`$ be the subfield with $`q^{n!}`$ elements. These fields increase and their union is $`\overline\kappa`$. Each $`F_n^\times`$ is cyclic of order $`N_n=q^{n!}-1`$, since finite subgroups of the multiplicative group of a field are cyclic. Moreover $`N_n\mid N_{n+1}`$. We choose generators $`g_n`$ of $`F_n^\times`$ inductively so that $`g_{n+1}^{N_{n+1}/N_n}=g_n`$. Given $`g_n`$, pick any generator $`h`$ of $`F_{n+1}^\times`$. Then $`h^{N_{n+1}/N_n}`$ generates the subgroup of order $`N_n`$, which is $`F_n^\times`$, so it equals $`g_n^k`$ with $`\gcd(k,N_n)=1`$. Reduction $`(\mathbb Z/N_{n+1})^\times\to(\mathbb Z/N_n)^\times`$ is surjective, so there is $`k'`$ prime to $`N_{n+1}`$ with $`kk'\equiv1\pmod{N_n}`$. Put $`g_{n+1}=h^{k'}`$. Now set $`\chi(g_n^j)=\exp(2\pi\mathrm ij/N_n)`$ and $`\chi(0)=0`$. This is well defined and compatible with the inclusions $`F_n\subseteq F_{n+1}`$, and it is injective and multiplicative. $`\square`$

In particular, the map $`x\mapsto\iota_\ell(\omega_\kappa(x))`$ is an injective multiplicative map $`\overline\kappa^\times\to\overline{\mathbb Q}_\ell^\times`$, and the [naming isomorphism](../definitions/grh_char_name.md) $`\mathrm{name}_{\omega_\kappa}`$ is a group isomorphism from the multiplicative characters of $`\kappa`$ onto $`\kappa^\times`$.

**Claim 5.** Let $`w`$ be a finite place of $`E`$ with $`\ell\notin\mathfrak p_w`$, let $`A`$ lie over $`w`$, and put $`q=q_w`$. There is $`\varphi\in\mathrm{Gal}(\Omega/E)`$ stabilizing $`A`$ with $`v_A(\varphi(x)-x^q)<1`$ for every $`x\in A`$. Every such $`\varphi`$ has $`\chi_\ell(\varphi)=q`$ in $`\mathbb Z_\ell`$.

*Proof.* The ring $`A\cap E`$ is a valuation ring of $`E`$. It contains $`\mathcal O_E`$, because $`\mathcal O_E`$ is integral over $`\mathbb Z\subseteq A`$ and valuation rings are integrally closed. Its maximal ideal meets $`\mathcal O_E`$ in $`\mathfrak p_w`$ because $`A`$ lies over $`w`$. So $`A\cap E=(\mathcal O_E)_{\mathfrak p_w}`$, with residue field $`\mathcal O_E/\mathfrak p_w`$ of $`q`$ elements. [Surjectivity of the decomposition group onto residue automorphisms](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_group_onto_residue_automorphisms.md), applied to the normal extension $`\Omega/E`$, gives $`\varphi`$.

For the second assertion, let $`k\ge1`$ and let $`\mu_{\ell^k}\subseteq\Omega`$ be the $`\ell^k`$-th roots of unity, which lie in $`A`$. We have $`\prod_{\eta\in\mu_{\ell^k}\setminus\{1\}}(1-\eta)=\ell^k`$, which is a unit of $`A`$ by (0.1). So $`1-\eta`$ is a unit for every $`\eta\ne1`$, and reduction modulo $`\mathfrak m_A`$ is injective on $`\mu_{\ell^k}`$. Since $`\varphi(\eta)`$ and $`\eta^q`$ lie in $`\mu_{\ell^k}`$ and are congruent modulo $`\mathfrak m_A`$, they are equal. So $`\varphi`$ acts on every $`\mu_{\ell^k}`$ by $`\eta\mapsto\eta^q`$, that is, $`\chi_\ell(\varphi)=q`$. $`\square`$

**Claim 6.** Let $`G`$ be a group, $`n`$ a finite index set with $`N=|n|`$, and $`R'\colon G\to\mathrm{GL}_n(\overline{\mathbb Q}_\ell)`$ a homomorphism. Let $`O`$ be a [coefficient ring](../definitions/grh_coeff_ring.md), with maximal ideal $`\mathfrak m`$ and residue field $`k`$. Let $`u\colon G\to\mathrm{Mat}_n(O)`$ be a multiplicative monoid homomorphism and $`Q\in\mathrm{GL}_n(\overline{\mathbb Q}_\ell)`$ with $`u(g)=Q^{-1}R'(g)Q`$ for all $`g`$. Let $`\gamma,\psi\in G`$, $`q\in\mathbb N`$ and $`\zeta\in O`$ satisfy:

- (a) $`R'(\gamma)^q=R'(\psi^{-1}\gamma\psi)`$;
- (b) $`R'(\gamma^{q^N})=R'(\gamma)`$;
- (c) $`\zeta`$ is a root of the characteristic polynomial of $`R'(\gamma)`$, and $`\|\zeta^{q^a}-\zeta^{q^b}\|=1`$ for all $`a\ne b`$ in $`\{0,\dots,N-1\}`$.

Then the $`O`$-span of $`u(G)`$ is $`\mathrm{Mat}_n(O)`$, and $`u(\psi^{-N})=\alpha\cdot1`$ for some $`\alpha\in O`$.

*Proof.* Since $`u(g)`$ is determined by $`R'(g)`$, every identity between values of $`R'`$ holds for $`u`$. Each $`u(g)`$ is invertible with inverse $`u(g^{-1})`$. Let $`\bar u\colon G\to\mathrm{Mat}_n(k)`$ be the reduction of $`u`$.

(i) *Conjugation.* By induction on $`j`$, using (a), we get $`R'(\psi^{-j}\gamma\psi^j)=R'(\gamma)^{q^j}`$. Indeed, $`R'(\psi^{-j-1}\gamma\psi^{j+1})=R'(\psi)^{-1}R'(\gamma)^{q^j}R'(\psi)=(R'(\psi)^{-1}R'(\gamma)R'(\psi))^{q^j}=R'(\gamma)^{q^{j+1}}`$. Hence $`\bar u(\gamma)\bar u(\psi^j)=\bar u(\psi^j)\bar u(\gamma)^{q^j}`$, and the same holds for $`u`$.

(ii) *Eigenvectors.* The characteristic polynomial of $`u(\gamma)`$ equals that of $`R'(\gamma)`$ and has coefficients in $`O`$. Its reduction is the characteristic polynomial of $`\bar u(\gamma)`$, so $`\bar\zeta`$ is an eigenvalue of $`\bar u(\gamma)`$. Let $`z\ne0`$ be an eigenvector and put $`z_a=\bar u(\psi)^az`$. Then $`z_a\ne0`$, and by (i), $`\bar u(\gamma)z_a=\bar u(\psi^a)\bar u(\gamma)^{q^a}z=\bar\zeta^{q^a}z_a`$. By (c) the elements $`\bar\zeta^{q^a}`$ for $`a< N`$ are pairwise distinct, because a difference of norm $`1`$ is a unit. Hence $`z_0,\dots,z_{N-1}`$ are linearly independent.

(iii) *Independence.* Suppose $`\sum_{a,b< N}c_{ab}\,\bar u(\psi^a\gamma^b)=0`$ with $`c_{ab}\in k`$. Apply this to $`z_l`$ for $`l< N`$. Since $`\bar u(\gamma^b)z_l=\bar\zeta^{bq^l}z_l`$ and $`\bar u(\psi^a)z_l=\bar u(\psi)^lz_a`$, we get

```math
0=\bar u(\psi)^l\sum_{a< N}\Bigl(\sum_{b< N}c_{ab}(\bar\zeta^{q^l})^b\Bigr)z_a .
```

Since $`\bar u(\psi)^l`$ is invertible and the $`z_a`$ are independent, the polynomial $`p_a(X)=\sum_{b< N}c_{ab}X^b`$ vanishes at the $`N`$ distinct points $`\bar\zeta^{q^l}`$, $`l< N`$. As $`\deg p_a< N`$, we get $`p_a=0`$. So all $`c_{ab}=0`$.

(iv) *Spanning.* The $`N^2`$ matrices $`\bar u(\psi^a\gamma^b)`$ are linearly independent in the $`N^2`$-dimensional space $`\mathrm{Mat}_n(k)`$. So the determinant of the coordinate matrix of the $`u(\psi^a\gamma^b)`$ in the standard basis of $`\mathrm{Mat}_n(O)`$ is nonzero modulo $`\mathfrak m`$, hence a unit of the local ring $`O`$. Therefore the $`u(\psi^a\gamma^b)`$ form an $`O`$-basis of $`\mathrm{Mat}_n(O)`$, and the span of $`u(G)`$ is everything.

(v) *Scalar.* By (i) with $`j=N`$ and by (b), $`u(\gamma)u(\psi^N)=u(\psi^N)u(\gamma^{q^N})=u(\psi^N)u(\gamma)`$. So $`Z=u(\psi^{-N})=u(\psi^N)^{-1}`$ commutes with $`u(\gamma)`$ and with $`u(\psi)`$. It therefore commutes with every $`u(\psi^a\gamma^b)`$, hence with all of $`\mathrm{Mat}_n(O)`$, in particular with every matrix unit. Thus $`Z=\alpha\cdot1`$ with $`\alpha`$ a diagonal entry of $`Z`$, so $`\alpha\in O`$. $`\square`$

**Claim 7.** Let $`\kappa`$ be a finite field with $`q`$ elements, let $`c\in\kappa[X]`$ be monic of degree $`d`$ with $`c(0)\ne0`$, let $`a\in\kappa^\times`$, and let $`c^{(a)}=a^dc(X/a)`$ be the polynomial with roots scaled by $`a`$.

- (a) $`c^{(a)}(0)=a^dc(0)\ne0`$, and the roots of $`c^{(a)}`$ in $`\overline\kappa`$, with multiplicity, are $`a`$ times those of $`c`$.
- (b) If $`c`$ is irreducible, so is $`c^{(a)}`$.
- (c) Suppose $`\xi`$ is a root of $`c`$ of multiplicative order $`n=q^d-1`$, and suppose $`a^{M'}=1`$ for some $`M'\ge1`$ with $`M'^2\mid q-1`$. Then $`a\xi`$ is a root of $`c^{(a)}`$ of order $`n`$.

*Proof.* (a) If $`c=\prod_j(X-\xi_j)`$, then $`a^d\prod_j(X/a-\xi_j)=\prod_j(X-a\xi_j)`$.

(b) $`c^{(a)}=a^d\sigma(c)`$ for the ring automorphism $`\sigma\colon X\mapsto a^{-1}X`$ of $`\kappa[X]`$, and irreducibility is preserved by automorphisms and by unit multiples.

(c) Let $`o`$ be the order of $`a`$, so $`o\mid M'`$. Let $`(a\xi)^{L}=1`$. We show $`n\mid L`$. Suppose not, and pick a prime $`p'`$ with $`v_{p'}(L)< v_{p'}(n)`$. Then $`\xi^L=a^{-L}`$. The order of $`\xi^L`$ is $`n/\gcd(n,L)`$, whose $`p'`$-adic valuation is $`v_{p'}(n)-v_{p'}(L)>0`$. The order of $`a^{-L}`$ has $`p'`$-adic valuation $`\max(0,v_{p'}(o)-v_{p'}(L))`$. Equating the two gives $`v_{p'}(o)=v_{p'}(n)\ge1`$. So $`p'\mid o`$, hence $`p'\mid M'`$, and $`p'o\mid M'^2\mid q-1\mid n`$. This gives $`v_{p'}(o)+1\le v_{p'}(n)`$, a contradiction. Conversely $`(a\xi)^n=1`$, because $`a^{q-1}=1`$ and $`q-1\mid n`$. $`\square`$

### The row conditions

**Step 1 (conditions 1 and 2).** The first part of the [labelled-column](../definitions/grh_is_labelled_column.md) hypothesis says that $`R`$ is a [column of level](../definitions/grh_is_column.md) $`\varnothing`$ for $`k`$ and $`J`$. This is condition 1. Condition 2 is the hypothesis that $`J`$ has row type $`(\varrho,k)`$. In particular $`1\le\varrho\le r_D`$.

**Step 2 (condition 3).** Let $`v\in\mathcal T'`$ and let $`A`$ lie over $`v`$. Pick $`i_v\in\{0,1\}`$ with $`g:=g_{i_v}\in\mathfrak p_v`$. The labels $`\tilde c_i(X-1)^0=\tilde c_i`$ are the twisted labels, so $`R`$ is a labelled column for them with $`S=\varnothing`$. [The uniform annihilating polynomials](grh_exists_inertia_eigenvalues.md), applied with $`l=i_v`$ and $`t=0`$, give $`\gamma\in I_A`$ with $`\gamma=\tau_A`$ if $`v`$ is [chosen](../definitions/grh_is_chosen.md). For each $`s\in I_A`$ they give a multiset $`\mu_s`$ such that:

- every $`y\in\mu_s`$ satisfies $`y^{g^{\varrho!}-1}=1`$;
- every $`y\in\mu_s`$ satisfies $`y^{g^d-1}=1`$ for some $`1\le d\le r_D`$;
- $`y\ne1`$ when $`s=\gamma`$;
- $`Q_s=\prod_{y\in\mu_s}(X-y)`$ annihilates $`R`$ at $`(A,s)`$ and at $`(\bar A,(s^{-1})^{\mathsf c})`$.

Put $`N=g^{\varrho!}-1`$.

(a) Since $`g\in\mathfrak p_v`$ and $`\varrho!\ge1`$, we have $`g^{\varrho!}\in\mathfrak p_v`$. If $`N\in\mathfrak p_v`$, then $`1=g^{\varrho!}-N\in\mathfrak p_v`$, which is absurd. By (0.1), $`v_A(N)=1`$.

(b) The local conditions of the column at $`v`$ (level $`\varnothing`$) show that $`R`$ is of finite type at $`A`$. Also $`v_A(\ell)=1`$ by (0.1). For $`s\in I_A`$, the polynomial $`X^N-1`$ vanishes at every root of $`Q_s`$, so Claim 3(b) gives $`R(s^N)=R(s)^N=1`$.

(c) Let $`\delta\in\{\gamma,(\gamma^{\mathsf c})^{-1}\}`$, the two values of the [identity-or-conjugate-inverse](../definitions/grh_id_or_conj_inv.md) of $`\gamma`$. Note $`(\gamma^{\mathsf c})^{-1}=(\gamma^{-1})^{\mathsf c}`$. Put $`B=A`$ if $`\delta=\gamma`$ and $`B=\bar A`$ otherwise. In both cases $`Q_\gamma`$ annihilates $`R`$ at $`(B,\delta)`$. Also $`v_B(\ell)=1`$: the conjugate place is $`\bar A=\mathsf c^{-1}(A)`$, and $`v_{\bar A}(\ell)=v_A(\mathsf c(\ell))=v_A(\ell)`$. By Claim 3(a), every eigenvalue $`x`$ of $`R(\delta)`$ lies in $`\mu_\gamma`$. So $`x\ne1`$, and $`x^{N_x}=1`$ for $`N_x=g^{d_x}-1\ge1`$ with some $`1\le d_x\le r_D`$.

Claim 1 with $`y=1`$ gives $`\|N_x\|\le\|x-1\|`$. Hence, since $`x-1\ne0`$ and the [truncated valuation](../definitions/grh_ell_val.md) $`v_\ell^+`$ decreases as the norm increases, $`v_\ell^+(x-1)\le v_\ell^+(N_x)=v_\ell(N_x)`$. Here $`v_\ell(N_x)`$ is the exponent of $`\ell`$ in $`N_x`$, since $`\|N_x\|=\ell^{-v_\ell(N_x)}`$. We have $`d_x\le r_D\le r_Dt_D`$. By [the divisibility into the chosen group order](grh_g_pow_sub_one_dvd_chosen_group_order.md), $`N_x`$ divides $`\#\mathcal G_{rt}>0`$ ([the chosen group order](../definitions/grh_chosen_group_order.md)). So $`v_\ell(N_x)\le v_\ell(\#\mathcal G_{rt})\le\mathrm{cr}_\ell`$ ([the crude unit](../definitions/grh_crude_unit.md)).

Over the algebraically closed field $`\overline{\mathbb Q}_\ell`$, $`\det(R(\delta)-1)=\prod_x(x-1)`$ over the $`\varrho`$ eigenvalues counted with multiplicity. The function $`v_\ell^+`$ satisfies $`v_\ell^+(1)=0`$ and $`v_\ell^+(xy)\le v_\ell^+(x)+v_\ell^+(y)`$. This is clear if $`xy=0`$. Otherwise it follows from $`\max(0,\alpha+\beta)\le\max(0,\alpha)+\max(0,\beta)`$ with $`\alpha=-\log_\ell\|x\|`$ and $`\beta=-\log_\ell\|y\|`$. Therefore $`v_\ell^+(\det(R(\delta)-1))\le\varrho\mathrm{cr}_\ell`$. With $`\gamma`$ and $`N`$, this is condition 3.

**Step 3 (a chosen place).** Since the map $`i\mapsto g_i`$ of the data is injective, $`g_0\ne g_1`$, so there is $`l`$ with $`g_l\ne\ell`$. By aptness condition 6, there is $`i\in I_{\mathrm{ch}}`$ with $`g_l\in\mathfrak p_{w}`$, where $`w=w_i`$, such that either $`\varrho=r_D`$ and $`c_i`$ is a [primitive label](../definitions/grh_is_primitive_label.md) of degree $`\varrho`$, or $`\varrho=1`$ and $`c_i=X-1`$. Write:

- $`\kappa=\kappa_i`$, $`q=|\kappa|`$, $`K=\overline\kappa`$ and $`\omega=\omega_\kappa`$;
- $`\psi=\psi^O_w`$, $`a=\mathrm{name}_\omega(\psi)^{-1}=\mathrm{name}_\omega(\psi^{-1})\in\kappa^\times`$, and $`\tilde c_i=c_i^{(a)}`$, the [twisted label](../definitions/grh_twisted_label.md).

We record the following facts.

- (3a) By aptness condition 1 and [the properties of chosen places](grh_is_chosen_chosen_place.md), $`w`$ is chosen and $`\psi^\vartheta_w=1`$.
- (3b) By [the norm of places above](grh_q_eq_g.md) $`g_l`$, $`q=g_l`$.
- (3c) The pair $`(l,w)`$ is a chosen place above $`g_l`$, so by [the divisibility](grh_dvd_card_res_field_sub_one.md) of $`q-1`$, $`9\mid q-1`$ and $`M^2\mid q-1`$.
- (3d) $`\mathfrak p_w\cap\mathbb Z`$ is a prime ideal containing $`g_l`$, so it equals $`g_l\mathbb Z`$. Since $`\ell\ne g_l`$ are primes, $`\ell\notin\mathfrak p_w`$. So $`w\in\mathcal T'`$, and $`v_A(\ell)=1`$ for every $`A`$ over $`w`$.
- (3e) By aptness condition 2, there is $`j_0`$ with $`1\le j_0\le m_D`$ such that $`\psi=\omega_w^{j_0}\psi^\vartheta_w=\omega_w^{j_0}`$, where $`\omega_w`$ is the [residue character](../definitions/grh_data_omega.md). By [the order](grh_order_of_omega.md) of $`\omega`$, $`\omega_w`$ has exact order $`M`$. Hence, for $`x\in\mathbb N`$, $`\psi^x=1`$ if and only if $`M\mid j_0x`$.
- (3f) Since $`\mathrm{name}_\omega`$ is a group isomorphism (Claim 4), $`a^x=1\iff\psi^{-x}=1\iff M\mid j_0x`$. In particular $`a^M=1`$.
- (3g) Since $`2\cdot5\mid18480\mid N_0`$, some $`p\in\{2,5\}`$ satisfies $`p\ne\ell`$ and $`p\mid N_0d`$. Hence $`p^{s_D+6}\mid M`$.

**Step 4 (root data).** By aptness condition 5, $`c_i`$ is monic of degree $`\varrho`$ with $`c_i(0)\ne0`$. So by Claim 7(a), $`\tilde c_i(0)\ne0`$ and every root of $`\tilde c_i`$ in $`K`$ is nonzero. We find $`e\in\mathbb N`$ and $`y\in K`$ such that, for every root $`\xi\in K`$ of $`\tilde c_i`$:

- (i) $`\xi^e=y`$;
- (ii) $`\xi^{q^\varrho}=\xi`$;
- (iii) for every $`u\in\mathbb N`$, the map $`\alpha\mapsto(\xi^{q^\alpha})^{\ell^u}`$ is injective on $`\{0,\dots,\varrho-1\}`$;

  and moreover

- (iv) $`y^x=1`$ implies $`M\mid j_0x`$, for every $`x\in\mathbb N`$.

*Case 1: $`\varrho=r_D`$ and $`c_i`$ is primitive.* By the data, $`r_D=3^{e'+1}`$ for some $`e'`$. The polynomial $`c_i`$ is irreducible of degree $`\varrho`$ and has a root $`\xi_1\in K`$ of order $`q^\varrho-1`$. By Claim 7(b) and (c) with $`M'=M`$, using (3c) and (3f), $`\tilde c_i`$ is irreducible of degree $`\varrho`$ and $`\xi_0=a\xi_1`$ is a root of order $`q^\varrho-1`$.

The roots of an irreducible polynomial of degree $`\varrho`$ over $`\kappa`$ are simple, and they are exactly $`\xi^{q^k}`$ for $`0\le k<\varrho`$, for any one root $`\xi`$ (Lidl–Niederreiter, *Finite Fields*, Theorem 2.14). Put $`e=\sum_{k<\varrho}q^k`$ and let $`y`$ be the product of the roots. Then $`y=\prod_{k<\varrho}\xi^{q^k}=\xi^e`$ for every root $`\xi`$, which gives (i). Since $`\xi_0^{q^\varrho-1}=1`$, every root $`\xi_0^{q^k}`$ satisfies (ii).

For (iv): $`y=\xi_0^e`$ and $`(q-1)e=q^\varrho-1`$ is the order of $`\xi_0`$, so $`y`$ has order $`q-1`$. Hence $`y^x=1`$ implies $`q-1\mid x`$, so $`M\mid x`$ by (3c), and $`M\mid j_0x`$.

For (iii): fix $`u`$ and put $`X_0=\xi_0^{\ell^u}`$. A root has the form $`\xi=\xi_0^{q^k}`$, so $`(\xi^{q^\alpha})^{\ell^u}=(X_0^{q^\alpha})^{q^k}`$. Since $`x\mapsto x^{q^k}`$ is injective on $`K`$, it suffices that $`\alpha\mapsto X_0^{q^\alpha}`$ is injective on $`\alpha<\varrho`$. Suppose $`X_0^{q^\alpha}=X_0^{q^\beta}`$ with $`\alpha<\beta<\varrho`$. Injectivity of Frobenius gives $`X_0^{q^{\beta-\alpha}}=X_0`$.

Let $`\mathcal S=\{n\in\mathbb N:X_0^{q^n}=X_0\}`$. It contains $`\varrho`$ and $`\beta-\alpha`$, and it is closed under addition. It is also closed under differences $`n'-n`$ with $`n\le n'`$, because $`(X_0^{q^{n'-n}})^{q^n}=X_0=X_0^{q^n}`$ and Frobenius is injective. By the Euclidean algorithm, $`\gcd(\beta-\alpha,\varrho)\in\mathcal S`$. This gcd divides $`3^{e'+1}`$ and is less than $`\varrho`$, so it divides $`3^{e'}`$, and $`3^{e'}\in\mathcal S`$.

Put $`Q=q^{3^{e'}}`$. Then $`X_0^{Q-1}=1`$. So the order $`Q^3-1`$ of $`\xi_0`$ divides $`\ell^u(Q-1)`$, that is, $`Q^2+Q+1\mid\ell^u`$, and $`Q^2+Q+1=\ell^{w'}`$ for some $`w'`$. Since $`9\mid q-1`$, we have $`Q\equiv1\pmod9`$, so $`Q^2+Q+1\equiv3\pmod9`$. Then $`3\mid\ell^{w'}`$ forces $`\ell=3`$, and $`9\nmid3^{w'}`$ forces $`w'=1`$, so $`Q^2+Q+1=3`$. This contradicts $`Q\ge2`$.

*Case 2: $`\varrho=1`$ and $`c_i=X-1`$.* Then $`\tilde c_i=X-a`$, whose only root in $`K`$ is $`a`$. Take $`e=1`$ and $`y=a`$. (i) is clear. (ii) holds since $`a\in\kappa`$, so $`a^q=a`$. (iii) is vacuous on $`\{0\}`$. (iv) is (3f).

**Step 5 (a tame element and a Frobenius).** Fix a valuation subring $`A`$ of $`\Omega`$ lying over $`w`$; it exists by Chevalley's extension theorem for valuations in the algebraic extension $`\Omega/E`$. By Claim 4, $`\omega`$ is injective. [The existence of tame exponents](grh_exists_is_tame_exponent.md), applied with $`K`$, $`T=\omega`$ and $`f=\varrho`$, gives $`s\in I_A`$ with [tame exponent](../definitions/grh_is_tame_exponent.md) $`1`$ at parameter $`\varrho!`$. The [labelling clause](../definitions/grh_is_labelled_at_2.md) of $`R`$ at $`(i,A)`$ then shows that

```math
F=\prod_{\xi\in\mathrm{roots}_K(\tilde c_i)}\bigl(X-\iota_\ell(\omega(\xi))\bigr)
```

annihilates $`R`$ at $`(A,s)`$. Here $`\omega^1(\xi)=\omega(\xi)`$ because $`\xi\ne0`$.

Let $`Z=\{\iota_\ell(\omega(\xi))\}`$ be the set of roots of $`F`$ and put $`y'=\iota_\ell(\omega(y))`$. The map $`\xi\mapsto\iota_\ell(\omega(\xi))`$ is injective and multiplicative on $`K^\times`$. So Step 4 gives, for every $`z\in Z`$:

- (i′) $`z^e=y'`$;
- (ii′) $`z^{q^\varrho}=z`$;
- (iii′) $`\alpha\mapsto(z^{q^\alpha})^{\ell^u}`$ is injective on $`\alpha<\varrho`$ for every $`u`$;

  and moreover

- (iv′) $`y'^x=1`$ implies $`y^x=1`$, hence $`M\mid j_0x`$.

Since $`z\ne0`$, (ii′) gives $`z^{q^\varrho-1}=1`$, so every $`z\in Z`$ has finite order and norm $`1`$.

By (3d) and the column's local conditions, $`R`$ is of finite type at $`A`$ and $`v_A(\ell)=1`$, so Claim 3 applies to $`(A,s,F)`$. Since $`\varrho\ge1`$, the characteristic polynomial of $`R(s)`$ has a root $`\zeta`$, and $`\zeta\in Z`$ by Claim 3(a). Claim 3(b) with $`p=X^{q^\varrho}-X`$ and with $`p=X^e-y'`$ (using (ii′) and (i′)) gives

```math
R(s)^{q^\varrho}=R(s),\qquad R(s)^e=y'\cdot1 .
```

By Claim 5 and (3b), (3d), there is $`\varphi`$ stabilizing $`A`$ with $`v_A(\varphi(x)-x^q)<1`$ on $`A`$ and $`\chi_\ell(\varphi)=q=g_l`$.

**Step 6 (condition 4).** By Step 2 at $`(w,A)`$ (recall $`w\in\mathcal T'`$), there is $`N`$ with $`v_A(N)=1`$ and $`R(x)^N=1`$ for all $`x\in I_A`$. Finite type gives an identity neighbourhood on whose intersection with $`I_A`$ the map $`R`$ is trivial. So [the structure of tame inertia](grh_tame_inertia.md), applied to $`f=R`$, $`n=N`$, $`q`$ and $`\varphi`$, gives $`R(\varphi s\varphi^{-1})=R(s)^q`$.

Let $`K_0`$ be the Galois closure of $`\mathbb Q_\ell(\zeta)`$ in $`\overline{\mathbb Q}_\ell`$, a finite Galois extension, and let $`O_0=\{x\in K_0:\|x\|\le1\}`$. Then $`O_0`$ is a coefficient ring containing $`\zeta`$, because $`\|\zeta\|=1`$. Let $`O\supseteq O_0`$ be a coefficient ring and $`u`$ an integral form of $`R`$ over $`O`$. Apply Claim 6 with $`G=\mathrm{Gal}(\Omega/E)`$, $`R'=R`$, $`\gamma=s`$, $`\psi=\varphi^{-1}`$, $`q`$, and $`\zeta`$. Its hypotheses hold:

- (a) $`R(s)^q=R(\varphi s\varphi^{-1})=R(\psi^{-1}s\psi)`$.
- (b) $`R(s^{q^\varrho})=R(s)`$ by Step 5.
- (c) $`\zeta\in O`$ is a root of the characteristic polynomial of $`R(s)`$. For $`\alpha\ne\beta`$ below $`\varrho`$, (iii′) gives $`(\zeta^{q^\alpha})^{\ell^u}\ne(\zeta^{q^\beta})^{\ell^u}`$ for all $`u`$, so Claim 2 gives $`\|\zeta^{q^\alpha}-\zeta^{q^\beta}\|=1`$.

Hence the $`O`$-span of the range of $`u`$ is $`\mathrm{Mat}_r(O)`$, and $`u(\varphi^\varrho)=u(\psi^{-\varrho})=\alpha\cdot1`$ with $`\alpha\in O`$. Moreover $`\chi_\ell(\varphi^\varrho)=q^\varrho=g_l^\varrho`$. This holds for every $`O\supseteq O_0`$, which is condition 4 with $`g=\varphi^\varrho`$ and $`i=l`$.

**Step 7 (condition 5).** Take $`\gamma'=s^e\in I_A`$. Since $`w\in\mathcal T'`$, $`\gamma'`$ lies in the union of the inertia groups above $`\mathcal T'`$, and $`R(\gamma')=y'\cdot1`$ by Step 5. Let $`\alpha\in\mathbb N`$ and $`1\le b\le4\varrho+2`$. By (i′), $`((y')^{\ell^\alpha})^b=\zeta^{e\ell^\alpha b}`$.

We apply Claim 2 to $`x=\zeta`$ with exponents $`e\ell^\alpha b`$ and $`0`$. Suppose that $`(\zeta^{e\ell^\alpha b})^{\ell^c}=1`$ for some $`c`$. Then $`y'^{\ell^{\alpha+c}b}=1`$, so $`M\mid j_0\ell^{\alpha+c}b`$ by (iv′), and $`p^{s_D+6}\mid j_0b\,\ell^{\alpha+c}`$ by (3g). Since $`p\ne\ell`$ are primes, $`p^{s_D+6}\mid j_0b`$. As $`j_0b\ge1`$, this gives $`2^{s_D}\le p^{s_D+6}\le j_0b\le m_D(4r_D+2)`$, using $`j_0\le m_D`$ and $`\varrho\le r_D`$ (aptness condition 4).

On the other hand, the data give $`m_D=2^{e''+1}`$ and $`s_D=22(e''+1)`$, so $`2^{s_D}=m_D^{22}`$. With $`x`$ the scale of $`D`$, they also give $`m_D\ge\exp((\log x)/2)`$ and $`r_D\le3\exp(5\log x)\le3m_D^{10}`$. Hence

```math
m_D(4r_D+2)\le m_D(12m_D^{10}+2)\le14m_D^{11}< m_D^{22}=2^{s_D},
```

because $`m_D^{11}\ge2^{11}>14`$. This is a contradiction. So $`(\zeta^{e\ell^\alpha b})^{\ell^c}\ne(\zeta^0)^{\ell^c}`$ for all $`c`$, and Claim 2 gives

```math
\bigl\|((y')^{\ell^\alpha})^b-1\bigr\|=\|\zeta^{e\ell^\alpha b}-\zeta^0\|=1 .
```

This is condition 5 with $`\gamma'`$ and $`y'`$.

Steps 1, 2, 6 and 7 establish the five row conditions, so $`R`$ satisfies the row conditions for $`k`$ and $`J`$. $`\blacksquare`$

## Formalization

```lean
lemma IsLabelledColumn.isRow (hc : IsApt O c ϑ) {R k J} (h :
  IsLabelledColumn (m := r) O k J (twistedLabel O c) ∅ R)
  (hJ : IsRowType D (card r) k J) : IsRow D k J R :=
```
