---
type: lemma
title: "Existence of triangular Taylor–Wiles places with prescribed Frobenius data"
status: draft
source:
  kind: note
depends_on: [grh_eventually_most_frobenii, grh_exists_detecting_points_cocycles, grh_exists_is_law, grh_finite_unramified_cocycles, grh_eq_zero_of_mem_even_classes, grh_mem_selmer_module_iff, grh_is_split_of_q_prime, grh_mem_selmer_module_of_tame_eq_zero, grh_sah, grh_cyc_char_eq_one_of_mem_inertia_above, grh_eventually_not_mem_star_not_mem, grh_chebotarev]
uses_definitions: [grh_the_prime, grh_unram_cm_field, grh_most_frobenii_at, grh_taylor_wiles_places, grh_is_prime_triangle, grh_frobenius_datum, grh_is_law_2, grh_is_split_place, grh_conj_gal_2, grh_is_pro_galois, grh_is_new_places, grh_id_or_conj_inv, grh_obeying, grh_stably_unram, grh_most_frobenii, grh_cyc_char, grh_num_inf_places, grh_places_dividing, grh_cyc_inv, grh_cyclo_field]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_isPrimeTriangle"
  module: "New.Selmer.TrianglePrimes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/TrianglePrimes.lean"
  lines: "24-123"
  statement_hash: "727b85516680"
  proof_hash: "7a1a9959abbe"
---

## Statement

Let $`\ell`$ be a prime and let $`E`$ be a CM number field with a specified embedding into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$. Assume that $`E`$ contains a primitive $`5040`$th root of unity, that is, $`E`$ is [stably unramified](../definitions/grh_stably_unram.md). Write $`G=\mathrm{Gal}(\Omega/E)`$, let $`\chi:G\to\mathbb Z_\ell^\times`$ be the $`\ell`$-adic cyclotomic character, and write $`g^{\mathsf c}=\mathsf c g\mathsf c`$ for [conjugation](../definitions/grh_conj_gal_2.md) by the chosen complex conjugation $`\mathsf c`$ of $`\Omega`$.

Let $`t,N,y,h\in\mathbb N`$, with $`N\ne0`$, and let $`\gamma\in G`$. Suppose that the image of $`E`$ is contained in $`\mathbb Q(\zeta_N)`$, that $`N+t< y`$, and that

```math
\chi(\gamma)^a-1\mid\ell^h\quad\text{in }\mathbb Z_\ell\quad\text{for every natural number }0< a< t.
```

Assume also that $`\ell\le y^2`$ or $`h=0`$, and that $`E`$ has at least four infinite places.

A [Frobenius datum](../definitions/grh_frobenius_datum.md) $`x=(w,A,\sigma)\in\mathsf{Frob}(E)`$ consists of a finite place $`w`$ of prime absolute norm $`q_w`$, a valuation subring $`A`$ of $`\Omega`$ above $`w`$, and a geometric Frobenius $`\sigma\in G`$ at $`A`$, so that $`\sigma^{-1}`$ induces the $`q_w`$-power map on the residue field. Write $`\mathrm{frob}(x)=\sigma`$. A set of such data belongs to the filter $`\mathcal F_E`$ of [most Frobenius data](../definitions/grh_most_frobenii.md) if every nonempty open subset of $`G`$ contains a nonempty open subset $`U`$ such that, for all but finitely many finite places $`w`$ of $`E`$, every datum over $`w`$ with Frobenius in $`U`$ belongs to the set. Write

```math
\mathcal F_{E,b}=\mathcal F_E\wedge\mathrm{frob}^{*}\mathcal N(b),
```

the [filter of most Frobenius data tending](../definitions/grh_most_frobenii_at.md) to $`b`$, where $`\mathrm{frob}^{*}`$ denotes pullback of filters. Let $`W`$ be a set of Frobenius data of $`E`$. Suppose that for every $`\nu\in\mathbb N`$ and every $`g\in G`$ there is a $`\delta\in G`$ with $`\chi(\delta)=1`$ and $`W\in\mathcal F_{E,\delta^{\ell^\nu}g}`$.

Then there exist a finite linearly ordered set $`J`$ and an order-preserving map $`\mathrm{ty}:J\to\{e\in\mathbb N:0< e< t\}`$ such that for every $`\nu\in\mathbb N`$ with $`\nu>0`$ there is a family $`\mathsf Q=(x_j)_{j\in J}`$ of [Taylor–Wiles places](../definitions/grh_taylor_wiles_places.md) of level $`\ell^\nu`$. Thus each $`x_j=(w_j,A_j,\phi_j)`$ is a Frobenius datum, the places $`w_j`$ are pairwise distinct, $`\overline w_i\ne w_j`$ for every $`i,j\in J`$, and $`q_{w_j}\equiv1\pmod{\ell^\nu}`$. Every $`x_j`$ belongs to $`W`$. With $`\tau_j`$ the chosen tame inertia generator at $`A_j`$ above $`w_j`$, the data $`(\nu,w,\tau,\phi,\gamma^{-1},t,\mathrm{ty},yh,y^{22}h)`$ form a [prime triangle](../definitions/grh_is_prime_triangle.md).

