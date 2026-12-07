---
type: lemma
title: "Boundedly many tied primes form a pencil that shortens the Selmer groups of balanced representations"
status: draft
source:
  kind: note
depends_on: [grh_selmer_module_mono, grh_exists_conj_side_detects, grh_finite_unramified_cocycles, grh_is_split_of_q_prime, grh_exists_is_anticyclotomic_at, grh_length_le_of_unseen_class, lib_length_additive_submodule_quotient, lib_submodule_free_module_pid]
uses_definitions: [grh_the_prime, grh_unram_cm_field, grh_selmer_module, grh_obeying, grh_id_or_conj_inv, grh_conj_gal_2, grh_is_auxiliary, grh_is_from_u1, grh_tame_generator]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_isPencil"
  module: "New.Selmer.TwistTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/TwistTheorem.lean"
  lines: "31-100"
---

## Statement

Let $`\ell`$ be [the fixed prime](../definitions/grh_the_prime.md) and let $`E`$ be a [CM number field embedded](../definitions/grh_unram_cm_field.md) in $`\Omega`$ and containing a primitive $`5040`$th root of unity; put $`G=\mathrm{Gal}(\Omega/E)`$ and let $`L_\ell`$ be the set of finite places of $`E`$ dividing $`\ell`$. For a valuation subring $`A`$ of $`\Omega`$ write $`I_A\subseteq G`$ for its inertia group and $`v_A`$ for its multiplicative valuation. For a finite set $`X`$ of finite places write $`\overline X`$ for the set of complex conjugates of its elements, and $`q_v`$ for the absolute norm of a finite place $`v`$. For $`g\in G`$ and a Boolean $`b`$ write $`g^{[b]}`$ for the [identity-or-conjugate-inverse](../definitions/grh_id_or_conj_inv.md) of $`g`$: $`g^{[\mathrm{true}]}=g`$ and $`g^{[\mathrm{false}]}=(g^{\mathsf c})^{-1}`$, with $`g^{\mathsf c}`$ the [conjugate](../definitions/grh_conj_gal_2.md).

**Auxiliary prime data.** For $`q\in\mathbb N`$, an *auxiliary prime datum of modulus $`q`$&#8203;* is a quadruple $`l=(A_l,\gamma_l,\varphi_l,h_l)`$ of a valuation subring $`A_l`$ of $`\Omega`$, elements $`\gamma_l,\varphi_l\in G`$ and a group homomorphism $`h_l\colon G\to\mathbb Z/q\mathbb Z`$. For a set $`T`$ of finite places and a finite place $`P`$, the datum $`l`$ is *anticyclotomic at $`P`$ for $`T`$&#8203;* if:

- (a) $`h_l`$ [comes](../definitions/grh_is_from_u1.md) from $`U(1)`$ relative to $`(T,\{P\})`$ (with target $`(\mathbb Z/q\mathbb Z,+)`$, whose identity is the class of $`0`$);
- (b) $`q_P\equiv1\pmod q`$;
- (c) $`A_l`$ lies over $`P`$: for every $`x\in\mathcal O_E`$, $`v_{A_l}(x)<1`$ if and only if $`x\in P`$;
- (d) $`\varphi_l`$ is a Frobenius at $`A_l`$: $`\varphi_l`$ stabilizes $`A_l`$ and $`v_{A_l}(\varphi_l(x)-x^{q_P})<1`$ for every $`x\in\Omega`$ with $`v_{A_l}(x)\le1`$;
- (e) $`P\notin T`$;
- (f) $`\gamma_l\in I_{A_l}`$, $`h_l(\gamma_l)=1\in\mathbb Z/q\mathbb Z`$, and $`\gamma_l`$ is the [chosen tame inertia generator](../definitions/grh_tame_generator.md) $`\tau_{A_l}`$ of $`A_l`$ over $`P`$.

**Pencils.** Let $`O`$ be a commutative ring, $`\iota`$ an index set, $`N\in\mathbb N`$, $`U=(U_i)_{i\in\iota}`$ a family of predicates on $`G`$, $`W\subseteq G`$, $`S_0`$ a finite set of finite places, $`P_0`$ a finite place, $`J`$ a finite set of finite places, and $`x`$ a map assigning to every finite place $`v`$ a pair $`x(v)=(l_v,t_v)`$ with $`l_v=(A_v,\gamma_v,\varphi_v,h_v)`$ an auxiliary prime datum of modulus $`\ell^N`$ and $`t_v=(t_{v,i})_{i\in\iota}\in O^\iota`$. We say that $`(P_0,J,x)`$ is a *pencil for $`(S_0,U,W,N)`$&#8203;* if:

