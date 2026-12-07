---
type: lemma
title: "Power residue reciprocity for trivialised cocycles at split primes"
status: draft
source:
  kind: note
depends_on: [grh_exists_kummer_chars, grh_split_places_decomp_group_le, grh_ramification_in_tower, grh_mem_and_conj_mem, grh_exists_mem_of_orbit_reps, grh_apply_inertia_eq_zero, grh_sum_ord_smul_frob_eq_zero, grh_artin_reciprocity, lib_hilbert90_multiplicative, lib_local_reciprocity_cup_product_invariant, grh_exists_local_artin_eq, grh_artin_at_eq_of_local_artin_eq, grh_artin_map_loc_idele, grh_sup_le_ker_abelian_lift_artin_map, grh_artin_map_surjective_2, lib_decomposition_inertia_algebraic_closure]
uses_definitions: [grh_is_tame_generator_for, grh_trivialised_cocycles, grh_lift_to_subgroup, grh_of_base, grh_is_complex_conj, grh_is_pro_galois, grh_split_places, grh_root_pow_hom, grh_place_over, grh_is_place_over_2, grh_artin_map_2, grh_artin_at, grh_is_local_artin_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "SplitPlaces.power_residue_reciprocity"
  module: "Lib.ClassField.GreenbergWiles.SplitPrimeReciprocity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GreenbergWiles/SplitPrimeReciprocity.lean"
  lines: "47-124"
  statement_hash: "6bc4a4b22f21"
  proof_hash: "6f36208b43ee"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`K`$ be a number field with a chosen embedding into $`\Omega`$. Let $`G`$ be a group with a topology and an action on $`\Omega`$ by field automorphisms such that $`G`$ is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$. Thus $`\Omega/K`$ is Galois, the action exhibits $`G`$ as its Galois group, $`G`$ is a compact totally disconnected topological group, and the stabiliser of each element of $`\Omega`$ is open. Let $`R`$ be a commutative ring, let $`m,N`$ be nonzero natural numbers, and put $`\Lambda=\mathbb Z/m\mathbb Z`$. Let $`U`$ be an open normal subgroup of $`G`$, $`I\subseteq G`$, and $`\iota`$ a finite index set. Write $`F=\Omega^U`$ and $`D=G/U`$. For each $`\delta\in D`$, fix a representative $`h_\delta\in G`$ of $`\delta`$.

Fix a [splitting datum](../definitions/grh_split_places.md) $`s\in\mathrm{Split}_\iota(m,N,I,U)`$. These data require that $`U`$ fix $`\mu_m(\Omega)`$ and that $`m\mid N`$. They give distinct finite primes $`v_i`$ of $`K`$ with $`v_i\nmid N`$, valuation subrings $`A_i`$ of $`\Omega`$ above $`v_i`$, and arithmetic Frobenius elements $`\phi_i\in U`$ at $`A_i`$, acting on its residue field by the $`\#k(v_i)`$-power map. The set $`I`$ consists exactly of the elements in the inertia groups at valuation subrings of $`\Omega`$ lying above finite primes of $`K`$ that neither divide $`N`$ nor belong to $`\{v_i:i\in\iota\}`$. The inertia group at every valuation subring above any finite prime of $`K`$ away from $`N`$ is contained in $`U`$. For every intermediate number field $`K\subseteq E\subseteq F`$, every finite idele of $`E`$ is a product of a principal idele and an idele whose components away from $`N`$ are local units.

Let $`\zeta=\zeta_m^{1}\in\mu_m(\Omega)`$ be the image of $`1\in\Lambda`$ under the [chosen embedding](../definitions/grh_root_pow_hom.md) $`k\mapsto\zeta_m^{k}`$, written multiplicatively. For each $`i\in\iota`$, choose $`\gamma_i\in G`$ that is a [tame generator](../definitions/grh_is_tame_generator_for.md) at $`A_i`$ for the exponent $`m`$. This means that $`\gamma_i`$ belongs to the inertia group at $`A_i`$ and that there are a uniformiser $`\pi_i\in K^\times`$ at $`v_i`$ and an element $`q_i\in\Omega^\times`$ with $`q_i^m=\pi_i`$ and $`\gamma_i(q_i)/q_i=\zeta`$.

Let $`V`$ be a discrete $`R`$-module with continuous $`R`$-linear action $`\rho`$ of $`G`$. Equip its underlying additive group with a $`\Lambda`$-module structure and assume that $`U`$ acts trivially on $`V`$. Let $`Y`$ be the group of $`N`$-units of $`F`$, the elements of $`F^\times`$ of order zero at every finite prime of $`F`$ away from $`N`$. The action of $`\delta\in D`$ on $`Y`$ is $`\delta y=h_\delta(y)`$. Let $`X=\Sigma_\Omega(N\infty)`$ be the set of places of $`\Omega`$ above $`N`$ and $`\infty`$, the disjoint union of the valuation subrings $`B`$ of $`\Omega`$ with $`v_B(N)<1`$ and the infinite places of $`\Omega`$, with their natural $`G`$-actions. A [trivialised cocycle](../definitions/grh_trivialised_cocycles.md), an element of $`\widetilde Z^1_I(X,V)`$, is a pair $`P=(\lambda,z)`$ consisting of a function $`\lambda:X\to V`$ and a continuous map $`z:G\to V`$, where $`z(g)=0`$ for $`g\in I`$ and
```math
\rho(g)\lambda(p)=\lambda(gp)+z(g)\qquad (g\in G,\ p\in X).
```

There is a homomorphism $`b:Y\to\Lambda^\iota`$ from multiplication on $`Y`$ to addition on $`\Lambda^\iota`$ with all three properties below. Write $`b_i(y)=b(y)_i`$.

1. For every $`y\in Y`$ and every $`r\in\Omega^\times`$ with $`r^m=y`$, one has, for every $`i\in\iota`$,

   $`\displaystyle \zeta^{b_i(y)}=\frac{\phi_i(r)}{r}.`$

2. For every trivialised cocycle $`(\lambda,z)`$, if $`z(\gamma_i)=0`$ for all $`i\in\iota`$, then $`z(g)=0`$ for all $`g\in U`$. Also, for every $`y\in Y`$ one has

   $`\displaystyle \sum_{(i,\delta)\in\iota\times D} b_i(\delta y)\cdot\rho(h_\delta^{-1})z(\gamma_i)=0.`$

3. If $`F`$ is totally complex, then for every $`f:\iota\times D\to\Lambda`$ satisfying

   $`\displaystyle \sum_{(i,\delta)\in\iota\times D} b_i(\delta y)f(i,\delta)=0\qquad\text{for every }y\in Y,`$

   and for every $`a\in V`$, there is a trivialised cocycle $`(\lambda,z)`$ such that for every $`i\in\iota`$,

   $`\displaystyle z(\gamma_i)=\sum_{\delta\in D}\rho(h_\delta)\bigl(f(i,\delta)\cdot a\bigr).`$

## Proof

Since $`U`$ is open in the compact group $`G`$, the discrete quotient $`D`$ is finite. Also, since $`U`$ is open, $`F`$ is a number field and $`U`$ is a profinite Galois group of $`\Omega/F`$. Let $`S_N`$ be the set of finite primes of $`F`$ dividing $`N`$, which is finite by finiteness of the finite places containing a nonzero natural number. Write $`\mathrm{ord}_w`$ for the additive order on $`F^\times`$ or $`F_w^\times`$, normalised to give a uniformiser order $`1`$. For each finite prime $`w`$ of $`F`$, let $`B_w`$ be the [chosen valuation subring](../definitions/grh_place_over.md) above $`w`$, written $`B_w`$ rather than $`A_w`$ to avoid confusion with the $`A_i`$. <!-- lean-cleanup: notation clash --> Write $`D_B\cap U`$ and $`I_B\cap U`$ for the decomposition and inertia groups of $`B`$ in $`U`$, where $`D_B`$ and $`I_B`$ are the decomposition group and the inertia group of $`B`$ in $`G`$.

Apply the [lift of the splitting datum to the fixed field of an open subgroup](../definitions/grh_lift_to_subgroup.md) with both the ambient subgroup and its designated normal subgroup given by $`U`$, so the latter is the whole of the new ambient group. For $`\theta=(i,\delta)`$, the lifted prime is the prime $`w_\theta`$ of $`F`$ below $`A_\theta=h_\delta^{-1}A_i`$, and its arithmetic Frobenius is $`\Phi_\theta=h_\delta^{-1}\phi_i h_\delta\in U`$. The $`w_\theta`$ are distinct and outside $`S_N`$. Put $`T=\{w_\theta:\theta\in\iota\times D\}`$ and $`\tau_\theta=h_\delta^{-1}\gamma_i h_\delta`$. The inclusion of inertia away from $`N`$ in $`U`$ gives $`\gamma_i\in U`$. Conjugation transports the stabiliser of a valuation subring and its action on the residue field, so $`\tau_\theta\in I_{A_\theta}\cap U`$. The characterization of the inertia set required of the lifted datum identifies $`I\cap U`$ with the union of the inertia groups in $`U`$ over finite primes of $`F`$ outside $`S_N\cup T`$. Also, [containment and conjugation invariance of the inertia set](grh_mem_and_conj_mem.md) give $`I\subseteq U`$ and stability of $`I`$ under conjugation by $`G`$.

Write $`\bar\chi_m(g)\in\Lambda^\times`$ for the cyclotomic character modulo $`m`$, so $`g(\zeta)=\zeta^{\bar\chi_m(g)}`$. Since $`\bar\chi_m`$ is trivial on $`U`$, [Kummer characters and detection of finite ideles](grh_exists_kummer_chars.md) by $`S`$-units give, for each $`x\in F^\times`$, a continuous character $`\kappa_x:U\to\Lambda`$ determined by
```math
\zeta^{\kappa_x(g)}=\frac{g(r)}r\qquad(r^m=x,\ g\in U).
```
Such roots exist in $`\Omega^\times`$ by algebraic closedness. The ratio is independent of the root since $`U`$ fixes $`\mu_m(\Omega)`$. Injectivity of $`k\mapsto\zeta_m^{k}`$ gives uniqueness of each exponent. Taking a product of roots for a product of elements of $`F^\times`$ gives $`\kappa_{xx'}=\kappa_x+\kappa_{x'}`$. Define $`b_i(y)=\kappa_y(\phi_i)`$ for $`y\in Y`$. This gives the homomorphism and its required root formula.

We use three consequences of this character formula. First, if $`w\notin S_N`$, $`B`$ lies above $`w`$, and $`x\in F^\times`$ is a unit at $`w`$, then $`\kappa_x`$ vanishes on $`I_B\cap U`$. Indeed, $`m\mid N`$ implies $`v_B(m)=1`$, and $`v_B(x)=1`$ since $`x`$ is a local unit. Each element of $`I_B\cap U`$ fixes $`x`$, so, since inertia fixes roots of fixed units when the exponent is a unit, it fixes every $`m`$-th root of $`x`$.

Second, for $`y\in Y`$ and $`\theta=(i,\delta)`$, apply $`h_\delta`$ to the root ratio for $`\Phi_\theta`$ acting on an $`m`$-th root $`r`$ of $`y`$. The result is the ratio for $`\phi_i`$ acting on $`h_\delta(r)`$, an $`m`$-th root of $`\delta y`$. Thus
```math
\kappa_y(\Phi_\theta)=\bar\chi_m(h_\delta)^{-1}b_i(\delta y).
```
Third, for every $`x\in F^\times`$,
```math
\kappa_x(\tau_\theta)=\bar\chi_m(h_\delta)^{-1}\bigl(\mathrm{ord}_{w_\theta}(x)\bmod m\bigr).
```
To see this, $`A_\theta`$ also lies above $`v_i`$ in $`K`$. Its decomposition group in $`G`$ is contained in $`U`$ because [decomposition groups above auxiliary split places lie in the prescribed subgroup](grh_split_places_decomp_group_le.md). The equality of normalised orders in [ramification in a tower of number fields](grh_ramification_in_tower.md), together with the agreement of the rational order with the normalized finite-place order on base-field units, therefore gives $`\mathrm{ord}_{w_\theta}(\pi_i)=1`$. Put $`n=\mathrm{ord}_{w_\theta}(x)`$. Since $`x/\pi_i^n`$ is a local unit at $`w_\theta`$, the first consequence gives $`\kappa_{x/\pi_i^n}(\tau_\theta)=0`$. The element $`h_\delta^{-1}(q_i)`$ is an $`m`$-th root of $`\pi_i`$, and its ratio under $`\tau_\theta`$ is $`h_\delta^{-1}(\zeta)=\zeta^{\bar\chi_m(h_\delta)^{-1}}`$. Additivity of $`\kappa`$ gives the formula, including when $`n`$ is negative.

Now fix a trivialised cocycle $`(\lambda,z)`$. Since $`X`$ is nonempty, the trivialisation equation gives the cocycle identity $`z(gg')=z(g)+\rho(g)z(g')`$ by computing $`\rho(gg')\lambda(p)`$ in two ways. In particular $`z|_U`$ is a continuous homomorphism into the additive group of $`V`$. If $`g\in U`$ fixes any point of $`X`$, the trivialisation equation gives $`z(g)=0`$. For $`w\in S_N`$, the point $`B_w`$ belongs to $`X`$, so $`z`$ vanishes on $`D_{B_w}\cap U`$. Every complex conjugation in $`U`$ fixes the infinite place of $`\Omega`$ defined by its witnessing embedding into $`\mathbb C`$, since conjugation preserves the complex absolute value. Hence $`z`$ vanishes on those elements as well.

Suppose first that $`z(\gamma_i)=0`$ for every $`i`$. At a prime $`w\notin S_N\cup T`$, the group $`I_{B_w}\cap U`$ is contained in $`I`$, so $`z`$ vanishes there. At $`w=w_\theta\in T`$, the place $`B_w`$ lies over $`v_i`$ in $`K`$. Apply [vanishing of a cocycle on inertia from vanishing at a tame generator](grh_apply_inertia_eq_zero.md) with $`B_w`$, $`\gamma_i`$, the cocycle $`z`$, and the trivial action of $`U`$. It gives zero on inertia at $`B_w`$, hence on $`I_{B_w}\cap U`$. Hence $`z`$ vanishes on $`I_{B_w}\cap U`$ for every finite prime $`w\notin S_N`$ of $`F`$. To deduce that $`z|_U=0`$, let $`u:V\to\mathbb Q/\mathbb Z`$ be any additive homomorphism, where $`\mathbb Q/\mathbb Z`$ carries the discrete topology. Because $`V`$ is discrete, $`u`$ is continuous, so $`\eta=u\circ z|_U:U\to\mathbb Q/\mathbb Z`$ is a continuous character of $`U`$. From the vanishing properties of $`z|_U`$ established above, $`\eta`$ vanishes on every complex conjugation in $`U`$, satisfies $`1\cdot\eta(g)=0`$ for every $`w\in S_N`$ and $`g\in D_{B_w}\cap U`$, and vanishes on $`I_{B_w}\cap U`$ for every finite prime $`w\notin S_N`$ of $`F`$. Apply [the kernel of an Artin character on principal ideles and prescribed local powers](grh_sup_le_ker_abelian_lift_artin_map.md) to the profinite Galois group $`U`$ of $`\Omega/F`$, the set $`S_N`$, the exponent $`n=1`$, and the character $`\eta`$. Since every element of $`F_w^\times`$ is a first power, the subgroup of finite ideles of $`F`$ that are first powers at $`S_N`$ and local units outside $`S_N`$ is simply the subgroup of finite ideles that are local units outside $`S_N`$. Thus $`\eta^{\mathrm{ab}}\circ\mathrm{Art}`$ is trivial on the subgroup of $`\mathbb A_{F,f}^\times`$ generated by the principal finite ideles $`F^\times`$ and the finite ideles that are local units outside $`S_N`$, where $`\mathrm{Art}:\mathbb A_{F,f}^\times\to U^{\mathrm{ab}}`$ is the [global Artin map](../definitions/grh_artin_map_2.md) for $`U`$ over $`F`$ and $`\eta^{\mathrm{ab}}`$ is the character induced on $`U^{\mathrm{ab}}`$. By the principal-idele generation hypothesis on $`s`$ applied to $`F\subseteq\Omega^U`$, this generated subgroup is all of $`\mathbb A_{F,f}^\times`$, so $`\eta^{\mathrm{ab}}\circ\mathrm{Art}`$ is trivial on $`\mathbb A_{F,f}^\times`$. For any $`g\in U`$, [surjectivity of the global Artin map on finite ideles](grh_artin_map_surjective_2.md) gives a finite idele $`a\in\mathbb A_{F,f}^\times`$ whose Artin image is the class of $`g`$ in $`U^{\mathrm{ab}}`$, whence $`u(z(g))=\eta(g)=\eta^{\mathrm{ab}}(\mathrm{Art}(a))=0`$ (writing values in $`\mathbb Q/\mathbb Z`$ additively). Since $`\mathbb Q/\mathbb Z`$ is divisible, additive homomorphisms $`V\to\mathbb Q/\mathbb Z`$ separate points of $`V`$, and therefore $`z(g)=0`$ for all $`g\in U`$.

To prove the sum identity, fix $`y\in Y`$. Put $`j:\Lambda\hookrightarrow\mathbb Q/\mathbb Z`$, $`j(\bar k)=k/m\bmod\mathbb Z`$, the standard embedding $`\mathbb Z/m\mathbb Z\hookrightarrow\mathbb Q/\mathbb Z`$; we write $`j`$ rather than $`\iota_m`$ because $`\iota`$ is the index set. <!-- lean-cleanup: notation clash --> Since $`mV=0`$, the fact that homomorphisms to $`\mathbb Q/\mathbb Z`$ separate points and the bijection on homomorphisms given by postcomposition with $`j`$ show that it suffices to test the sum under $`j\circ u`$ for every additive $`u:V\to\Lambda`$. Such a map respects $`\Lambda`$-scalars because each scalar is represented by an integer and $`u`$ commutes with integer multiplication. Fix $`u`$ and put $`\psi=u\circ z|_U`$. The map $`g\mapsto\zeta^{\psi(g)}`$ is a continuous multiplicative cocycle with values in $`\Omega^\times`$ with its discrete topology. Indeed, $`\psi`$ is a continuous homomorphism and $`U`$ fixes $`\mu_m(\Omega)`$. By [Hilbert's Theorem 90 for continuous cocycles with values in field units](../library/serre_galois_cohomology/assets/lib_hilbert90_multiplicative.md), there is $`r\in\Omega^\times`$ with $`g(r)/r=\zeta^{\psi(g)}`$ for all $`g\in U`$. Then $`x=r^m`$ is fixed by $`U`$, so $`x\in F^\times`$. Injectivity of $`k\mapsto\zeta_m^{k}`$ gives $`\psi=\kappa_x`$. In particular, every $`g\in U`$ with $`z(g)=0`$ fixes $`r`$.

Set $`\chi=j\circ\kappa_y`$, a continuous character of $`U`$ killed by $`m`$. Use additive notation for its values, including its evaluation on the topological abelianisation of $`U`$. The conjugation formula for a cocycle under a fixed-point condition gives $`z(\tau_\theta)=\rho(h_\delta^{-1})z(\gamma_i)`$, because $`\gamma_i`$ acts trivially on $`V`$. Using the two formulas at $`\Phi_\theta`$ and $`\tau_\theta`$, we obtain
```math
j\left(u\left(\sum_{(i,\delta)} b_i(\delta y)\cdot\rho(h_\delta^{-1})z(\gamma_i)\right)\right)
=\sum_\theta\mathrm{ord}_{w_\theta}(x)\,\chi(\Phi_\theta).
```
Indeed, the term before applying $`j`$ is $`b_i(\delta y)\psi(\tau_\theta)`$, which is $`\mathrm{ord}_{w_\theta}(x)\kappa_y(\Phi_\theta)`$ in $`\Lambda`$.

We apply [vanishing of a valuation-weighted sum of Frobenius character values](grh_sum_ord_smul_frob_eq_zero.md) to $`\chi`$, $`x`$, and the distinct primes $`w_\theta`$ with places $`A_\theta`$ and Frobenii $`\Phi_\theta`$. Note first that for any subgroup $`H\le U`$ fixing $`r`$, we have $`r\in(\Omega^\times)^H`$, $`x=r^m`$, and $`m\chi|_H=0`$. Since the carry cocycle restricted to $`H\times H`$ represents $`\delta(\chi|_H)\cup x`$, biadditivity of the cyclic class gives $`\delta(\chi|_H)\cup x=\delta(\chi|_H)\cup r^m=m(\delta(\chi|_H)\cup r)=\delta(m\chi|_H)\cup r=0`$. For the principal-idele hypothesis, the stabiliser $`H=\mathrm{Stab}_U(r)`$ of $`r`$ in $`U`$ is open, by the open-stabiliser requirement of a profinite Galois group, and it contains every complex conjugation in $`U`$, by the vanishing of $`z`$ on those elements. Applying the biadditivity calculation to $`H=\mathrm{Stab}_U(r)`$ shows that the restriction of the cyclic class of $`(\chi,x)`$ to this open stabiliser vanishes. Thus [Artin reciprocity for a cyclic class vanishing on an open subgroup](grh_artin_reciprocity.md) gives zero for $`\chi`$ on the global Artin image of the principal idele $`x_f`$.

At each $`w_\theta`$, inertia is in $`\ker\chi`$ by the local-unit consequence for $`y`$. For $`w\in S_N`$, put $`D_w=D_{B_w}\cap U`$. Since $`z`$ vanishes on $`D_w`$, this group fixes $`r`$. Because $`B_w`$ lies over $`w`$, an embedding $`e_w\colon\Omega\hookrightarrow F_w^{\mathrm{sep}}`$ inducing $`B_w`$ [identifies](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) $`D_w`$ equivariantly with the absolute Galois group $`\mathrm{Gal}(F_w^{\mathrm{sep}}/F_w)`$. By equivariance, $`e_w(r)`$ is fixed by $`\mathrm{Gal}(F_w^{\mathrm{sep}}/F_w)`$ and hence lies in $`F_w^\times`$. Therefore the image of $`x=r^m`$ in $`F_w^\times`$ is the $`m`$-th power $`e_w(r)^m`$. Since $`\chi^{\mathrm{ab}}\circ\mathrm{Art}_w\colon F_w^\times\to\mathbb Q/\mathbb Z`$ is a group homomorphism (writing values in $`\mathbb Q/\mathbb Z`$ additively) and $`m\chi=0`$, we obtain
```math
\chi(\mathrm{Art}_w(x))=\chi^{\mathrm{ab}}\bigl(\mathrm{Art}_w(e_w(r)^m)\bigr)=m\,\chi^{\mathrm{ab}}\bigl(\mathrm{Art}_w(e_w(r))\bigr)=0.
```
For $`w\notin S_N\cup T`$, the inertia group at $`B_w`$ is in $`I`$, so it fixes $`r`$ as well. The quotient $`x/r^m=1`$ has valuation $`1`$, and inertia is in $`\ker\chi`$ by the local-unit consequence for $`y`$. This supplies the root and inertia-kernel alternative of that vanishing result at each such $`w`$. The lemma therefore gives zero for the displayed sum of orders times Frobenius values. As this holds for every $`u`$, separation by characters proves the asserted identity in $`V`$.

Finally assume that $`F`$ is totally complex, and fix $`f`$ satisfying the stated annihilation condition and $`a\in V`$. For each $`\theta=(i,\delta)`$ let $`e_\theta`$ be the representative in $`\{0,\ldots,m-1\}`$ of $`\bar\chi_m(h_\delta)f(i,\delta)\in\Lambda`$. By [realizing inverse Frobenius powers at a prescribed valuation](grh_exists_local_artin_eq.md), choose $`\xi_\theta\in F_{w_\theta}^\times`$ of order $`1`$ whose local Artin image in the abelianised decomposition group at $`A_\theta`$ is the class of $`\Phi_\theta^{-1}`$. This is the inverse of the arithmetic Frobenius under the Artin convention of that lemma. By [the determination of the Artin symbol in the abelianisation by the local Artin symbol](grh_artin_at_eq_of_local_artin_eq.md), the image under the local map into the topological abelianisation of $`U`$ is also the class of $`\Phi_\theta^{-1}`$ there. Form the finite idele
```math
\alpha=\prod_\theta [\xi_\theta]_{w_\theta}^{e_\theta},
```
where each single-place idele $`[\xi]_w`$ is $`1`$ at every other place. By multiplicativity and [the global Artin map on a finite idele supported at one place](grh_artin_map_loc_idele.md), for every $`y\in Y`$ the additive value of $`j\circ\kappa_y`$ on the global Artin image of $`\alpha`$ is
```math
-\sum_\theta e_\theta\,(j\circ\kappa_y)(\Phi_\theta)
=-j\left(\sum_{(i,\delta)}b_i(\delta y)f(i,\delta)\right)=0.
```

The idele conclusion of the Kummer character result now applies. The field $`F`$ is totally complex, $`S_N`$ is finite and contains all primes dividing $`m`$, and the principal ideles together with ideles that are units away from $`S_N`$ generate the finite ideles, by the hypothesis on $`s`$. The $`S_N`$-units used in that lemma are precisely $`Y`$ by the $`N`$-unit criterion for units from the base field. The conclusion gives $`\alpha=x_f\beta`$ with $`x\in F^\times`$, where $`\beta`$ is a local $`m`$-th power at each prime of $`S_N`$ and a local unit outside $`S_N`$. At primes in $`S_N`$ the idele $`\alpha`$ has component $`1`$, so $`x`$ is a local $`m`$-th power there. Outside $`S_N`$, orders of $`x`$ equal the orders of the components of $`\alpha`$. The distinctness of the $`w_\theta`$ gives $`\mathrm{ord}_{w_\theta}(x)=e_\theta`$, and at every prime outside $`S_N\cup T`$ the order of $`x`$ is zero.

Consider the continuous homomorphism $`z_0:U\to V`$ given by $`z_0(g)=\kappa_x(g)\cdot a`$. It is a cocycle for the restricted action since $`U`$ acts trivially. It vanishes on $`I\cap U`$ by the lifted inertia description and the local-unit consequence for $`x`$. By the orbit representatives for places above the primes dividing $`N`$ and the infinite places, representatives for the $`U`$-orbits of $`X`$ can be taken to be $`B_w`$ for $`w\in S_N`$ and one infinite place above each infinite place of $`F`$. At each $`B_w`$ in this list, $`x`$ is a local $`m`$-th power, so $`D_{B_w}\cap U`$ fixes every $`m`$-th root of $`x`$, since an element of the decomposition group with trivial cyclotomic character fixes the $`m`$-th roots of a local $`m`$-th power. Thus $`z_0`$ vanishes on the finite-place stabilisers. At an infinite-place representative, the dichotomy for elements fixing an infinite place says that a stabiliser element is the identity or a complex conjugation. The latter is excluded since $`F`$ is totally complex, so that $`U`$ contains no complex conjugation. Hence $`z_0`$ also vanishes on the infinite-place stabilisers. Apply [extending a cocycle trivialisation from orbit representatives](grh_exists_mem_of_orbit_reps.md) with prescribed trivialising value zero on every representative. It gives a trivialisation of $`z_0`$ over $`U`$.

Let $`(\lambda_0,z_0)`$ be this trivialised cocycle over $`U`$. For $`g\in G`$ and $`\delta\in D=G/U`$, set $`k(g,\delta)=h_\delta^{-1}gh_{g^{-1}\delta}`$; since $`gh_{g^{-1}\delta}U=g(g^{-1}\delta)=\delta=h_\delta U`$, we have $`k(g,\delta)\in U`$ and $`gh_{g^{-1}\delta}=h_\delta k(g,\delta)`$. Define $`\lambda\colon X\to V`$ and $`z\colon G\to V`$ by

```math
\lambda(p)=\sum_{\delta\in D}\rho(h_\delta)\lambda_0(h_\delta^{-1}p),\qquad z(g)=\sum_{\delta\in D}\rho(h_\delta)z_0\bigl(k(g,\delta)\bigr).
```

To verify that $`(\lambda,z)`$ is a trivialised cocycle over $`G`$, reindex $`\rho(g)\lambda(p)=\sum_{\delta'\in D}\rho(gh_{\delta'})\lambda_0(h_{\delta'}^{-1}p)`$ by $`\delta=g\delta'`$ (so $`\delta'=g^{-1}\delta`$). Using $`gh_{g^{-1}\delta}=h_\delta k(g,\delta)`$ and the $`U`$-trivialisation identity $`\rho(k(g,\delta))\lambda_0(h_{g^{-1}\delta}^{-1}p)=\lambda_0(k(g,\delta)h_{g^{-1}\delta}^{-1}p)+z_0(k(g,\delta))=\lambda_0(h_\delta^{-1}gp)+z_0(k(g,\delta))`$ turns the $`\delta`$-summand into $`\rho(h_\delta)\bigl(\lambda_0(h_\delta^{-1}gp)+z_0(k(g,\delta))\bigr)`$, and summing over $`\delta\in D`$ gives $`\rho(g)\lambda(p)=\lambda(gp)+z(g)`$. Because $`U`$ is open in $`G`$, the map $`g\mapsto g^{-1}\delta`$ into the discrete quotient $`D`$ is locally constant, so each $`g\mapsto k(g,\delta)`$ is continuous into $`U`$; since $`z_0`$ is continuous and $`D`$ is finite, $`z`$ is continuous. For any $`g\in I\subseteq U`$, normality of $`U`$ gives $`g^{-1}\delta=\delta`$, and conjugation stability of $`I`$ gives $`k(g,\delta)=h_\delta^{-1}gh_\delta\in I\cap U`$, so $`z_0(k(g,\delta))=0`$ for every $`\delta\in D`$ and hence $`z(g)=0`$. Thus $`(\lambda,z)`$ is a trivialised cocycle over $`G`$. At $`g=\gamma_i\in U`$, normality of $`U`$ again gives $`g^{-1}\delta=\delta`$, so $`k(\gamma_i,\delta)=h_\delta^{-1}\gamma_i h_\delta=\tau_{(i,\delta)}`$. The inertia formula above and the order of $`x`$ at $`w_{(i,\delta)}`$ give
```math
\kappa_x(\tau_{(i,\delta)})=\bar\chi_m(h_\delta)^{-1}(e_{(i,\delta)}\bmod m)=f(i,\delta).
```
Substitution into the corestriction formula yields
```math
z(\gamma_i)=\sum_{\delta\in D}\rho(h_\delta)\bigl(f(i,\delta)\cdot a\bigr),
```
as required.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GreenbergWiles/SplitPrimeReciprocity.lean#L47-L124)

```lean
/-- Let U fix V, mV = 0, γ_i satisfy `IsTameGeneratorFor`, and ζ^(b(y)_i) = φ_i r/r for N-units y =
r^m. Trivialised cocycles z obey ∑ b(gy)_i g⁻¹z(γ_i) = 0 and vanish on U if all z(γ_i) = 0. For
totally complex fixed field, ∑ b(gy)_i f(i,g) = 0 for all y makes (∑_g f(i,g) ga)_i some
(z(γ_i))_i. -/
lemma SplitPlaces.power_residue_reciprocity (γ : ι → G) (hγ : ∀ i, IsTameGeneratorFor m (s.valRing
  i) (γ i)) [Fintype ι] (t : V.TrivialOn U.1.1) : ∃ b : _ →+ ι → _, (∀ y r, m • r = ↑y → ∀ i,
  (rootPowHom Ω m).1 (b y i) = unitsRep (s.φ i) r - r) ∧ (∀ P ∈ V.trivialisedCocycles (PlaceAboveS
  N) I, ((∀ i, P.2 (γ i) = 0) → ∀ g ∈ U, P.2 g = 0) ∧ ∀ y, ∑ θ : _ × _, b (fixedSUnitsRep N U θ.2 y)
  θ.1 • V.ρ θ.2.out⁻¹ (P.2 (γ θ.1)) = 0) ∧ (IsTotallyComplex (fixedFieldOf U.1.1) → ∀ f : _ → _,
  (∀ y, ∑ θ, b (fixedSUnitsRep N U θ.2 y) θ.1 * f θ = 0) → ∀ a, ∃ P ∈ V.trivialisedCocycles
  (PlaceAboveS N) I, ∀ i, P.2 (γ i) = ∑ δ, V.ρ δ.out (f (i, δ) • a)) := by
  let Q := U.1.1
  let S := s.liftToSubgroup _ ⟨⊤, normal_top⟩ le_rfl le_top (fun g _ ↦ s.cyc_eq_one _ g.2) _ out_eq'
  obtain ⟨⟨κ, C, Ξ⟩, c, j, A', d, hd, R⟩ := exists_kummer_chars (S.cyc_eq_one · ⟨⟩),
    (S.cyc_eq_one · ⟨⟩), (rootPowHom Ω m).2.1, @FinPlace.isPlaceOver_placeOver (fixedFieldOf Q),
    (s.decompGroup_le (s.isPlaceOver _) <| hγ · |>.1.1), s.principal_sup_idelesUnitOff _ le_rfl,
    (exists_nsmul (Ω := Ω) · (ne m) |>.choose_spec)
  have Z x q h := (map_eq_zero_iff _ j).1 (C x _ (R _) q ▸ sub_eq_zero.2 h)
  have J {B v} (h : IsPlaceOver (K := fixedFieldOf Q) B v) b x a {q} i :=
    Z x q (ext (inertia_fixes_root_of_unit i (h.valuation_natCast_eq_one_iff.2
    (b ∘ v.1.mem_of_dvd s.dvd_level.natCast)) congr($(R _).1) a congr($(x.2 _).1)))
  have n θ x : (κ (ofBase Q Ω (.ofMul x))).1 ⟨_, U.2.1 _ (d θ.1) θ.2.out⁻¹⟩ =
    cycCharMod Ω m θ.2.out⁻¹ * ↑(-((S.v θ).valuation (fixedFieldOf Q) x.1).log) := by
    have O : IsPlaceOver (S.valRing θ) _ := (s.isPlaceOver _).smul _
    obtain ⟨n, a, π, y, hπ, hy, l⟩ :=
      (O.ramification_in_tower Q (S.isPlaceOver θ)).1 (s.decompGroup_le O), hγ θ.1
    exact .trans (sub_eq_zero.1 (κ.map_sub .. ▸ J (S.isPlaceOver θ) (S.level_notMem _) _
      (O.ordRat_eq_zero_iff.1 (by simp [*, Q, O.ordRat_ofBase, (s.isPlaceOver
      _).isUniformiser_iff.1, n.2 ▸ (S.isPlaceOver θ).ordRat_ofBase x])) (a.conj _))) ((fun c : ℤ ↦
      j ((C ⟨_, ((c • ofBase G Ω (.ofMul π)).2 ·)⟩ (c • unitsRep θ.2.out⁻¹ y) (by simp [(ofBase G Ω
      _).2 _, smul_comm m, ← map_nsmul, *]) _).trans (.trans (by simp [← zsmul_one, ← l,
      smul_sub, -zsmul_eq_mul] : unitsRep (_ : G) _ - _ = _) (map_cycCharMod_mul ..).symm))) _)
  let b := AddMonoidHom.mk' (fun x i ↦ (κ ((fixedSUnits N U).inclusion inf_le_right x)).1 ⟨_,
    (s.isFrob i).2⟩) (by clear * -; aesop)
  have L x h θ := j ((C x _ (R _) (S.φ θ)).trans
    (by erw [map_cycCharMod_mul _ θ.2.out⁻¹ (b (fixedSUnitsRep N U θ.2.out ⟨_, h, x.2⟩) θ.1),
    C _ _ (R _ ▸ (map_nsmul (unitsRep _) ..).symm)]; ext; simp [S, liftToSubgroup, mul_smul]))
  refine ⟨b, by tauto, fun P p ↦ (snd_mem_Z1 p).elim fun y z ↦ ?_, fun _ f hf a ↦ by
    choose ξ v e using
      (S.isPlaceOver · |>.exists_localArtin_eq ((inv_inv _).substr (S.isFrob _).1) 1)
    obtain ⟨_, ⟨x, rfl⟩, _, ⟨hx, H⟩, E⟩ := mem_sup.1 (Ξ (finite_natCast_mem _) hd (·.1.mem_of_dvd
      s.dvd_level.natCast) (∏ θ, locIdele _ (ξ θ) ^ (cycCharMod Ω m θ.2.out * f θ).val)
      (by simp [(S.isPlaceOver _).artinAt_eq_of_localArtin_eq (e _), ofBase_mem_sUnits,
      ← toAdd_eq_zero, ← map_nsmul, ← map_sum, mul_comm (f _), mul_assoc, *]))
    cases eq_div_of_mul_eq'' E
    let X := ofBase Q Ω (.ofMul x)
    simp [idelesUnitOff, Units.ext_iff, ideleAt, field] at H
    exact ⟨_, corestrict_mem _ s.mem_and_conj_mem (trivialisedCocycles.exists_mem_of_orbit_reps
      (PlaceAboveS.bijective_orbits Q N A') ((κ X).2.imp (continuous_bot (f := (· • a))).comp fun h
      p q ↦ t _ p.2 _ ▸ by simp [h, add_smul]) (Set.ext S.mem_inertia_iff ▸ fun g ⟨u, b, k, B, h,
      i⟩ ↦ by simp [J h b X (h.valuationVia_eq_one_iff.2 (H u b ▸ by simp [Ne.symm (k ⟨_, ·⟩)])),
      i]) 0 (Sum.rec (fun u g e ↦ by simp [Z X g (ext ((A' u).smul_root_eq_of_local_pow (by
      simpa [u.2.ne_of_notMem, S.level_notMem] using mem_iInf.1 hx u) congr($(R X).1) g
      (by repeat injections) (c g)))]) fun u g e ↦ by simp [(eq_one_or_isComplexConj
      (by injections)).resolve_right (·.false_of_isTotallyComplex),
      Z])).choose_spec.1, fun i ↦ congr(∑ δ, V.ρ _ ($(.trans (by exact δ.ind' (by simp [(eq_one_iff
      _).2, d, X])) ((n (i, δ) x).trans (by rw [← H _ (S.level_notMem _),
      Finset.prod_eq_single (i, δ)] <;> simp +contextual [v, S.v_injective.ne, eq_comm]))) • a))⟩⟩
  have T y (g : Q) (e : g.1 • y = y) := by simpa [*] using p.2.1 g y
  have hc c (h : IsComplexConj c) := T (.inr _) c (congrArg _ ((mem_stabilizer_mk_iff ..).2 (.inr
    (RingHom.ext h.choose_spec).symm)))
  have hD u k := (T (.inl ⟨_, (A' u).valuation_natCast_lt_one_iff.2 k⟩) · congr(.inl ⟨$(·), _⟩))
  refine ⟨fun h ↦ (eq_zero_of_unramified_off _ hd ⟨_, by fun_prop, by simp [*]⟩ hc hD (fun u _ q e ↦
    by_cases (s.apply_inertia_eq_zero (A' u).isPlaceOver_below ·.choose_spec (hγ _) ⟨_, y,
    z⟩ t (h _) e) (p.2.2 _ <| (s.mem_inertia_iff _).2 ⟨_, by simpa, ·, _, (A' u).isPlaceOver_below,
    e⟩)) ⟨·, ·⟩), fun ⟨x, i, f⟩ ↦ eq_zero_of_forall_hom_eq_zero ((bijective_ofZMod_comp
    (char_nsmul_eq_zero m)).2.forall.2 fun u ↦ (hilbert90_unitsRep ⟨fun g : Q ↦ (rootPowHom ..).1 (u
    (P.2 g)), by fun_prop, by simp [← map_cycCharMod_mul, *]⟩).elim fun r e ↦ ?_)⟩
  obtain ⟨a, hr⟩ := ((ofBase_bijective Q).2 ⟨m • r, by simp [← add_eq_of_eq_sub (e _),
        ← map_nsmul]⟩).imp fun _ ↦ (congr($(·).1).symm)
  have E {g : Q} (k : P.2 g = 0) := by simpa [k] using (e g).symm
  have J {B v} k h := (@J B v k h ⟨_,
    f⟩ (i _ (k.valuation_natCast_eq_one_iff.2 h)) · · ▸ map_zero (ofZMod m))
  refine .trans (by simp [← map_zsmul, *, ZMod.map_smul, show u (V.ρ _ _) =
    _ from cocycle_conj_eq_smul (a :=
    V.ρ) z _ ▸ n _ a ▸ j (C _ r hr _ ▸ e _)]; ac_rfl) (sum_ord_smul_frob_eq_zero (?_ :
    m • ofZModCocycle m _ = 0) (artin_reciprocity ⟨_, IsProGalois.isOpen_stabilizer _⟩ (congr($(E <|
    hc · ·).1)) (resH2_cyclicClass_eq_zero hr (⟨ext ·.2, ?_⟩))) S.v_injective (⟨S.isPlaceOver ·,
    (S.isFrob _).1, J (S.isPlaceOver _) (S.level_notMem _)⟩) fun u k ↦ (em _).imp (fun l ↦ (A'
    _).abelianLift_artinAt_eq_one_iff.2 (resH2_cyclicClass_eq_zero hr (⟨E <|
    hD u l _ ·.2, ?_⟩))) fun l ↦ ⟨⟨r, hr ▸ by simp, (E <| p.2.2 · <| (S.mem_inertia_iff _).2 ⟨_, l,
    k, _, A' u, ·⟩)⟩, J (A' u) l⟩) <;> simp [funext_iff, ← map_nsmul]
```