Explicitly, put $`\alpha=\gamma^{-1}`$, $`B=yh`$, $`C=y^{22}h`$, and $`L=\{w:w\mid\ell\}`$. For a coefficient ring $`O`$, meaning the ring of integers of a finite Galois extension of $`\mathbb Q_\ell`$ in the fixed $`\ell`$-adic algebraic closure, put $`M_O=O/\ell^\nu O`$. Let $`Z_O(S,e)`$ be the set of locally constant cocycles $`z:G\to M_O`$ for the scalar action $`\chi^{-e}`$ that vanish on inertia above every finite place outside $`S`$. Let $`\mathcal E_O(S,e)`$ consist of the elements of $`Z_O(L\cup S\cup\overline S,e)`$ satisfying $`z(g^{\mathsf c})=z(g)`$ for every $`g`$ and vanishing on the intersection of $`\ker\chi`$ with each decomposition group above $`\ell`$. The triangle conditions are the following.

1. Each $`w_j`$ lies outside $`L`$, each $`\phi_j`$ fixes the $`\ell^\nu`$th roots of unity, and each $`\tau_j`$ is a chosen tame generator at a place of $`\Omega`$ above $`w_j`$.
2. There is a finite subset $`s\subseteq G`$ with $`(|J|+|s|)B\le C`$ such that, for every $`O`$, every $`e\in\mathbb N`$, and every $`z\in Z_O(L,e)`$, vanishing on $`s`$ implies $`z=0`$.
3. For every $`a\in\{0,\ldots,t-1\}`$, the product

   $`\displaystyle P_a=\prod_{\substack{0\le k< t\\k\ne a}}\bigl(\chi(\gamma)^a-\chi(\gamma)^k\bigr)`$

   divides $`\ell^B`$ in $`\mathbb Z_\ell`$. An empty product is $`1`$.
4. For every $`O`$, every $`j\in J`$, and every $`z\in\mathcal E_O(\{w_i:i\in J\},\mathrm{ty}(j))`$, suppose that for every $`i< j`$ one has $`z(\tau_i)=0`$ and, if $`\mathrm{ty}(i)=\mathrm{ty}(j)`$, also $`z(\phi_i)=0`$. Then $`\ell^B z(\tau_j)=0`$.
5. For every $`O`$ and every natural number $`0< e< t`$, put $`d(g)=\chi(g)^{-e}-1`$ in $`O`$. Then $`4d(\alpha)^2\mid\ell^B`$ in $`O`$. For every $`z\in\mathcal E_O(\varnothing,e)`$ for which $`z(\phi_j)=0`$ at all $`j`$ of type $`e`$, one has

```math
d(\alpha)(z+z)(g)=d(g)(z+z)(\alpha)\qquad\text{for all }g\in G.
```

## Proof

By [the existence of a uniform finite detecting set for Tate-twisted cocycles unramified outside a prime](grh_exists_detecting_points_cocycles.md), choose a finite set $`p\subseteq G`$ that detects cocycles unramified outside $`\ell`$ for all natural twists, all the coefficient rings in the statement, and all exponents $`\nu`$. The same result gives $`|p|\le y^{20}`$ when $`N\le y`$ and $`\ell\le y^2`$. Give $`p`$ any linear order. Put $`D=\{e\in\mathbb N:0< e< t\}`$ and take $`J=D\times p`$ with its lexicographic order and $`\mathrm{ty}(e,b)=e`$. For $`b\in p`$ put $`g_b=(\alpha b)^{-1}(b\alpha)`$. Each $`g_b`$ belongs to $`\ker\chi`$ because $`\chi`$ is a character.

Write $`X=\chi(\gamma)`$. For distinct $`a,k\in\{0,\dots,t-1\}`$, the difference $`X^a-X^k`$ is $`X^{|a-k|}-1`$ times a unit of $`\mathbb Z_\ell`$. It therefore divides $`\ell^h`$. Whenever $`a`$ exists there are $`t-1`$ factors in $`P_a`$, and $`N+t< y`$ with $`N\ge1`$ gives $`t+2\le y`$. Hence

```math
(\ell^h)^3P_a\mid\ell^{(t+2)h}\mid\ell^B.
```

For $`e\in D`$ put $`D_e=X^e-1`$. Since the $`\ell`$-adic cyclotomic character is congruent to $`1`$ modulo $`4`$, applied to $`\gamma^e`$, we have $`4\mid D_e`$, and the hypothesis gives $`D_e\mid\ell^h`$. Thus $`4D_e^2\mid(\ell^h)^3`$, so $`4D_e^2P_e\mid\ell^B`$. In particular, both $`4P_e`$ and $`4D_e^2`$ divide $`\ell^B`$.

