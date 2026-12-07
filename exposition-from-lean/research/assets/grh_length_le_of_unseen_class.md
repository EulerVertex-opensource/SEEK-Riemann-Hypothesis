---
type: lemma
title: "A tied Selmer module that no admissible new prime shortens is short"
status: draft
source:
  kind: note
depends_on: [grh_finite_unramified_cocycles, grh_exists_conj_side_detects, grh_exists_split_primes_relations, grh_exists_is_anticyclotomic_at, lib_length_additive_submodule_quotient, grh_is_split_of_q_prime, grh_artin_map_loc_idele, grh_artin_at_trivial_iff_decomp_group_le, grh_exists_is_tame_generator_for, grh_exists_apply_eq_nsmul, lib_local_reciprocity_law, grh_card_trivialised_of_is_higman_projective]
uses_definitions: [grh_the_prime, grh_unram_cm_field, grh_selmer_module, grh_obeying, grh_id_or_conj_inv, grh_conj_gal_2, grh_is_auxiliary, grh_is_from_u1, grh_tame_generator, grh_trivialised_cocycles, grh_is_higman_projective, grh_split_places, grh_frobenii_detect_roots, grh_dvr]
tags: [lean, gap-at-import]
formal:
  system: lean4
  decl: "IsPencil.length_le_of_unseen_class"
  module: "New.Selmer.TiltingLemma"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/TiltingLemma.lean"
  lines: "94-198"
---

## Statement

Let $`\ell`$ be [the fixed prime](../definitions/grh_the_prime.md) and let $`E`$ be a [CM number field embedded](../definitions/grh_unram_cm_field.md) in $`\Omega`$ and containing a primitive $`5040`$th root of unity; put $`G=\mathrm{Gal}(\Omega/E)`$. For $`g\in G`$ and a Boolean $`b`$ write $`g^{[b]}`$ for the [identity-or-conjugate-inverse](../definitions/grh_id_or_conj_inv.md) of $`g`$ ($`g^{[\mathrm{true}]}=g`$, $`g^{[\mathrm{false}]}=(g^{\mathsf c})^{-1}`$ with $`g^{\mathsf c}`$ the [conjugate](../definitions/grh_conj_gal_2.md)). For a finite set $`X`$ of finite places write $`\overline X`$ for the set of complex conjugates of its elements. Auxiliary prime data, pencils and the tie relations $`\mathrm{Tie}_i(J,x)`$ are as in the statement of [pencils of tied primes](grh_exists_is_pencil.md).

Let $`O`$ be a commutative ring that is a $`\mathbb Z_\ell`$-algebra, a [discrete valuation ring](../definitions/grh_dvr.md) of characteristic $`0`$, free of finite rank as a $`\mathbb Z_\ell`$-module, and such that $`O/\mathfrak a`$ is finite for every nonzero ideal $`\mathfrak a`$. Let $`\iota`$ be an index set, $`V=(V_i)_{i\in\iota}`$ a family of predicates on $`G`$, $`W\subseteq G`$, $`S_0`$ a finite set of finite places, $`M,N\in\mathbb N`$, $`P_0`$ a finite place, $`J`$ a finite set of finite places, and $`x`$ a map assigning to each finite place $`v`$ a pair $`x(v)=(l_v,t_v)`$, with $`l_v=(A_v,\gamma_v,\varphi_v,h_v)`$ an auxiliary prime datum of modulus $`\ell^N`$ and $`t_v\in O^\iota`$, such that $`(P_0,J,x)`$ is a pencil for $`(S_0,V,W,N)`$. Let $`n`$ be a finite index set and $`\rho\colon G\to\mathrm{Mat}_n(O)`$ a monoid homomorphism.

Let $`i\in\iota`$, let $`S`$ be a finite set of finite places of $`E`$, $`\mathcal L`$ a set of finitely supported functions $`G\to\mathrm{Mat}_n(O)`$, $`\gamma\in G`$ and $`\beta\in\mathbb N\cup\{\infty\}`$. Assume:

- $`\rho`$ is balanced for $`S`$ up to $`\beta`$, with relations $`\mathcal L`$, element $`\gamma`$ and exponent $`M`$, in the sense of the seven conditions in the statement of [balanced integral forms of rows](grh_is_row_eventually_is_balanced.md) (read for this ring $`O`$, with $`f`$ the number of infinite places of $`E`$);
- for every $`g\in G`$, $`V_i(g)`$ holds exactly when $`\rho(g)\equiv1\pmod{\ell^MO}`$, that is, the image of $`\rho(g)`$ in $`\mathrm{Mat}_n(O/\ell^MO)`$ is the identity;
- $`S\subseteq S_0`$;
- $`a\in O`$ is nonzero and divides $`\ell^M`$.

For a finite set $`T`$ of finite places put
```math
X(T)=\mathrm{Sel}\Bigl(\rho,\ S\cup T\cup\overline T,\ \mathcal L\cup\mathrm{Tie}_i(J,x)\cup\{\delta_\gamma\cdot1\},\ O/aO\Bigr),
```
where $`\mathrm{Sel}`$ is the [Selmer module](../definitions/grh_selmer_module.md) (the tie relations are always those of $`J`$ and $`x`$). For $`g\in G`$ let $`\Phi_g`$ be the $`O`$-linear map from the module of functions $`G\to(O/aO)^n`$ to the module of functions $`\{\mathrm{true},\mathrm{false}\}\times n\to O/aO`$ given by $`\Phi_g(c)(b,e)=c(g^{[b]})_e`$. Suppose that:

1. there are $`c\in X(J)`$, $`g\in G`$ and $`e\in n`$ such that $`c(g)_e`$ is a unit of the ring $`O/aO`$;
2. for every finite place $`P\notin J`$ and every auxiliary prime datum $`l=(A_l,\gamma_l,\varphi_l,h_l)`$ of modulus $`\ell^N`$ such that, for every $`t\in O`$, $`(P_0,J\cup\{P\},x_t)`$ is a pencil for $`(S_0,V,W,N)`$, where $`x_t`$ agrees with $`x`$ away from $`P`$ and $`x_t(P)=(l,t\,e_i)`$ with $`t\,e_i\in O^\iota`$ the vector with entry $`t`$ at $`i`$ and $`0`$ elsewhere, one has

   $`\displaystyle X(J)\subseteq\Phi_{\varphi_l}^{-1}\Bigl(\Phi_{\gamma_l}\bigl(X(J\cup\{P\})\bigr)\Bigr),`$

   that is, for every $`c\in X(J)`$ there is $`c'\in X(J\cup\{P\})`$ with $`c(\varphi_l^{[b]})=c'(\gamma_l^{[b]})`$ for both Booleans $`b`$.

Then $`\mathrm{length}_O X(J)\le\beta`$ in $`\mathbb N\cup\{\infty\}`$, where $`\mathrm{length}_O`$ is the length of $`O`$-modules.

## Proof

If $`\beta=\infty`$, the assertion is immediate. Assume henceforth $`\beta<\infty`$. Put $`B=O/aO`$, $`D=B^n`$, $`T=S\cup J\cup\overline J`$, and $`\mathcal K=\mathcal L\cup\mathrm{Tie}_i(J,x)`$. We use the seven balanced conditions as definitions, and use the pencil conditions as definitions; the existence conclusion of [pencils of tied primes](grh_exists_is_pencil.md) is not used. Write $`d=\mathrm{length}_O D`$ and $`f=|V_E^\infty|`$.

### Finite coefficients and coboundaries

The ring $`B`$ is finite because $`a\ne0`$, and $`D`$ is finite since $`n`$ is finite. The reduced action on $`D`$ factors through reduction modulo $`\ell^M`$, since $`a\mid\ell^M`$. Its local constancy follows from balanced condition 1, so it is continuous for the discrete topology on $`D`$. In particular $`D`$ is a finite discrete continuous $`G`$-module killed by $`\ell^{M+1}`$. Its $`O`$-length $`d`$ is finite: over a [DVR](../definitions/grh_dvr.md) the finite nonzero-principal quotient $`B`$ has a finite filtration by powers of a uniformizer, and $`D`$ is a finite direct sum of such quotients. If $`B=0`$, then $`X(J)=0`$ and the target is immediate; the remaining route may therefore assume $`B≠0`$.

For $`b\in D`$ write $`d_b(g)=\rho(g)b-b`$. This is a locally constant cocycle by the cocycle identity for a coboundary and local constancy of the reduced action. It vanishes on all inertia outside $`S`$ by balanced condition 2, and obeys $`\mathcal L`$ by balanced condition 6.

For $`v\in J`$, auxiliaryness gives $`v,\bar v\notin S_0`$, hence $`v,\bar v\notin S`$. Both $`\gamma_v`$ and $`(\gamma_v^{\mathsf c})^{-1}`$ are inertia elements at those respective places, so $`d_b`$ vanishes at both. Set $`t_v=t_{v,i}`$. If $`t_v=0`$, the corresponding tie is satisfied. If $`t_v\ne0`$, pencil condition 6 and $`V_i(h)\Longleftrightarrow\rho(h)\equiv1\pmod{\ell^M}`$ give $`d_b(\varphi_v^{[b']})=0`$ for both Boolean values $`b'`$. Thus in either case
```math
d_b(\gamma_v^{[b']})=t_vd_b(\varphi_v^{[b']}),
```
and $`d_b`$ obeys every relation of $`\mathcal K`$.


### The local enlargement and the split evaluation

For every place $`v`$ and choice $`A_v\mid v`$, let $`L_v`$ be the image under restriction to $`D_{A_v}`$ of all locally constant global $`\rho`$-cocycles obeying $`\mathcal K`$, without any ramification restriction. Let $`Y(P)`$ be the Selmer module with ramification allowed in $`T\cup P`$ and with these conditions $`L_v`$ for $`v\in T`$, as in the statement of split primes realizing Selmer relations, and put $`Y=Y(\varnothing)`$. There are no complex conjugations in $`G`$ because $`E`$ is CM: a real embedding of $`E`$ would be induced by a complex conjugation fixing $`E`$. Thus the archimedean condition is vacuous. Each $`L_v`$ contains the restrictions of every $`d_b`$ by the coboundary calculation. Those coboundaries lie in $`Y`$.

Every member of $`X(J)`$ belongs to $`Y`$ and vanishes at $`\gamma`$; hence $`X(J)\subseteq\ker(\mathrm{ev}_\gamma|_Y)`$. The module $`Y`$ is finite by [finiteness of unramified cocycles](grh_finite_unramified_cocycles.md), applied with coefficients $`D`$ and the finite ramification set $`T`$. Balanced condition 4 gives $`\rho(\gamma)=s\,1`$ with $`s-1\in O^\times`$. Consequently
```math
\mathrm{ev}_\gamma(d_b)=(s-1)b,
```
so evaluation $`Y\to D`$ is a split surjection, with section $`u\mapsto d_{(s-1)^{-1}u}`$. [Additivity of length](../library/eisenbud_commutative_algebra/assets/lib_length_additive_submodule_quotient.md) gives
```math
\mathrm{length}_O X(J)+d
\le\mathrm{length}_O\ker(\mathrm{ev}_\gamma|_Y)+d
=\mathrm{length}_O Y.
```
This argument needs no assertion that $`Y`$ itself obeys the global relations $`\mathcal K`$; only its prescribed local modules and its coboundaries have been used.


### The cost of each added place

Fix $`v\in T\setminus S`$, and choose $`w\in J`$ with $`v=w`$ or $`v=\bar w`$. The datum at $`w`$ provides $`A_w\mid w`$, the chosen tame generator $`\gamma_w`$, and arithmetic Frobenius $`\varphi_w`$; $`w\nmid\ell`$ by anticyclotomic condition (e). Balanced condition 2 makes $`\rho`$ trivial on inertia above $`v`$. Apply [conjugate-side detection](grh_exists_conj_side_detects.md) with coefficient module $`B`$, the exponent $`M`$, and this $`A_w,v`$; it yields a Boolean $`b_v`$ and $`A_v\mid v`$. Let $`C`$ be the module of all locally constant global $`\mathcal K`$-cocycles. Define two linear maps on $`C`$: $`e(c)=c(\varphi_w^{[b_v]})\in D`$ and $`r(c)=c|_{D_{A_v}}`$, whose image is $`L_v`$.