1. $`J`$ is [auxiliary](../definitions/grh_is_auxiliary.md) for $`S_0`$;
2. $`P_0\in J`$;
3. for every $`v\in J`$, $`l_v`$ is anticyclotomic at $`v`$ for $`L_\ell`$;
4. for every $`v\in J`$ with $`v\ne P_0`$ and every $`w\in J`$, $`h_w(\varphi_v)=1`$ if $`w=P_0`$ and $`h_w(\varphi_v)=0`$ otherwise;
5. $`\varphi_{P_0}\in W`$;
6. for every $`v\in J`$, every $`i\in\iota`$ with $`t_{v,i}\ne0`$ and every Boolean $`b`$, $`U_i\bigl(\varphi_v^{[b]}\bigr)`$ holds.

**Ties.** For a finite index set $`n`$, a finite set $`J`$ of finite places, a map $`x`$ as above and $`i\in\iota`$, the *tie relations* $`\mathrm{Tie}_i(J,x)`$ are the finitely supported functions $`G\to\mathrm{Mat}_n(O)`$
```math
\delta_{\gamma_v^{[b]}}\cdot 1-\delta_{\varphi_v^{[b]}}\cdot(t_{v,i}\cdot1)\qquad(v\in J,\ b\in\{\mathrm{true},\mathrm{false}\}),
```
where $`\delta_g\cdot A`$ is the function with value $`A`$ at $`g`$ and $`0`$ elsewhere. A function $`c`$ [obeys](../definitions/grh_obeying.md) such a relation exactly when $`c(\gamma_v^{[b]})=t_{v,i}\,c(\varphi_v^{[b]})`$.

**Claim.** Let $`\iota`$ be a finite set, $`(n_i)_{i\in\iota}`$ finite index sets, $`S\subseteq S_0`$ finite sets of finite places of $`E`$, and let $`z\in G`$ lie in $`I_A`$ for some valuation subring $`A`$ of $`\Omega`$ lying over a place of $`S_0\setminus L_\ell`$. Let $`M\in\mathbb N`$, $`\gamma_i\in G`$ and $`\beta_i\in\mathbb N\cup\{\infty\}`$ for $`i\in\iota`$. Let $`O`$ be a commutative ring that is a $`\mathbb Z_\ell`$-algebra, a discrete valuation ring of characteristic $`0`$, free of finite rank as a $`\mathbb Z_\ell`$-module, and such that $`O/\mathfrak a`$ is finite for every nonzero ideal $`\mathfrak a`$. For each $`i`$ let $`\rho_i\colon G\to\mathrm{Mat}_{n_i}(O)`$ be a monoid homomorphism and $`\mathcal L_i`$ a set of finitely supported functions $`G\to\mathrm{Mat}_{n_i}(O)`$, such that $`\rho_i`$ is balanced for $`S`$ up to $`\beta_i`$, with relations $`\mathcal L_i`$, element $`\gamma_i`$ and exponent $`M`$, in the sense of the seven conditions in the statement of [balanced integral forms of rows](grh_is_row_eventually_is_balanced.md) (read for this ring $`O`$, with $`f`$ the number of infinite places of $`E`$). Let $`W`$ be a neighbourhood of $`z`$ in $`G`$ and let $`a\in O`$ divide $`\ell^M`$. Put $`U_i(g)`$ to mean that $`\rho_i(g)\equiv1\pmod{\ell^MO}`$, that is, the image of $`\rho_i(g)`$ in $`\mathrm{Mat}_{n_i}(O/\ell^MO)`$ is the identity.

Then there is $`J_0\in\mathbb N`$ such that for every $`N\in\mathbb N`$ there are $`P_0`$, $`J`$ and $`x`$ with $`(P_0,J,x)`$ a pencil for $`(S_0,U,W,N)`$, $`|J|\le J_0`$, and, for every $`i\in\iota`$,
```math
\mathrm{length}_O\mathrm{Sel}\Bigl(\rho_i,\ S\cup J\cup\overline J,\ \mathcal L_i\cup\mathrm{Tie}_i(J,x)\cup\{\delta_{\gamma_i}\cdot1\},\ O/aO\Bigr)\le\beta_i,
```
where $`\mathrm{Sel}`$ is the [Selmer module](../definitions/grh_selmer_module.md) and $`\mathrm{length}_O`$ is the length of $`O`$-modules in $`\mathbb N\cup\{\infty\}`$.

## Proof

**Notation.** Let $`\mathfrak m`$ be the maximal ideal of the discrete valuation ring $`O`$, $`\varpi`$ a uniformizer (so $`\mathfrak m=\varpi O`$), $`\mathbb F=O/\mathfrak m`$ the residue field, $`s\mapsto\bar s`$ the residue map, and $`\mathrm{ord}\colon O\to\mathbb N\cup\{\infty\}`$ the normalized valuation. Every nonzero $`k\in O`$ is $`k=w\varpi^{\mathrm{ord}k}`$ with $`w`$ a unit. For $`k\in O`$ put $`B_k=O/kO`$. For $`j\in\iota`$, a finite set $`T`$ of finite places, a finite set $`J'`$ of finite places and a map $`x'`$ as in the statement, put
```math
R_j(J',x')=\mathcal L_j\cup\mathrm{Tie}_j(J',x')\cup\{\delta_{\gamma_j}\cdot1\},\qquad X^j_k(T;J',x')=\mathrm{Sel}\bigl(\rho_j,\ S\cup T\cup\overline T,\ R_j(J',x'),\ B_k\bigr),
```
and $`g^j_k(J',x')=\mathrm{length}_OX^j_k(J';J',x')\in\mathbb N\cup\{\infty\}`$. The module in the claim is $`X^i_a(J;J,x)`$. For $`g\in G`$, $`j\in\iota`$ and $`k\in O`$ let $`\Phi^{j,k}_g`$ be the $`O`$-linear map from the module of functions $`G\to B_k^{n_j}`$ to the module $`B_k^{\{\mathrm{true},\mathrm{false}\}\times n_j}`$ given by $`\Phi^{j,k}_g(c)(b,e)=c(g^{[b]})_e`$; we drop $`j,k`$ from the notation when they are clear. For a pencil we write $`x'(v)=(l'_v,t'_v)`$ and $`l'_v=(A'_v,\gamma'_v,\varphi'_v,h'_v)`$.