Fix $`\nu>0`$. Put $`R=\mathbb Z/\ell^\nu\mathbb Z`$, let $`\kappa:G\to R^\times`$ be the reduction of $`\chi`$, and put $`K=\ker\kappa`$. The reduction is the cyclotomic character modulo $`\ell^\nu`$, $`\bar\chi_{\ell^\nu}`$, by [the cyclotomic character reduction formula](grh_cyc_char_mod_prime_pow_eq.md). Its kernel is open, and it is invariant under $`g\mapsto g^{\mathsf c}`$ since $`\chi(g^{\mathsf c})=\chi(g)`$. Let $`m\in\mathbb Z`$ be the signed representative of $`\kappa(\gamma)`$ of least absolute value. Write $`v|_{E^+}`$ for the place of the maximal real subfield $`E^+`$ below a finite place $`v`$ of $`E`$.

We choose, in increasing order of $`j=(e,b)\in J`$, a Frobenius datum $`x_j=(w_j,A_j,\phi_j)`$, a finite set $`T_j`$ of places of $`E^+`$, and a function $`r_j:G\to R`$. At each stage we require $`x_j\in W`$, $`w_j\nmid\ell`$, $`\phi_j\in K`$, and $`w_j|_{E^+}\notin T_j`$. We require $`w_j|_{E^+}\ne w_i|_{E^+}`$, $`w_j|_{E^+}\notin T_i`$, and $`r_i(\phi_j)=0`$ for every $`i< j`$. Define $`I_j=\{i< j:\mathrm{ty}(i)=e\}`$ and $`\Phi_j=\{\phi_i:i\in I_j\}`$. The remaining requirements are that $`r_j`$ be a [reciprocity law](../definitions/grh_is_law_2.md) of level $`\nu`$ and twist $`e`$ for $`(\Phi_j,T_j)`$, that $`2r_j(\phi_j)\mid\ell^B`$ in $`R`$, and that

```math
z(\phi_j)=2z(g_b)\qquad\text{for every }O\text{ and }z\in\mathcal E_O(\varnothing,e).
```

To carry out the induction, consider all pairs $`(d,f)`$ in which $`d\in\mathbb N`$ and $`f:G\to R`$ is a reciprocity law of level $`\nu`$ and twist $`d`$ for some set of Frobenius elements and some finite exceptional set. By the conjugation identity in the definition of a reciprocity law, the restriction of $`f`$ to $`K`$ is additive for the group law on $`K`$, and $`f(\gamma k\gamma^{-1})=\kappa(\gamma)^{d+1}f(k)`$ for $`k\in K`$. Also $`f(k^{\mathsf c})=-f(k)`$ on $`K`$ by the oddness condition in that definition.

Let $`H`$ be the subgroup of the product of copies of $`\mathbb Z`$ indexed by these pairs consisting of vectors $`V`$ for which some $`k\in K`$ satisfies $`V(d,f)\bmod\ell^\nu=f(k)`$ at every coordinate. This is a subgroup because each restriction to $`K`$ is additive, which realizes addition and negation of vectors by multiplication and inversion in $`K`$. Every $`k\in K`$ has an integer lift of its evaluation vector in $`H`$. Project $`H`$ to $`\mathbb Z^{I_j}`$ by restricting to the coordinates $`(e,r_i)`$ for $`i\in I_j`$. This image is free abelian of rank $`k_0\le |I_j|`$, as a subgroup of a finite-rank free abelian group. Choose a basis of the image, choose lifts $`V_1,\ldots,V_{k_0}\in H`$, and choose realizing elements $`u_1,\ldots,u_{k_0}\in K`$.

Apply [the existence of a reciprocity law with prescribed zeros and a unit value](grh_exists_is_law.md) with the earlier data indexed by $`I_j`$ and with the list $`u_1,\ldots,u_{k_0}`$. The earlier data lie away from $`\ell`$, have Frobenius in $`K`$, and have distinct places below in $`E^+`$ by the induction. The rank bound, positivity of $`\nu`$, and the infinite-place hypothesis give the remaining premises. That result supplies $`T_j`$ and a law $`r_j`$ of twist $`e`$ for $`(\Phi_j,T_j)`$ that vanishes on the $`u_s`$. It also supplies $`w\in K`$ with $`r_j(w)`$ a unit of $`R`$.

Choose a lift $`V_w\in H`$ of the evaluations at $`w`$. Express its projection in the chosen basis, with integer coefficients $`n_s`$, and set $`V=\sum_s n_sV_s-V_w`$. Its $`(e,r_i)`$-coordinates vanish for $`i\in I_j`$, and its $`(e,r_j)`$-coordinate reduces to $`-r_j(w)`$ because $`r_j(u_s)=0`$.