If $`e(c)=0`$, the tie gives $`c(\gamma_w^{[b_v]})=t_we(c)=0`$. Such a $`c`$ belongs to $`\mathrm{Sel}(\rho,\Sigma_f(E),\mathcal K,B)`$, so the detection statement applies with every finite place permitted. It first kills inertia above $`v`$ and then all of $`D_{A_v}`$. Thus $`r(c)=0`$, proving $`\ker e\subseteq\ker r`$. Consequently $`r`$ induces a surjection $`\mathrm{im}e\twoheadrightarrow L_v`$, $`e(c)\mapsto r(c)`$. This is well-defined by that kernel inclusion, and $`\mathrm{im}e`$ is a submodule of $`D`$. Additivity and monotonicity of length give $`\mathrm{length}_O L_v\le\mathrm{length}_O\mathrm{im}e\le d`$.

For $`v\in S`$, restriction of the global $`\mathcal K`$-cocycles is contained in restriction of the global $`\mathcal L`$-cocycles, so $`\mathrm{length}_O L_v\le\mathrm{length}_O Z_{A_v}(a)`$. The infimum over $`A_v\mid v`$ is attained: these are extended natural numbers on a nonempty set; either one is finite and there is a minimum, or all are infinite. These choices can be made independently of the local cost bound because $`S`$ and $`T\setminus S`$ are disjoint.


### Split-prime witnesses and the dual action

Put $`m=\ell^{M+1}`$ and $`U=\ker(\rho\bmod\ell^M)\cap\ker\bar\chi_m`$. It is open and normal by balanced condition 1 and continuity of the finite cyclotomic character. It fixes $`D`$, since $`a\mid\ell^M`$, and fixes $`\mu_m`$. It contains no complex conjugation since $`E`$ is CM. The representation is unramified outside $`T`$, and every local module in the local enlargement contains coboundaries. Thus [split primes realizing Selmer relations](grh_exists_split_primes_relations.md), with its base set $`S`$ there taken to be $`T`$ here, supplies $`q,\Lambda,I,(F_\lambda),\pi,T'`$ and an evaluation map, which we denote by $`\gamma_{\rm split}\colon\Lambda\to G`$. Set $`\eta_\lambda=\gamma_{\rm split}(\lambda)`$ in the annihilator below. Write $`P_\Lambda`$ for its set of split primes. The existence, root detection and conclusions 1--3 of that result do not assume its additional trivialised-cocycle count; only its cardinality inequality does.

Define the finite group
```math
\mathcal A=\left\{(\nu_\lambda)\in\mathrm{Hom}_{\mathbb Z}(D,\mathbb Q/\mathbb Z)^\Lambda:
\sum_\lambda\nu_\lambda(c(\eta_\lambda))=0\quad\text{for every }c\in Y(P_\Lambda)\right\}.
```
For $`\nu\in\mathcal A`$, set $`x_\nu(u)=\nu_{\pi(u)}`$, for all $`u\in G`$. Conclusion 2 with $`g=1`$ shows that its restriction to $`U`$ is a homomorphism to the additive character group of $`D`$ (putting both arguments equal to $`1`$ first gives $`x_\nu(1)=0`$). The same conclusion, with its first argument $`1`$, gives
```math
x_\nu(gug^{-1})(v)=x_\nu(u)(\chi_O(g)\rho(g^{-1})v)
\qquad(u\in U,\ v\in D).
```
Here the action of $`\bar\chi_m(g)`$ on $`D`$ equals that of $`\chi_O(g)`$: both are reductions of the same $`\ell`$-adic unit, and $`mD=0`$. Conclusion 1 says $`x_\nu(F_\lambda)=\nu_\lambda`$, with $`F_\lambda\in U`$, so equality of two $`x_\nu`$ on $`U`$ forces equality of their indexing families. All evaluations of $`x_\nu`$ below are at elements of $`U`$.


### Realizing the symmetry at a new prime

Write $`c(g)=g^{\mathsf c}`$, $`\chi=\chi_O`$, $`z=\gamma_{P_0}`$, and let $`y\in X(J)`$ and $`g_0,e`$ witness the unit-coordinate hypothesis. Let $`K`$ be the normal closure of $`\gamma`$ and $`c(\gamma)^{-1}`$, put $`H_0=[K,G]\cap U`$, and put $`H=H_0\cap c(H_0)`$. These are normal subgroups and $`H`$ is $`c`$-stable and contained in $`U`$. For every $`g`$, $`[g,\gamma]\in H`$: it and its conjugate belong to $`[K,G]`$, their reduced matrices are identity since $`\rho(\gamma)=s1`$ and $`\rho(c\gamma)=s^{-1}1`$, and their cyclotomic characters are $`1`$. The scalar $`s`$ is a unit because $`\rho(\gamma)`$ is invertible and $`n`$ is nonempty, as witnessed by $`e`$. Also $`\chi(\gamma)=\chi(c\gamma)=1`$ because $`\gamma`$ is inertia away from $`\ell`$. Since $`P_0,\overline {P_0}\notin S`$, balanced condition 2 and the same inertia fact give $`z,c(z)\in U`$.

Fix $`\nu\in\mathcal A`$, $`h\in H`$ and $`t\in O`$. We prove
```math
x_\nu(zh)(t y(zh))=x_\nu(c(zh))(t y(c(zh))). \qquad\text{(I)}
```
Apply [anticyclotomic prime approximation](grh_exists_is_anticyclotomic_at.md) with its finite sets
```math
S_{\mathrm{app}}=J\setminus\{P_0\},\qquad
R_{\mathrm{app}}=J\cup S_0\cup\overline {S_0}\cup T'.
```
Its normal-closure hypothesis holds for $`zh`$. Indeed $`P_0`$ is outside $`S_{\mathrm{app}}^{\pm}\cup L_\ell`$, by auxiliaryness and the anticyclotomic condition at $`P_0`$, and $`z`$ is inertia there. Both $`\gamma`$ and $`c(\gamma)^{-1}`$ are inertia at places of $`S_0\cup\overline {S_0}`$ outside $`L_\ell`$. Those places are disjoint from $`S_{\mathrm{app}}^{\pm}`$ by auxiliaryness. Thus the normal closure of the permitted inertias contains $`z,K`$, and hence $`zh`$.