**Standard facts on length.** We use [additivity of length](../library/eisenbud_commutative_algebra/assets/lib_length_additive_submodule_quotient.md): for a submodule $`N\subseteq M`$, $`\mathrm{length}M=\mathrm{length}N+\mathrm{length}M/N`$, and isomorphic modules have equal length. Consequences used below:

- (L1) $`N\subseteq M`$ implies $`\mathrm{length}N\le\mathrm{length}M`$.
- (L2) For an $`O`$-linear map $`f`$ and a submodule $`Z`$ of its domain, $`Z/(Z\cap\ker f)\cong f(Z)`$ by the first isomorphism theorem, so $`\mathrm{length}Z=\mathrm{length}f(Z)+\mathrm{length}(Z\cap\ker f)`$.
- (L3) For a finite set $`m`$ and a module $`D`$, $`\mathrm{length}D^m=|m|\mathrm{length}D`$, by induction on $`|m|`$ using, in the induction step, the submodule $`D^{m'}\times 0`$ with quotient $`D`$, where $`m'=m\setminus\{u\}`$ for a chosen $`u\in m`$.
- (L4) A finite module $`D`$ has finite length: along a strictly increasing chain of submodules the cardinalities strictly increase and are at most $`|D|`$, so every chain has at most $`|D|`$ steps. A nonzero module has length at least $`1`$, because of the chain $`0\subsetneq D`$.

For $`k\ne0`$ the ring $`B_k`$ is finite (by the hypothesis on $`O`$), hence of finite length. If moreover $`k\mid\ell^M`$, then $`\ell^M\cdot b=0`$ for every $`b\in B_k`$, because $`\ell^MO\subseteq kO`$. Note also that $`\ell^M\ne0`$ in $`O`$, since $`O`$ has characteristic $`0`$; hence $`a\ne0`$.

**Claim 1 (removing ramification at pencil primes).** Let $`(P_0,J',x')`$ be a pencil for $`(S_0,U,W,N)`$, let $`T`$ be a set of finite places, $`k\in O`$ with $`k\mid\ell^M`$, $`j\in\iota`$, and let $`K\subseteq R`$ be sets of relations. If $`c\in\mathrm{Sel}(\rho_j,S\cup J'\cup\overline{J'},R,B_k)`$ and $`c(\gamma'^{[b]}_w)=0`$ for every $`w\in J'\setminus T`$ and both Booleans $`b`$, then $`c\in\mathrm{Sel}(\rho_j,S\cup T\cup\overline T,K,B_k)`$.

*Proof.* By [the transfer of Selmer membership](grh_selmer_module_mono.md) (with $`K\subseteq R`$), it suffices to show that $`c`$ vanishes on $`I_{A''}`$ for every valuation subring $`A''`$ over every place $`v\in(S\cup J'\cup\overline{J'})\setminus(S\cup T\cup\overline T)`$. Fix such $`v`$. Then $`v\notin S`$ and $`v\in J'\cup\overline{J'}`$, so $`v=w`$ or $`v=\overline w`$ for some $`w\in J'`$. In both cases $`w\notin T`$: if $`v=w`$ this is $`v\notin T`$, and if $`v=\overline w`$ with $`w\in T`$ we would get $`v\in\overline T`$. So $`w\in J'\setminus T`$. By pencil condition 3, $`l'_w`$ is anticyclotomic at $`w`$ for $`L_\ell`$: by (c) $`A'_w`$ lies over $`w`$; by (e) $`w\notin L_\ell`$, that is, $`w`$ does not contain $`\ell`$; by (f) $`\gamma'_w`$ is the [chosen tame inertia generator](../definitions/grh_tame_generator.md) $`\tau_{A'_w}`$. Since $`v\notin S`$, condition 2 of balancedness of $`\rho_j`$ gives $`\rho_j(g)=1`$ for every $`g`$ in inertia above $`v`$. Finally $`\ell^M`$ kills $`B_k`$. These are the hypotheses of [detection by tame inertia](grh_exists_conj_side_detects.md) with base place $`w`$, valuation subring $`A'_w`$, generator $`\gamma'_w`$, coefficient module $`B_k`$ and target place $`v`$. It yields a Boolean $`b`$ such that every element of any Selmer module of $`\rho_j`$ with coefficients $`B_k`$ that vanishes at $`\gamma'^{[b]}_w`$ vanishes on inertia above $`v`$. Our $`c`$ is such an element and vanishes at $`\gamma'^{[b]}_w`$ by hypothesis. $`\square`$