For each $`a\in\{0,\ldots,t-1\}`$ with $`a\ne e`$, multiplication in coordinate $`(d,f)`$ by $`m^{d+1}-m^{a+1}`$ preserves $`H`$. Indeed, if $`V'`$ is realized by $`k\in K`$, choose an element of $`K`$ realizing $`-m^{a+1}V'`$, which belongs to $`H`$. Multiplying that element on the left by $`\gamma k\gamma^{-1}`$ gives the required realizing element, by the conjugation formula and additivity on $`K`$. Apply all these coordinate multiplications to $`V`$ and take a realizing element $`u\in K`$ for the resulting vector. For any $`i< j`$ of type $`e`$, the coordinate was already zero. For any $`i< j`$ of another type $`a`$, the corresponding multiplier is zero. It follows that $`r_i(u)=0`$ for all $`i< j`$. In the new law's coordinate, reduction of the multipliers gives

```math
r_j(u)=-\kappa(\gamma)^{t-1}\overline{P_e}\,r_j(w),
```

where $`\overline{P_e}`$ is reduction to $`R`$. In particular, $`4r_j(u)`$ divides the image of $`\ell^B`$ in $`R`$, since $`4P_e\mid\ell^B`$ in $`\mathbb Z_\ell`$.

Put $`\beta=g_b g_b^{\mathsf c} u(u^{\mathsf c})^{-1}\in K`$. Apply the hypothesis on $`W`$ at $`(\nu,\beta)`$ to choose $`\delta`$ with $`\chi(\delta)=1`$ and $`W\in\mathcal F_{E,\theta}`$ for $`\theta=\delta^{\ell^\nu}\beta\in K`$. If $`f:G\to R`$ is additive on $`K`$, then

```math
f(\theta)=\ell^\nu f(\delta)+f(g_b)+f(g_b^{\mathsf c})+f(u)-f(u^{\mathsf c}).
```

The first term is zero in $`R`$. For each law $`r_i`$ with $`i\le j`$, oddness makes the two $`g_b`$ terms cancel and the two $`u`$ terms give $`2r_i(u)`$. For any cocycle in $`\mathcal E_O(\varnothing,e)`$, the restriction to $`K`$ is additive because the action is trivial there, and conjugation invariance makes its value at $`\theta`$ equal to $`2z(g_b)`$.

The latter equality must be transferred from $`\theta`$ to the chosen Frobenius simultaneously for all $`O`$ and $`z`$. Consider the continuous $`R`$-valued cocycles of character $`\kappa^{-e}`$ unramified outside $`\ell`$. They form a finite set by [the finiteness of continuous Galois cocycles unramified outside a finite set](grh_finite_unramified_cocycles.md), since the coefficient module is finite and discrete, its action is continuous by openness of $`K`$ (continuity of a homomorphism with open kernel), and the set of places above $`\ell`$ is finite. For any $`O`$ and any $`z\in\mathcal E_O(\varnothing,e)`$, composing with an additive homomorphism $`\lambda:M_O\to R`$ yields a member of that finite set. Indeed, the scalar action on both modules factors through $`R`$, additive homomorphisms commute with this scalar action, and composition preserves local constancy and vanishing on inertia outside $`\ell`$.

Choose an open neighborhood of $`\theta`$ contained in $`K`$ on which all these finitely many $`R`$-valued cocycles and all $`r_i`$ with $`i\le j`$ are constant. If $`\phi`$ lies in this neighborhood, then every such $`\lambda`$ kills $`z(\phi)-2z(g_b)`$. Since [additive maps to the residue ring separate points for even Selmer cocycles](grh_eq_zero_of_mem_even_classes.md), applied to this difference, $`z(\phi)=2z(g_b)`$ for every $`O`$ and every $`z\in\mathcal E_O(\varnothing,e)`$.

We can require the new place $`w_j`$ to avoid the places above $`\ell`$ and its place below in $`E^+`$ to avoid the finite set

```math
T_j\cup\bigcup_{i< j}(\{w_i|_{E^+}\}\cup T_i).
```