Choose the approximation neighbourhood so that its Frobenius $`\varphi`$ lies in $`U\cap c(U)`$, all $`h_w(\varphi)`$ for $`w\in J`$ equal $`h_w(zh)`$, and the locally constant expression
```math
Q_t(u)=x_\nu(u)(t y(u))-x_\nu(cu)(t y(cu))
```
has $`Q_t(\varphi)=Q_t(zh)`$. Such a neighbourhood exists: $`zh,c(zh)\in U`$, the $`h_w`$, $`\pi`$, $`y`$ and their composites with $`c`$ are locally constant, and $`J`$ is finite. Approximation supplies $`P`$ of prime norm, outside $`R_{\mathrm{app}}^{\pm}`$, and $`l=(A,\tau,\varphi,h_l)`$ with $`h_l(\varphi)=0`$, anticyclotomic at $`P`$ for every subset of $`S_{\mathrm{app}}\cup L_\ell`$.

For every $`r\in O`$ the update $`x_r(P)=(l,r e_i)`$ is a pencil. Here are all six checks. (1) $`P,\bar P`$ are outside $`S_0\cup J`$, while $`P\ne\bar P`$ by [prime norm implies split](grh_is_split_of_q_prime.md); thus $`J\cup\{P\}`$ is auxiliary. (2) $`P_0`$ stays in it. (3) The new datum is anticyclotomic for $`L_\ell`$, and the old data do not change. (4) For $`w\in J`$, one has $`h_w(z)=1`$ if $`w=P_0`$ and $`0`$ otherwise: the first is condition (f); for $`w\ne P_0`$, the character is unramified at $`P_0`$ and hence kills its inertia. Also $`h_w(h)=0`$, since $`h\in[K,G]`$ and the character has abelian target. Therefore $`h_w(\varphi)`$ is the required value. The new character has $`h_l(\varphi)=0`$. For $`v\in J\setminus\{P_0\}`$ it kills the whole decomposition group above $`v`$, because it comes from $`U(1)`$ for a set containing $`v`$; hence $`h_l(\varphi_v)=0`$. (5) The datum at $`P_0`$, including its membership in $`W`$, does not change. (6) The old nonzero ties are unchanged; the only possibly nonzero new coordinate is $`i`$, and $`\varphi,c(\varphi)^{-1}\in U`$ imply $`V_i`$ at both elements.

For completeness, the character consequences of “comes from $`U(1)`$” used in (4) follow directly from its idele description and [the global Artin map on an idele supported at one place](grh_artin_map_loc_idele.md). Off its ramification place $`w,\bar w`$, local units give ideles $`a/\bar a`$ on which its defining $`\eta`$ is trivial, so it kills inertia by [local reciprocity](../library/neukirch_algebraic_number_theory/assets/lib_local_reciprocity_law.md), whose local unit image is inertia. At a place $`v`$ in its specified set $`S_{\mathrm{app}}`$, every local idele, with arbitrary valuation, is supported in $`S_{\mathrm{app}}^{\pm}`$, and $`a/\bar a`$ is $`1`$ at $`P`$; the same condition on $`\eta`$ makes the character trivial on the whole local Artin image. [Triviality on the local Artin image](grh_artin_at_trivial_iff_decomp_group_le.md) then gives triviality on the decomposition group. One applies that statement after embedding the finite additive target $`\mathbb Z/\ell^N\mathbb Z`$ in $`\mathbb Q/\mathbb Z`$ by $`j\mapsto j/\ell^N`$. No existence conclusion about pencils is used.