**Claim 2 (finiteness).** For $`k\ne0`$ with $`k\mid\ell^M`$, $`j\in\iota`$, a finite set $`T`$ and any set $`R`$ of relations, the module $`\mathrm{Sel}(\rho_j,S\cup T\cup\overline T,R,B_k)`$ is finite, hence of finite length by (L4).

*Proof.* The module $`V=B_k^{n_j}`$ is finite; give it the discrete topology and let $`G`$ act by $`g\cdot v=\rho_j(g)v`$. This is an $`O`$-linear action, since $`\rho_j`$ is a monoid homomorphism. It is continuous. Indeed, if $`\rho_j(g)\equiv\rho_j(g')\pmod{\ell^MO}`$ then $`\rho_j(g)v=\rho_j(g')v`$, because $`\ell^MO`$ annihilates $`B_k`$; by condition 1 of balancedness, $`g\mapsto\rho_j(g)\bmod\ell^MO`$ is locally constant, so each map $`g\mapsto g\cdot v`$ is locally constant, and $`G\times V\to V`$ is continuous since $`V`$ is discrete. Every element of the Selmer module is locally constant, hence continuous, satisfies the cocycle identity, and vanishes on inertia at every place outside the finite set $`S\cup T\cup\overline T`$. By [finiteness of unramified cocycles](grh_finite_unramified_cocycles.md) there are only finitely many such maps. $`\square`$

**Claim 3 (dividing by $`\varpi`$).** Let $`a'\ne0`$, $`j\in\iota`$, and let $`R`$ be a set of relations and $`\Sigma`$ a set of places. Put $`Y'=\mathrm{Sel}(\rho_j,\Sigma,R,B_{a'})`$ and $`Y=\mathrm{Sel}(\rho_j,\Sigma,R,B_{\varpi a'})`$. If no $`y\in Y`$ has an entry $`y(g)_e`$ that is a unit of $`B_{\varpi a'}`$, then $`\mathrm{length}Y\le\mathrm{length}Y'`$.

*Proof.* The map $`\mu\colon B_{a'}\to B_{\varpi a'}`$, $`[r]\mapsto[\varpi r]`$, is well defined and $`O`$-linear. It is injective: $`\varpi r\in\varpi a'O`$ implies $`r\in a'O`$, since $`O`$ is a domain. Let $`\mu_*`$ apply $`\mu`$ to every value and entry of a function $`G\to B_{a'}^{n_j}`$. It is $`O`$-linear and injective, and $`\mu_*(Ac)=A\mu_*(c)`$ pointwise for matrices $`A`$ over $`O`$. Let $`y\in Y`$. For $`g\in G`$ and $`e\in n_j`$ pick $`r\in O`$ with $`[r]=y(g)_e`$. If $`r\notin\mathfrak m`$, then $`r`$ is a unit of $`O`$ and $`y(g)_e`$ a unit of $`B_{\varpi a'}`$, which is excluded. So $`r=\varpi s`$ with $`s\in O`$; set $`c(g)_e=[s]\in B_{a'}`$. Then $`\mu_*(c)=y`$. The Selmer module is cut out by locally constancy and by relations $`\sum_\gamma f(\gamma)c(\gamma)=0`$: the cocycle relations, the relations $`\delta_g\cdot1`$ for $`g`$ in inertia outside $`\Sigma`$, and those of $`R`$. For each such $`f`$, $`\mu(\sum_\gamma f(\gamma)c(\gamma))=\sum_\gamma f(\gamma)y(\gamma)=0`$, so $`\sum_\gamma f(\gamma)c(\gamma)=0`$ by injectivity. On a neighbourhood where $`y`$ is constant, $`c=\mu_*^{-1}(y)`$ is constant too. Hence $`c\in Y'`$, and $`Y\subseteq\mu_*(Y')\cong Y'`$. Now (L1) gives the claim. $`\square`$

**Claim 4 (tilting).** Let $`k\ne0`$, $`m`$ a finite set, $`D`$ an $`O`$-module, $`\Phi_0,\Phi_1\colon D\to B_k^m`$ $`O`$-linear maps, and $`Y\subseteq D`$ a submodule. There is a set $`\Lambda\subseteq\mathbb F`$ with $`|\Lambda|\le|m|`$ such that for every $`s\in O`$ with $`\bar s\notin\Lambda`$,
```math
\mathrm{length}\bigl(Y\cap\ker(s\Phi_0-\Phi_1)\bigr)\le\mathrm{length}\bigl(Y\cap\ker\Phi_0\cap\Phi_1^{-1}(\Phi_0(Y))\bigr).
```