These are cofinite conditions on finite places of $`E`$ by [cofinite avoidance of prescribed finite places, their conjugates, and primes above a nonzero natural number](./grh_eventually_not_mem_star_not_mem.md) and contraction of finite places being cofinite-to-cofinite. By [cofinite conditions holding along the filter of most Frobenius elements](grh_eventually_most_frobenii.md), they hold eventually in $`\mathcal F_E`$. Intersect these conditions with membership in $`W`$ and the condition that the Frobenius lie in the chosen neighborhood of $`\theta`$. The first set lies in $`\mathcal F_E`$, the third in $`\mathrm{frob}^*\mathcal N(\theta)`$, and $`W\in\mathcal F_{E,\theta}`$, so their intersection belongs to the filter $`\mathcal F_{E,\theta}=\mathcal F_E\wedge\mathrm{frob}^*\mathcal N(\theta)`$. To see that $`\mathcal F_{E,\theta}`$ is proper, note that every member of $`\mathcal F_{E,\theta}`$ contains $`X\cap\mathrm{frob}^{-1}(V)`$ for some $`X\in\mathcal F_E`$ and some neighborhood $`V`$ of $`\theta`$ in $`G`$. Choose an open set $`V_0\subseteq V`$ with $`\theta\in V_0`$. By the definition of $`\mathcal F_E`$, there exist a nonempty open set $`U\subseteq V_0`$ and a finite set $`S`$ of finite places of $`E`$ such that every Frobenius datum $`(w,A,\sigma)`$ of $`E`$ with $`w\notin S`$ and $`\sigma\in U`$ lies in $`X`$. Because inversion is a homeomorphism of the topological group $`G`$ with its Krull topology, $`U^{-1}`$ is open and nonempty. Applying [the Chebotarev density theorem](grh_chebotarev.md) to $`U^{-1}`$ and $`S`$ yields a finite place $`w\notin S`$ of prime absolute norm $`q_w`$, a valuation subring $`A`$ of $`\Omega`$ lying over $`w`$, and a $`q_w`$-Frobenius $`\tau\in U^{-1}`$ at $`A`$. Then $`x=(w,A,\tau^{-1})`$ is a Frobenius datum of $`E`$ with $`w\notin S`$ and $`\mathrm{frob}(x)=\tau^{-1}\in U\subseteq V_0\subseteq V`$, so $`x\in X\cap\mathrm{frob}^{-1}(V)`$. Thus every member of $`\mathcal F_{E,\theta}`$ is nonempty, and in particular we may choose $`x_j`$ in the intersection above. For $`i< j`$ we have $`r_i(\phi_j)=r_i(\theta)=2r_i(u)=0`$, and $`2r_j(\phi_j)=4r_j(u)\mid\ell^B`$ in $`R`$. The neighborhood gives the required equality for all even cocycles, and the place conditions give the remaining induction requirements. This completes the construction, including the case where $`J`$ is empty.

The places $`w_j`$ are distinct since their places below in $`E^+`$ are distinct. Conjugate places have the same place below, since a finite place and its conjugate lie above the same prime of the maximal real subfield, so no $`w_i`$ is conjugate to a different $`w_j`$. Each $`w_j`$ is distinct from its own conjugate because [a finite place of prime absolute norm is split](grh_is_split_of_q_prime.md), using its prime norm and that $`E`$ is stably unramified. Because $`w_j\nmid\ell`$, the valuation of $`\ell^\nu`$ at $`A_j`$ is $`1`$ by the description of natural numbers of valuation one at a place lying over a finite place. The arithmetic Frobenius $`\phi_j^{-1}`$ lies in $`K`$ since $`\phi_j`$ does. Since a Frobenius element at $`A_j`$ lies in the kernel of $`\bar\chi_{\ell^\nu}`$ exactly when the norm of $`w_j`$ is $`1`$ modulo $`\ell^\nu`$, the norm of $`w_j`$ is $`1`$ modulo $`\ell^\nu`$. This gives the Taylor–Wiles family, and the construction shows that it is a family of [new places](../definitions/grh_is_new_places.md) contained in $`W`$.

Use $`s=p`$ for the detection condition. If $`h=0`$ the cost is zero. If $`\ell\le y^2`$, then $`N\le y`$ and $`|p|\le y^{20}`$. As $`|D|\le t`$ and $`t+1\le y`$, it follows that $`(|J|+|p|)yh=(|D|+1)|p|yh\le y^{22}h`$. The product divisibility was proved above.

For the triangular step, fix $`j`$, put $`e=\mathrm{ty}(j)`$, and take an even cocycle $`z`$ as in condition 4. Its values at the earlier tame generators are zero. Its values at their conjugates are zero by evenness, and its values at the inverses of those conjugates are zero by the value of an additive cocycle at an inverse. Apply [the removal of new ramification from a Selmer cocycle by vanishing on tame generators](grh_mem_selmer_module_of_tame_eq_zero.md) to the earlier places. The ramification set before application is contained in the union of the desired set $`L\cup\{w_i,\overline w_i:i\ge j\}`$ and the earlier places and their conjugates. The other premise on the representation holds because $`\chi^{-e}`$ is trivial on $`\ker\chi`$. Hence $`z`$ is unramified outside the desired set. Its evenness and its vanishing condition at the decomposition groups above $`\ell`$ persist, so it belongs to $`\mathcal E_O(\{w_i:i\ge j\},e)`$. It vanishes on $`\Phi_j`$ by the hypothesis on the earlier Frobenius values of type $`e`$.

Now apply the reciprocity condition in the definition of a reciprocity law for $`r_j`$ to the family indexed by $`i\ge j`$, at its index $`j`$. The places below in $`E^+`$ are distinct, the Frobenius data are [split of level](../definitions/grh_is_split_place.md) $`\nu`$, and all these places below avoid $`T_j`$. At every $`i>j`$ the constructed value $`r_j(\phi_i)`$ is zero. Taking the natural number $`\ell^B`$ in the reciprocity law is allowed by $`2r_j(\phi_j)\mid\ell^B`$ in $`R`$. The resulting equality is $`\ell^B z(\tau_j)=0`$.

