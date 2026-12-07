---
type: lemma
title: "A new prime of prime norm near a given inertial element carrying an anticyclotomic datum"
status: draft
source:
  kind: note
depends_on: [lib_class_group_finite_prime_to_ideal, lib_ideles_to_ideal_class_group, lib_s_unit_theorem, lib_chebotarev_density, lib_decomposition_inertia_algebraic_closure, grh_exists_local_artin_eq, grh_local_artin_tame_symbol, grh_exists_comp_artin_map, grh_artin_map_loc_idele, grh_artin_at_eq_of_local_artin_eq]
uses_definitions: [grh_the_prime, grh_unram_cm_field, grh_is_from_u1, grh_tame_generator, grh_artin_map_2]
tags: [lean, gap-at-import]
formal:
  system: lean4
  decl: "exists_isAnticyclotomicAt"
  module: "New.Selmer.Corepresentable"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/Corepresentable.lean"
  lines: "77-131"
---

## Statement

Let $`\ell`$ be [the fixed prime](../definitions/grh_the_prime.md) and let $`E`$ be a [CM number field embedded](../definitions/grh_unram_cm_field.md) in $`\Omega`$ and containing a primitive $`5040`$th root of unity; put $`G=\mathrm{Gal}(\Omega/E)`$ with its profinite topology, and let $`L_\ell`$ be the set of finite places of $`E`$ dividing $`\ell`$. For a valuation subring $`A`$ of $`\Omega`$ write $`I_A\subseteq G`$ for its inertia group, and for a set $`X`$ of finite places write $`I(X)`$ for the union of the groups $`I_A`$ over all valuation subrings $`A`$ of $`\Omega`$ lying over a place of $`X`$. For a set $`X`$ of finite places write $`X^{\pm}=\{v: v\in X\text{ or }\overline v\in X\}`$ for its conjugation closure, where $`\overline v`$ is the complex conjugate of $`v`$, and write $`q_v`$ for the absolute norm of a finite place $`v`$. Auxiliary prime data of modulus $`q`$, and the notion of an auxiliary prime datum being *anticyclotomic at $`P`$ for $`T`$&#8203;* (conditions (a) to (f)), are as in the statement of [pencils of tied primes](grh_exists_is_pencil.md).

Let $`N\in\mathbb N`$, let $`S`$ be a finite set of finite places of $`E`$, let $`R`$ be a finite set of finite places of $`E`$, let $`z\in G`$, and let $`W\subseteq G`$. Assume that $`z`$ lies in the normal closure in $`G`$ (the smallest normal subgroup containing the set) of
```math
I\bigl(R\setminus(S^{\pm}\cup L_\ell)\bigr),
```
and that $`W`$ is a neighbourhood of $`z`$ in $`G`$. Then there exist a finite place $`P`$ of $`E`$ with $`P\notin R^{\pm}`$ (that is, $`P\notin R`$ and $`\overline P\notin R`$) and $`q_P`$ a prime number, and an auxiliary prime datum $`l=(A_l,\gamma_l,\varphi_l,h_l)`$ of modulus $`\ell^N`$, such that $`\varphi_l\in W`$, $`h_l(\varphi_l)=0`$ in $`\mathbb Z/\ell^N\mathbb Z`$, and $`l`$ is anticyclotomic at $`P`$ for $`T`$ for every set $`T`$ of finite places with $`T\subseteq S\cup L_\ell`$.

## Proof

We use additive notation for all characters with values in $`C=\mathbb Z/m\mathbb Z`$, where $`m=\ell^N\ge1`$. In particular the prescribed value of the character on the tame generator is $`1\bmod m`$, and its prescribed value on the Frobenius is $`0\bmod m`$. Put $`D=S^{\pm}\cup L_\ell`$ and $`R_0=R\setminus D`$. Complex conjugation on $`E`$, its places, and its finite ideles is denoted by a bar. The set $`L_\ell`$ is finite and conjugation invariant, so $`D`$ is finite and conjugation invariant.