*Proof.* Let $`Z=\sum_{s\in O}\bigl(Y\cap\ker(s\Phi_0-\Phi_1)\bigr)\subseteq Y`$.

(a) $`\Phi_1(Z)\subseteq\Phi_0(Z)`$. Take $`y\in Y\cap\ker(s\Phi_0-\Phi_1)`$. Then $`sy`$ lies in the same submodule, hence in $`Z`$, and $`\Phi_1(y)=s\Phi_0(y)=\Phi_0(sy)`$. These $`y`$ generate $`Z`$, and $`\Phi_0(Z)`$ is a submodule.

Let $`\pi\colon O^m\to B_k^m`$ be reduction and $`Q=\pi^{-1}(\Phi_0(Z))\subseteq O^m`$. Since $`O`$ is a principal ideal domain, $`Q`$ is [free of rank](../library/lang_algebra/assets/lib_submodule_free_module_pid.md) $`r\le|m|`$; fix a basis $`e_1,\dots,e_r`$. For each $`p`$ choose $`z_p\in Z`$ with $`\Phi_0(z_p)=\pi(e_p)`$, and define $`\sigma\colon Q\to Z`$ by $`\sigma(e_p)=z_p`$. Then $`\Phi_0\circ\sigma=\pi|_Q`$, since both are linear and agree on the basis. Because $`\pi`$ is surjective, $`\pi(Q)=\Phi_0(Z)`$. By (a), $`\Phi_1(z_p)\in\Phi_0(Z)`$, so we can choose $`q_p\in Q`$ with $`\pi(q_p)=\Phi_1(z_p)`$. Define $`\psi\colon Q\to Q`$ by $`\psi(e_p)=q_p`$; then $`\pi\circ\psi=\Phi_1\circ\sigma`$. Let $`\chi(X)=\det(X\cdot1-[\psi])\in O[X]`$, where $`[\psi]`$ is the matrix of $`\psi`$ in the basis. It is monic of degree $`r`$, so its reduction $`\bar\chi\in\mathbb F[X]`$ is monic of degree $`r`$ and has at most $`r`$ roots. Let $`\Lambda`$ be its set of roots; then $`|\Lambda|\le r\le|m|`$.

Let $`s\in O`$ with $`\bar s\notin\Lambda`$. The residue of $`\chi(s)=\det(s\cdot1-[\psi])`$ is $`\bar\chi(\bar s)\ne0`$, so $`\chi(s)\notin\mathfrak m`$ is a unit of the local ring $`O`$. The adjugate identity $`\mathrm{adj}(N)N=N\mathrm{adj}(N)=\det(N)\cdot1`$ then shows that $`s-\psi`$ is bijective on $`Q`$.

(b) $`\Phi_0(Z)\subseteq(s\Phi_0-\Phi_1)(Z)`$. Let $`w\in\Phi_0(Z)=\pi(Q)`$, say $`w=\pi(q)`$, and put $`q'=(s-\psi)^{-1}(q)`$. Then $`\sigma(q')\in Z`$ and
```math
(s\Phi_0-\Phi_1)(\sigma(q'))=s\pi(q')-\pi(\psi(q'))=\pi\bigl((s-\psi)q'\bigr)=\pi(q)=w.
```

(c) $`Z\cap\ker\Phi_0\subseteq Y\cap\ker\Phi_0\cap\Phi_1^{-1}(\Phi_0(Y))`$, because $`Z\subseteq Y`$ and, by (a), $`\Phi_1(Z)\subseteq\Phi_0(Z)\subseteq\Phi_0(Y)`$.

Write $`\Psi=s\Phi_0-\Phi_1`$ and put $`\Theta=Y\cap\ker\Phi_0\cap\Phi_1^{-1}(\Phi_0(Y))`$. By (L2) twice, then (b), (c) and (L1),
```math
\mathrm{length}(Z\cap\ker\Psi)+\mathrm{length}\Psi(Z)=\mathrm{length}Z=\mathrm{length}\Phi_0(Z)+\mathrm{length}(Z\cap\ker\Phi_0)\le\mathrm{length}\Psi(Z)+\mathrm{length}\Theta.
```
Since $`\Psi(Z)\subseteq B_k^m`$ and $`B_k^m`$ is finite, $`\mathrm{length}\Psi(Z)`$ is finite by (L4) and (L1), and can be cancelled. So $`\mathrm{length}(Z\cap\ker\Psi)\le\mathrm{length}\Theta`$. Finally $`Y\cap\ker\Psi\subseteq Z\cap\ker\Psi`$ by the definition of $`Z`$, and (L1) concludes. $`\square`$

**Induction.** Since $`a\ne0`$, we prove the claim for all $`a`$ dividing $`\ell^M`$ by induction on $`\mathrm{ord}a`$.

