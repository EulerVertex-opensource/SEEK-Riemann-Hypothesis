---
type: lemma
title: "Existence of a reciprocity law with prescribed zeros and a unit value"
status: draft
source:
  kind: note
depends_on: [grh_stably_unram_exists_is_unit_sub_star, grh_exists_split_primes_relations, grh_chebotarev, grh_card_mul_pow_le, grh_card_trivialised_of_is_higman_projective, grh_finite_unramified_cocycles, grh_exists_primitive_relation, grh_mem_selmer_module_iff, grh_exists_is_tame_generator_for, grh_eq_zero_on_decomp_group, grh_eq_zero_of_mem_even_classes, grh_exists_apply_eq_nsmul, grh_cyc_char_eq_one_of_mem_inertia_above]
uses_definitions: [grh_frobenius_datum, grh_is_split_place, grh_is_law_2, grh_cm_conj, grh_conj_gal_2, grh_is_pro_galois, grh_d0, grh_split_places, grh_z1, grh_tame_generator, grh_selmer_z1, grh_frobenii_detect_roots, grh_finite_killed_fixed_inj, grh_cyc_char, grh_fin_place, grh_inertia_above, grh_is_frob_2, grh_is_place_over_2, grh_places_dividing, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_isLaw"
  module: "New.Selmer.ReciprocityLaw"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/ReciprocityLaw.lean"
  lines: "48-195"
  statement_hash: "f15ca43f70ba"
  proof_hash: "658f3456990d"
---

## Statement

Let $`\ell`$ be a prime, let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`E`$ be a CM number field with a chosen embedding into $`\Omega`$. Assume that $`E`$ contains a primitive $`5040`$th root of unity and has at least four infinite places. Write $`K=E^+`$ for its maximal real subfield, $`G_E=\mathrm{Gal}(\Omega/E)`$, and $`w^+`$ for the contraction to $`K`$ of a finite place $`w`$ of $`E`$. Let $`r,e\in\mathbb N`$ with $`r>0`$, put $`m=\ell^r`$ and $`R=\mathbb Z/m\mathbb Z`$, and write $`\chi_m`$ for the cyclotomic character modulo $`m`$. Write $`g^c`$ for conjugation of $`g`$ by the fixed complex conjugation of $`\Omega`$.

Let $`I`$ be a finite index set and $`k\in\mathbb N`$ with $`k\le |I|`$. For each $`i\in I`$, give a finite place $`w_i`$ of $`E`$ of prime absolute norm, a valuation subring $`A_i`$ of $`\Omega`$ over $`w_i`$, and a geometric Frobenius $`\sigma_i\in G_E`$ at $`A_i`$. This means that $`\sigma_i^{-1}`$ stabilizes $`A_i`$ and acts on its residue field by the $`\mathrm Nw_i`$-power map. Assume that $`w_i\nmid\ell`$ and $`\chi_m(\sigma_i)=1`$ for every $`i`$, and that $`i\mapsto w_i^+`$ is injective. For every map $`y:\{0,\ldots,k-1\}\to G_E`$, there exist a function $`z:G_E\to R`$ and a finite set $`T`$ of finite places of $`K`$ such that $`z`$ is a [reciprocity law](../definitions/grh_is_law_2.md) of level $`r`$ and twist $`e`$ for $`(\Phi,T)`$, where $`\Phi=\{\sigma_i:i\in I\}`$, $`z(y(i))=0`$ for every $`0\le i< k`$, and some $`g\in G_E`$ satisfies $`z(g)\in R^\times`$ and $`\chi_m(g)=1`$.

Here being a reciprocity law of level $`r`$ and twist $`e`$ for $`(\Phi,T)`$ requires $`z`$ to be locally constant and to satisfy, for all $`g\in G_E`$ and $`a,b\in\ker\chi_m`$,
```math
z(gag^{-1}b)=\chi_m(g)^{e+1}z(a)+z(b),\qquad z(b^c)=-z(b).
```
Its reciprocity condition is as follows. Take any finite family $`(w'_j,A'_j,\sigma'_j)_{j\in J}`$ of Frobenius data of the same kind, with $`w'_j\nmid\ell`$, $`\chi_m(\sigma'_j)=1`$, and pairwise distinct $`(w'_j)^+`$ outside $`T`$. For any $`j\in J`$ with $`z(\sigma'_i)=0`$ for all $`i\ne j`$, take any coefficient ring $`O`$, namely the ring of integers of a finite Galois extension of $`\mathbb Q_\ell`$ inside the fixed $`\overline{\mathbb Q}_\ell`$. Let $`C:G_E\to O/\ell^rO`$ be a locally constant cocycle for the action by the $`-e`$ power of the $`\ell`$-adic cyclotomic character. Assume that $`C`$ vanishes on inertia outside the places over $`\ell`$, the $`w'_i`$, and their complex conjugates, that $`C(g^c)=C(g)`$ for all $`g`$, that $`C`$ vanishes on the intersection of each decomposition group above $`\ell`$ with the kernel of the full $`\ell`$-adic cyclotomic character, and that $`C`$ vanishes on $`\Phi`$. Then for every $`n\in\mathbb N`$ such that $`2z(\sigma'_j)`$ divides the residue class of $`n`$ in $`R`$, one has $`n\,C(\tau_j)=0`$, where $`\tau_j=\tau_{A'_j}`$ is the [chosen tame inertia generator](../definitions/grh_tame_generator.md) in $`G_E`$ at $`A'_j`$. The coefficient module here is the module of functions on a one-point set, identified with their values at that point.

## Proof

Identify $`G_E`$ with its image $`H`$ under the scalar-restriction embedding $`\iota:G_E\hookrightarrow G=\mathrm{Gal}(\Omega/K)`$. Since $`E/K`$ is quadratic, the closed embedding and index of the subgroup fixing the intermediate field and the open embedding for Galois restriction make $`H`$ an open and closed subgroup of index two. The fixed complex conjugation $`c_0`$ belongs to $`G`$ because it fixes $`K`$, by the restriction of the chosen complex conjugation to an embedded CM field and the description of membership in the maximal real subfield. It has order two, and no complex conjugation in $`G`$ belongs to $`H`$, since $`E`$ is totally complex. Each $`s\in G`$ can therefore be written uniquely as $`\iota(p(s))c_0^{\epsilon(s)}`$, with $`\epsilon(s)\in\{0,1\}`$. The map $`p:G\to G_E`$ is continuous, since on each of the two open cosets it is either the inverse of the embedding or right multiplication by $`c_0`$ followed by that inverse. In particular $`p\circ\iota`$ is the identity. Multiplication in these coordinates gives
```math
p(st)=p(s)\bigl(p(t)\bigr)^{c_0^{\epsilon(s)}},
```
where the superscript denotes conjugation and is the identity when $`\epsilon(s)=0`$.

Every finite inertia group in $`G`$ lies in $`H`$. To see this, let $`B`$ be a valuation subring of $`\Omega`$ over a finite place $`v`$ of $`K`$. By the existence of a finite place of the intermediate field below a valuation subring, it lies over some finite place $`w`$ of $`E`$ above $`v`$. If an inertia element at $`B`$ lay outside $`H`$, its action on $`E`$ would be CM conjugation. By [the existence of a unit of the form](grh_stably_unram_exists_is_unit_sub_star.md) $`y-\overline y`$ in a stably unramified CM field, there is $`a\in\mathcal O_E`$ such that $`a-a^c`$ is a unit. The image of $`a`$ belongs to $`B`$, and the inertia condition would put the image of $`a-a^c`$ in the maximal ideal of $`B`$. This would put the unit $`a-a^c`$ in $`w`$, a contradiction. Hence, for any set of finite places of $`K`$, $`p`$ sends the inertia groups above it into the inertia groups in $`G_E`$ above the inverse image of that set.

Write $`\chi`$ for the full $`\ell`$-adic cyclotomic character on either Galois group. The composite $`\kappa=\chi\circ p`$ is a continuous character on $`G`$, since cyclotomic characters are invariant under conjugation and the multiplication formula for $`p`$ holds. Since the $`\ell`$-adic cyclotomic character is trivial on inertia at places away from $`\ell`$, $`\kappa`$ is trivial on inertia away from $`\ell`$. If $`c\in G`$ is a complex conjugation, then $`\iota(p(c))=cc_0`$. Both factors have cyclotomic character $`-1`$, so $`\kappa(c)=1`$. Let $`\rho:G\to R^\times`$ be the reduction of $`\kappa`$ modulo $`m`$, and put $`V=H\cap\ker(\chi_m:G\to R^\times)`$. This is open and normal. By the reduction of the $`\ell`$-adic cyclotomic character modulo $`\ell^r`$, $`\rho`$ agrees with $`\chi_m`$ on $`H`$, so $`V\subseteq\ker\rho`$. Use the discrete $`G`$-module $`M=R`$ with action $`s\cdot a=\rho(s)^{-e}a`$. This action is continuous because it factors through the finite discrete image of $`\rho`$ with open kernel. It is trivial on $`V`$, on complex conjugations, and on inertia away from $`\ell`$.

Let $`S`$ be the finite set of places of $`K`$ over $`\ell`$ together with all $`w_i^+`$. For every finite place $`v`$ of $`K`$ choose a valuation subring $`P_v`$ of $`\Omega`$ over $`v`$, taking $`P_{w_i^+}=A_i`$. These choices are compatible by injectivity and because a valuation subring lies over the induced place on the base field. Write $`D_v`$ for the decomposition group at $`P_v`$ in $`G`$. The norm formula $`\mathrm Nw_i=(\mathrm Nw_i^+)^{f(w_i/w_i^+)}`$ and the primality of $`\mathrm Nw_i`$ give $`f(w_i/w_i^+)=1`$. Thus $`\iota(\sigma_i^{-1})`$ is arithmetic Frobenius at $`P_{w_i^+}`$ for $`K`$, and it lies in $`V`$ because $`\chi_m(\sigma_i)=1`$.

For any coefficient module $`B`$ used below, let $`L_v(B)`$ be the submodule of functions $`D_v\to B`$ that vanish on all of $`D_v`$ if $`v\nmid\ell`$, and on $`D_v\cap\ker\kappa`$ if $`v\mid\ell`$. For $`v\in S`$ these local conditions contain all local coboundaries for $`M`$ and for its stable submodule $`M[\ell]`$. At $`v\mid\ell`$, the action is trivial on $`D_v\cap\ker\kappa`$. At $`v\nmid\ell`$, inertia lies in the open subgroup $`\ker\rho`$ and the chosen arithmetic Frobenius belongs to $`V\subseteq\ker\rho`$. Thus, since an open subgroup containing inertia and a Frobenius contains the decomposition group, the whole decomposition group lies in $`\ker\rho`$. In each case $`s\cdot a-a`$ vanishes on the required subgroup.

For a set of finite places $`P`$ of $`K`$, let $`Y_B(P)`$ denote the space $`Z^1_{\mathcal L}(B)`$ of [Selmer](../definitions/grh_selmer_z1.md) $`1`$-cocycles with these local conditions. It consists of continuous $`B`$-valued cocycles on $`G`$ that vanish on complex conjugations and on inertia outside $`S\cup P`$, and whose restrictions at $`v\in S`$ lie in $`L_v(B)`$. Apply [the existence of split primes realizing Selmer cocycle relations](grh_exists_split_primes_relations.md) to $`M`$, $`S`$, the places $`P_v`$, the local conditions $`L_v(M)`$, the modulus $`m`$, and $`V`$, with the target additive group taken to be $`R`$. The trivial-action and coboundary hypotheses have just been checked. Also $`V`$ fixes $`\mu_m`$ and contains no complex conjugation. The lemma gives a positive level $`q`$ with every $`v\in S`$ dividing $`q`$, a finite index set $`\Lambda`$, split-place data $`s`$ with distinct primes $`v_\lambda\nmid q`$ and arithmetic Frobenii $`\phi_\lambda\in V`$, elements $`\gamma_\lambda\in G`$, a locally constant map $`\pi:G\to\Lambda`$, and a finite set $`T\supseteq S`$. Put $`P_0=\{v_\lambda:\lambda\in\Lambda\}`$. The Frobenii $`\phi_\lambda`$ [detect](../definitions/grh_frobenii_detect_roots.md) $`m`$-th roots of $`q`$-units. In multiplicative notation, every $`u\in\Omega^\times`$ such that $`u^m`$ is a $`q`$-unit fixed by $`V`$ and every $`\phi_\lambda`$ fixes $`u`$ is itself fixed by $`V`$.

We next bound the size of $`Z=Y_M(P_0)[\ell]`$. Put $`W=M[\ell]`$, a cyclic additive group of order $`\ell`$ since $`r>0`$. Every cocycle in $`Z`$ takes values in $`W`$. Viewing it as a $`W`$-valued function gives an injection $`Z\hookrightarrow Y_W(P_0)`$, since continuity, the cocycle identity, and all the vanishing conditions pass to $`W`$. Both Selmer spaces are finite by [the finiteness of continuous Galois cocycles unramified outside a finite set](grh_finite_unramified_cocycles.md), applied to the finite set $`S\cup P_0`$ and the respective finite coefficient modules.

For the count, let $`U'`$ be the common kernel of the action of $`G`$ on $`W`$ and of the cyclotomic character modulo $`\ell`$. It contains $`V`$, since $`V`$ acts trivially and $`\ell\mid m`$. It is open and normal, and its index divides $`(\ell-1)^2`$, the order of $`\mathrm{Aut}(W)\times(\mathbb Z/\ell\mathbb Z)^\times`$. In particular its index is prime to $`\ell`$. The hypotheses of the definition of a [finite discrete module killed](../definitions/grh_finite_killed_fixed_inj.md) by $`\ell`$, fixed by $`U'`$, with injective shifted action hold for $`W`$, the subgroup $`U'`$, the identity element of $`G`$, and the integer $`0`$. Indeed $`W`$ is finite, is killed by $`\ell`$, is fixed by $`U'`$, and the relevant endomorphism is the identity. By the Higman projectivity criterion for such modules when the index is prime to $`\ell`$, $`W`$ is Higman projective relative to $`U'`$.

For any closed subgroup $`D\subseteq G`$, there is an element $`d\in D`$ such that every open subgroup of $`D`$ containing both $`\ker(\kappa|_D)`$ and $`d`$ is all of $`D`$. First, $`4\mid\kappa(s)-1`$ in $`\mathbb Z_\ell`$ for every $`s\in D`$: for odd $`\ell`$ this is immediate because $`4`$ is a unit in $`\mathbb Z_\ell`$, while for $`\ell=2`$ the field $`E`$ contains a primitive $`4`$th root of unity (as $`4\mid 5040`$), so $`p(s)\in G_E`$ fixes $`\mu_4`$ and hence $`\kappa(s)=\chi(p(s))\equiv 1\pmod 4`$ in $`\mathbb Z_2`$. Define a continuous homomorphism $`\mu:D\to\mathbb Z_\ell^\times`$ with $`\ker\mu\subseteq\ker(\kappa|_D)`$ whose image in $`(\mathbb Z/\ell^{k+2}\mathbb Z)^\times`$ is cyclic for every $`k\in\mathbb N`$: if $`\ell`$ is odd, take $`\mu=\kappa|_D`$ (since every $`(\mathbb Z/\ell^{k+2}\mathbb Z)^\times`$ is cyclic); if $`\ell=2`$, take $`\mu=(\kappa|_D)^2`$. In the latter case, $`5`$ has order $`2^k`$ in $`(\mathbb Z/2^{k+2}\mathbb Z)^\times`$ (since $`5^{2^n}\equiv 1+2^{n+2}\pmod{2^{n+3}}`$ by induction on $`n`$), while $`|(\mathbb Z/2^{k+2}\mathbb Z)^\times|=2^{k+1}`$, so $`\langle 5\rangle`$ has index $`2`$ in $`(\mathbb Z/2^{k+2}\mathbb Z)^\times`$ and contains every square; thus the image of $`\mu`$ modulo $`2^{k+2}`$ lies in $`\langle 5\rangle`$ and is cyclic. Moreover, if $`s\in\ker\mu`$ then $`\kappa(s)^2=1`$ in $`\mathbb Z_2^\times`$, so $`\kappa(s)=\pm 1`$, and $`4\mid\kappa(s)-1`$ forces $`\kappa(s)=1`$, giving $`\ker\mu\subseteq\ker(\kappa|_D)`$. For each $`k\in\mathbb N`$, choose $`\gamma_k\in D`$ whose image under $`\mu`$ generates the finite cyclic image of $`\mu`$ in $`(\mathbb Z/\ell^{k+2}\mathbb Z)^\times`$. Since $`D`$ is a closed subgroup of the compact Galois group $`G`$, it is compact, so $`(\gamma_k)`$ has a cluster point $`d\in D`$. Now let $`U\subseteq D`$ be any open subgroup containing $`\ker(\kappa|_D)`$ and $`d`$. Then $`U`$ is also closed in $`D`$, hence compact, so $`\mu(U)`$ is compact and therefore closed in the Hausdorff group $`\mathbb Z_\ell^\times`$. Because $`U`$ is an open neighborhood of $`d`$, we have $`\gamma_k\in U`$ for infinitely many $`k`$. Given any $`g\in D`$, for each $`k`$ there is $`n_k\in\mathbb N`$ with $`\mu(\gamma_k)^{n_k}\equiv\mu(g)\pmod{\ell^{k+2}}`$, so $`|\mu(\gamma_k^{n_k})-\mu(g)|_\ell\le\ell^{-(k+2)}\to 0`$ as $`k\to\infty`$. Along the infinitely many $`k`$ with $`\gamma_k\in U`$ we have $`\mu(\gamma_k^{n_k})\in\mu(U)`$, and closedness of $`\mu(U)`$ gives $`\mu(g)\in\mu(U)`$. Since $`\ker\mu\subseteq\ker(\kappa|_D)\subseteq U`$, it follows that $`g\in\mu^{-1}(\mu(U))=U`$, so $`U=D`$. Choose such an element $`d_1`$ for the open (hence closed) subgroup $`D=U'`$. Put $`d_0=c_0`$ if $`c_0\in U'`$ and $`d_0=1`$ otherwise. Use [the Chebotarev density theorem](grh_chebotarev.md) to add two distinct primes away from $`q`$ and $`P_0`$, with arithmetic Frobenii $`\phi'_1\in d_1^{-1}V`$ and $`\phi'_0\in d_0^{-1}V`$ at chosen places of $`\Omega`$. These cosets are nonempty and open, and in the second application one also excludes the first new prime. Both Frobenii belong to $`U'`$. The resulting family is a family of [auxiliary split places](../definitions/grh_split_places.md) for modulus $`\ell`$, level $`q`$, and subgroup $`U'`$. Its inertia set is the union of inertia groups away from $`q`$ and all the enlarged family's primes. Inertia away from $`q`$ already lies in $`V`$, hence lies in $`U'`$. The required condition on principal ideles and ideles that are units off the primes over $`q`$ passes from $`V`$ to $`U'`$ because every intermediate number field in $`\Omega^{U'}`$ lies in $`\Omega^V`$. The remaining requirements follow from the old family and the choices of the new primes.

For this enlarged family, suppose $`u\in\Omega^\times`$ has $`u^\ell`$ a $`q`$-unit fixed by $`U'`$ and is fixed by every Frobenius of the enlarged family. Then $`u^m`$ is a $`q`$-unit fixed by $`V`$, so the original root-detection property implies that the stabilizer $`F`$ of $`u`$ contains $`V`$. The two new Frobenii give $`d_1,d_0\in F`$, since $`d_i\phi'_i\in V`$. If $`g\in U'`$ and $`\kappa(g)=1`$, then $`\iota(p(g))\in V`$. For $`g\in H`$ this gives $`g\in F`$. For $`g\notin H`$, the decomposition $`g=\iota(p(g))c_0`$ implies $`c_0\in U'`$, so $`d_0=c_0\in F`$ and again $`g\in F`$. Thus $`F\cap U'`$ contains $`\ker(\kappa|_{U'})`$ and $`d_1`$. It is open in $`U'`$ because it contains the open subgroup $`V`$. The defining property of $`d_1`$ gives $`U'\subseteq F`$. This is the fixedness condition of [the count of trivialised cocycles for a Higman-projective module](grh_card_trivialised_of_is_higman_projective.md) with the identity element and integer $`0`$. The lemma therefore bounds the number of trivialised $`W`$-valued cocycles for the enlarged family by $`\ell^{|\Lambda|+3}`$.

Let $`P_+`$ be $`P_0`$ together with the two new primes. Every cocycle in $`Y_W(P_+)`$ vanishes on inertia outside $`S\cup P_+`$. Since $`W`$ is a finite discrete $`G`$-module and $`S\cup P_+`$ is finite, [finiteness of cocycles unramified outside a finite set](grh_finite_unramified_cocycles.md) makes this Selmer space finite. As $`P_0\subseteq P_+`$, the injection $`Z\hookrightarrow Y_W(P_0)`$ followed by inclusion into $`Y_W(P_+)`$ gives $`|Z|\le |Y_W(P_+)|`$ for the natural-number cardinalities of item 13 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Apply [the cardinality bound for Selmer cocycles with auxiliary ramification](grh_card_mul_pow_le.md) to $`W`$ and the family with prime set $`P_+`$. Write $`d_K=|\mathrm{Inf}(K)|`$, where $`\mathrm{Inf}(F)`$ denotes the set of infinite places of a number field $`F`$. The result is
```math
|Z|\,\ell^{|S|+d_K}\le \ell^{|\Lambda|+3}\prod_{v\in S}|L_v(W)\cap Z^1(D_v,W)|.
```
For $`v\nmid\ell`$ the factor is $`1`$ by the definition of $`L_v(W)`$. For $`v\mid\ell`$ it is at most $`\ell`$. To see this, use the generator property above for the closed decomposition group $`D_v`$. Evaluation at the resulting element is injective on $`L_v(W)\cap Z^1(D_v,W)`$. A cocycle in its kernel has an open zero subgroup, by the cocycle identity and continuity into the discrete group $`W`$ (the kernel of the cocycle). This subgroup contains both $`\ker(\kappa|_{D_v})`$ and the chosen element, so it is all of $`D_v`$. Since evaluation is additive, a trivial kernel gives the asserted injectivity. Let $`a`$ and $`b`$ be the numbers of primes in $`S`$ away from and over $`\ell`$, respectively. Then $`a\ge |I|\ge k`$. Each real place of $`K`$ extends to one complex place of the CM extension $`E`$, so $`d_K=|\mathrm{Inf}(E)|\ge4`$. Consequently
```math
|Z|\,\ell^{a+b+d_K}\le \ell^{|\Lambda|+3+b},\qquad |Z|\,\ell^{k+1}\le \ell^{|\Lambda|},
```
where the second inequality follows by cancellation and $`a+d_K\ge k+4`$.

Apply [the existence of a primitive relation with prescribed zero coordinates](grh_exists_primitive_relation.md) to the finite additive group $`Y_M(P_0)`$, the evaluation map $`X\mapsto(X(\gamma_\lambda))_{\lambda\in\Lambda}`$, and the list of indices $`\pi(\iota(y(i)^{-1}))`$. The bound just proved is its torsion-cardinality hypothesis. It yields coefficients $`n_\lambda\in R`$ satisfying
```math
\sum_{\lambda\in\Lambda}n_\lambda X(\gamma_\lambda)=0\quad(X\in Y_M(P_0)),\qquad n_{\pi(\iota(y(i)^{-1}))}=0\quad(0\le i< k),
```
and some $`n_{\lambda_0}`$ is a unit. Put $`N(s)=n_{\pi(s)}`$ for $`s\in G`$, and define $`z(g)=N(\iota(g^{-1}))`$. It is locally constant and vanishes at each $`y(i)`$.

Use the relation clause of the split-prime relations above with the additive maps $`x\mapsto n_\lambda x`$. The just-established annihilation of $`Y_M(P_0)`$ gives $`N(\phi_\lambda)=n_\lambda`$ and, for $`s\in G`$ and $`a,b\in V`$, gives
```math
N(asbs^{-1})=N(a)+\chi_m(s)\rho(s)^eN(b).
```
Here the factor $`\rho(s)^e`$ is the action of $`s^{-1}`$ on $`M`$, and the displayed formula is the relation clause evaluated at $`1\in R`$. With $`s=a=b=1`$ this gives $`N(1)=0`$. For $`g\in G_E`$ and $`a,b\in\ker(\chi_m|_{G_E})`$, invert $`gag^{-1}b`$ and use the formula with the left factor $`\iota(b^{-1})`$, conjugating element $`\iota(g)`$, and right factor $`\iota(a^{-1})`$. Since $`\rho=\chi_m`$ on $`H`$, this gives the required twisted conjugation and addition formula for $`z`$. Taking the conjugating element to be $`c_0`$ and the left factor to be $`1`$ gives $`N(c_0bc_0^{-1})=-N(b)`$ for $`b\in V`$, because $`\chi_m(c_0)=-1`$ and $`\rho(c_0)=1`$. This gives the required oddness of $`z`$. Finally $`\phi_{\lambda_0}\in V\subseteq H`$, so take $`g\in G_E`$ with $`\iota(g^{-1})=\phi_{\lambda_0}`$. Then $`\chi_m(g)=1`$ and $`z(g)=n_{\lambda_0}\in R^\times`$.

To verify the reciprocity condition, fix a test family as in the statement, a distinguished index $`j`$, and $`O,C,n`$ satisfying that condition's hypotheses. Put $`v'_i=(w'_i)^+`$ and $`P'=\{v'_i:i\in J\}`$. By [the separation of even Selmer cocycles by additive maps to the residue ring](grh_eq_zero_of_mem_even_classes.md), it suffices to apply every additive map $`u:O/\ell^rO\to R`$ for which $`f=u\circ C`$ is a continuous cocycle for the $`\chi_m^{-e}`$ action on $`R`$, and prove $`u(nC(\tau_j))=0`$. Such an $`f`$ inherits evenness and all the stated vanishing properties of $`C`$. Define $`X=f\circ p:G\to M`$. It is continuous. The multiplication formula for $`p`$, the evenness of $`f`$, and $`\chi_m(p(s))=\rho(s)`$ show that $`X(st)=X(s)+\rho(s)^{-e}X(t)`$.

The doubled cocycle $`2X`$ belongs to $`Y_M(P')`$. For inertia outside $`S\cup P'`$, the image under $`p`$ is inertia at a place of $`E`$ outside the primes over $`\ell`$ and outside the $`w'_i`$ and their conjugates, since each pair of conjugate places has the same contraction to $`K`$. Thus $`X`$ vanishes there. For any complex conjugation $`c\in G`$, the action of $`c`$ on $`M`$ is trivial, so $`c^2=1`$ gives $`2X(c)=X(1)=0`$. For the local condition at $`v\in S`$ above $`\ell`$, take $`g\in D_v\cap\ker\kappa`$. Then $`g^2\in H\cap D_v`$ and $`\kappa(g^2)=1`$. Thus $`p(g^2)`$ lies in the decomposition group in $`G_E`$ at $`P_v`$ and has full $`\ell`$-adic cyclotomic character $`1`$. The local hypothesis on $`f`$ gives $`X(g^2)=0`$, and triviality of the action of $`g`$ gives $`2X(g)=X(g^2)`$. At $`v\in S`$ away from $`\ell`$, one has $`v=w_i^+`$ for some original index $`i`$. Since $`v\in T`$ and all $`v'_h`$ lie outside $`T`$, $`X`$ vanishes on inertia at $`P_v`$ by the same inertia and contraction argument. It also vanishes at the arithmetic Frobenius $`\iota(\sigma_i^{-1})`$, by $`f(\sigma_i)=0`$ and the cocycle inverse formula. Then [the vanishing of a continuous cocycle on the decomposition group](grh_eq_zero_on_decomp_group.md) gives $`X|_{D_v}=0`$. This verifies every local condition for $`2X`$.

At each test place $`A'_i`$ use [the existence of a tame generator at a place above a finite prime](grh_exists_is_tame_generator_for.md) to choose an inertia element $`\delta_i`$ of $`G`$ normalized for modulus $`m`$. The arithmetic Frobenius at $`A'_i`$ over $`K`$ is represented by $`\iota((\sigma'_i)^{-1})`$, again by the prime-norm calculation, and it belongs to $`V`$. The places $`v'_i`$ are distinct and outside $`T`$, so the split-prime reciprocity clause of [the split-prime relations](grh_exists_split_primes_relations.md) applies to the maps $`x\mapsto n_\lambda x`$ and to $`2X`$. It yields
```math
0=\sum_{i\in J}N\bigl(\iota((\sigma'_i)^{-1})\bigr)\,2X(\delta_i)=2z(\sigma'_j)X(\delta_j),
```
since all other coefficients vanish. At $`A'_j`$, the residue characteristic is prime to $`m`$ and inertia acts trivially on $`M`$, since $`\kappa`$ is trivial on inertia away from $`\ell`$. The restriction of $`X`$ to inertia is therefore additive. Since [images of inertia elements are natural multiples of the image of a tame generator](grh_exists_apply_eq_nsmul.md), applied to $`\iota(\tau_j)`$ in that inertia group, there is an integer $`h\in\mathbb N`$ with $`X(\iota(\tau_j))=hX(\delta_j)`$. The left side is $`f(\tau_j)`$. Writing the image of $`n`$ in $`R`$ as $`2z(\sigma'_j)b`$ for some $`b\in R`$ now gives $`n f(\tau_j)=0`$. By additivity, this is $`u(nC(\tau_j))=0`$. The separation lemma then gives $`nC(\tau_j)=0`$. Thus the reciprocity condition holds, and the constructed $`z`$ and $`T`$ satisfy all the conclusions.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/ReciprocityLaw.lean#L48-L195)

```lean
/-- Let E be stably unramified with ≥ 4 infinite places, r ≥ 1. Given Frobenii x_i fixing μ_{ℓ^r},
at degree-one places off ℓ over distinct primes of E⁺, and at most as many y_i, some function z with
`IsLaw` kills all y_i and takes a unit value on an element fixing μ_{ℓ^r}. -/
lemma exists_isLaw {r} e (hr : 0 < r) (hf : 4 ≤ Fintype.card (InfinitePlace E)) {I k}
  [Fintype I] (hI : k ≤ Fintype.card I) {x : I → FrobeniusDatum E} (hx : ∀ i, IsSplitPlace r (x i))
    (i : Injective (primeBelowPlus <| x · |>.w)) (y : Fin k → _) : ∃ z T, IsLaw r e (.range
  (x · |>.frob)) T z ∧ (∀ i, z (y i) = 0) ∧ ∃ g, IsUnit (z g) ∧ cycCharMod Ω (ℓ ^ r) g = 1 := by
  let K := maximalRealSubfield E
  let res : Gal(Ω/E) →* _ := AlgEquiv.restrictScalarsHom (maximalRealSubfield E)
  let c₀ : Gal(Ω/maximalRealSubfield E) := {cmConj with commutes' x :=
    (mem_maximalRealSubfield_iff_star_eq.1 x.2 ▸ cmConj_algebraMap x.1 :)}
  obtain ⟨⟨⟨⟨ce, ij⟩, _⟩, -, ix⟩, cs : IsComplexConj c₀, -, op⟩ := (@is_quadratic E _ _ _).2 ▸
    isClosedEmbedding_galois_restrict res, isComplexConj_cmConj,
    isOpenEmbedding_galois_restrict res (by tauto)
  have N c (h : IsComplexConj c) :
    c ∉ res.range | ⟨s, e⟩ => (e ▸ h).false_of_isTotallyComplex (c := s)
  choose p o using fun σ ↦ show ite (σ ∈ res.range) σ (σ * c₀) ∈ res.range by
    split <;> simp [mul_mem_iff_of_index_two, *]
  obtain ⟨cp, _, p1⟩ := ce.continuous_iff.2 ((continuous_congr o).2 (continuous_id.if
    (op.frontier_eq ▸ by simp) (by fun_prop))), normal_of_index_eq_two ix,
    (ij <| (o _).trans <| ite_eq_left ⟨·, rfl⟩)
  have μ g h : p (g * h) = p g * p h ∨ p (g * h) = p g * conjGal (p h) := by
    simp only [← ij.eq_iff, map_mul, mul_mem_iff_of_index_two, *,
      show res (conjGal (p h)) = c₀ * res _ * c₀ from rfl]; grind [cs.mul_self]
  have u W g : g ∈ inertiaAbove W → p g ∈ inertiaAbove (primeBelowPlus ⁻¹' W) := fun ⟨v, a, A, hA,
    h⟩ ↦ by
    obtain ⟨⟨w, hw, rfl⟩, e⟩ := hA.exists_above (L := E), o g; split at e; exact ⟨w, a, A, hw,
      (e ▸ h :)⟩
    cases StablyUnram.exists_isUnit_sub_star.elim fun y u ↦ w.1.notMem_of_isUnit u ((hw _).1 (by
      simpa [← (by simpa [res, c₀] using congr($e (algebraMap E Ω y)) :)] using
        h.2 _ (A.valuation_le_one ⟨_, algebraMap_ringOfIntegers_mem A (star y)⟩)))
  let κ := MonoidHom.mk' (cycChar Ω ℓ ∘ p) (by cases μ · · <;> simp [*])
  have hu g h : κ g = 1 :=
    cycChar_eq_one_of_mem_inertiaAbove (by simpa using! u (placesDividing _ ℓ)ᶜ g h)
  let ρ := (Units.map (PadicInt.toZModPow r).1).comp κ
  let V := OpenNormalSubgroup.mk ⟨res.range ⊓ (cycCharMod Ω (ℓ ^ r)).ker,
    op.inter isOpen_ker_cycCharMod.1⟩
  have U s (h : cycCharMod Ω (ℓ ^ r) s = 1) : res s⁻¹ ∈ V := ⟨⟨_, rfl⟩, by simpa⟩
  have v : V ≤ ρ.ker | _, ⟨⟨s, rfl⟩, h⟩ => by simpa [ρ, κ, *, cycCharMod_prime_pow_eq] using! h
  have D (x : FrobeniusDatum E) : IsFrob x.valRing (primeBelowPlus x.w).q (res x.frob⁻¹) :=
    ((x.prime_q.pow_eq_iff.1 ((primeBelowPlus x.w).1.absNorm_pow_inertiaDeg _)).1 ▸ x.isFrob :)
  obtain ⟨⟨S, hS⟩, hm, l, w⟩ := (placesDividing _ ℓ ∪ .range (primeBelowPlus <| x
    · |>.w)).toFinite.exists_finset, dvd_pow_self ℓ hr.ne', @NeZero.one_le ℓ _, isOpen_mono v V.1.2
  choose P hP η Φ using fun u : FinPlace _ ↦ show ∃ A, IsPlaceOver A u ∧ (u ∈ S → u ∉ placesDividing
    _ ℓ → ∃ i, IsFrob A u.q (res (x i).frob⁻¹)) from if h : ∃ i, primeBelowPlus (x i).w =
    u then h.rec fun i e ↦ e ▸ ⟨_, (x i).isPlaceOver.isPlaceOver_below, by tauto⟩ else ⟨_,
    u.isPlaceOver_placeOver, by simp +contextual [*]⟩
  let M := DiscreteModule.of (charRep (ZMod (ℓ ^ r)) (ρ ^ e)⁻¹)
    (((Continuous.of_isOpen_ker _ w).pow e).inv.fst'.smul continuous_snd)
  generalize m : M = A
  have t {g} (h : ρ g = 1) : A.ρ g = 1 := m ▸ by ext; simp [M, charRep, h]
  have t' {g} (h : κ g = 1) := @t g (by simp [ρ, h])
  have L (B := A) (r : ∀ {g}, A.ρ g = 1 → B.ρ g = 1) u (h : u ∈ S) : (d0 (B.restrictTo (decompGroup
    _ (P u))).ρ).range ≤ .pi {g | ↑ℓ ∈ u.1 → κ g = 1} ⊥ := fun _ ⟨m, J⟩ ↦ J ▸ fun g a ↦
    sub_eq_zero.2 congr($(r (if b : _ then t' (a b) else t ((hP _).decompGroup_le (Φ u h b) w
    (by simp [ρ, hu · ⟨u, b, _, hP u, ·⟩]) (v (U _ (hx _).2)) g.2))) m)
  have hu' g (h : g ∈ inertiaAbove Sᶜ) := t' (hu g (h.imp (by simp +contextual [hS])))
  have C c (h : IsComplexConj c) := t' (by simp [IsComplexConj.cycChar_eq_neg_one, *] :
    cycChar Ω ℓ (res (p c)) = 1)
  have c := exists_split_primes_relations hu' hP _ (L A id) @C A V (congr($(t <|
    @v · ·) ·)) (fun _ ↦ (·.2)) (N _ · ·.1)
  extract_lets Y at c
  choose q ι _ Q _ s γ π T hT hST hπ _ d H using c
  let Z := (smulAddHom _ (Y (.range s.v)) ℓ).ker
  -- the count of the `ℓ`-torsion cocycles; for it the module `A = M` is kept abstract
  have B : .card Z * ℓ ^ (k + 1) ≤ ℓ ^ Fintype.card ι := by
    let W := A.submodule (ℓ • LinearMap.id).ker fun g a h ↦ by simpa using congr(A.ρ g $h)
    obtain ⟨_, hM⟩ : Finite W ∧ .card W = ℓ := by subst m; use inferInstance,
      (IsAddCyclic.card_nsmulAddMonoidHom_ker ..).trans (by simp [M, Nat.gcd_eq_right hm])
    have r {g} (h : A.ρ g = 1) : W.ρ g = 1 := by ext; simp [W, h]
    let ψ := ((DistribMulAction.toAddAut _ W).comp W.ρ.asGroupHom).prod (cycCharMod Ω ℓ)
    have u : V ≤ ψ.ker
      | _, h => Prod.ext (by ext; exact congr($(r (t (v h))) _)) (cycCharMod_eq_one_of_dvd hm h.2)
    let O := OpenNormalSubgroup.mk ⟨_, isOpen_mono u V.1.2⟩
    have G {D : Subgroup _} [IsClosed (SetLike.coe D)] := exists_procyclic_generator (κ.domRestrict
      D) ((continuous_cycChar ℓ).comp cp |>.comp continuous_subtype_val)
      (four_dvd_cycChar_sub_one <| p ·)
    obtain ⟨γ, hγ⟩ := @G _ O.isClosed
    choose v n _ B R φ Q X _ using fun g : O × _ ↦ chebotarev (V.1.2.preimage (continuous_const_mul
      g.1.1)) ⟨g.1⁻¹, by simp⟩ (((finite_natCast_mem q).union (Set.finite_range s.v)).insert g.2)
    let t := (cond · (γ, ofNonempty) (dite _ (⟨c₀, ·⟩) fun _ ↦ 1, v (γ, ofNonempty)))
    simp [-Prod.forall] at n
    let s' : SplitPlaces ℓ q _ O _ := ⟨fun _ h ↦ congr($h.2), hm.trans s.dvd_level, _, s.4.sumElim
      (Bool.injective_iff.2 (n (t _)).1) (by simp [n]), by simp [s.level_notMem, n],
      Sum.rec s.valRing (B ∘ t),
      Sum.rec s.isPlaceOver (R ∘' t), Sum.rec s.φ (φ ∘ t), Sum.rec (s.isFrob · |>.imp id (u ·))
      fun _ ↦ ⟨X _, (mul_mem_cancel_left (by simp)).1 (u (Q _))⟩, by congr!, (s.inertiaGroup_le
      · · |>.trans u), fun F _ h ↦ s.principal_sup_idelesUnitOff F (@h · · <| inclusion u ·)⟩
    have c : W.FiniteKilledFixedInj ℓ O 1 0 := ⟨‹_›, by simp [← hM], fun _ h ↦ (congr($h.1 ·)),
      fun _ _ ↦ by simp⟩
    have B := (card_mul_pow_le (r <| hu' · ·) hP _ (L W r) (r <| C _ ·) s'
      (s'.card_trivialised_of_isHigmanProjective c (c.isHigmanProjective_of_coprime (.of_dvd_right
      (index_ker ψ ▸ card_subgroup_dvd_card _) (by simp [← sq, l, ← Nat.card_congr
      (MulAutMultiplicative W).1, Nat.totient_prime Fact.out, (hM ▸ (isCyclic_of_prime_card (α :=
      Multiplicative W) hM).card_mulAut :)]))) fun y m f ↦ by
      let F := MulAction.stabilizer Gal(Ω/K) y.toMul
      have H : V ≤ F := d y (hm.choose_spec ▸ mul_nsmul y .. ▸ nsmul_mem (m.imp id (· <|
        inclusion u ·)) _) (f <| .inl ·)
      have e j := (mul_mem_cancel_right (f (.inr j))).1 (H (Q _))
      simpa using! hγ (F.subgroupOf _) (fun g (a : cycChar Ω ℓ (p g) = 1) ↦ by
        have b := o g ▸ U (p g)⁻¹ (by simp [a, cycCharMod_prime_pow_eq])
        split at b; exacts [H b, (F.mul_mem_cancel_right (by
          simpa [t, (mul_mem_cancel_left g.2).1 (u b)] using e false)).1 (H b)]) (isOpen_mono H
        V.1.2).preimage_val (e true)).1 hT).trans' (mul_le_mul_left (@Nat.card_le_card_of_injective
      Z _ ((finite_unramified_cocycles W).subset fun _ ↦ (·.1)) (fun x ↦ ⟨fun g ↦ ⟨_,
      congr($(x.2).1 g)⟩, x.1.2.imp (.imp (.imp (·.subtype_mk _) (Subtype.ext <| · · ·)) fun b ↦
      (Subtype.ext <| b · <| ·.imp (by simp +contextual [s']))) (.imp (Subtype.ext <| · · · · ·)
      (Subtype.ext <| · · ·))⟩) (by simp [Injective, funext_iff])) _)
    grw [S.prod_le_prod' (g := fun v ↦ ite (↑ℓ ∉ v.1) 1 (.card W)) fun v _ ↦ ?_, hM,
      card_infinitePlace_eq_card_infinitePlace, ← hf, ← S.card_filter_add_card_filter_not (↑ℓ ∉
      ·.1), ← hI.trans (card_le_card_of_injOn _ ?_ i.injOn)] at B
    simpa [prod_ite, pow_add, pow_succ, ← mul_assoc, add_right_comm _ _ 4, NeZero.pos] using B
    simp [hS, (hx _).1]
    split; simp [Pi.bot_def, *, inf_eq_left.2]
    exact G.elim fun γ hγ ↦ Nat.card_le_card_of_injective _ (.of_ker
      ((LinearMap.proj γ).domRestrict _) fun ⟨_, x⟩ ↦ Subtype.ext ∘ funext ∘
      hγ (cocycleKer (W.restrictTo _).ρ x.2.2) (x.1 · ∘ const _) (x.2.1.1 {0} (by simp)))
  subst m
  choose n a n2 j β using exists_primitive_relation (.mk' (·.1 ∘ γ) (by bound)) (π ∘ res ∘ y⁻¹) hr B
    ((finite_unramified_cocycles M).subset inf_le_left)
  obtain ⟨α, ad, law⟩ := H (.mulRight <| n ·) (a ⟨·, ·⟩)
  exact ⟨(n <| π <| res ·⁻¹), T, ⟨(hπ.comp n).comp_continuous (by fun_prop), fun g a b h h' ↦ by
    simpa [M, charRep, ρ, ↓map_inv, κ, *, cycCharMod_prime_pow_eq, pow_succ', add_comm] using!
      ad (res g) _ (U b h') _ (U a h) 1, fun b h ↦ by
    simpa [by simpa using (ad 1 1 · 1 · 1), *, cs.cycCharMod_eq_neg_one, ← map_inv
      conjGal, -map_inv, inv_eq_iff_mul_eq_one.2 cs.mul_self] using! (ad c₀ 1 V.one_mem _ (U b
      h) 1), fun w i h j z O c Z φ _ ⟨y, b⟩ ↦ eq_zero_of_mem_evenClasses Z fun f ⟨l, fs⟩ ↦ by
    obtain ⟨⟨⟨h1, h2, -⟩, h3, h4⟩, F⟩ := Z.imp mem_selmerModule_iff.1 id,
      (w · |>.isPlaceOver.isPlaceOver_below (K := K))
    choose δ hδ using exists_isTameGeneratorFor Gal(Ω/K) (ℓ ^ r) ∘' F
    let X : Z1 M.ρ := ⟨_, l.comp cp, (by cases μ · · <;>
      simp [M, charRep, ρ, κ, *, -h1, cycCharMod_prime_pow_eq])⟩
    have x4 g a : (X + X).1 g = 0 := h2 _ ((u (placesDividing _ ℓ ∪ .range (primeBelowPlus <|
      w · |>.w))ᶜ g a).imp fun _ ↦ .imp (mt (by
      clear * -; simp [placesDividing]; grind only [primeBelowPlus_star])) id) |> (by simp [X, ·])
    choose m hm using (hδ j).exists_apply_eq_nsmul (F j) (by simp [(w j).w.2.pow_mem_iff_mem, *,
               (h j).1.1]) (τ := res _) (w j).isPlaceOver.tameGenerator.2 X.1 (X.2.1.1 · ⟨⟩)
      (by simp [X.2.2, t' <| hu · ⟨_, by simp [placesDividing, (h j).1.1], _, F j, ·⟩])
    have := (law _ _ _ δ i (⟨(h _).2, F _, hδ ·, D _, U _ (h _).1.2⟩) _ ⟨⟨(X + X).2, (x4 · <|
      ·.imp (by simp +contextual [hS]))⟩, fun u a ⟨g, d⟩ b ↦ if c : _ then by
      simpa [X, t' (b c), h4 (p (g * g)) ⟨_, (hP u).valuation_natCast_lt_one_iff.2 c,
        ((o _).trans (ite_eq_left (mul_self_mem_of_index_two ix g)) ▸ mul_mem d d :),
          κ.ker.mul_mem (b c)
        (b c)⟩] using (X.2.2 g g).symm else DiscreteModule.Z1.eq_zero_on_decompGroup _ (hP u) (Φ u a
      c) (x4 · ⟨u, (·.elim c fun ⟨j, e⟩ ↦ (h j).2 (e ▸ hST a :)), _, hP u, ·⟩) (by simp [X, *,
      cocycle_apply_inv h1, -map_inv]) g d, fun g h ↦ by
      simpa [C g h, h.mul_self ▸ X.2.2 g g] using X.2.2 1 1⟩).symm.trans
      (Fintype.sum_eq_single j (by simp [z · ·, -map_inv]))
    simp [X, p1] at this hm; simp [↓map_nsmul, b, hm]
    linear_combination -m * y * this⟩, n2, (s.isFrob j).2.elim fun ⟨g, e⟩ a ↦
    ⟨g⁻¹, by simpa [e, β] using congr(IsUnit ($(α j) 1)), by simpa [← e] using! a⟩⟩
```