First we construct a finite set $`B\supseteq D`$ with
```math
B\cap R_0=\varnothing,\qquad
J=E^\times U_B,
\qquad
U_B=\{a\in J:\mathrm{ord}_v(a_v)=0\text{ for }v\notin B\},
\qquad\text{(1)}
```
where $`J=\mathbb A_{E,f}^{\times}`$ and principal ideles identify $`E^\times`$ with a subgroup of $`J`$. By [finiteness of the class group and prime-to-ideal representatives](../library/neukirch_algebraic_number_theory/assets/lib_class_group_finite_prime_to_ideal.md), choose one integral ideal in each ideal class, relatively prime to the product of the primes in $`R_0`$; an empty product means the unit ideal. Let $`B`$ consist of $`D`$ and the prime divisors of these finitely many ideals. These ideals generate the class group and have support in $`B`$. The [idele description of the ideal class group](../library/neukirch_algebraic_number_theory/assets/lib_ideles_to_ideal_class_group.md) now proves (1): subtract an ideal supported on $`B`$ from the divisor of an arbitrary idele to obtain a principal divisor, and remove a corresponding principal idele. The remaining idele is a unit away from $`B`$.

Let
```math
E_B^\times=\{x\in E^\times:\mathrm{ord}_v(x)=0\text{ for }v\notin B\}.
```
By [Dirichlet's S-unit theorem](../library/neukirch_algebraic_number_theory/assets/lib_s_unit_theorem.md), applied with the finite places $`B`$ and all archimedean places, choose finitely many group generators $`u_1,\ldots,u_d`$ for $`E_B^\times`$, including generators of its finite torsion subgroup. Choose $`y_j\in\Omega`$ with $`y_j^m=u_j`$, and put
```math
M=E(\mu_m,y_1,\ldots,y_d).
```
This is a finite Galois extension: it is the splitting field of $`X^m-1`$ and the polynomials $`X^m-u_j`$. At every finite place $`r\notin B`$, the integer $`m`$ is a unit and every $`u_j`$ is a unit. Over the maximal unramified extension of the completion $`E_r`$, the reductions of these polynomials split over the algebraic closure of the residue field, with distinct nonzero roots. Each root lifts uniquely by Hensel's lemma, since its derivative is a unit. Thus all their roots lie in the maximal unramified extension. It follows that $`M/E`$ is unramified at $`r`$. In particular every inertia group above a place of $`R_0`$ acts trivially on $`M`$. The kernel of $`G\to\mathrm{Gal}(M/E)`$ is normal, so it contains the normal closure of their union. The hypothesis on $`z`$ therefore implies
```math
z|_M=1.
\qquad\text{(2)}
```
This uses the normal-closure hypothesis itself; membership in one inertia group is not required.

Choose an open normal subgroup $`V\subseteq G`$ with $`zV\subseteq W`$. Such a subgroup exists because the open normal subgroups form a basis at the identity in the profinite group $`G`$. Let $`L/E`$ be a finite Galois extension containing $`M`$ and the fixed field of $`V`$. Apply [Chebotarev density](../library/neukirch_algebraic_number_theory/assets/lib_chebotarev_density.md) to $`z|_L`$. We can require the resulting place $`P`$ to have prime absolute norm, as well as to avoid $`B\cup R^{\pm}`$. Here is the degree assertion explicitly. If $`a=[E:\mathbb Q]`$, there are at most $`a`$ places of $`E`$ above a rational prime $`p`$, and each place of residue degree at least two has norm at least $`p^2`$. Consequently, for real $`s>1`$,
```math
\sum_{\substack{v\text{ finite}\,;\ q_v\text{ not prime}}}q_v^{-s}
\le a\sum_{p\text{ rational prime}}p^{-2s},
```
which stays bounded as $`s`$ decreases to $`1`$. These places have Dirichlet density zero. Removing them and finitely many further places from a positive-density Chebotarev set leaves a nonempty set.

Choose a prime of $`L`$ above this $`P`$ whose Frobenius is exactly $`z|_L`$, and extend its valuation to a valuation ring $`A`$ of $`\Omega`$. By the [description of decomposition and inertia in the algebraic closure](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md), arithmetic Frobenius lifts at $`A`$ exist and form a single coset of $`I_A`$. Choose one, denoted $`\sigma`$. Since $`P`$ is unramified in $`L`$, every such lift restricts to $`z|_L`$. Hence
```math
\text{every arithmetic Frobenius at }A\text{ belongs to }zV\subseteq W.
\qquad\text{(3)}
```
By (2), $`P`$ splits completely in $`M`$. As $`P\notin B`$ and $`L_\ell\subseteq B`$, the residue characteristic of $`P`$ does not divide $`m`$. Reduction therefore preserves the order of the $`m`$-th roots of unity, which are fixed by Frobenius. Writing $`Q=q_P`$, this gives $`m\mid Q-1`$. Moreover $`y_j`$ is a local unit at $`A`$, and complete splitting in $`M`$ puts its residue in $`\kappa_P`$, the residue field of $`E`$ at $`P`$. Thus
```math
\overline{u_j}\in(\kappa_P^\times)^m,
\qquad
\overline{x}\in(\kappa_P^\times)^m\quad(x\in E_B^\times).
\qquad\text{(4)}
```
The second assertion follows by taking products and inverses of the chosen generators. The bars in (4) denote residue reduction only.

We also need $`P\ne\overline P`$. This follows from the root-of-unity hypothesis, and we give the argument. Write $`E^+`$ for the maximal real subfield. Since $`E`$ contains $`i`$ and a primitive cube root $`\zeta_3`$, and neither is real, both generate the quadratic extension $`E/E^+`$. At places of $`E^+`$ of residue characteristic different from $`2`$, the polynomial $`X^2+1`$ has unit discriminant, so adjoining $`i`$ is unramified. At residue characteristic $`2`$, use $`X^2+X+1`$, whose discriminant is $`-3`$, to obtain the same conclusion by adjoining $`\zeta_3`$. Therefore $`E/E^+`$ is unramified at every finite place. If $`P=\overline P`$, the place below it would have a unique place above it; in an unramified quadratic extension that place has residue degree two. Its absolute norm would be a square, contradicting the primality of $`Q`$. Thus
```math
P\ne\overline P.
\qquad\text{(5)}
```

Let $`\tau=\tau_A\in I_A`$ be the [chosen tame inertia generator](../definitions/grh_tame_generator.md). Identify the decomposition group at $`A`$ with the absolute Galois group of $`K=E_P`$, using the decomposition-group result cited above. By [realization of inverse Frobenius powers at a prescribed valuation](grh_exists_local_artin_eq.md), applied with $`g=\tau`$, $`n=0`$ and residue exponent $`1=Q^0`$, there is a unit $`b\in\mathcal O_K^\times`$ whose chosen local Artin image is the class of $`\tau`$ in the topological abelianization of this decomposition group. The hypotheses hold because $`\tau^{-1}\in I_A`$ acts trivially on the residue field. Its residue $`c\in\kappa_P^\times`$ generates that cyclic group. To check this normalization, apply the defining property of $`\tau`$ with $`n=Q-1`$: for some uniformizer $`\pi\in E`$ and some $`t`$ with $`t^{Q-1}=\pi`$, the ratio $`\tau(t)/t`$ has order $`Q-1`$. The [tame symbol formula for the chosen local Artin map](grh_local_artin_tame_symbol.md), with $`s=\tau`$ and $`u=b`$, says that its residue agrees with $`c`$: every element of $`\kappa_P`$ is represented by an integer of $`E`$, to which the formula applies. Reduction preserves the order of a root of unity of order prime to the residue characteristic. For completeness, if such a root $`\zeta=1+\epsilon`$ reduces to $`1`$ and has order dividing $`a`$ prime to that characteristic, then $`0=(1+\epsilon)^a-1=\epsilon(a+\binom a2\epsilon+\cdots+\epsilon^{a-1})`$; the factor in parentheses is a unit, so $`\epsilon=0`$. Thus $`c`$ has order $`Q-1`$, as asserted. This also covers $`Q-1=1`$. These two exact project results retain the project's local Artin normalization throughout.

Because $`m\mid Q-1`$, there is a homomorphism
```math
\alpha:\kappa_P^\times\longrightarrow C,
\qquad \alpha(c^j)=j\bmod m.
\qquad\text{(6)}
```
It is well-defined since changing $`j`$ by $`Q-1`$ does not change its residue modulo $`m`$. It kills all $`m`$-th powers. In view of (4), the homomorphism
```math
F:U_B\longrightarrow C,\qquad F(a)=\alpha(a_P\bmod P)
```
vanishes on the principal ideles in $`U_B`$, which are exactly $`E_B^\times`$. Evaluation uses a local unit since $`P\notin B`$. Equation (1) therefore defines a unique homomorphism $`\theta:J\to C`$ by
```math
\theta(xa)=F(a)\qquad(x\in E^\times,\ a\in U_B).
\qquad\text{(7)}
```
Indeed, if $`xa=x'a'`$, then $`a/a'=x'/x\in E_B^\times`$, and $`F(a)=F(a')`$. This also proves additivity, triviality on principal ideles, and $`\theta|_{U_B}=F`$. The subgroup $`U_B`$ is open in the restricted-product topology: it enlarges the usual open subgroup of everywhere local units by allowing arbitrary components at finitely many places. The kernel of $`F`$ is open in $`U_B`$, because reduction at $`P`$ is continuous with finite discrete target. It lies in $`\ker\theta`$, so $`\theta`$ is continuous.

Define $`\lambda:J\to C`$ by
```math
\lambda(a)=\theta(a/\overline a).
```
This is a continuous homomorphism trivial on principal ideles. By [factorization of finite idele homomorphisms through the global Artin map](grh_exists_comp_artin_map.md), applied to $`\lambda`$, there is a continuous character $`h:G\to C`$ such that
```math
\mathrm{Art}(a)=q_G(g)\quad\Longrightarrow\quad
h(g)=\theta(a/\overline a)
\qquad(a\in J,\ g\in G),
\qquad\text{(8)}
```
where $`q_G:G\to G^{\mathrm{ab,top}}`$ is the quotient map. Indeed $`E`$ is totally complex, $`G`$ with its usual action is a profinite Galois group with open element stabilizers, $`C`$ with the discrete topology is $`T_1`$, and $`\lambda`$ is continuous and trivial on all principal ideles. The cited factorization is expressly for the project's [global Artin map on finite ideles](../definitions/grh_artin_map_2.md), so no identification with an oppositely normalized Artin map is needed.

For the chosen local unit $`b`$, let $`a(b)\in J`$ be the idele equal to $`b`$ at $`P`$ and $`1`$ elsewhere. Both $`a(b)`$ and $`\overline{a(b)}`$ belong to $`U_B`$, because they are units everywhere. By (5), the $`P`$-component of $`\overline{a(b)}`$ is $`1`$. By [the local Artin symbol at any place](grh_artin_at_eq_of_local_artin_eq.md) over $`P`$, the chosen local Artin image of $`b`$ gives $`\mathrm{Art}_P(b)=q_G(\tau)`$. By [the global Artin map on a single-place idele](grh_artin_map_loc_idele.md), we therefore have $`\mathrm{Art}(a(b))=q_G(\tau)`$. Equations (6)--(8) now show
```math
h(\tau)=\lambda(a(b))
=\theta(a(b))-\theta(\overline{a(b)})
=\alpha(c)=1\bmod m.
\qquad\text{(9)}
```
There is no sign ambiguity: $`c`$ in (6) is the residue of the unit whose local Artin image is the class of the specified $`\tau`$.

Choose an integer $`e`$ whose residue modulo $`m`$ is $`-h(\sigma)`$ and put $`\varphi=\sigma\tau^e`$. Multiplication by an inertia element preserves being an arithmetic Frobenius at $`A`$, so $`\varphi`$ is a Frobenius there. By (3), $`\varphi\in W`$, and (9) gives
```math
h(\varphi)=h(\sigma)+e=0\quad\text{in }C.
\qquad\text{(10)}
```

Set $`l=(A,\tau,\varphi,h)`$. We verify the six conditions in the statement's definition of anticyclotomic auxiliary data, without using any assertion about pencils. Let $`T\subseteq S\cup L_\ell`$ be arbitrary and put $`T^{\pm}=T\cup\overline T`$. Then $`T^{\pm}\subseteq D\subseteq B`$ and $`P\notin T`$. The character $`h`$ is locally constant by continuity into $`C`$, and $`\theta`$ is the witnessing idele homomorphism for its [coming](../definitions/grh_is_from_u1.md) from $`U(1)`$. It is trivial on principal ideles by (7); the Artin compatibility requirement is (8). For the remaining vanishing condition, let $`a`$ be a finite idele which is a unit outside $`T^{\pm}`$ and is congruent to $`1`$ at the places of $`\{P\}\setminus T^{\pm}`$. Since $`T^{\pm}\subseteq B`$ and $`P\notin B`$, we have $`a\in U_B`$ and $`a_P\equiv1\pmod P`$. Equations (6)--(7) give $`\theta(a)=0`$. This is precisely the second vanishing requirement in that definition. Hence condition (a) holds for this arbitrary $`T`$.

Condition (b) is $`Q\equiv1\pmod m`$, proved above. The construction of $`A`$ gives condition (c), and the construction of $`\varphi`$ gives condition (d). We already checked condition (e), namely $`P\notin T`$. Condition (f) follows from $`\tau=\tau_A\in I_A`$ and (9). None of these choices depends on $`T`$, so the same datum works for every indicated subset. Finally $`P\notin R^{\pm}`$ and $`Q`$ is prime by its Chebotarev choice, while (3) and (10) give the two additional requirements on $`\varphi`$.

When $`N=0`$, $`m=1`$ and $`C`$ is the trivial group. All the constructions remain valid: the Kummer extension is trivial, the congruence modulo $`1`$ holds, (6) is the zero character, and $`1\bmod1=0\bmod1`$ in (9). Thus the tame-generator condition and the Frobenius correction impose no extra restriction in this case. This proves the claim. $`\square`$

## Formalization

```lean
lemma exists_isAnticyclotomicAt [ThePrime ℓ'] N (S : Finset (FinPlace E₁)) {R} (h₀ : R.Finite) {z W}
  (h : z ∈ normalClosure (inertiaAbove (R \ (.conjClosure S ∪ placesDividing E₁ ℓ')))) (hW :
  W ∈ nhds z) : ∃ P ∉ R.conjClosure, P.q.Prime ∧ ∃ l : AuxPrimeData E₁ (ℓ' ^ N), l.φ ∈ W ∧
  l.h l.φ = 1 ∧ ∀ T ⊆ ↑S ∪ placesDividing E₁ ℓ', IsAnticyclotomicAt T P l := by
```

The section variables supply `{E₁ : Type} [Field E₁] [UnramCMField E₁] {ℓ' : ℕ}`. Here `Set.conjClosure X = X ∪ star ⁻¹' X` (Lib/Adelic/Adeles/LocalComponents.lean:38), and `l.h l.φ = 1` is the identity of `Multiplicative (ZMod (ℓ' ^ N))`, that is $`0\in\mathbb Z/\ell^N\mathbb Z`$. The structures `AuxPrimeData` and `IsAnticyclotomicAt` are in New/Selmer/Corepresentable.lean (lines 38-52).