*Base case: $`\mathrm{ord}a=0`$, so $`a`$ is a unit.* Put $`J_0=1`$ and let $`N\in\mathbb N`$. We have $`z\in I(S_0\setminus L_\ell)`$, and the conjugation closure of the empty set is empty, so $`z`$ lies in the normal closure of $`I(S_0\setminus(\emptyset\cup L_\ell))`$. Apply [the existence of anticyclotomic data at a new prime](grh_exists_is_anticyclotomic_at.md) with this $`N`$, the empty set in place of $`S`$, $`R=S_0`$, $`z`$ and $`W`$. It yields a place $`P_0`$ with $`P_0\notin S_0`$, $`\overline{P_0}\notin S_0`$ and $`q_{P_0}`$ prime, and a datum $`l`$ of modulus $`\ell^N`$ with $`\varphi_l\in W`$ that is anticyclotomic at $`P_0`$ for every $`T\subseteq L_\ell`$, in particular for $`T=L_\ell`$. Let $`J=\{P_0\}`$ and $`x(v)=(l,0)`$ for all $`v`$. We check the pencil conditions.

1. $`J`$ is auxiliary for $`S_0`$: we have $`P_0\notin S_0`$, $`q_{P_0}`$ is prime, and $`\overline{P_0}\notin S_0`$. Also $`\overline{P_0}\ne P_0`$ by [split places of prime norm](grh_is_split_of_q_prime.md), so $`\overline{P_0}\notin J`$.
2. $`P_0\in J`$.
3. $`l`$ is anticyclotomic at $`P_0`$ for $`L_\ell`$.
4. This condition is vacuous, since $`J`$ has no element $`v\ne P_0`$.
5. $`\varphi_{P_0}=\varphi_l\in W`$.
6. This condition is vacuous, since all slopes are $`0`$.

So $`|J|=1\le J_0`$. Since $`a`$ is a unit, $`B_a=0`$, so every module of functions $`G\to B_a^{n_i}`$ is zero and its length is $`0\le\beta_i`$.

*Inductive step: $`\mathrm{ord}a\ge1`$.* Write $`a=\varpi a'`$ with $`a'\in O`$ and $`\mathrm{ord}a'=\mathrm{ord}a-1`$. Then $`a'\mid a\mid\ell^M`$, $`a'\ne0`$, and the induction hypothesis for $`a'`$ gives $`J_1\in\mathbb N`$ such that for every $`N`$ there are $`P_0,J,x`$ with $`(P_0,J,x)`$ a pencil for $`(S_0,U,W,N)`$, $`|J|\le J_1`$ and $`g^j_{a'}(J,x)\le\beta_j`$ for all $`j`$. For $`j\in\iota`$ let $`\lambda_j=\mathrm{length}\mathrm{Sel}(\rho_j,S,\emptyset,B_a)`$, which is finite by Claim 2 with $`T=\emptyset`$, and let $`\lambda=\mathrm{length}B_a<\infty`$. Put
```math
J_0=J_1+\sum_{j\in\iota}\bigl(2J_1|n_j|\lambda+\lambda_j\bigr)\in\mathbb N,
```
a finite sum because $`\iota`$ is finite, and independent of $`N`$.

Fix $`N`$, and let $`P_0,J,x`$ be given by the induction hypothesis for $`N`$. Let $`\mathcal S`$ be the set of pairs $`(J',x')`$ such that $`(P_0,J',x')`$ is a pencil for $`(S_0,U,W,N)`$, $`g^j_{a'}(J',x')\le\beta_j`$ for all $`j`$, and $`|J'|+\sum_jg^j_a(J',x')\le J_0`$.

*$`\mathcal S`$ is nonempty: $`(J,x)\in\mathcal S`$.* Only the last condition needs proof. Fix $`j`$ and let $`\mathcal X=X^j_a(J;J,x)`$. Let $`E_J`$ be the $`O`$-linear map $`c\mapsto(\Phi_{\gamma_v}(c))_{v\in J}`$ into $`\bigl(B_a^{\{\mathrm{true},\mathrm{false}\}\times n_j}\bigr)^J`$. By Claim 1 with $`T=\emptyset`$, $`R=R_j(J,x)`$ and $`K=\emptyset`$, we get $`\mathcal X\cap\ker E_J\subseteq\mathrm{Sel}(\rho_j,S,\emptyset,B_a)`$. By (L2), (L1) and (L3),
```math
g^j_a(J,x)=\mathrm{length}E_J(\mathcal X)+\mathrm{length}(\mathcal X\cap\ker E_J)\le2|J||n_j|\lambda+\lambda_j\le2J_1|n_j|\lambda+\lambda_j.
```
Summing over $`j`$ and adding $`|J|\le J_1`$ gives at most $`J_0`$.

For $`(J',x')\in\mathcal S`$ the sum $`\sum_jg^j_a(J',x')`$ is a natural number at most $`J_0`$. Choose $`(J,x)\in\mathcal S`$ (renaming) for which this sum is minimal. Then $`(P_0,J,x)`$ is a pencil for $`(S_0,U,W,N)`$ and $`|J|\le J_0`$. It remains to show $`g^i_a(J,x)\le\beta_i`$ for each $`i\in\iota`$. Fix $`i`$.