The target's no-shortening hypothesis now gives $`y'\in X(J\cup\{P\})`$ with
```math
y'(\tau)=y(\varphi),\qquad
y'(c(\tau)^{-1})=y(c(\varphi)^{-1}).
```
The representation is trivial on inertia at $`P`$ and $`\bar P`$, since both are outside $`S`$. Choose a generator $`\delta`$ for the prescribed root $`\zeta_m`$ at $`A`$ using [existence of tame generators](grh_exists_is_tame_generator_for.md). Apply [inertia images are multiples of a tame-generator image](grh_exists_apply_eq_nsmul.md) to the locally constant map
```math
u\longmapsto\bigl(y'(u),y'(c(u)^{-1})\bigr)\in D\times D.
```
It is additive on $`I_A`$, since the two inertia actions are trivial. The prime $`P`$ does not divide $`m`$, by the anticyclotomic condition for $`L_\ell`$. The result gives one common $`k\in\mathbb N`$ such that
```math
k y'(\delta)=y(\varphi),\qquad
k y'(c(\delta)^{-1})=y(c(\varphi)^{-1}).
```
The element $`c(\delta)^{-1}`$ is a generator for $`\zeta_m`$ at $`c(A)`$: if $`r^m`$ is a uniformizer and $`\delta(r)/r=\zeta_m`$, then inertia fixes $`\mu_m`$ and $`c`$ inverts it, so $`c(\delta)^{-1}(c(r))/c(r)=\zeta_m`$. Also $`c(\varphi)`$ is arithmetic Frobenius at $`c(A)`$. Thus conclusion 3 of split primes realizing Selmer relations, with the two distinct primes $`P,\bar P`$, applies to $`tk y'`$. This cocycle belongs to $`Y(\{P,\bar P\})`$: it obeys the old relations and its extra ramification is confined to those two primes. As $`P,\bar P\notin T'`$, it gives
```math
x_\nu(\varphi)(t y(\varphi))+
x_\nu(c\varphi)(t y(c(\varphi)^{-1}))=0.
```
Since $`c\varphi\in U`$, the inverse-cocycle identity makes the second argument $`-t y(c\varphi)`$. Hence $`Q_t(\varphi)=0`$, and the choice of neighbourhood proves (I).


### The mirror algebra and the torsion injection

Fix $`\nu`$ and suppress it from $`x=x_\nu`$. The restrictions of $`x,y`$ to $`U`$ are additive, the latter because $`U`$ fixes $`D`$. For $`a,b\in H`$, take (I) at $`h=ab,a,b,1`$, and subtract the last three with signs $`-,-,+`$ from the first. Expansion on $`U`$ gives, for every $`t\in O`$,
```math
x(a)(t y(b))+x(b)(t y(a))
=x(ca)(t y(cb))+x(cb)(t y(ca)). \qquad\text{(P)}
```
Denote these four expressions by $`A_t,B_t,C_t,D_t`$ in order. Since $`H`$ is normal, (P) also applies with $`a`$ replaced by $`\gamma a\gamma^{-1}`$. The cocycle identity, $`y(\gamma)=0`$, $`\rho(\gamma)=s1`$, $`\rho(c\gamma)=s^{-1}1`$, and dual equivariance give
```math
A_{s^{-1}t}+B_{st}=C_{st}+D_{s^{-1}t}.
```
Replace $`t`$ here by $`st`$ and subtract (P) at $`t`$. The result is $`B_{(s^2-1)t}=C_{(s^2-1)t}`$. Both $`s-1`$ and $`s+1`$ are units, so $`s^2-1`$ is a unit and
```math
x(b)(t y(a))=x(ca)(t y(cb))\qquad(a,b\in H,\ t\in O). \qquad\text{(R)}
```
This cancellation uses substitution in the scalar parameter; it does not cancel a scalar acting on $`\mathbb Q/\mathbb Z`$.

Let $`\tau_0=[g_0,\gamma]\in H`$. The cocycle identity gives $`y(\tau_0)=(1-s)y(g_0)`$, so $`y(\tau_0)_e`$ is a unit of $`B`$. Apply (R) with $`a=k\tau_0k^{-1}`$ and use equivariance and $`y(k\tau_0k^{-1})=\rho(k)y(\tau_0)`$ to obtain
```math
x(b)(t\rho(k)y(\tau_0))
=x(c\tau_0)(\chi(ck)t\rho(ck)^{-1}y(cb))
\qquad(b\in H,\ k\in G,\ t\in O). \qquad\text{(M)}
```
The $`O`$-span of the vectors $`\rho(k)y(\tau_0)`$ is all of $`D`$. Indeed the span of the matrices is all of $`\mathrm{Mat}_n(O)`$ by balanced condition 3; an elementary matrix with its sole nonzero entry in column $`e`$ sends $`y(\tau_0)`$ to any prescribed multiple of that unit coordinate, hence these images span every coordinate of $`D`$.

Choose $`g,\alpha,\alpha'`$ from balanced condition 7 and put $`\delta=\alpha-\chi(cg)\alpha'`$. In (M) put $`b=c\tau_0`$ and compare $`(k,\alpha t)`$ with $`(kg,t)`$. Their left sides coincide because $`\rho(g)=\alpha1`$, whereas $`\rho(cg)^{-1}=\alpha'1`$ makes the difference of the right sides
```math
x(c\tau_0)(\delta\chi(ck)t\rho(ck)^{-1}y(\tau_0))=0.
```
The matrices $`\chi(ck)\rho(ck)^{-1}`$ also span all matrices: as $`k`$ varies, $`ck`$ and its inverse range over $`G`$, and each $`\chi(ck)`$ is a unit of $`O`$. The same unit-coordinate argument therefore shows that $`x(c\tau_0)`$ vanishes on $`\delta D`$. Each $`\nu`$ consequently determines a character of $`D/\delta D`$.

This assignment is injective. If two families give equal characters at $`c\tau_0`$, (M) and the spanning argument imply equality of their $`x`$ on $`H`$. For $`u\in U`$, equivariance and additivity give
```math
x([u,\gamma])(v)=x(u)((1-s^{-1})v).
```
The commutator belongs to $`H`$, and $`1-s^{-1}`$ is a unit, so equality on $`H`$ implies equality on $`U`$. The witness identity $`x_\nu(F_\lambda)=\nu_\lambda`$ then implies equality of the families. We have proved an injection
```math
\mathcal A\hookrightarrow\mathrm{Hom}_{\mathbb Z}(D/\delta D,\mathbb Q/\mathbb Z).
```
For a finite abelian group the character group has the same order, as follows by decomposing into finite cyclic groups and observing that a cyclic group of order $`j`$ has exactly $`j`$ characters. The endomorphism $`\delta:D\to D`$ has $`|D/\delta D|=|D[\delta]|`$ by its kernel-image cardinality formula. Thus $`|\mathcal A|\le|D[\delta]|`$, completing the bound on the annihilator.


### The central-element count

We now prove the counting assertion needed to apply the cardinality conclusion of [split primes realizing Selmer relations](grh_exists_split_primes_relations.md). Throughout this subsection, write $`K=E`$, $`z=\gamma`$, $`r=M+1`$, and $`k=|\Lambda|+1`$. Keep $`q,U,I`$ and the split-prime witnesses already chosen. For any finite module $`A`$ fixed by $`U`$, use the [trivialised cocycles](../definitions/grh_trivialised_cocycles.md) to put
```math
C_H(A)=\widetilde Z^1_{I\cap H}(\Sigma_\Omega(q\infty),A)
```
for an open subgroup $`H\supseteq U`$, using the restricted action. Thus $`C_G(A)`$ is the group whose cardinality must be bounded. The set of places in this definition is the same for all $`H`$. It is nonempty. Every module and homomorphism below has its given continuous action and the discrete topology.