Finally, fix $`O`$ and $`e\in D`$, and put $`d(g)=\chi(g)^{-e}-1`$ in $`O`$. Since $`d(\alpha)`$ is the image of $`D_e`$, the divisibility $`4D_e^2\mid\ell^B`$ gives $`4d(\alpha)^2\mid\ell^B`$ in $`O`$. Take $`z\in\mathcal E_O(\varnothing,e)`$ vanishing at the Frobenius elements of type $`e`$ and set $`v=z+z`$. The function

```math
F(g)=v(\alpha g)-v(g\alpha)=d(\alpha)v(g)-d(g)v(\alpha)
```

is a locally constant cocycle of twist $`-e`$. In fact $`d(gg')=d(g)+\chi(g)^{-e}d(g')`$, so the second expression satisfies the cocycle identity, and the first expression is locally constant by continuity of the translations. On inertia outside $`\ell`$, both $`v`$ and $`d`$ vanish, the latter because the $`\ell`$-adic cyclotomic character is trivial on inertia at places away from $`\ell`$. Thus $`F\in Z_O(L,e)`$.

For $`b\in p`$, the datum at $`j=(e,b)`$ gives $`v(g_b)=z(\phi_j)=0`$. Since $`b\alpha=(\alpha b)g_b`$, the cocycle identity gives $`v(b\alpha)=v(\alpha b)`$ and therefore $`F(b)=0`$. The detecting property of $`p`$ gives $`F=0`$, which is the asserted coboundary identity. All triangle conditions hold for the family at the fixed $`\nu`$. The choices of $`J`$ and $`\mathrm{ty}`$ preceded the choice of $`\nu`$, so the construction gives the required family for every positive $`\nu`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/TrianglePrimes.lean#L24-L123)