*Case 1: no element of $`X^i_a(J;J,x)`$ has an entry that is a unit of $`B_a`$.* By Claim 3 (with $`\Sigma=S\cup J\cup\overline J`$ and $`R=R_i(J,x)`$), $`g^i_a(J,x)\le g^i_{a'}(J,x)\le\beta_i`$.

*Case 2: some element of $`X^i_a(J;J,x)`$ has a unit entry.* We apply [the bound for tied Selmer modules no new prime shortens](grh_length_le_of_unseen_class.md) to the pencil $`(P_0,J,x)`$ for $`(S_0,U,W,N)`$, the representation $`\rho_i`$, the index $`i`$, the data $`S,\mathcal L_i,\gamma_i,\beta_i`$, and the element $`a`$. Its hypotheses hold: $`\rho_i`$ is balanced; $`U_i(g)`$ means $`\rho_i(g)\equiv1\pmod{\ell^MO}`$ by definition; $`S\subseteq S_0`$; $`a\ne0`$ divides $`\ell^M`$. Its module $`X(T)`$ is our $`X^i_a(T;J,x)`$, and its hypothesis 1 is the case assumption. It remains to verify its hypothesis 2. Then it gives $`g^i_a(J,x)=\mathrm{length}X^i_a(J;J,x)\le\beta_i`$.

So let $`P\notin J`$ and let $`l`$ be an auxiliary prime datum of modulus $`\ell^N`$ such that $`(P_0,J\cup\{P\},x_t)`$ is a pencil for every $`t\in O`$, where $`x_t`$ agrees with $`x`$ away from $`P`$ and $`x_t(P)=(l,te_i)`$. For $`k\in\{a',a\}`$ put $`Y^j_k=X^j_k(J\cup\{P\};J,x)`$, write $`\Phi_0=\Phi^{j,k}_{\gamma_l}`$ and $`\Phi_1=\Phi^{j,k}_{\varphi_l}`$, let $`C_k=\Phi_1^{-1}(\Phi_0(Y^i_k))`$ (for $`j=i`$), and let $`\varepsilon_k=\mathrm{length}\bigl(X^i_k(J;J,x)/(X^i_k(J;J,x)\cap C_k)\bigr)`$. We must show $`X^i_a(J;J,x)\subseteq C_a`$. Suppose not. Then the quotient defining $`\varepsilon_a`$ is nonzero, so $`\varepsilon_a\ge1`$ by (L4).

*Choice of a slope.* For $`k\in\{a',a\}`$, Claim 4 with $`m=\{\mathrm{true},\mathrm{false}\}\times n_i`$, $`D`$ the functions $`G\to B_k^{n_i}`$, $`\Phi_0,\Phi_1`$ (for $`j=i`$) and $`Y=Y^i_k`$ gives a set $`\Lambda_k\subseteq\mathbb F`$ with $`|\Lambda_k|\le2|n_i|`$. The set $`\{0\}\cup\Lambda_{a'}\cup\Lambda_a`$ has at most $`4|n_i|+1`$ elements. By condition 5 of balancedness of $`\rho_i`$, $`|\mathbb F|>4|n_i|+2`$, so some element of $`\mathbb F`$ lies outside it; lift it to $`t\in O`$. Then $`\bar t\ne0`$, so $`t`$ is a unit of $`O`$, and $`\bar t\notin\Lambda_{a'}\cup\Lambda_a`$. Put $`x^\ast=x_{t^{-1}}`$ and $`J^\ast=J\cup\{P\}`$. By hypothesis $`(P_0,J^\ast,x^\ast)`$ is a pencil for $`(S_0,U,W,N)`$. The slope of $`x^\ast`$ at $`P`$ in row $`j`$ is $`\theta_j=t^{-1}`$ if $`j=i`$ and $`\theta_j=0`$ otherwise.

*Claim 5.* For all $`j`$ and $`k\in\{a',a\}`$, $`X^j_k(J^\ast;J^\ast,x^\ast)\subseteq Y^j_k\cap\ker(\Phi_0-\theta_j\Phi_1)`$. Indeed, both modules have ramification set $`S\cup J^\ast\cup\overline{J^\ast}`$. Since $`P\notin J`$, $`x^\ast`$ agrees with $`x`$ on $`J`$, so $`\mathrm{Tie}_j(J^\ast,x^\ast)`$ is $`\mathrm{Tie}_j(J,x)`$ together with the two relations $`\delta_{\gamma_l^{[b]}}\cdot1-\delta_{\varphi_l^{[b]}}\cdot(\theta_j\cdot1)`$. Hence $`R_j(J^\ast,x^\ast)\supseteq R_j(J,x)`$, and an element $`c`$ of the left side lies in $`Y^j_k`$. Obeying the two extra relations means $`c(\gamma_l^{[b]})-\theta_jc(\varphi_l^{[b]})=0`$ for both $`b`$, that is, $`(\Phi_0-\theta_j\Phi_1)(c)=0`$.