First record an elementary exact-sequence fact. If $`0\to A\to B\to C\to0`$ is exact, the induced sequence $`0\to C_H(A)\to C_H(B)\to C_H(C)`$ is exact: a pair of functions mapping to zero has a unique pair of lifts into $`A`$, and their defining identities lift through the injection. The lift of the cocycle is continuous, since the inverse of the injection on its finite image is continuous. Consequently, whenever the two outside groups are finite,
```math
|C_H(B)|\le |C_H(A)|\,|C_H(C)|. \qquad\text{(C1)}
```
If the outside groups are bounded by $`|A|^b,|C|^b`$, respectively, and $`|C_H(B)|=|B|^b`$, then both bounds are equalities and $`C_H(B)\to C_H(C)`$ is surjective. This follows by comparing with $`|B|^b=|A|^b|C|^b`$; all factors are positive integers.

We will use [the count for Higman-projective coefficients](grh_card_trivialised_of_is_higman_projective.md) only for modules killed by $`\ell`$, with all its hypotheses checked. The original [root-detection property](../definitions/grh_frobenii_detect_roots.md) for $`\ell^r`$ implies its corresponding property for $`\ell`$: if $`y^\ell`$ is a $`q`$-unit fixed by $`U`$ and all the chosen Frobenii fix $`y`$, then $`y^{\ell^r}`$ is also such a unit, so $`U`$ fixes $`y`$. In particular $`U`$ fixes $`z(y)/y`$. Moreover $`z`$ fixes $`\mu_\ell`$, because $`\chi_\ell(z)=1`$. The field $`K`$ is totally complex. Hence, for every finite $`\ell`$-killed module $`A`$ fixed by $`U`$, with $`z-1`$ injective and with [Higman's property](../definitions/grh_is_higman_projective.md) relative to $`U`$, that result gives the equality
```math
|C_G(A)|=|A|^k. \qquad\text{(C2)}
```
The action may be viewed as $`\mathbb F_\ell`$-linear; Higman's criterion only asks for an additive endomorphism.

Here is the Sylow reduction needed to obtain exactness without assuming projectivity. Write $`\Delta=G/U`$, let $`P/U`$ be an $`\ell`$-Sylow subgroup of $`\Delta`$, and let $`B=N_G(P)`$. Then $`P\trianglelefteq B`$, both are open, $`[B:P]`$ and $`h=[G:B]`$ are prime to $`\ell`$, and $`z\in B`$, because its image in $`\Delta`$ is central. The group $`P`$ fixes $`\mu_\ell`$: its image on $`\mu_\ell`$ is simultaneously an $`\ell`$-group and a subgroup of $`\mathbb F_\ell^\times`$.

The original split primes split completely in $`\Omega^U`$. Indeed their decomposition groups are contained in $`U`$: their inertia lies in $`U`$, their chosen Frobenius lies in $`U`$, and inertia together with Frobenius topologically generates the decomposition group. Over $`K_B=\Omega^B`$ the split-prime family is therefore indexed by $`\Lambda\times G/B`$. Choose representatives $`t`$ for the left cosets $`G/B`$, containing $`1`$. If $`A_\lambda`$ is the original chosen place of $`\Omega`$, the lifted place is the restriction of $`t^{-1}A_\lambda`$ to $`K_B`$, with chosen Frobenius $`t^{-1}F_\lambda t`$. They satisfy the [splitting-data](../definitions/grh_split_places.md) hypotheses both for $`U\trianglelefteq B`$ and for $`P\trianglelefteq B`$, now at modulus $`\ell`$. In fact all inertia away from $`q`$ is contained in $`U`$, and its union away from the chosen primes is still $`I`$; the prescribed idele generation holds for each intermediate field between $`K_B`$ and $`\Omega^U`$ by the original splitting-data condition. Distinctness of the lifted primes follows from the decomposition-group inclusion. The fixed field $`K_B`$ is totally complex.

For the data relative to $`P`$, the root hypothesis required by the projective count also holds. Suppose $`y^\ell`$ is a $`P`$-fixed $`q`$-unit and the lifted Frobenii fix $`y`$. The representatives include $`1`$, so the original Frobenii fix $`y`$, and original root detection implies that $`U`$ fixes $`y`$. For $`p\in P`$, the quotient $`p(y)/y`$ belongs to $`\mu_\ell`$. On $`U`$-fixed elements the actions of $`z`$ and $`p`$ commute, because $`[z,p]\in U`$ and $`U`$ is normal. Since $`z`$ fixes $`\mu_\ell`$, it follows that
```math
p\bigl(z(y)/y\bigr)/(z(y)/y)=z\bigl(p(y)/y\bigr)/(p(y)/y)=1.
```
Thus $`P`$ fixes $`z(y)/y`$, as required. Relative to $`U`$ the same assertion follows directly from root detection.

Put $`b=|\Lambda|h+1`$. For every finite $`\ell`$-killed $`B`$-module $`A`$ fixed by $`U`$ with $`z-1`$ injective, we claim
```math
0<|C_B(A)|\le |A|^b. \qquad\text{(C3)}
```
When $`P`$ fixes $`A`$, averaging by the inverse of $`[B:P]`$ supplies Higman's endomorphism relative to $`P`$; the projective count just checked gives equality. In general the $`\ell`$-group $`P/U`$ has nonzero fixed vectors in every nonzero finite $`\mathbb F_\ell`$-module: orbit counting gives $`|A^{P/U}|\equiv |A|\equiv0\pmod\ell`$, and $`0`$ is fixed. The invariant subspace is $`B`$-stable because $`P`$ is normal. The endomorphism $`z-1`$ is $`B`$-linear, so on a stable subspace and its quotient it remains invertible: its inverse is a polynomial in this invertible operator on the finite-dimensional space, and preserves every stable subspace. Induction on $`\dim_{\mathbb F_\ell}A`$, using the nonzero invariant subspace and (C1), proves (C3). The zero module has exactly one trivialised pair, covering the initial case.

In fact equality holds in (C3) for every such $`A`$. To see this without an unproved projectivity assumption, let $`\Delta_B=B/U`$, write the order of the central element $`\bar z\in\Delta_B`$ as $`\ell^j d`$ with $`d`$ prime to $`\ell`$, and set $`S=\langle\bar z^{\ell^j}\rangle`$. This is a central subgroup of order $`d`$. Set $`E_A=\mathrm{Map}(\Delta_B/S,A)`$ with the diagonal action, and embed $`A`$ by constant functions. Both $`E_A`$ and $`E_A/A`$ are killed by $`\ell`$ and fixed by $`U`$. The map $`z-1`$ on $`E_A`$ is injective: a $`z`$-fixed function would be fixed by $`z^{\ell^j}`$, which acts trivially on the indexing set and acts on every value by an operator whose difference from $`1`$ is $`(z-1)^{\ell^j}`$, an invertible operator on $`A`$. Injectivity passes to the quotient as above. The module $`E_A`$ is Higman-projective relative to $`U`$: let $`\tau`$ be $`d^{-1}`$ times projection onto the coordinate $`S`$. The sum of its conjugates over $`\Delta_B`$ is the identity, since every coordinate occurs exactly $`d`$ times. The projective count over $`K_B`$ therefore gives $`|C_B(E_A)|=|E_A|^b`$. Apply (C1), (C3) to $`0\to A\to E_A\to E_A/A\to0`$. All cardinalities must attain their bounds, proving the claim. Applying the same comparison to any short exact sequence of these $`B`$-modules proves that $`C_B`$ takes it to a short exact sequence.

The functor $`C_G`$ likewise takes short exact sequences of finite $`\ell`$-killed $`U`$-fixed modules with $`z-1`$ injective to short exact sequences. Its groups are finite: restriction $`C_G(A)\to C_B(A)`$ is injective, since it retains the entire trivialising function and that function determines the cocycle using any place. For surjectivity, take a pair $`p=(f,c)\in C_G(C)`$ and lift its restriction to $`C_B(V)`$ for a given surjection $`V\to C`$. Corestrict this lifted pair to $`G`$ by summing its translates over coset representatives $`t\in G/B`$. The trivialising function is
```math
F(x)=\sum_t t\,\widetilde f(t^{-1}x).
```
Write $`g\cdot w`$ for the action on the coefficient module containing $`w`$ and $`d_w(g)=g\cdot w-w`$ for the corresponding coboundary. The defining identities show that $`g\cdot F(x)-F(gx)`$ is independent of $`x`$, continuous in $`g`$, and zero on $`I`$: here $`I\subseteq U\subseteq B`$ and every conjugate of an element of $`I`$ is again in $`I`$. Thus this is a pair in $`C_G(V)`$. Its image in $`C_G(C)`$ has function $`h f+v`$, where $`v=\sum_t c(t)\in C`$, since $`t f(t^{-1}x)=f(x)+c(t)`$; consequently its cocycle is $`h c+d_v`$. Lift $`v`$ to $`\widetilde v\in V`$ and subtract the constant-function coboundary pair $`(\widetilde v,d_{\widetilde v})`$. This pair is allowed since $`I`$ fixes $`V`$. We obtain a lift of $`h p`$. Multiplication by $`h`$ is invertible on $`V`$ and $`C`$, since $`h`$ is prime to $`\ell`$, so dividing supplies a lift of $`p`$. This proves exactness.

It remains to pass from projective to arbitrary $`\ell`$-killed coefficients with the correct exponent $`k`$, rather than $`b`$. Define the positive rational number
```math
\Phi(A)=|C_G(A)|/|A|^k.
```
By the exactness just proved, $`\Phi`$ is multiplicative in short exact sequences, and (C2) says it is $`1`$ on Higman-projective modules. The following elementary permutation argument shows it is $`1`$ on every module in this category.

Fix $`A`$. In $`\Delta=G/U`$, again write $`\mathrm{ord}(\bar z)=\ell^j d`$, put $`S=\langle\bar z^{\ell^j}\rangle`$, and put $`\Gamma=\Delta/S`$. For each finite $`\Gamma`$-set $`Y`$, let
```math
F(Y)=\Phi(\mathrm{Map}(Y,A))
```
with the diagonal action. These modules have $`z-1`$ invertible by exactly the $`\ell^j`$-power argument used above. The function $`F`$ is multiplicative on disjoint unions. Write
```math
X_e=\{x\colon\Gamma\to\mathbb F_\ell:\ \sum_{g\in\Gamma}x(g)=e\}\qquad(e=0,1),
```
with the permutation action. For every finite $`\Gamma`$-set $`Y`$, the module $`\mathrm{Map}(X_1\times Y,A)`$ is Higman-projective: take the additive endomorphism multiplying its value at $`(x,y)`$ by $`d^{-1}x(1)`$. Its conjugate sum over $`\Delta`$ multiplies that value by $`\sum_{g\in\Gamma}x(g)=1`$. Thus $`F(X_1\times Y)=1`$.

We also have $`F(X_0\times Y)=F(X_1\times Y)`$. Here are the details of the comparison, so no representation-theoretic comparison theorem is assumed. Let $`L=X_0`$ with its additive elementary abelian $`\ell`$-group structure, and form $`L\rtimes\Delta`$, with $`\Delta`$ acting through $`\Gamma`$. It acts on $`L`$ by affine transformations, on $`Y`$ through $`\Gamma`$, and on $`A`$ through $`\Delta`$. The module $`T=\mathrm{Map}(L\times Y,A)`$ has two restrictions to $`\Delta`$, along
```math
s_0(g)=(0,g),\qquad s_1(g)=(g\epsilon-\epsilon,g),
```
where $`\epsilon`$ is the function with value $`1`$ at $`1\in\Gamma`$ and $`0`$ elsewhere. These restrictions are the two modules indexed by $`X_0\times Y`$ and $`X_1\times Y`$, respectively, the latter via $`x\mapsto x+\epsilon`$. Every finite characteristic-$`\ell`$ module of $`L\rtimes\Delta`$ has a finite filtration with $`L`$ acting trivially on its successive quotients: take the nonzero $`L`$-invariants, which are stable under the whole group, and repeat on the smaller quotient. The invariant-space argument is the same orbit count used for (C3). On these successive quotients the two restrictions agree, since $`s_1(g)s_0(g)^{-1}\in L`$. Both restrictions of $`T`$ have $`z-1`$ invertible by the power argument, and so do their subquotients. Multiplicativity of $`\Phi`$ along this filtration proves the asserted equality. Consequently
```math
F(X_0\times Y)=1 \quad\text{for every finite }{\Gamma}\text{-set }{Y}. \qquad\text{(C4)}
```
Now prove $`F(\Gamma/H)=1`$ for each subgroup $`H\le\Gamma`$ by induction on $`|H|`$. Decompose $`X_0\times\Gamma/H`$ into $`\Gamma`$-orbits. They correspond to the $`H`$-orbits on $`X_0`$, and their stabilizers are subgroups of $`H`$. Those with a proper stabilizer contribute $`1`$ by induction. Those with stabilizer $`H`$ contribute $`F(\Gamma/H)`$; their number is $`|X_0^H|>0`$, since the zero function is fixed. By (C4), therefore, $`F(\Gamma/H)^{|X_0^H|}=1`$, and positivity gives $`F(\Gamma/H)=1`$. This includes the initial case $`H=1`$, where all stabilizers are $`H`$. Take $`H=\Gamma`$. Its singleton quotient gives $`\Phi(A)=1`$.

We have proved $`|C_G(A)|=|A|^k`$ for every finite $`\ell`$-killed $`U`$-fixed module with $`z-1`$ injective. Finally filter $`D`$ by powers of $`\ell`$. Its successive quotients are killed by $`\ell`$, fixed by $`U`$, and have $`z-1`$ invertible because $`z`$ acts as the scalar $`s`$ and $`s-1`$ is a unit. Repeated use of (C1), together with multiplication of the coefficient cardinalities in this filtration, gives
```math
0<|C_G(D)|\le |D|^k=|D|^{|\Lambda|+1}.
```
Positivity also follows directly from the zero pair. This proves the precise count required for the full exponent of $`D`$.


### The length inequality

The central-element count permits the cardinality conclusion of split primes realizing Selmer relations. Together with the injection proved by the mirror algebra, it gives
```math
|Y|\,|D|^{|T|+f}\le |D[\delta]|\,|D|\prod_{v\in T}|L_v|.
```
The intersections with local cocycle groups in that conclusion are exactly $`L_v`$, since every member of $`L_v`$ is the restriction of a global cocycle. All the modules here are finite, as we check before using ordinary cardinalities. The modules $`Y,D`$ are finite by the preceding reductions. Put
```math
z_v=\inf_{A\mid v}\mathrm{length}_O Z_A(a)\qquad(v\in S),
```
and choose the minimizing place as above. Balanced condition 7 and $`\beta<\infty`$ imply that all $`z_v`$ and $`|n|\mathrm{ord}_O\delta`$ are finite, because their sum is bounded by the finite number $`(|S|+f)d+\beta`$. The unit-coordinate hypothesis makes $`n`$ nonempty. Thus $`\delta\ne0`$, and every $`L_v`$ has finite length, bounded by $`z_v`$ on $`S`$ and by $`d`$ on $`T\setminus S`$. A finite-length module over $`O`$ is finite because its successive simple factors are the finite residue field.

Let $`k_O`$ be that residue field. A composition series of any finite $`O`$-module $`A`$ gives $`|A|=|k_O|^{\mathrm{length}_O A}`$. Since $`|k_O|>1`$, the cardinality inequality is equivalent to
```math
\mathrm{length}_O Y+(|T|+f)d
\le\mathrm{length}_O D[\delta]+d+\sum_{v\in T}\mathrm{length}_O L_v.
```
Writing $`a`$ and $`\delta`$ as units times powers of a uniformizer gives
```math
\mathrm{length}_O D[\delta]=|n|\min(\mathrm{ord}_O a,\mathrm{ord}_O\delta)
\le |n|\mathrm{ord}_O\delta.
```
Use the split evaluation inequality $`\mathrm{length}_O X(J)+d\le\mathrm{length}_O Y`$, the local bounds, and $`|T|=|S|+|T\setminus S|`$. Cancelling the finite terms $`d`$ and $`|T\setminus S|d`$ gives
```math
\mathrm{length}_O X(J)+(|S|+f)d
\le |n|\mathrm{ord}_O\delta+\sum_{v\in S}z_v
\le (|S|+f)d+\beta,
```
where the last inequality is balanced condition 7 for the given $`a\mid\ell^M`$. The remaining common term is finite, so cancellation proves $`\mathrm{length}_O X(J)\le\beta`$.


## Formalization

```lean
lemma IsPencil.length_le_of_unseen_class [PadicIntegerRing O ℓ] {i S L γ β} (r : IsBalanced ℓ S ρ L
  γ β M) (hV : V i = (reduceModPow ℓ M ρ · = 1)) (hS : S ⊆ S₀) {a : O} [NeZero a] (ha : a ∣ ℓ ^ M) :
  let X T := (selmerModule ρ (unionWithConj S T) (L ∪ tieRelations J x i ∪ {.single γ 1}) (QuotSpan
    a)); (∃ y ∈ X J, ∃ g e, IsUnit (y g e)) → (∀ P ∉ J, ∀ l, (∀ t, IsPencil ℓ S₀ V W N P₀ (insert P
    J) (Function.update x P (l, Pi.single i t))) → X J ≤ ((X (insert P J)).map (evalConjPair
    l.γ)).comap (evalConjPair l.φ)) → length O (X J) ≤ β := fun ⟨y, hy, g, k, hu⟩ Z ↦ by
```

The section variables supply `{ℓ} {E} {ι} {O} [ThePrime ℓ] [Field E] [UnramCMField E] [CommRing O] {V W S₀ M N P₀ J} {x : _ → AuxPrimeData E _ × (ι → O)} (hp : IsPencil ℓ S₀ V W N P₀ J x) {n : Type} [Fintype n] {ρ : Gal(Ω/E) →* Matrix n n O}`. The map `evalConjPair g` (New/Selmer/TiltingLemma.lean:18) sends $`c`$ to $`(b,e)\mapsto c(g^{[b]})_e`$, and `unionWithConj S T = S ∪ (T ∪ T.image star)`.