```lean
/-- Let E ⊂ ℚ(ζ_N) have ≥ 4 infinite places, N + t < y, cyc(γ)^a − 1 ∣ ℓ^h for 0 < a < t, ℓ ≤ y² or
h = 0, and W contain, for all ν and g, most Frobenii near δ^(ℓ^ν)·g for some δ with cyc(δ) = 1. Then
some finite ordered J with types ty carries, for each ν ≥ 1, Taylor–Wiles places of norm ≡ 1 mod
ℓ^ν, with Frobenii in W, satisfying `IsPrimeTriangle` for γ⁻¹, yh, y²²h.

Triangular Taylor–Wiles primes controlling the even classes. -/
lemma exists_isPrimeTriangle {ℓ E} [ThePrime ℓ] [Field E] [UnramCMField E] t {N y h γ} [NeZero N]
  (hE : ∀ x, algebraMap E Ω x ∈ cycloField N) (hN : N + t < y) (hh : ∀ a ∈ Set.Ioo 0 t,
  (cycChar Ω ℓ γ ^ a).1 - 1 ∣ ℓ ^ h) (hy : ℓ ≤ y ^ 2 ∨ h = 0) (hf : 4 ≤ numInfPlaces E) {W} (hW :
  ∀ ν g, ∃ δ, cycChar Ω ℓ δ = 1 ∧ W ∈ mostFrobeniiAt E (δ ^ ℓ ^ ν * g)) : ∃ J,
  ∃ (_ : Fintype J) (_ : LinearOrder J), ∃ ty, ∀ ν > 0, ∃ Q : TaylorWilesPlaces E J (ℓ ^
  ν), IsPrimeTriangle ν Q.w (Q.frobData · |>.isPlaceOver.tameGenerator) (Q.frobData · |>.frob) γ⁻¹ t
  ty (y * h) (y ^ 22 * h) ∧ ∀ j, Q.frobData j ∈ W := by
  choose p hq R using exists_detecting_points_cocycles hE ℓ
  let g i := (γ⁻¹ * i)⁻¹ * (i * γ⁻¹)
  have hD (a : Fin t) : (ℓ ^ h) ^ 3 * ∏ k ∈ {a}ᶜ, ((cycChar Ω ℓ γ ^ a.1).1 -
      (cycChar Ω ℓ γ ^ k.1).1) ∣ ℓ ^ (y * h) := by
    grw [prod_dvd_prod_of_dvd _ (fun _ ↦ ℓ.cast ^ h) fun k n ↦ ?_, pow_mul']
    simp [card_compl, ← pow_add]; grind [pow_dvd_pow, NeZero, Fin]
    wlog H : k < a generalizing a k; grind [mem_compl, neg_dvd, _=_ neg_sub]
    erw [← pow_sub_mul_pow _ H.le, ← sub_one_mul, Units.mul_right_dvd]; grind
  have h2 a k := dvd_trans (by nth_grw 1 [← hh _ ⟨k, a.2⟩, pow_succ', ← map_pow,
    ← four_dvd_cycChar_sub_one]) (hD a)
  obtain ⟨⟨⟩⟩ := exists_wellFoundedLT p, (mostFrobeniiAt E 1).nonempty_of_neBot
  let J := {e : Fin t // 0 < e.1} ×ₗ p
  use J, inferInstance, inferInstance, ⟨_, Prod.Lex.monotone_fst⟩, fun ν hν ↦ ?_
  let κ := cycCharMod (Γ := Gal(Ω/E)) Ω (ℓ ^ ν)
  let m := (κ γ).1.valMinAbs
  -- the values of all relations at a point that fixes `μ_{ℓ^ν}`
  let H := (AddSubgroup.ofSub {v : _ → ℤ | ∃ y, κ y = 1 ∧ ∀ {d Φ T z}, IsLaw ν d Φ T z → z y = v (d,
    z)} ⟨(·.2 1 |>.cast), 1, by simp⟩ fun _ ⟨a, _, p⟩ _ ⟨b, _, q⟩ ↦ ⟨a / b, by simp [*], fun h ↦ by
    simp [← p h, ← q h, by simpa [κ, *] using h.map_conj_mul 1 (a / b) b]⟩).toIntSubmodule
  let I (j : J) := {i : Set.Iio j | i.1.1.1 = j.1.1}
  -- recursive choice of a prime `x` with a relation `z` and its exceptional set `T`
  have F j := (fix_eq (fun (j : J) f ↦ epsilon fun (x, T, z) ↦ IsSplitPlace ν x ∧ IsLaw ν j.1
    (.range fun i : I j ↦ (f _ i.1.2).1.frob) T z ∧ 2 * z x.frob ∣ ↑(ℓ ^ (y * h)) ∧
    (∀ O, ∀ c ∈ evenClasses O ∅ ν j.1, (c + c) (g j.2) = c x.frob) ∧
    (∀ i h, primeBelowPlus (f i h).1.w ≠ primeBelowPlus x.w ∧ primeBelowPlus
    x.w ∉ (f i h).2.1 ∧ (f i h).2.2 x.frob = 0) ∧ primeBelowPlus x.w ∉ T ∧ x ∈ W) j).symm
  generalize fix (α := J) _ = f at F
  replace F := fix fun j p ↦ F j ▸ epsilon_spec (by
    choose h₁ hz _ _ h₃ _ using (SetCoe.forall' (s := .Iio j)).1 p
    -- the next relation `r`, and a point `u` where the earlier ones vanish and it does not
    let B := Module.finBasis ℤ (H.map (.funLeft _ _ fun i : I j ↦ (↑j.1, (f i).2.2)))
    choose v hv hb using (B · |>.2); choose y hy k using id hv
    choose _ T₀ r hk w U hw using exists_isLaw j.1 hν hf (I := I j) (.trans
      (Submodule.finrank_le _) (by simp)) (h₁ ·) (.of_lt_imp_ne (by simp +contextual [h₃])) y
    have n : (·.2 w |>.cast) ∈ H := ⟨w, by simpa⟩
    choose c A using B.mem_submodule_iff'.1 ⟨_, n, rfl⟩
    have ⟨u, hu, L⟩ := prod_induction (s := {j.1.1}ᶜ) (fun a (d, _) ↦ (m ^ d - m ^ a.1) * m) (∀ v ∈
      H, · * v ∈ H) (by simp +contextual [mul_assoc]) (by simp) (fun a _ _ k@⟨b, B, q⟩ ↦ (zsmul_mem
      k (-m ^ (a.1 + 1))).rec fun a ⟨A, p⟩ ↦
      ⟨_, by simp [*], fun k ↦ (k.map_conj_mul γ b a B A).trans
      (by simp [p k, q k, m]; ring)⟩) _ (sub_mem (H.sum_smul_mem (t := univ) c fun j _ ↦ hv j) n)
    have h₄ (i : Set.Iio j) : (f i).2.2 u = 0 := by by_cases i.1.1.1 = j.1.1 <;> simp [L (hz i),
      prod_eq_zero (i := i.1.1.1), I, (by simpa [← hb] using congrFun A ⟨i, ·⟩), *]
    choose δ hδ V using hW _ _
    -- additive functions at the element that the next Frobenius approximates
    have Y (f : _ → ZMod (ℓ ^ ν)) n (hf : ∀ a b, κ a = 1 → κ b = 1 → f (a * b) = f a + f b) :
        f (δ ^ n * (g j.2 * conjGal (g j.2) * (u / conjGal u))) =
        n • f δ + (f (g j.2) + f (conjGal (g j.2)) + (f u - f (conjGal u))) := by
      clear * - hf hδ hu
      have := hf (u / conjGal u) (conjGal u)
      induction n <;> simp_all [pow_succ, add_smul, κ, cycCharMod_prime_pow_eq, g, mul_comm]
    have R {e Φ T z} (h : IsLaw ν e Φ T z) :=
      (Y z (ℓ ^ ν) (by simpa using h.map_conj_mul 1)).trans (by simp [CharP.cast_eq_zero, *,
      κ, ↓h.odd, g, mul_comm, mul_two] : _ = 2 * z u) ▸ h.isLocallyConstant.eventually_eq _
    refine (nonempty_of_mem (inter_mem V (inter_mem_inf (eventually_mostFrobenii
      ((eventually_notMem_star_notMem ℓ ∅).and (tendsto_place_comap_cofinite (algebraMap _ E)
      (Set.toFinite (T₀ ∪ ⋃ i, insert (primeBelowPlus (f i).1.w) (f
      i).2.1)).compl_mem_cofinite :)) fun _ ↦ id) ⟨_, (R r).and ((eventually_all.2 (R <| hz ·)).and
      (((selmerZ1.finite_unramified_cocycles (.of (charRep ..) (((Continuous.of_isOpen_ker κ
      Fact.out).pow _).inv.fst'.smul continuous_snd)) (placesDividing E
      ℓ).toFinite).eventually_all.2 fun x h ↦ (continuous_discrete_rng.1 h.1.1 _).mem_nhds rfl).and
      (isOpen_ker_cycCharMod.1.mem_nhds (by simp [cycCharMod_prime_pow_eq, g, mul_comm, *])))),
      .rfl⟩))).elim fun x ⟨a, ⟨z, n⟩, b, c, d, o⟩ ↦ ⟨(x, _, _),
      ⟨z.2.2, o⟩, r, by simpa [L r, ← k _ r, cycCharMod_prime_pow_eq, ← mul_assoc, map_ofNat, sq,
      m, *, κ, ((Units.isUnit _).map _).pow] using map_dvd (toZModPow ν) ((mul_dvd_mul_right
      ⟨_, rfl⟩ _).trans (h2 _ j.1.2)), fun O k hk ↦ sub_eq_zero.1 (eq_zero_of_mem_evenClasses hk
      fun u m ↦ (fun d ↦ ?_) (d _ ⟨m, ?_⟩)), by simp [h₄] at n c; simpa [Ne.symm, *]⟩
    erw [map_sub, d, Y (u <| k ·)]
    all_goals simp +contextual [hk.2.1, mem_selmerModule_iff.1 hk.1, ↓m.2, κ, charRep,
      CharP.cast_eq_zero])
  choose a d k l c e s using F
  have inj : Injective (primeBelowPlus ∘ _) := .of_lt_imp_ne (swap (c · · · |>.1))
  have hw : IsNewPlaces ν _ (f · |>.1.isPlaceOver.tameGenerator) _ := (and_assoc.1 ⟨a ·, _, _, rfl⟩)
  refine ⟨⟨(f · |>.1), ⟨inj.of_comp, by grind [isSplit_of_q_prime, primeBelowPlus_star,
    FrobeniusDatum.prime_q]⟩, (f · |>.1.isFrob.mem_ker_cycCharMod_iff
    (by simp [(FrobeniusDatum.isPlaceOver _).valuation_natCast_eq_one_iff, (a _).1]) |>.1
    (inv_mem (a _).2) |>.symm.dvd')⟩, ⟨hw, ⟨p, hy.elim (by
    simp [J]; grw [card_subtype_le, hq y (by omega) ·, Fintype.card_fin]
    nlinarith [(y ^ 21 * h).zero_le]) (by simp [·]), by tauto⟩, dvd_of_mul_left_dvd ∘' hD, fun O j z
    hz H ↦ (d j).reciprocity (J := Set.Ici j) _ inj.injOn.injective (⟨a ·, by clear * - c e; grind⟩)
    ⊥ (c · _ ·.bot_lt |>.2.2) O z ⟨IsNewPlaces.mem_selmerModule_of_tame_eq_zero (J := Set.Iio j)
    (hw ·) hz.1 (by simp +contextual [idOrConjInv, cocycle_apply_inv (mem_selmerModule_iff.1
    hz.1).1, hz.2.1, *, -smul_eq_zero]),
    hz.2⟩ (fun _ ⟨i, e⟩ ↦ e ▸ (H _ i.1.2).2 i.2) _ (k j), fun O e ↦
    ⟨by simpa [cycInv, map_ofNat] using map_dvd (algebraMap _ O) (
    .trans ⟨_, rfl⟩ (h2 _ e.2)), fun z k K ↦ ?_⟩⟩, s⟩
  choose m u _ c
    using by simpa [mem_selmerModule_iff, tateTwist, -Pi.add_apply] using add_mem k.1 k.1
  refine congrFun (sub_eq_zero.1 (R (e := e) _ (mem_selmerModule_iff.2 ⟨?_, ?_, ?_,
    (funext ?_).subst ((c.comp_continuous (continuous_const_mul γ⁻¹)).sub
    (c.comp_continuous (continuous_mul_const γ⁻¹)))⟩) fun _ h ↦
    sub_eq_zero.2 (sah m _ _ (l (e, ⟨_, h⟩) O z k ▸ K _ rfl)))) <;> simp +contextual [m, tateTwist,
    cycInv, u, cycChar_eq_one_of_mem_inertiaAbove, obeying, -Pi.add_apply] <;> intros <;> module
```
