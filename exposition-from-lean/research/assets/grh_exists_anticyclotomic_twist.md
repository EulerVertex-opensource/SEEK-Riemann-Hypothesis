---
type: lemma
title: "One anticyclotomic character shortens the Selmer groups of balanced representations and controls family values"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_pencil, grh_length_le_of_drop_ties, grh_exists_sharp_fitting_poly, grh_exists_roots_of_unity_ell_val_le, grh_exists_local_artin_eq, grh_artin_at_eq_of_local_artin_eq, grh_artin_map_loc_idele, lib_henselian_dvr_finite_extension]
uses_definitions: [grh_the_prime, grh_unram_cm_field, grh_coeff_ring, grh_norm_length, grh_selmer_module, grh_obeying, grh_id_or_conj_inv, grh_conj_gal_2, grh_ell_val, grh_is_aux_twist, grh_is_auxiliary, grh_is_from_u1, grh_is_new_places, grh_tame_generator, grh_artin_map_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_anticyclotomic_twist"
  module: "New.Selmer.TwistTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/TwistTheorem.lean"
  lines: "103-195"
---

## Statement

Let $`\ell`$ be [the fixed prime](../definitions/grh_the_prime.md) and let $`E`$ be a [CM number field embedded](../definitions/grh_unram_cm_field.md) in $`\Omega`$ and containing a primitive $`5040`$th root of unity; put $`G=\mathrm{Gal}(\Omega/E)`$, let $`L_\ell`$ be the set of finite places of $`E`$ dividing $`\ell`$, and write $`v_\ell^+`$ for the [truncated](../definitions/grh_ell_val.md) $`\ell`$-adic valuation. For a finite set $`X`$ of finite places write $`\overline X`$ for the set of complex conjugates of its elements.

Let $`S\subseteq S_0`$ be finite sets of finite places of $`E`$, and let $`z\in G`$ lie in the inertia group of some valuation subring of $`\Omega`$ lying over a place of $`S_0\setminus L_\ell`$. Let $`\iota`$, $`\kappa`$, $`T`$ be finite sets, let $`(n_i)_{i\in\iota}`$ be finite index sets, $`M\in\mathbb N`$, $`\gamma_i\in G`$ and $`\beta_i\in\mathbb N\cup\{\infty\}`$ for $`i\in\iota`$. Let $`O`$ be a [coefficient ring](../definitions/grh_coeff_ring.md) for $`\ell`$ and, for each $`i`$, let $`\rho_i\colon G\to\mathrm{Mat}_{n_i}(O)`$ be a monoid homomorphism and $`\mathcal L_i`$ a set of finitely supported functions $`G\to\mathrm{Mat}_{n_i}(O)`$. Assume:

- each $`\rho_i`$ is balanced for $`S`$ up to $`\beta_i`$, with relations $`\mathcal L_i`$, element $`\gamma_i`$ and exponent $`M`$, in the sense of the seven conditions in the statement of [balanced integral forms of rows](grh_is_row_eventually_is_balanced.md) (with $`f`$ the number of infinite places of $`E`$);
- for each $`k\in\kappa`$, $`\mu_k=(\mu_{k,t})_{t\in T}`$ is a family of homomorphisms $`G\to\overline{\mathbb Q}_\ell^\times`$ and $`\mathrm{val}_k`$ assigns an element of $`\overline{\mathbb Q}_\ell`$ to each finite set of finite places and each monoid homomorphism $`G\to\overline{\mathbb Q}_\ell`$, such that $`(\mu_k,\mathrm{val}_k)`$ is a family for $`S_0`$, in the sense of the four conditions in the statement of [families for ramified pairs](grh_exists_is_family.md) with $`S_0`$ in place of the bad places;
- $`B_i\in[0,\infty)`$ for each $`i`$, and, with $`\lambda_O`$ the [normalized length](../definitions/grh_norm_length.md), $`\mathrm{ord}_O`$ the normalized additive valuation of $`O`$ and $`\delta`$ running over $`z`$ and $`(z^{\mathsf c})^{-1}`$ (the [identity-or-conjugate-inverse](../definitions/grh_id_or_conj_inv.md) of $`z`$, with $`z^{\mathsf c}`$ the [conjugate](../definitions/grh_conj_gal_2.md)),

  $`\displaystyle \lambda_O\Bigl(\beta_i+\sum_{\delta}\mathrm{ord}_O\det\bigl(\rho_i(\delta)-1\bigr)\Bigr)\le B_i;`$

- $`c,\eta`$ are nonnegative reals with $`\eta>0`$ and $`v_\ell^+\bigl(\mu_{k,t}(z)-1\bigr)\le c`$ for all $`k,t`$;
- $`m\in\mathbb N`$.

Then there are a finite set $`I`$ of finite places of $`E`$ and a monoid homomorphism $`\psi\colon G\to\overline{\mathbb Q}_\ell`$ such that for every $`d\in\mathbb N`$ with $`1\le d\le m`$:

1. for every $`k\in\kappa`$,

   $`\displaystyle v_\ell^+\bigl(\mathrm{val}_k(I,\psi^d)\bigr)\le v_\ell^+\bigl(\mathrm{val}_k(\varnothing,1)\bigr)+8c+\eta;`$

2. $`\psi^d`$ is an [auxiliary twist](../definitions/grh_is_aux_twist.md) for $`(S_0,I)`$ with bound $`\eta`$;
3. for every $`i\in\iota`$ and every sufficiently large coefficient ring $`O'`$ there are an inclusion $`O\subseteq O'`$, with inclusion map $`e\colon O\to O'`$, and a monoid homomorphism $`\psi'\colon G\to O'`$ whose image in $`\overline{\mathbb Q}_\ell`$ is $`\psi^d`$, such that

   $`\displaystyle \lambda_{O'}\Bigl(\mathrm{length}_{O'}\mathrm{Sel}\bigl(\rho'_i,\ S\cup I\cup\overline I,\ e(\mathcal L_i\cup\{\delta_{\gamma_i}\}),\ O'/\ell^MO'\bigr)\Bigr)\le B_i+\eta .`$

   Here $`\rho'_i(g)=\psi'(g)\,e(\rho_i(g))`$, $`\mathrm{Sel}`$ is the [Selmer module](../definitions/grh_selmer_module.md), $`\delta_{\gamma_i}`$ is the finitely supported function with value the identity matrix at $`\gamma_i`$ and $`0`$ elsewhere, and $`e(\cdot)`$ applies $`e`$ to every matrix entry of every relation.

## Proof

**Notation.** Throughout, $`\|\cdot\|`$ is the norm of $`\overline{\mathbb Q}_\ell`$ (it extends the $`\ell`$-adic absolute value and is ultrametric), $`D_\ell=L_\ell\cup\overline{L_\ell}`$, and for a valuation subring $`A`$ of $`\Omega`$ we write $`I_A`$ for its inertia group in $`G`$ and $`v_A`$ for its multiplicative valuation. For $`g\in G`$ and a Boolean $`b`$ we write $`g^{[b]}`$ for the identity-or-conjugate-inverse: $`g^{[\mathrm{true}]}=g`$, $`g^{[\mathrm{false}]}=(g^{\mathsf c})^{-1}`$. We write $`\bar\rho_i(g)`$ for the image of $`\rho_i(g)`$ in $`\mathrm{Mat}_{n_i}(O/\ell^MO)`$. For a coefficient ring $`R`$, $`\mathrm{ord}_R`$ is its normalized additive valuation and $`\lambda_R`$ its [normalized length](../definitions/grh_norm_length.md). Elements of coefficient rings are viewed in $`\overline{\mathbb Q}_\ell`$. Auxiliary prime data, the property "anticyclotomic at $`P`$", pencils and the tie relations $`\mathrm{Tie}_i(J,x)`$ are as defined in the statement of [pencils of tied primes](grh_exists_is_pencil.md). For $`a\in\mathbb Z/q\mathbb Z`$ ($`q\ge1`$), $`[a]\in\{0,\ldots,q-1\}`$ is its least nonnegative representative.

We first record nine auxiliary facts.

*Claim 1 (coefficient rings).* Let $`R=\{x\in K:\|x\|\le1\}`$ be a coefficient ring, $`K`$ a finite Galois extension of $`\mathbb Q_\ell`$ inside $`\overline{\mathbb Q}_\ell`$.

- (a) $`R`$ is a $`\mathbb Z_\ell`$-algebra and a discrete valuation ring of characteristic $`0`$, free of finite rank as a $`\mathbb Z_\ell`$-module, and $`R/\mathfrak a`$ is finite for every nonzero ideal $`\mathfrak a`$. Every unit of $`R`$ has norm $`1`$.
- (b) For every $`x\in R`$, $`\lambda_R(\mathrm{ord}_Rx)=v_\ell^+(x)`$.
- (c) For coefficient rings $`R_1,R_2`$ there is a coefficient ring containing both. For every $`x\in\overline{\mathbb Q}_\ell`$ with $`\|x\|\le1`$ there is a coefficient ring $`R_x`$ with $`x\in R'`$ for every coefficient ring $`R'\supseteq R_x`$. Consequently, finitely many properties, each holding for all coefficient rings containing a given one, hold simultaneously for all coefficient rings containing a single one.

*Proof.* (a) The field $`\mathbb Q_\ell`$ is complete for its discrete valuation, has characteristic $`0`$ and residue field with $`\ell`$ elements. By [finite extensions of henselian discretely valued fields](../library/neukirch_algebraic_number_theory/assets/lib_henselian_dvr_finite_extension.md), the $`\ell`$-adic valuation has exactly one extension to $`K`$; this extension is discrete, its valuation ring $`\mathcal O_K`$ is the integral closure of $`\mathbb Z_\ell`$ in $`K`$ and is a free $`\mathbb Z_\ell`$-module of rank $`[K:\mathbb Q_\ell]`$, and $`\#(\mathcal O_K/\ell^s\mathcal O_K)=\ell^{s[K:\mathbb Q_\ell]}`$ is finite for every $`s`$. The restriction of $`\|\cdot\|`$ to $`K`$ extends the $`\ell`$-adic absolute value, so by uniqueness its valuation ring $`R`$ equals $`\mathcal O_K`$. It contains $`\mathbb Z_\ell`$, and it has characteristic $`0`$ as a subring of a field of characteristic $`0`$. A nonzero ideal $`\mathfrak a`$ of the discrete valuation ring $`R`$ is $`\varpi^sR`$ for a uniformizer $`\varpi`$ and some $`s`$. Since $`\|\ell\|=\ell^{-1}<1`$, $`\ell`$ is not a unit of $`R`$, so $`\ell\in\varpi R`$ and $`\ell^s\in\mathfrak a`$; thus $`R/\mathfrak a`$ is a quotient of the finite ring $`R/\ell^sR`$. If $`w`$ is a unit, then $`\|w\|\le1`$ and $`\|w^{-1}\|\le1`$ with $`\|w\|\,\|w^{-1}\|=1`$, so $`\|w\|=1`$.

(b) Let $`\varpi`$ be the irreducible element used to define $`\lambda_R`$; it is a non-unit of $`R`$, so $`\|\varpi\|<1`$ by (a) and $`c_R=-\log_\ell\|\varpi\|>0`$. If $`x=0`$, both sides are $`\infty`$. Otherwise $`x=w\varpi^s`$ with $`w`$ a unit and $`s=\mathrm{ord}_Rx`$, so $`\|x\|=\|\varpi\|^s`$ by (a), and $`-\log_\ell\|x\|=s\,c_R\ge0`$. Hence $`v_\ell^+(x)=s\,c_R=\lambda_R(s)`$.

(c) If $`R_i=\mathcal O_{K_i}`$, the compositum $`K_1K_2`$ is a finite Galois extension of $`\mathbb Q_\ell`$ in $`\overline{\mathbb Q}_\ell`$, and its coefficient ring contains $`R_1`$ and $`R_2`$. If $`\|x\|\le1`$, then $`x`$ is algebraic over $`\mathbb Q_\ell`$, because $`\overline{\mathbb Q}_\ell`$ is an algebraic closure of $`\mathbb Q_\ell`$. The Galois closure $`K_x`$ of $`\mathbb Q_\ell(x)`$ in $`\overline{\mathbb Q}_\ell`$ is finite Galois (characteristic $`0`$), and $`x`$ lies in its coefficient ring $`R_x`$, hence in every coefficient ring containing $`R_x`$. The last sentence follows by taking an upper bound of the finitely many given rings, which exists by the first sentence and induction. $`\square`$

*Claim 2 (comparing valuations).* Let $`x,y\in\overline{\mathbb Q}_\ell`$ and let $`c\ge0`$ be real. (a) $`v_\ell^+(x)\le c`$ if and only if $`\|x\|\ge\ell^{-c}`$. (b) If $`\|x\|\le\|y\|`$ then $`v_\ell^+(y)\le v_\ell^+(x)`$. In particular, if $`x`$ divides $`y`$ in a coefficient ring, then $`v_\ell^+(x)\le v_\ell^+(y)`$.

*Proof.* (a) If $`\|x\|=0`$, then $`v_\ell^+(x)=\infty>c`$ and $`\|x\|<\ell^{-c}`$. If $`\|x\|>0`$, then, as $`c\ge0`$, $`\max\{0,-\log_\ell\|x\|\}\le c`$ holds if and only if $`-\log_\ell\|x\|\le c`$, that is, $`\|x\|\ge\ell^{-c}`$. (b) If $`\|x\|=0`$, the right side is $`\infty`$. Otherwise $`0<\|x\|\le\|y\|`$, so $`-\log_\ell\|y\|\le-\log_\ell\|x\|`$, and $`t\mapsto\max\{0,t\}`$ is monotone. If $`y=xr`$ with $`r`$ in a coefficient ring, then $`\|r\|\le1`$, so $`\|y\|\le\|x\|`$, and (b) applies with the roles exchanged. $`\square`$

*Claim 3 (continuous characters are unitary).* If $`\nu\colon G\to\overline{\mathbb Q}_\ell^\times`$ is a continuous homomorphism, then $`\|\nu(g)\|=1`$ for all $`g\in G`$.

*Proof.* The map $`g\mapsto\|\nu(g)\|`$ is a continuous homomorphism from the compact group $`G`$ to the multiplicative group $`\mathbb R_{>0}`$, so its image $`H`$ is a compact subgroup of $`\mathbb R_{>0}`$. If $`r\in H`$ with $`r\ne1`$, then one of $`r,r^{-1}`$ exceeds $`1`$ and its powers lie in $`H`$ and are unbounded, contradicting compactness. So $`H=\{1\}`$. $`\square`$

*Claim 4 (point characters).* Let $`J`$ be a finite set of finite places, $`N\in\mathbb N`$, $`h_j\colon G\to\mathbb Z/\ell^N\mathbb Z`$ ($`j\in J`$) group homomorphisms, $`R`$ a commutative ring and $`y\in R^J`$ with $`y_j^{\ell^N}=1`$ for all $`j`$. Put
```math
\chi_y(g)=\prod_{j\in J}y_j^{\,[h_j(g)]}\qquad(g\in G).
```

- (a) $`\chi_y\colon G\to R`$ is a monoid homomorphism, and for $`d\in\mathbb N`$, $`\chi_y(g)^d=\chi_{y^d}(g)`$, where $`y^d=(y_j^d)_j`$ again satisfies $`(y_j^d)^{\ell^N}=1`$.
- (b) If every $`h_j`$ is locally constant, then $`\chi_y`$ is locally constant.
- (c) Suppose $`R`$ is a coefficient ring, every $`h_j`$ [comes](../definitions/grh_is_from_u1.md) from $`U(1)`$ relative to $`(L_\ell,\{j\})`$, and $`I`$ is a set of finite places with $`y_j=1`$ for every $`j\in J\setminus I`$. Then $`\chi_y\colon G\to\overline{\mathbb Q}_\ell`$ comes from $`U(1)`$ relative to $`(L_\ell,I)`$.

*Proof.* (a) Since $`y_j^{\ell^N}=1`$, the power $`y_j^s`$ ($`s\in\mathbb N`$) depends only on $`s`$ modulo $`\ell^N`$. As $`[h_j(gg')]\equiv[h_j(g)]+[h_j(g')]`$ and $`[h_j(1)]=0`$, we get $`\chi_y(gg')=\chi_y(g)\chi_y(g')`$ and $`\chi_y(1)=1`$. Also $`\chi_y(g)^d=\prod_j(y_j^d)^{[h_j(g)]}=\chi_{y^d}(g)`$. (b) The value $`\chi_y(g)`$ depends only on the tuple $`(h_j(g))_{j\in J}`$, and the set of $`g'`$ with $`h_j(g')=h_j(g)`$ for all $`j`$ is a finite intersection of open neighbourhoods of $`g`$. (c) Write the monoid $`\mathbb Z/\ell^N\mathbb Z`$ additively, and for each $`j`$ let $`\eta_j`$ be a homomorphism from the finite ideles to $`\mathbb Z/\ell^N\mathbb Z`$ as in the definition of coming from $`U(1)`$ for $`h_j`$. Put $`\eta(a)=\prod_jy_j^{[\eta_j(a)]}`$; it is a monoid homomorphism by the computation in (a). Condition 1: $`\eta_j(t_f)=0`$ for $`t\in E^\times`$, so $`\eta(t_f)=1`$. Condition 2: let $`a`$ be a unit at every place outside $`D_\ell`$ with $`v_w(a_w-1)<1`$ for all $`w\in I\setminus D_\ell`$. For $`j\notin I`$ the factor is $`1^{[\eta_j(a)]}=1`$. For $`j\in I`$ we have $`\{j\}\setminus D_\ell\subseteq I\setminus D_\ell`$, so condition 2 for $`h_j`$ gives $`\eta_j(a)=0`$ and the factor is $`y_j^0=1`$. So $`\eta(a)=1`$. Condition 3: if the Artin map sends $`x`$ to the class of $`g`$, then $`h_j(g)=\eta_j(x/\bar x)`$ for every $`j`$, so $`\chi_y(g)=\eta(x/\bar x)`$. Local constancy follows from (b), since characters coming from $`U(1)`$ are locally constant. $`\square`$

*Claim 5 (characters from $`U(1)`$ are unramified away from the modulus).* Let $`C`$ be a commutative monoid, $`I`$ a set of finite places, and $`\chi\colon G\to C`$ a homomorphism coming from $`U(1)`$ relative to $`(L_\ell,I)`$. Let $`v`$ be a finite place with $`v\notin I`$ and $`\bar v\notin I`$, let $`A`$ lie over $`v`$, and let $`g\in I_A`$. Then $`\chi(g)=1`$.

*Proof.* Since $`I_A`$ is a group, $`g^{-1}`$ stabilizes $`A`$ and $`g^{-1}a\equiv a=a^{1}\pmod{\mathfrak m_A}`$ for all $`a\in A`$. Apply [local Artin preimages](grh_exists_local_artin_eq.md) with $`\Gamma=G`$, $`q=1=q_v^0`$ and $`n=0`$: there is $`x\in E_v^\times`$ with $`v(x)=1`$ whose local Artin symbol at $`A`$ is the class of $`g`$. By [comparison of local Artin maps](grh_artin_at_eq_of_local_artin_eq.md), $`\mathrm{Art}_v(x)`$ is the class of $`g`$ in $`G^{\mathrm{ab}}`$, and by [the Artin map on local ideles](grh_artin_map_loc_idele.md) the global Artin map sends the idele $`a=[x]_v`$ (component $`x`$ at $`v`$, $`1`$ elsewhere) to the class of $`g`$. Choose $`\eta_\chi`$ to be a monoid homomorphism on the finite ideles witnessing that $`\chi`$ [comes](../definitions/grh_is_from_u1.md) from $`U(1)`$ relative to $`(L_\ell,I)`$. Condition 3 then gives $`\chi(g)=\eta_\chi(a/\bar a)`$, where $`\bar a=[\bar x]_{\bar v}`$ has the conjugate $`\bar x\in E_{\bar v}^\times`$ at $`\bar v`$ and $`1`$ elsewhere. Both $`a`$ and $`\bar a`$ have unit components at every place, since $`v(x)=1`$ and conjugation preserves valuations. For $`u\in I\setminus D_\ell`$ we have $`u\ne v`$ and $`u\ne\bar v`$, so the components of $`a`$ and $`\bar a`$ at $`u`$ equal $`1`$, and $`v_u(1-1)=0<1`$. Condition 2 gives $`\eta_\chi(a)=\eta_\chi(\bar a)=1`$. As $`\eta_\chi(a)=\eta_\chi(a/\bar a)\,\eta_\chi(\bar a)`$, we get $`\chi(g)=\eta_\chi(a/\bar a)=1`$. $`\square`$

*Claim 6 (point characters on a pencil).* Let $`(P_0,J,x)`$ be a pencil for some $`(S_0,U,W,N)`$, with data $`x(v)=((A_v,\gamma_v,\varphi_v,h_v),t_v)`$, and let $`\chi_y`$ be as in Claim 4 for the characters $`(h_j)_{j\in J}`$. Then $`\chi_y(\gamma_v)=y_v`$ for every $`v\in J`$, and $`\chi_y(\varphi_v)=y_{P_0}`$ for every $`v\in J\setminus\{P_0\}`$.

*Proof.* Let $`v\in J`$. By pencil condition 3, $`l_v`$ is anticyclotomic at $`v`$ for $`L_\ell`$: $`A_v`$ lies over $`v`$, $`\gamma_v\in I_{A_v}`$ and $`h_v(\gamma_v)=1`$. Let $`w\in J`$ with $`w\ne v`$. Then $`h_w`$ comes from $`U(1)`$ relative to $`(L_\ell,\{w\})`$. Moreover $`v\ne w`$, and $`\bar v\ne w`$ because otherwise $`\bar w=v\in J`$, which is excluded since $`J`$ is auxiliary (pencil condition 1). So Claim 5 (with $`C=\mathbb Z/\ell^N\mathbb Z`$ and $`I=\{w\}`$) gives $`h_w(\gamma_v)=0`$. Hence $`\chi_y(\gamma_v)=y_v^{[1]}=y_v`$, because $`[1]\equiv1\pmod{\ell^N}`$ and powers of $`y_v`$ depend only on the exponent modulo $`\ell^N`$. For $`v\ne P_0`$, pencil condition 4 gives $`h_w(\varphi_v)=1`$ for $`w=P_0`$ and $`0`$ otherwise, so $`\chi_y(\varphi_v)=y_{P_0}`$. $`\square`$

*Claim 7 (points on a line through a root of unity).* Let $`R`$ be a commutative ring, $`k\in\mathbb N`$, $`u\in R`$ with $`u^{\ell^k}=1`$, and $`t\in R`$. Then $`\ell`$ divides $`\bigl((1+t(u-1))-1\bigr)^{\ell^k}=t^{\ell^k}(u-1)^{\ell^k}`$ in $`R`$.

*Proof.* If $`k=0`$, then $`u=1`$ and the element is $`0`$. Let $`k\ge1`$. In $`R/\ell R`$ the binomial coefficients $`\binom{\ell}{i}`$, $`0< i<\ell`$, vanish, so $`\alpha\mapsto\alpha^\ell`$ is additive, and so is $`\alpha\mapsto\alpha^{\ell^k}`$. Hence $`(u-1)^{\ell^k}\equiv u^{\ell^k}+(-1)^{\ell^k}=1+(-1)^{\ell^k}\pmod{\ell R}`$. If $`\ell`$ is odd this is $`0`$. If $`\ell=2`$ it is $`2\equiv0`$. So $`\ell\mid(u-1)^{\ell^k}`$, and hence $`\ell\mid t^{\ell^k}(u-1)^{\ell^k}`$. $`\square`$

*Claim 8 (determinants and characteristic polynomials).* Let $`R`$ be a commutative ring, $`A,A'\in\mathrm{Mat}_n(R)`$ with $`AA'=1`$, and $`u\in R`$. Then $`\det(uA-1)`$ divides $`\det(u\cdot1-A')`$, the characteristic polynomial of $`A'`$ evaluated at $`u`$.

*Proof.* $`(uA-1)A'=uAA'-A'=u\cdot1-A'`$, and the determinant is multiplicative. $`\square`$

*Claim 9 (the neighbourhood $`W`$).* Let $`W`$ be the set of $`g\in G`$ such that $`v_\ell^+(\mu_{k,t}(g)-1)\le c`$ for all $`k\in\kappa`$, $`t\in T`$, and $`\bar\rho_i(g)=\bar\rho_i(z)`$ and $`\bar\rho_i(g^{[\mathrm{false}]})=\bar\rho_i(z^{[\mathrm{false}]})`$ for all $`i\in\iota`$. Then $`W`$ is a neighbourhood of $`z`$ in $`G`$.

*Proof.* Since $`\kappa`$, $`T`$ and $`\iota`$ are finite, it suffices to show that each condition defines a neighbourhood of $`z`$. Fix $`k,t`$ and put $`r=\|\mu_{k,t}(z)-1\|`$; by hypothesis and Claim 2(a), $`r\ge\ell^{-c}>0`$. The set of $`g`$ with $`\|\mu_{k,t}(g)-\mu_{k,t}(z)\|< r`$ is open, by continuity of $`\mu_{k,t}`$ (condition 1 of a family) and of the inclusion of units, and contains $`z`$. For such $`g`$ the ultrametric inequality gives $`\|\mu_{k,t}(g)-1\|=\|(\mu_{k,t}(g)-\mu_{k,t}(z))+(\mu_{k,t}(z)-1)\|=r\ge\ell^{-c}`$, so $`v_\ell^+(\mu_{k,t}(g)-1)\le c`$ by Claim 2(a). Fix $`i`$. By condition 1 of balanced representations, $`\bar\rho_i`$ is locally constant, so $`\{g:\bar\rho_i(g)=\bar\rho_i(z)\}`$ is a neighbourhood of $`z`$. The map $`g\mapsto g^{[\mathrm{false}]}=(\mathsf cg\mathsf c)^{-1}`$ is continuous, since conjugation by the fixed element $`\mathsf c`$ and inversion are continuous on the profinite group $`\mathrm{Gal}(\Omega/\mathbb Q)`$. So the preimage under it of the neighbourhood $`\{h:\bar\rho_i(h)=\bar\rho_i(z^{[\mathrm{false}]})\}`$ of $`z^{[\mathrm{false}]}`$ is a neighbourhood of $`z`$. $`\square`$

**Step 1 (the pencil bound).** By Claim 1(a), $`O`$ satisfies the ring hypotheses of [pencils of tied primes](grh_exists_is_pencil.md). Apply it with $`S\subseteq S_0`$, $`z`$, the $`\rho_i`$, $`\mathcal L_i`$, $`\gamma_i`$, $`\beta_i`$, $`M`$, the neighbourhood $`W`$ of Claim 9, and $`a=\ell^M`$. Write $`U_i(g)`$ for $`\bar\rho_i(g)=1`$. We obtain $`J_0\in\mathbb N`$ such that:

(P1) for every $`N\in\mathbb N`$ there are $`P_0,J,x`$ such that $`(P_0,J,x)`$ is a pencil for $`(S_0,U,W,N)`$, $`|J|\le J_0`$, and for every $`i`$,
```math
\mathrm{length}_O\mathrm{Sel}\bigl(\rho_i,\ S\cup J\cup\overline J,\ \mathcal L_i\cup\mathrm{Tie}_i(J,x)\cup\{\delta_{\gamma_i}\cdot1\},\ O/\ell^MO\bigr)\le\beta_i .
```

**Step 2 (constants).** Choose a real $`\delta>0`$ with $`(8J_0+2)\delta<\eta`$. For $`s`$ in the disjoint union $`\iota\sqcup\kappa`$ put $`b_s=B_i`$ if $`s=i\in\iota`$, and $`b_s=v_\ell^+(\mathrm{val}_k(\varnothing,1))+8c`$ if $`s=k\in\kappa`$. These are finite: $`B_i<\infty`$ by hypothesis, and $`\mathrm{val}_k(\varnothing,1)\ne0`$ by condition 4 of a family. Put $`L_1=J_0\bigl(2\sum_{i\in\iota}|n_i|+2|\kappa|\,|T|\bigr)`$ and $`L_2=\sum_{d=1}^md`$.

**Step 3 (choice of $`N_1`$ and $`N`$).** Apply [roots of unity keeping valuations low](grh_exists_roots_of_unity_ell_val_le.md) with index set $`\iota\sqcup\kappa`$, $`\delta`$, $`m=1`$, $`L=L_1`$, $`a=1`$, $`q=1`$ and bounds $`(b_s)_s`$. Fix one $`N_1`$ beyond its threshold, and a coefficient ring $`O_1`$ such that its conclusion (for $`N_1`$) holds for every coefficient ring containing $`O_1`$. Apply the same result again with index set $`\iota\sqcup\kappa`$, $`\delta`$, $`m`$, $`L=L_2`$, $`a=\ell^{N_1}`$, $`q=J_0`$ and bounds $`B'_s=\delta+b_s+8J_0\delta`$. Fix $`N`$ beyond its threshold with moreover $`N\ge N_1+2M`$, and a coefficient ring $`O_2`$ such that its conclusion (for $`N`$) holds for every coefficient ring containing $`O_2`$.

**Step 4 (the pencil).** By (P1) for this $`N`$, fix a pencil $`(P_0,J,x)`$ for $`(S_0,U,W,N)`$ with $`|J|\le J_0`$, write $`x(v)=((A_v,\gamma_v,\varphi_v,h_v),t_v)`$, and put $`J'=J\setminus\{P_0\}`$ and $`S'=S\cup J\cup\overline J`$. The pencil conditions give:

- (i) $`J`$ is auxiliary for $`S_0`$, hence so is every subset of $`J`$;
- (ii) for $`v\in J`$: $`h_v`$ comes from $`U(1)`$ relative to $`(L_\ell,\{v\})`$, so it is locally constant; $`A_v`$ lies over $`v`$; $`\varphi_v`$ stabilizes $`A_v`$ with $`v_{A_v}(\varphi_v(x)-x^{q_v})<1`$ for $`v_{A_v}(x)\le1`$; $`v\notin L_\ell`$; and $`\gamma_v`$ is the [chosen tame inertia generator](../definitions/grh_tame_generator.md) of $`A_v`$;
- (iii) $`\varphi_{P_0}\in W`$. So $`v_\ell^+(\mu_{k,t}(\varphi_{P_0})-1)\le c`$ for all $`k,t`$, and $`\bar\rho_i(\varphi_{P_0}^{[b]})=\bar\rho_i(z^{[b]})`$ for all $`i`$ and $`b`$.

For $`y`$ in a coefficient ring with $`y_j^{\ell^N}=1`$ ($`j\in J`$), $`\chi_y`$ denotes the point character of Claim 4 for $`(h_j)_{j\in J}`$.

**Step 5 (a large coefficient ring $`O'`$ and value polynomials).** For each $`k\in\kappa`$ and $`I\subseteq J`$, the set $`I`$ is auxiliary for $`S_0`$ by (i). Condition 2 of a family gives a finite set $`\alpha_{k,I}`$ and $`g_a\in G`$, $`c_a\in\overline{\mathbb Q}_\ell`$ ($`a\in\alpha_{k,I}`$) with $`\|c_a\|\le1`$ and $`\mathrm{val}_k(I,\chi)=\sum_ac_a\chi(g_a)`$ for all monoid homomorphisms $`\chi\colon G\to\overline{\mathbb Q}_\ell`$. By Claim 3, the elements $`\mu_{k,t}(\varphi_v^{\varepsilon})`$ ($`k\in\kappa`$, $`t\in T`$, $`v\in J`$, $`\varepsilon=\pm1`$) have norm $`1`$. By Claim 1(c), fix a coefficient ring $`O'`$ containing $`O`$, $`O_1`$ and $`O_2`$, all the $`c_a`$ (for all $`k`$ and $`I\subseteq J`$) and all the $`\mu_{k,t}(\varphi_v^{\varepsilon})`$; there are finitely many. Let $`e\colon O\to O'`$ be the inclusion. Put
```math
V_{k,I}=\sum_{a\in\alpha_{k,I}}c_a\prod_{j\in J}X_j^{[h_j(g_a)]}\in O'[X_j:j\in J].
```
Then (P2): for every $`y\in O'^J`$ with $`y_j^{\ell^N}=1`$ for all $`j`$, $`V_{k,I}(y)=\sum_ac_a\chi_y(g_a)=\mathrm{val}_k(I,\chi_y)`$, using Claim 4(a).

**Step 6 (sharp polynomials at the point $`1`$).** For $`i\in\iota`$ put $`\mathcal L'_i=\mathcal L_i\cup\{\delta_{\gamma_i}\cdot1\}\cup\mathrm{Tie}_i(J',x)`$. Apply [the sharp Fitting polynomial](grh_exists_sharp_fitting_poly.md) with $`\ell\ne0`$, $`M`$, $`q=\ell^N`$, $`O_0=O`$, the discrete valuation ring $`O`$ of characteristic $`0`$ (Claim 1(a)), $`e_0=\mathrm{id}`$, $`\sigma=J`$, $`h=(h_j)_{j\in J}`$ (locally constant by (ii)), $`\rho=\rho_i`$ (with $`\bar\rho_i`$ locally constant by condition 1 of balanced representations), $`S'`$, $`\mathcal L'_i`$ and $`y_0=(1)_{j\in J}`$. Since $`1^s=1`$, the twisted function $`r_{(1),\mathrm{id}}`$ is $`\rho_i`$. We get $`G_i\in O[X_j:j\in J]`$ with:

- (G1) $`\mathrm{ord}_OG_i((1)_j)\le\mathrm{length}_O\mathrm{Sel}(\rho_i,S',\mathcal L'_i,O/\ell^MO)`$;
- (G2) for every discrete valuation ring $`O''`$, ring homomorphism $`e''\colon O\to O''`$ and $`y\in O''^J`$: $`\mathrm{length}_{O''}\mathrm{Sel}(r_{y,e''},S',e''(\mathcal L'_i),O''/\ell^MO'')\le\mathrm{ord}_{O''}(G_i^{e''}(y))`$.

Apply [dropping ties](grh_length_le_of_drop_ties.md) to the pencil $`(P_0,J,x)`$ for $`(S_0,U,W,N)`$ and $`\rho=\rho_i`$, with $`k=N_1`$, $`O'=O`$, $`e=\mathrm{id}`$, $`u=1`$, $`I=\{P_0\}`$, $`w(P_0,b)=z^{[b]}`$, $`S=S'`$ and $`\mathcal L=\mathcal L'_i`$. Its hypotheses hold. On inertia above places outside $`S_0\supseteq S`$, $`\rho_i=1`$ by condition 2 of balanced representations. We have $`N_1+2M\le N`$. $`U_i(g)`$ means $`\bar\rho_i(g)=1`$. $`O`$ is a discrete valuation ring and $`1^{\ell^{N_1}}=1`$. We have $`u=1`$. Finally $`\bar\rho_i(\varphi_{P_0}^{[b]})=\bar\rho_i(z^{[b]})`$ by (iii). With $`u=1`$ all $`y_j=1`$, so $`r=\rho_i`$, and we get
```math
\mathrm{length}_O\mathrm{Sel}(\rho_i,S',\mathcal L'_i,O/\ell^MO)\le\mathrm{length}_O\mathrm{Sel}\bigl(\rho_i,S',\mathcal L'_i\cup\mathrm{Tie}_i(\{P_0\},x),O/\ell^MO\bigr)+\sum_b\mathrm{ord}_O\det\bigl(\rho_i(z^{[b]})-1\bigr).
```
Since $`\mathrm{Tie}_i(J',x)\cup\mathrm{Tie}_i(\{P_0\},x)=\mathrm{Tie}_i(J,x)`$, the relation set $`\mathcal L'_i\cup\mathrm{Tie}_i(\{P_0\},x)`$ equals $`\mathcal L_i\cup\mathrm{Tie}_i(J,x)\cup\{\delta_{\gamma_i}\cdot1\}`$, and by (P1) the first term is at most $`\beta_i`$. With (G1), monotonicity and additivity of $`\lambda_O`$, Claim 1(b) and the hypothesis on $`B_i`$:
```math
v_\ell^+\bigl(G_i((1)_j)\bigr)=\lambda_O\bigl(\mathrm{ord}_OG_i((1)_j)\bigr)\le\lambda_O\Bigl(\beta_i+\sum_b\mathrm{ord}_O\det\bigl(\rho_i(z^{[b]})-1\bigr)\Bigr)\le B_i=b_i.\qquad\text{(E1)}
```

For $`k\in\kappa`$ we claim (E2): $`v_\ell^+(\mathrm{val}_k(\{P_0\},1))\le b_k`$, where $`1`$ is the constant homomorphism. Apply condition 3 of a family with $`I=\varnothing`$, $`P=P_0\notin\varnothing`$, $`\chi=1`$, $`A=A_{P_0}`$, $`\varphi=\varphi_{P_0}`$ and the constant $`c`$. Here $`\{P_0\}`$ is auxiliary by (i). The constant $`1=\chi_{(1)}`$ comes from $`U(1)`$ relative to $`(L_\ell,\varnothing)`$ by Claim 4(c). $`A_{P_0}`$ and $`\varphi_{P_0}`$ are as required by (ii). And $`v_\ell^+(1-\mu_{k,t}(\varphi_{P_0})\cdot1^{\varepsilon})=v_\ell^+(\mu_{k,t}(\varphi_{P_0})-1)\le c`$ by (iii), since $`\|1-x\|=\|x-1\|`$. Hence $`v_\ell^+(\mathrm{val}_k(\{P_0\},1))\le v_\ell^+(\mathrm{val}_k(\varnothing,1))+8c=b_k`$.

**Step 7 (a root of unity on the line).** For $`s\in\iota\sqcup\kappa`$ and $`j\in J`$ put $`\tau_{s,j}=1`$ if $`j=P_0`$; $`\tau_{s,j}=e(t_{j,i})`$ if $`j\ne P_0`$ and $`s=i\in\iota`$; and $`\tau_{s,j}=0`$ if $`j\ne P_0`$ and $`s\in\kappa`$. Let $`\Lambda_s(X)=(1+\tau_{s,j}(X-1))_{j\in J}`$, and define one-variable polynomials over $`O'`$ by $`F^1_i(X)=G_i^e(\Lambda_i(X))`$ for $`i\in\iota`$ and $`F^1_k(X)=V_{k,\{P_0\}}(\Lambda_k(X))`$ for $`k\in\kappa`$. At $`X=1`$ all coordinates of $`\Lambda_s(1)`$ equal $`1`$. So $`F^1_i(1)=e(G_i((1)_j))`$ has $`v_\ell^+\le b_i`$ by (E1). By (P2), $`F^1_k(1)=\mathrm{val}_k(\{P_0\},\chi_{(1)})=\mathrm{val}_k(\{P_0\},1)`$ has $`v_\ell^+\le b_k`$ by (E2).

Let $`T_1=(J\times\iota\times\{\mathrm{true},\mathrm{false}\})\sqcup((\kappa\times T)\times J\times\{\pm1\})`$. Put $`D_{(v,i,b)}=\det\bigl(X\cdot1-e(\rho_i((\varphi_v^{[b]})^{-1}))\bigr)`$, monic of degree $`|n_i|`$, and $`D_{((k,t),v,\varepsilon)}=X-\mu_{k,t}(\varphi_v^{\varepsilon})`$, monic of degree $`1`$ with coefficients in $`O'`$ by the choice of $`O'`$. Then $`\sum_{T_1}\deg D=|J|\bigl(2\sum_i|n_i|+2|\kappa||T|\bigr)\le L_1`$. Apply the conclusion of Step 3 for $`N_1`$ in $`O'\supseteq O_1`$, with a one-point set $`\sigma`$ ($`|\sigma|=1\le1`$), $`m=1`$, the polynomials $`F^1_s`$, the point $`1`$ (so that $`\ell\mid(1-1)^1=0`$) and the $`D_n`$. We obtain $`u_0\in O'`$ with:

- (U1) $`u_0^{\ell^{N_1}}=1`$, hence $`\|u_0\|=1`$ and, as $`N\ge N_1`$, $`u_0^{\ell^N}=1`$;
- (U2) $`v_\ell^+(F^1_s(u_0))\le\delta+b_s`$ for every $`s\in\iota\sqcup\kappa`$;
- (U3) $`v_\ell^+(D_n(u_0))\le\delta`$ for every $`n\in T_1`$.

Put $`y^{(s)}=\Lambda_s(u_0)\in O'^J`$. For $`s=k\in\kappa`$ this point $`y'=y^{(k)}`$ does not depend on $`k`$: $`y'_{P_0}=u_0`$ and $`y'_j=1`$ for $`j\ne P_0`$. By (U1), $`(y'_j)^{\ell^N}=1`$; write $`\chi'=\chi_{y'}`$.

**Step 8 (second polynomials and their values on the line).** For $`i\in\iota`$ apply [the sharp Fitting polynomial](grh_exists_sharp_fitting_poly.md) with $`O_0=O`$, the discrete valuation ring $`O'`$ of characteristic $`0`$, $`e_0=e`$, $`\sigma=J`$, $`h`$, $`\rho_i`$, $`S'`$, $`\mathcal L_i\cup\{\delta_{\gamma_i}\cdot1\}`$ and $`y_0=y^{(i)}`$. We get $`F_i\in O'[X_j:j\in J]`$ with:

- (F1) $`\mathrm{ord}_{O'}F_i(y^{(i)})\le\mathrm{length}_{O'}\mathrm{Sel}\bigl(r_{y^{(i)},e},S',e(\mathcal L_i\cup\{\delta_{\gamma_i}\cdot1\}),O'/\ell^MO'\bigr)`$;
- (F2) for every discrete valuation ring $`O''`$, ring homomorphism $`e'\colon O'\to O''`$ and $`y\in O''^J`$: $`\mathrm{length}_{O''}\mathrm{Sel}\bigl(r_{y,e'\circ e},S',(e'\circ e)(\mathcal L_i\cup\{\delta_{\gamma_i}\cdot1\}),O''/\ell^MO''\bigr)\le\mathrm{ord}_{O''}(F_i^{e'}(y))`$.

For $`k\in\kappa`$ put $`F_k=V_{k,J}`$.

(E3) For $`i\in\iota`$: $`v_\ell^+(F_i(y^{(i)}))\le\delta+b_i+8J_0\delta`$. Apply [dropping ties](grh_length_le_of_drop_ties.md) with $`k=N_1`$, $`O'`$, $`e`$, $`u=u_0`$ (by (U1)), $`I=J'`$ (so $`P_0\notin I`$), $`w(v,b)=\varphi_v^{[b]}`$ (so the last hypothesis is trivial), $`S=S'`$ and $`\mathcal L=\mathcal L_i\cup\{\delta_{\gamma_i}\cdot1\}`$. The other hypotheses hold as in Step 6. Its point is $`y_j=1+\tau_{i,j}(u_0-1)=y^{(i)}_j`$, so $`r=r_{y^{(i)},e}`$, and
```math
\mathrm{length}_{O'}\mathrm{Sel}\bigl(r,S',e(\mathcal L_i\cup\{\delta_{\gamma_i}\cdot1\}),O'/\ell^MO'\bigr)\le\mathrm{length}_{O'}\mathrm{Sel}\bigl(r,S',e(\mathcal L'_i),O'/\ell^MO'\bigr)+\sum_{(v,b)\in J'\times\{\mathrm{true},\mathrm{false}\}}\mathrm{ord}_{O'}\det\bigl(u_0\,e(\rho_i(\varphi_v^{[b]}))-1\bigr).
```
By (G2) with $`O''=O'`$, $`e''=e`$ and $`y=y^{(i)}`$, the first term on the right is at most $`\mathrm{ord}_{O'}(G_i^e(y^{(i)}))=\mathrm{ord}_{O'}(F^1_i(u_0))`$. For each $`(v,b)`$ put $`A=e(\rho_i(\varphi_v^{[b]}))`$ and $`A'=e(\rho_i((\varphi_v^{[b]})^{-1}))`$. Then $`AA'=e(\rho_i(1))=1`$, so by Claim 8, $`\det(u_0A-1)`$ divides $`D_{(v,i,b)}(u_0)`$ in $`O'`$. By Claim 2(b) and (U3), $`v_\ell^+(\det(u_0A-1))\le v_\ell^+(D_{(v,i,b)}(u_0))\le\delta`$. Combining with (F1), applying the monotone additive map $`\lambda_{O'}`$ and Claim 1(b), and using (U2):
```math
v_\ell^+\bigl(F_i(y^{(i)})\bigr)\le v_\ell^+\bigl(F^1_i(u_0)\bigr)+\sum_{(v,b)\in J'\times\{\mathrm{true},\mathrm{false}\}}v_\ell^+\bigl(\det(u_0A-1)\bigr)\le\delta+b_i+2|J'|\delta\le\delta+b_i+8J_0\delta .
```

(E4) For $`k\in\kappa`$: $`v_\ell^+(F_k(y'))\le\delta+b_k+8J_0\delta`$. By (P2), $`V_{k,I}(y')=\mathrm{val}_k(I,\chi')`$ for every $`I\subseteq J`$. In particular $`v_\ell^+(\mathrm{val}_k(\{P_0\},\chi'))=v_\ell^+(F^1_k(u_0))\le\delta+b_k`$ by (U2). We show by induction on $`|I|`$ that for every $`I\subseteq J'`$,
```math
v_\ell^+\bigl(\mathrm{val}_k(\{P_0\}\cup I,\chi')\bigr)\le v_\ell^+\bigl(\mathrm{val}_k(\{P_0\},\chi')\bigr)+8|I|\delta .
```
For $`I=\varnothing`$ this is trivial. Let $`I=I_0\cup\{v\}`$ with $`v\in J'\setminus I_0`$. Apply condition 3 of a family with base set $`\{P_0\}\cup I_0`$, $`P=v`$, $`\chi=\chi'`$, $`A=A_v`$, $`\varphi=\varphi_v`$ and the constant $`\delta`$. We check its hypotheses. $`v\notin\{P_0\}\cup I_0`$. The set $`\{P_0\}\cup I`$ is auxiliary for $`S_0`$ by (i). $`\chi'`$ comes from $`U(1)`$ relative to $`(L_\ell,\{P_0\}\cup I_0)`$ by Claim 4(c), as $`y'_j=1`$ for $`j\ne P_0`$. $`A_v`$ and $`\varphi_v`$ are as required by (ii). For the bound, let $`t\in T`$ and $`\varepsilon\in\{1,-1\}`$, and put $`\mu=\mu_{k,t}(\varphi_v)`$, so $`\|\mu\|=1`$ by Claim 3. By Claim 6, $`\chi'(\varphi_v)=y'_{P_0}=u_0`$, with $`\|u_0\|=1`$. For $`\varepsilon=1`$, $`1-\mu u_0=-\mu(u_0-\mu^{-1})`$, so $`\|1-\mu u_0\|=\|u_0-\mu_{k,t}(\varphi_v^{-1})\|=\|D_{((k,t),v,-1)}(u_0)\|`$. For $`\varepsilon=-1`$, $`1-\mu u_0^{-1}=-u_0^{-1}(\mu-u_0)`$, so $`\|1-\mu u_0^{-1}\|=\|D_{((k,t),v,1)}(u_0)\|`$. By Claim 2(b) and (U3), $`v_\ell^+(1-\mu\chi'(\varphi_v)^{\varepsilon})=v_\ell^+(D_{((k,t),v,-\varepsilon)}(u_0))\le\delta`$. Condition 3 gives $`v_\ell^+(\mathrm{val}_k(\{P_0\}\cup I,\chi'))\le v_\ell^+(\mathrm{val}_k(\{P_0\}\cup I_0,\chi'))+8\delta`$, and the induction hypothesis finishes the step. With $`I=J'`$, $`\{P_0\}\cup J'=J`$ and $`|J'|\le J_0`$:
```math
v_\ell^+\bigl(F_k(y')\bigr)=v_\ell^+\bigl(\mathrm{val}_k(J,\chi')\bigr)\le\delta+b_k+8J_0\delta .
```

**Step 9 (a common tuple of roots of unity).** Apply the conclusion of Step 3 for $`N`$ in $`O'\supseteq O_2`$, with $`\sigma=J`$ ($`|J|\le J_0`$), $`T_2=\{1,\ldots,m\}`$, $`D_d=X^d-1`$ (monic of degree $`d\ge1`$, total degree $`L_2`$), $`F_{s,d}=F_s`$ and $`u_{s,d}=y^{(s)}`$ for all $`1\le d\le m`$. The hypotheses hold. By Claim 7 with $`k=N_1`$, $`u=u_0`$ and $`t=\tau_{s,j}`$, $`\ell`$ divides $`(y^{(s)}_j-1)^{\ell^{N_1}}`$. And $`v_\ell^+(F_s(y^{(s)}))\le B'_s`$ by (E3) and (E4). We obtain $`\zeta\in O'^J`$ such that, for all $`s\in\iota\sqcup\kappa`$, $`j\in J`$ and $`1\le d\le m`$:

- (Z1) $`v_\ell^+(F_s(\zeta^d))\le\delta+(\delta+b_s+8J_0\delta)< b_s+\eta`$, because $`(8J_0+2)\delta<\eta`$;
- (Z2) $`\zeta_j^{\ell^N}=1`$;
- (Z3) $`v_\ell^+(\zeta_j^d-1)\le\delta`$.

**Step 10 (conclusion).** Put $`I=J`$ and $`\psi=\chi_\zeta\colon G\to O'\subseteq\overline{\mathbb Q}_\ell`$, a monoid homomorphism by Claim 4(a) and (Z2). For $`d\in\mathbb N`$, $`\psi^d=\chi_{\zeta^d}`$. Fix $`d`$ with $`1\le d\le m`$.

1. For $`k\in\kappa`$, by (P2) and (Z1), $`v_\ell^+(\mathrm{val}_k(J,\psi^d))=v_\ell^+(V_{k,J}(\zeta^d))=v_\ell^+(F_k(\zeta^d))\le b_k+\eta=v_\ell^+(\mathrm{val}_k(\varnothing,1))+8c+\eta`$.
2. $`\psi^d`$ is an [auxiliary twist](../definitions/grh_is_aux_twist.md) for $`(S_0,J)`$ with bound $`\eta`$. The set $`J`$ is auxiliary for $`S_0`$ by (i). The character $`\psi^d=\chi_{\zeta^d}`$ comes from $`U(1)`$ relative to $`(L_\ell,J)`$ by Claim 4(c) (with $`I=J`$ and (ii)). Take $`\sigma(v)=\gamma_v`$ for $`v\in J`$. By (ii), $`v\notin L_\ell`$ and $`A_v`$ lies over $`v`$ with chosen tame generator $`\gamma_v`$; the cyclotomic condition modulo $`\ell^0=1`$ holds trivially, so $`\sigma`$ satisfies the [new-places condition](../definitions/grh_is_new_places.md) of level $`0`$. By Claim 6 and (Z3), $`\sum_{v\in J}v_\ell^+(\psi^d(\gamma_v)-1)=\sum_{v\in J}v_\ell^+(\zeta_v^d-1)\le|J|\delta\le J_0\delta<\eta`$.
3. Let $`i\in\iota`$. We show that every coefficient ring $`O''\supseteq O'`$ has the required property, so it holds for every sufficiently large coefficient ring. Then $`O\subseteq O'\subseteq O''`$; let $`e'\colon O'\to O''`$ be the inclusion, so that $`e'\circ e`$ is the inclusion of $`O`$ into $`O''`$. Let $`\psi'=\chi_{\zeta^d}`$ computed in $`O''`$. It is a monoid homomorphism $`G\to O''`$ by Claim 4(a), and its image in $`\overline{\mathbb Q}_\ell`$ is $`\psi^d`$. For every $`g\in G`$, $`\rho'_i(g)=\psi'(g)\,(e'\circ e)(\rho_i(g))=r_{\zeta^d,e'\circ e}(g)`$, and $`(e'\circ e)(\mathcal L_i\cup\{\delta_{\gamma_i}\cdot1\})`$ is the relation set of the statement. Also $`S'=S\cup I\cup\overline I`$, and $`O''`$ is a discrete valuation ring by Claim 1(a). By (F2), Claim 1(b) and (Z1),

   $`\displaystyle \lambda_{O''}\bigl(\mathrm{length}_{O''}\mathrm{Sel}(\rho'_i,S\cup I\cup\overline I,(e'\circ e)(\mathcal L_i\cup\{\delta_{\gamma_i}\}),O''/\ell^MO'')\bigr)\le\lambda_{O''}\bigl(\mathrm{ord}_{O''}F_i(\zeta^d)\bigr)=v_\ell^+\bigl(F_i(\zeta^d)\bigr)\le B_i+\eta,`$

   where $`F_i^{e'}(\zeta^d)=e'(F_i(\zeta^d))=F_i(\zeta^d)`$.

This proves the three conclusions for every $`d`$ with $`1\le d\le m`$. $`\blacksquare`$

## Formalization

```lean
lemma exists_anticyclotomic_twist {κ T : Type} [Finite κ] [Finite T] {O : CoeffRing ℓ} {ρ : ∀ i,
  _ →* Matrix _ (n i) O} {μ : κ → T → _} {L : ∀ _, _} {B : ι → _} (hρ : ∀ i, IsBalanced ℓ S (ρ i)
  (L i) (γ i) (β i) M) {val : κ → _} (hf : ∀ k, IsFamily S₀ (μ k) (val k)) (hB : ∀ i, B i ≠ ⊤) (hβ :
  ∀ i, O.normLength (β i + ∑ b, addVal _ (ρ i (idOrConjInv b z) - 1).det) ≤ B i) {c η : ℝ≥0} (hc :
  ∀ k t, ellVal ((μ k t z).1 - 1) ≤ c) (hη : 0 < η) m : ∃ I ψ, ∀ d ∈ Set.Icc 1 m,
  (∀ k, ellVal (val k I (ψ ^ d)) ≤ ellVal (val k ∅ 1) + 8 * c + η) ∧ IsAuxTwist S₀ I (ψ ^ d) η ∧
  ∀ i, ∀ᶠ O' in atTop, ∃ hO : O ≤ O', ∃ ψ', (∀ g, (ψ' g).1 = (ψ ^ d) g) ∧
  O'.normLength (length O' (selmerModule (twistRep (inclusion hO).1 ψ' (ρ i)) (unionWithConj S I)
  (mapRel (inclusion hO).1 '' (L i ∪ {.single (γ i) 1})) (QuotSpan (ℓ ^ M : ↑O')))) ≤ B i + η := by
```

The section variables of the file supply `{ℓ} [ThePrime ℓ] {E ι : Type} [Field E] [UnramCMField E] [Finite ι] {n : ι → Type} [∀ i, Fintype (n i)] {S₀ S : Finset (FinPlace E)} {z M} {γ β : ι → _} (hS : S ⊆ S₀) (hz : z ∈ inertiaAbove (S₀ \ placesDividing E ℓ))`.