*Claim 6.* For all $`j`$ and $`k\in\{a',a\}`$: $`Y^j_k\cap\ker\Phi_0\subseteq X^j_k(J;J,x)`$. Apply Claim 1 to the pencil $`(P_0,J^\ast,x_0)`$, with $`T=J`$ and $`K=R=R_j(J,x)`$. The only $`w\in J^\ast\setminus J`$ is $`P`$, with $`\gamma`$-component $`\gamma_l`$, and an element of $`\ker\Phi_0`$ vanishes at $`\gamma_l^{[b]}`$ for both $`b`$.

*Claim 7.* For $`k\in\{a',a\}`$: $`\varepsilon_k+g^i_k(J^\ast,x^\ast)\le g^i_k(J,x)`$, and $`g^j_k(J^\ast,x^\ast)\le g^j_k(J,x)`$ for $`j\ne i`$. For $`j=i`$, since $`t`$ is a unit, $`\ker(\Phi_0-t^{-1}\Phi_1)=\ker(t\Phi_0-\Phi_1)`$. By Claim 5, Claim 4 (as $`\bar t\notin\Lambda_k`$), Claim 6 and (L1),
```math
g^i_k(J^\ast,x^\ast)\le\mathrm{length}\bigl(Y^i_k\cap\ker(t\Phi_0-\Phi_1)\bigr)\le\mathrm{length}\bigl(Y^i_k\cap\ker\Phi_0\cap C_k\bigr)\le\mathrm{length}\bigl(X^i_k(J;J,x)\cap C_k\bigr).
```
Adding $`\varepsilon_k`$ and using additivity for $`X^i_k(J;J,x)\cap C_k\subseteq X^i_k(J;J,x)`$ gives the first inequality. For $`j\ne i`$ we have $`\theta_j=0`$, so Claim 5, Claim 6 and (L1) give $`g^j_k(J^\ast,x^\ast)\le\mathrm{length}(Y^j_k\cap\ker\Phi_0)\le g^j_k(J,x)`$.

*Contradiction with minimality.* For $`k=a`$, summing Claim 7 over $`j`$ gives $`\varepsilon_a+\sum_jg^j_a(J^\ast,x^\ast)\le\sum_jg^j_a(J,x)\le J_0`$. All terms are finite, and $`\varepsilon_a\ge1`$, so $`\sum_jg^j_a(J^\ast,x^\ast)+1\le\sum_jg^j_a(J,x)`$. We check that $`(J^\ast,x^\ast)\in\mathcal S`$:

- $`(P_0,J^\ast,x^\ast)`$ is a pencil.
- For $`k=a'`$, Claim 7 gives $`g^j_{a'}(J^\ast,x^\ast)\le g^j_{a'}(J,x)\le\beta_j`$ for every $`j`$.
- $`|J^\ast|+\sum_jg^j_a(J^\ast,x^\ast)\le|J|+1+\sum_jg^j_a(J^\ast,x^\ast)\le|J|+\sum_jg^j_a(J,x)\le J_0`$.

But $`\sum_jg^j_a(J^\ast,x^\ast)<\sum_jg^j_a(J,x)`$, contradicting the minimal choice of $`(J,x)`$. Hence $`X^i_a(J;J,x)\subseteq C_a`$, which is hypothesis 2 of the lemma, and Case 2 is done.

So for every $`N`$ the pencil $`(P_0,J,x)`$ satisfies $`|J|\le J_0`$ and $`g^i_a(J,x)\le\beta_i`$ for all $`i`$. This completes the induction and the proof. $`\blacksquare`$

## Formalization

```lean
lemma exists_isPencil {O W} [CommRing O] [PadicIntegerRing O ℓ] {ρ : ∀ i, _ →* Matrix _ (n i) O}
  {L : ∀ _, Set _} (h : ∀ i, IsBalanced ℓ S (ρ i) (L i) (γ i) (β i) M) (hW : W ∈ nhds z) {a : O} :
  a ∣ ℓ ^ M → ∃ J₀, ∀ N, let X T J x i a := selmerModule (ρ i) (unionWithConj S T) (L i ∪
    tieRelations J x i ∪ {.single (γ i) 1}) (QuotSpan a)
  let Q := IsPencil ℓ S₀ (fun i g ↦ reduceModPow ℓ M (ρ i) g = 1) W N
  ∃ P₀ J x, Q P₀ J x ∧ #J ≤ J₀ ∧ ∀ i, length O (X J J x i a) ≤ β i := by
```

The section variables of the file supply `{ℓ} [ThePrime ℓ] {E ι : Type} [Field E] [UnramCMField E] [Finite ι] {n : ι → Type} [∀ i, Fintype (n i)] {S₀ S : Finset (FinPlace E)} {z M} {γ β : ι → _} (hS : S ⊆ S₀) (hz : z ∈ inertiaAbove (S₀ \ placesDividing E ℓ))`. The structures `AuxPrimeData`, `IsAnticyclotomicAt`, `IsPencil` and the definition `tieRelations` are in New/Selmer/Corepresentable.lean (lines 38-52, 243-256).
