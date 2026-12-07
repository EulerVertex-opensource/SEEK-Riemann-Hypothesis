---
type: lemma
title: "An anticyclotomic character of auxiliary modulus is the inverse avatar of a tame character"
status: draft
source:
  kind: note
depends_on: [grh_artin_map_surjective_2, grh_hilbert90_finite_idele, lib_norm_of_principal_ideal, lib_ideles_to_ideal_class_group, lib_class_group_finite_prime_to_ideal, lib_divisible_group_injective]
uses_definitions: [grh_parameters_2, grh_data_2, grh_the_prime, grh_padic_iso, grh_is_auxiliary, grh_bad_places, grh_is_from_u1, grh_data_tame_char, grh_inv_avatar, grh_aut_char, grh_has_weight, grh_has_weight_to_algebraic, grh_avatar, grh_artin_map_2, grh_to_adele_2, grh_a, grh_cm_type_2, grh_data_e, grh_g_prod, grh_data_n_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_tameChar_invAvatar_eq"
  module: "New.Selmer.ValueFamilies"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/ValueFamilies.lean"
  lines: "97-106"
---

## Statement

Fix [admissible parameters](../definitions/grh_parameters_2.md) $`P`$ and [admissible data](../definitions/grh_data_2.md) $`D`$ for $`P`$, with CM field $`E`$, and put $`G=\mathrm{Gal}(\Omega/E)`$. Let $`\ell`$ be [the fixed prime](../definitions/grh_the_prime.md) with its [chosen isomorphism](../definitions/grh_padic_iso.md) $`\iota_\ell\colon\mathbb C\to\overline{\mathbb Q}_\ell`$. Let $`I`$ be a finite set of finite places of $`E`$ that is [auxiliary](../definitions/grh_is_auxiliary.md) for the [bad places](../definitions/grh_bad_places.md) $`\mathrm{Bad}(D,\ell)`$. Let $`\psi\colon G\to\overline{\mathbb Q}_\ell`$ be a monoid homomorphism that [comes](../definitions/grh_is_from_u1.md) from $`U(1)`$ relative to $`(L,I)`$, where $`L`$ is the set of finite places of $`E`$ dividing $`\ell`$. Then there is a [weight-zero tame character](../definitions/grh_data_tame_char.md) $`\tau`$ for $`D`$ whose finite set of places is $`I`$ and whose [inverse avatar](../definitions/grh_inv_avatar.md) is $`\psi`$:

```math
Q_\tau=I,\qquad \psi=\psi_{\tau,\iota_\ell}.
```

## Proof

The idea: restrict the idele character behind $`\psi`$ to the norm-one adeles. The result kills the rational points and the integral norm-one adeles congruent to $`1`$ at $`I`$, so it is a weight-zero character $`\mu`$ with tame part supported on $`I`$. Take $`\tau`$ with underlying character $`\mu^{-1}`$; its inverse avatar is then computed through the base change and the Artin map.

**Notation.** Let $`\mathcal O_E`$ be the ring of integers of the [CM field](../definitions/grh_data_e.md) $`E`$, with its [CM type](../definitions/grh_cm_type_2.md): the embeddings $`\Phi_v\colon E\to\mathbb C`$, one inducing each infinite place $`v\in V=V_E^\infty`$. Let $`c\colon a\mapsto\bar a`$ be the complex conjugation of $`E`$. It is the nontrivial automorphism of $`E`$ over its maximal totally real subfield $`E^+`$, so $`c\ne\mathrm{id}`$ and $`c^2=\mathrm{id}`$.

For a finite place $`w`$, write $`\mathfrak p_w`$ for its prime ideal, $`E_w`$ for the completion, $`\mathcal O_w`$ for its ring of integers, $`k_w=\mathcal O_w/\mathfrak p_w\mathcal O_w`$, and $`q_w=|\mathcal O_E/\mathfrak p_w|`$ for the absolute norm. Put $`\widehat{\mathcal O}_E=\prod_w\mathcal O_w\subseteq\mathbb A_{E,f}`$, and let $`\mathrm{red}_w(y)\in k_w`$ be the class of $`y_w`$, for $`y\in\widehat{\mathcal O}_E`$.

By [the definition](../definitions/grh_a.md) of $`\mathbb A_E`$, $`\mathbb A_E=\mathbb C^V\times\mathbb A_{E,f}`$. The star acts by complex conjugation on each coordinate of $`\mathbb C^V`$, and by the map $`y\mapsto\bar y`$ induced by $`c`$ on $`\mathbb A_{E,f}`$. Let

```math
U=U(1)(\mathbb A_E)=\{u\in\mathbb A_E:u^*u=uu^*=1\}.
```

This is a commutative group with $`u^{-1}=u^*`$. Write $`u=(u_\infty,u_f)`$, and let $`u_v`$ be the $`v`$-coordinate of $`u_\infty`$. Write $`\Delta\colon E\to\mathbb A_E`$ for the [diagonal map](../definitions/grh_to_adele_2.md), $`\Delta(a)=((\Phi_v(a))_v,j_f(a))`$, where $`j_f(a)`$ is the diagonal finite adele. Put $`U_E=U\cap\Delta(E)`$. For a finite set $`T`$ of finite places put

```math
U_T=\{u\in U:\ u_f\in\widehat{\mathcal O}_E\ \text{and}\ \mathrm{red}_w(u_f)=1\ \text{for all}\ w\in T\},
```

and $`U_0=U_\varnothing`$, so that $`U_T\subseteq U_0`$. Finally put $`L^\pm=L\cup\{\bar w:w\in L\}`$, and for $`g\in G`$ write $`[g]`$ for its class in the topological abelianization of $`G`$.

**Standing facts.**

(F1) The map $`y\mapsto\bar y`$ on $`\mathbb A_{E,f}`$ is a ring automorphism and its own inverse, and $`\overline{j_f(a)}=j_f(\bar a)`$. Its $`w`$-component is the image of the $`\bar w`$-component under the isomorphism $`E_{\bar w}\to E_w`$ induced by $`c`$, which maps $`\mathcal O_{\bar w}`$ onto $`\mathcal O_w`$. Hence the map preserves $`\widehat{\mathcal O}_E`$ and $`\widehat{\mathcal O}_E^\times`$.

(F2) For $`a\in E`$ and $`v\in V`$ we have $`\Phi_v(\bar a)=\overline{\Phi_v(a)}`$, hence $`\Delta(a)^*=\Delta(\bar a)`$. *Proof.* Put $`\sigma=\Phi_v`$ and $`\tau_0=\sigma|_{E^+}`$; then $`\tau_0`$ is real-valued because $`E^+`$ is totally real. Since $`[E:E^+]=2`$, at most two ring homomorphisms $`E\to\mathbb C`$ extend $`\tau_0`$. The maps $`\sigma`$ and $`\sigma\circ c`$ are two distinct ones, distinct because $`c\ne\mathrm{id}`$ and $`\sigma`$ is injective. The map $`\overline{\quad}\circ\sigma`$ also extends $`\tau_0`$. It differs from $`\sigma`$, because $`E`$ is totally complex and so $`\sigma(E)\not\subseteq\mathbb R`$. Hence $`\overline{\quad}\circ\sigma=\sigma\circ c`$. Together with (F1), this gives $`\Delta(a)^*=\Delta(\bar a)`$.

(F3) Let $`u\in U`$. Then $`u_f\bar u_f=1`$, so $`u_f\in\mathbb A_{E,f}^\times`$ with inverse $`\bar u_f`$, and $`u\mapsto u_f`$ is a group homomorphism $`U\to\mathbb A_{E,f}^\times`$. If $`u\in U_0`$, then $`\bar u_f\in\widehat{\mathcal O}_E`$ by (F1), so $`u_f\in\widehat{\mathcal O}_E^\times`$. In that case $`\mathrm{red}_w(u_f)\in k_w^\times`$ for every $`w`$, with inverse $`\mathrm{red}_w(\bar u_f)`$. For every $`u\in U`$ and $`v\in V`$ we have $`|u_v|=1`$.

(F4) Each $`k_w`$ is finite. *Proof.* Pick $`0\ne\alpha\in\mathfrak p_w`$. By [the norm of a principal ideal](../library/neukirch_algebraic_number_theory/assets/lib_norm_of_principal_ideal.md), $`\mathcal O_E/\alpha\mathcal O_E`$ is finite, hence so is its quotient $`\mathcal O_E/\mathfrak p_w`$. The map $`\mathcal O_E/\mathfrak p_w\to k_w`$ is surjective, because $`\mathcal O_E`$ is dense in $`\mathcal O_w`$ and $`\mathfrak p_w\mathcal O_w`$ is open.

(F5) If $`\beta\colon k\to\mathbb C`$ is a multiplicative character of a field, then for $`a\in k^\times`$ we have $`\beta(a)\beta(a^{-1})=\beta(1)=1`$. So $`\beta`$ restricts to a homomorphism $`k^\times\to\mathbb C^\times`$. In particular, the trivial character takes the value $`1`$ on $`k^\times`$.

(T) The ring $`\mathbb A_E`$ is a topological ring, and $`\widehat{\mathcal O}_E`$ is an open subring of $`\mathbb A_{E,f}`$ carrying the product topology. The group $`U`$ carries the subspace topology.

**Step 0 (unpacking the hypothesis).** By the definition of [coming](../definitions/grh_is_from_u1.md) from $`U(1)`$ relative to $`(L,I)`$, with values in $`C=\overline{\mathbb Q}_\ell`$, there is a monoid homomorphism $`\eta\colon\mathbb A_{E,f}^\times\to\overline{\mathbb Q}_\ell`$ satisfying three conditions.

- (H1) $`\eta(j_f(t))=1`$ for all $`t\in E^\times`$.
- (H2) Let $`a\in\mathbb A_{E,f}^\times`$ be such that $`a_w\in\mathcal O_w^\times`$ for every $`w\notin L^\pm`$ and $`v_w(a_w-1)<1`$ for every $`w\in I\setminus L^\pm`$. Then $`\eta(a)=1`$.
- (H3) If $`\mathrm{Art}(x)=[g]`$, then $`\psi(g)=\eta(x\bar x^{-1})`$.

Since $`\eta(a)\eta(a^{-1})=\eta(1)=1`$, the map $`\eta`$ takes values in $`\overline{\mathbb Q}_\ell^\times`$ and is a group homomorphism into it.

**Claim 1 ($`U_E`$ and $`U_T`$ are subgroups, and $`U_T`$ is open).** *Proof.* $`\Delta(E)`$ is a subring. If $`u=\Delta(a)\in U_E`$, then $`u^{-1}=u^*=\Delta(\bar a)\in\Delta(E)`$ by (F2). So $`U_E`$ is a subgroup.

Clearly $`1\in U_T`$. Let $`u,u'\in U_T`$. Then $`(uu'^{-1})_f=u_f\bar u'_f\in\widehat{\mathcal O}_E`$ by (F1). For $`w\in T`$, (F3) gives $`\mathrm{red}_w(u_f\bar u'_f)=\mathrm{red}_w(u_f)\mathrm{red}_w(u'_f)^{-1}=1`$. So $`U_T`$ is a subgroup.

For openness: the condition $`\mathrm{red}_w(y)=1`$ says $`y_w\in1+\mathfrak p_w\mathcal O_w`$, an open subset of $`\mathcal O_w`$. So $`O_T=\{y\in\widehat{\mathcal O}_E:y_w\in1+\mathfrak p_w\mathcal O_w\ \forall w\in T\}`$ is open in $`\widehat{\mathcal O}_E`$, hence in $`\mathbb A_{E,f}`$, by (T). Therefore $`U_T=U\cap(\mathbb C^V\times O_T)`$ is open in $`U`$. $`\square`$

**Claim 2 (the class group $`C_I=U/U_EU_I`$ is finite).** *Proof.* $`U_EU_I`$ is a subgroup because $`U`$ is commutative. Define $`\delta\colon\mathbb A_{E,f}^\times\to U`$ by $`\delta(y)=(1,y\bar y^{-1})`$. It lands in $`U`$ because $`\overline{y\bar y^{-1}}=\bar yy^{-1}`$ by (F1), and it is a homomorphism. Let $`\varphi\colon\mathbb A_{E,f}^\times\to C_I`$ be $`\delta`$ followed by the quotient map.

*(a) $`\varphi`$ is surjective.* Let $`u\in U`$, so $`u_f\bar u_f=1`$. Apply [Hilbert 90 for finite ideles](grh_hilbert90_finite_idele.md) with $`K=\mathbb Q`$, the field called $`L`$ there equal to $`E`$, and $`\sigma=c`$, which has order $`2`$. The hypothesis there reads $`u_f\bar u_f=1`$, so there is $`y\in\mathbb A_{E,f}^\times`$ with $`u_f\bar y=y`$, that is, $`u_f=y\bar y^{-1}`$. Then $`u=(u_\infty,1)\,\delta(y)`$. The factor $`(u_\infty,1)`$ lies in $`U`$ by (F3), and it lies in $`U_I`$ because its finite part is $`1`$. So the class of $`u`$ is $`\varphi(y)`$.

*(b) $`j_f(E^\times)\subseteq\ker\varphi`$.* Let $`x\in E^\times`$ and put $`a=x/\bar x\in E`$. Then $`a\bar a=1`$, so $`\Delta(a)^*\Delta(a)=\Delta(\bar aa)=1`$ by (F2), and $`\Delta(a)\in U_E`$. By (F1), $`\delta(j_f(x))`$ and $`\Delta(a)`$ have the same finite part $`j_f(a)`$. So $`\delta(j_f(x))\Delta(a)^{-1}`$ has finite part $`1`$ and lies in $`U_I`$. Hence $`\delta(j_f(x))\in U_EU_I`$.

*(c) A finite-index subgroup $`V_0`$ of $`\widehat{\mathcal O}_E^\times`$ lies in $`\ker\varphi`$.* The homomorphism $`y\mapsto(\mathrm{red}_w(y))_{w\in I}`$ from $`\widehat{\mathcal O}_E^\times`$ to $`\prod_{w\in I}k_w^\times`$ has finite target by (F4), so its kernel $`V_1`$ has finite index. Put $`V_2=\{y:\bar y\in V_1\}`$. Conjugation is an automorphism of $`\widehat{\mathcal O}_E^\times`$ by (F1), so $`V_2`$ also has finite index, and so does $`V_0=V_1\cap V_2`$. For $`y\in V_0`$ we have $`y\bar y^{-1}\in\widehat{\mathcal O}_E`$, and for $`w\in I`$, $`\mathrm{red}_w(y\bar y^{-1})=\mathrm{red}_w(y)\mathrm{red}_w(\bar y)^{-1}=1`$. So $`\delta(y)\in U_I`$.

*(d) Counting.* Since $`E`$ is totally complex, $`I_E=(\mathbb C^\times)^V\times\mathbb A_{E,f}^\times`$, and we view $`y\in\mathbb A_{E,f}^\times`$ as the idele $`(1,y)`$. By [ideles and the ideal class group](../library/neukirch_algebraic_number_theory/assets/lib_ideles_to_ideal_class_group.md), whose map depends only on the finite components, $`y\mapsto`$ the class of $`\prod_{\mathfrak p}\mathfrak p^{\mathrm{ord}_{\mathfrak p}(y_{\mathfrak p})}`$ is a surjection $`\mathbb A_{E,f}^\times\to\mathrm{Cl}_E`$, where $`\mathrm{ord}_{\mathfrak p}`$ is the normalized additive valuation at $`\mathfrak p`$. Its kernel is $`j_f(E^\times)\widehat{\mathcal O}_E^\times`$. Indeed, $`(1,y)=\beta x`$ with $`\beta\in I_E^{S_\infty}`$ and $`x\in E^\times`$ gives $`y=\beta_fx`$ with $`\beta_f\in\widehat{\mathcal O}_E^\times`$. Conversely, $`y=\beta_fx`$ gives $`(1,y)=(x_\infty^{-1},\beta_f)\,x`$.

By [finiteness of the class group](../library/neukirch_algebraic_number_theory/assets/lib_class_group_finite_prime_to_ideal.md), $`h_E=|\mathrm{Cl}_E|<\infty`$. The map $`\widehat{\mathcal O}_E^\times\to j_f(E^\times)\widehat{\mathcal O}_E^\times/j_f(E^\times)V_0`$ is surjective and kills $`V_0`$. Hence

```math
[\mathbb A_{E,f}^\times:j_f(E^\times)V_0]\le h_E\,[\widehat{\mathcal O}_E^\times:V_0]<\infty .
```

By (b) and (c), $`j_f(E^\times)V_0\subseteq\ker\varphi`$. Since $`\varphi`$ is surjective by (a), $`|C_I|\le[\mathbb A_{E,f}^\times:j_f(E^\times)V_0]<\infty`$. $`\square`$

**Claim 3 (the restricted character).** The map $`\chi_0\colon U\to\overline{\mathbb Q}_\ell^\times`$, $`\chi_0(u)=\eta(u_f)`$, is a group homomorphism that is trivial on $`U_E`$ and on $`U_I`$.

*Proof.* It is a homomorphism by (F3) and Step 0.

Let $`u\in U_E`$, say $`u=\Delta(y)`$ with $`y\in E`$. We have $`y\ne0`$, since $`\Delta(0)=0`$ and $`0^*0=0\ne1`$. Then $`u_f=j_f(y)`$, so $`\chi_0(u)=1`$ by (H1).

Let $`u\in U_I`$. By (F3), $`u_f\in\widehat{\mathcal O}_E^\times`$, so $`(u_f)_w\in\mathcal O_w^\times`$ for every finite place $`w`$, in particular for $`w\notin L^\pm`$. For $`w\in I`$, and in particular for $`w\in I\setminus L^\pm`$, the condition $`\mathrm{red}_w(u_f)=1`$ says $`(u_f)_w-1\in\mathfrak p_w\mathcal O_w`$, that is, $`v_w((u_f)_w-1)<1`$. So $`\chi_0(u)=\eta(u_f)=1`$ by (H2). $`\square`$

**Claim 4 (a character in $`\widehat{[U(1)]}`$).** Put $`\chi=\iota_\ell^{-1}\circ\chi_0\colon U\to\mathbb C^\times`$. It is a homomorphism, because $`\iota_\ell`$ is a ring isomorphism, and it is trivial on $`U_EU_I`$ by Claim 3. Moreover $`|\chi(u)|=1`$ for all $`u`$, and $`\chi`$ is continuous. Hence $`\chi`$, with codomain the unit circle $`\mathbb S^1`$, is an element $`\mu\in\widehat{[U(1)]}`$ in the sense of [the definition of automorphic characters](../definitions/grh_aut_char.md).

*Proof.* The map $`u\mapsto|\chi(u)|`$ is a homomorphism $`U\to\mathbb R_{>0}`$, trivial on $`U_EU_I`$, so it factors through $`C_I`$, which is finite by Claim 2. Let $`n_I=|C_I|`$. By Lagrange's theorem $`u^{n_I}\in U_EU_I`$, so $`|\chi(u)|^{n_I}=1`$, and $`|\chi(u)|=1`$ because it is a positive real number.

For continuity, let $`u_0\in U`$. The map $`v\mapsto u_0v`$ is a homeomorphism of $`U`$: it is the restriction of multiplication by a fixed adele, which is continuous by (T), and its inverse is multiplication by $`u_0^*`$. So $`u_0U_I`$ is an open neighbourhood of $`u_0`$ by Claim 1, and $`\chi`$ is constant on it. Thus $`\chi`$ is locally constant, hence continuous. Finally, $`\chi(u)=1`$ for every $`u\in U\cap\Delta(E)=U_E`$, and $`\chi(1)=1`$. $`\square`$

**Claim 5 (weight and tame part of $`\mu`$).** There are multiplicative characters $`\alpha_w\colon k_w\to\mathbb C`$, with $`\alpha_w=1`$ for $`w\notin I`$, such that $`\mu`$ [has weight](../definitions/grh_has_weight.md) $`0`$ with tame residue characters $`\alpha=(\alpha_w)_w`$.

*Proof.* Let $`\Pi=\prod_{w\in I}k_w^\times`$ and $`\rho\colon U_0\to\Pi`$, $`\rho(u)=(\mathrm{red}_w(u_f))_{w\in I}`$. It is well defined by (F3), and it is a homomorphism because each $`\mathrm{red}_w`$ is a ring homomorphism. Its kernel is exactly $`U_I`$. So $`\chi|_{U_0}`$ factors through $`\rho`$: if $`\rho(u)=\rho(u')`$, then $`u'^{-1}u\in U_I`$ and $`\chi(u)=\chi(u')`$ by Claim 4. This gives a homomorphism $`\bar\chi\colon\rho(U_0)\to\mathbb C^\times`$ with $`\bar\chi(\rho(u))=\chi(u)`$.

The group $`\mathbb C^\times`$ is abelian and divisible: if $`z=re^{it}`$ with $`r>0`$ and $`n\ge1`$, then $`r^{1/n}e^{it/n}`$ is an $`n`$-th root of $`z`$. By [divisible abelian groups are injective](../library/lang_algebra/assets/lib_divisible_group_injective.md), applied in multiplicative notation to the subgroup $`\rho(U_0)\le\Pi`$, $`\bar\chi`$ extends to a homomorphism $`\Theta\colon\Pi\to\mathbb C^\times`$.

For $`w\in I`$, let $`\varepsilon_w\colon k_w^\times\to\Pi`$ insert an element at the coordinate $`w`$, with $`1`$ elsewhere, and put $`\theta_w=\Theta\circ\varepsilon_w`$. Every $`a\in\Pi`$ is the finite product $`\prod_{w\in I}\varepsilon_w(a_w)`$, so $`\Theta(a)=\prod_{w\in I}\theta_w(a_w)`$.

For $`w\in I`$, define $`\alpha_w(a)=\theta_w(a)`$ for $`a\in k_w^\times`$ and $`\alpha_w(0)=0`$. For $`w\notin I`$, let $`\alpha_w=1`$ be the trivial character. Each $`\alpha_w`$ is a multiplicative character: it maps $`1`$ to $`1`$; it is multiplicative on $`k_w^\times`$, and if $`a`$ or $`b`$ is $`0`$ then both $`\alpha_w(ab)`$ and $`\alpha_w(a)\alpha_w(b)`$ are $`0`$; and it vanishes on the only nonunit $`0`$.

Now check the two conditions of the weight. First, $`\{w:\alpha_w\ne1\}\subseteq I`$ is finite. Second, let $`u\in U`$ with $`u_f\in\widehat{\mathcal O}_E`$. Then $`u\in U_0`$ and

```math
\mu(u)=\chi(u)=\Theta(\rho(u))=\prod_{w\in I}\alpha_w\bigl(\mathrm{red}_w(u_f)\bigr).
```

For $`w\notin I`$, $`\alpha_w(\mathrm{red}_w(u_f))=1`$ by (F3) and (F5). So the set of $`w`$ where the factor differs from $`1`$ is contained in $`I`$, and the finite-support product $`\prod^{\mathrm{fin}}_w\alpha_w(\mathrm{red}_w(u_f))`$ equals the product over $`I`$. Since $`\prod_{v\in V}u_v^{0}=1`$, this is the required formula $`\mu(u)=\bigl(\prod_vu_v^0\bigr)\prod_w^{\mathrm{fin}}\alpha_w(\mathrm{red}_w(u_f))`$. $`\square`$

**Claim 6 (the tame character $`\tau`$).** Let $`\tau_{\mathrm{aut}}=\mu^{-1}`$, the pointwise inverse, which lies in $`\widehat{[U(1)]}`$. Let $`\beta_w=\alpha_w^{-1}`$, that is, $`\beta_w(a)=\alpha_w(a)^{-1}`$ for $`a\ne0`$ and $`\beta_w(0)=0`$. Then $`\tau=(\tau_{\mathrm{aut}},I,\beta)`$ is a [weight-zero tame character](../definitions/grh_data_tame_char.md) for $`D`$ with $`Q_\tau=I`$.

*Proof.* The pointwise inverse $`\mu^{-1}=\bar\mu`$ is again continuous, circle-valued and trivial on $`U_E`$. Each $`\beta_w`$ is a multiplicative character by the same check as in Claim 5. Moreover $`\beta_w=1`$ if and only if $`\alpha_w=1`$, so $`\{w:\beta_w\ne1\}\subseteq I`$ is finite and $`\beta_w=1`$ for $`w\notin I`$. For $`u\in U`$ with $`u_f\in\widehat{\mathcal O}_E`$, Claim 5 gives

```math
\mu^{-1}(u)=\prod_{w\in I}\alpha_w\bigl(\mathrm{red}_w(u_f)\bigr)^{-1}=\prod_{w\in I}\beta_w\bigl(\mathrm{red}_w(u_f)\bigr)=\Bigl(\prod_vu_v^0\Bigr)\prod_w^{\mathrm{fin}}\beta_w\bigl(\mathrm{red}_w(u_f)\bigr),
```

using $`\mathrm{red}_w(u_f)\in k_w^\times`$ (F3) and the fact that the factors outside $`I`$ are $`1`$. So $`\mu^{-1}`$ has weight $`0`$ and tame part $`\beta`$.

Since $`I`$ is [auxiliary](../definitions/grh_is_auxiliary.md) for $`\mathrm{Bad}(D,\ell)`$, every $`w\in I`$ satisfies $`\bar w\notin I`$.

Coprimality: let $`w\in I`$. By auxiliarity, $`q_w`$ is prime and $`w\notin\mathrm{Bad}(D,\ell)`$. The element $`q_w\cdot1`$ lies in $`\mathfrak p_w`$, because $`q_w`$ is the order of the additive group $`\mathcal O_E/\mathfrak p_w`$, so Lagrange's theorem gives $`q_w\cdot\bar 1=0`$ there. Let $`g_0g_1`$ be the [product of the two primes](../definitions/grh_g_prod.md) and $`N`$ the [chosen prime level](../definitions/grh_data_n_2.md). If $`q_w`$ divided $`g_0g_1N`$, then it would divide $`\ell g_0g_1N`$, and $`\ell g_0g_1N\cdot1\in q_w\mathcal O_E\subseteq\mathfrak p_w`$. That would put $`w`$ in the [bad places](../definitions/grh_bad_places.md), a contradiction. So the prime $`q_w`$ does not divide $`g_0g_1N`$, and $`\gcd(g_0g_1N,q_w)=1`$. An integer coprime to each factor of a finite product is coprime to the product, so $`\gcd\bigl(g_0g_1N,\prod_{w\in I}q_w\bigr)=1`$ (the empty product being $`1`$).

All conditions of a weight-zero tame character hold, with $`Q_\tau=I`$. $`\square`$

**Claim 7 ($`\psi=\psi_{\tau,\iota_\ell}`$).** *Proof.* Let $`g\in G`$. The group $`G=\mathrm{Gal}(\Omega/E)`$ with its Krull topology is a profinite Galois group of $`\Omega/E`$: $`\Omega/E`$ is Galois, since $`\Omega`$ is an algebraic closure of $`\mathbb Q`$ containing $`E`$; $`G`$ is compact and totally disconnected; and stabilizers of elements of $`\Omega`$ are open. By [surjectivity of the global Artin map](grh_artin_map_surjective_2.md), there is $`x\in\mathbb A_{E,f}^\times`$ with $`\mathrm{Art}(x)=[g]`$, where $`\mathrm{Art}`$ is the [global Artin map](../definitions/grh_artin_map_2.md). By (H3),

```math
\psi(g)=\eta(x\bar x^{-1}).
```

Now compute $`\psi_{\tau,\iota_\ell}(g)`$ from the definition of the [inverse avatar](../definitions/grh_inv_avatar.md). There, $`\nu=\tau_{\mathrm{aut}}^{-1}=\mu`$, which has weight $`0`$ and tame part $`\beta^{-1}=\alpha`$. The algebraic Hecke character $`\nu^{\mathrm{alg}}_{0,0}=(\theta,m)`$ is the one of [the algebraic character attached to a weighted character](../definitions/grh_has_weight_to_algebraic.md) with $`k=j=0`$. Its finite character is

```math
\theta(x)=\nu(y/\bar y)\,\upsilon(y)^{0}\bigl(\sqrt{|x|_{\mathbb A_f}}\bigr)^{0}=\nu(y/\bar y),\qquad y=(1,x),
```

and its infinity type is $`m(\Phi_v)=0+0-0=0`$ and $`m(\overline{\Phi_v})=0-0=0`$. The $`\ell`$-adic [avatar](../definitions/grh_avatar.md) $`\mathrm{av}(\theta,m)`$ satisfies, for this $`x`$ and $`g`$ with $`\mathrm{Art}(x)=[g]`$,

```math
\psi_{\tau,\iota_\ell}(g)=\mathrm{av}(\theta,m)(g)=\iota_\ell(\theta(x))\prod_\sigma\widehat{(\iota_\ell\circ\sigma)}(x)^{0}=\iota_\ell(\theta(x)).
```

Here $`\bar y=(1,\bar x)`$, so $`y/\bar y=(1,x\bar x^{-1})=\delta(x)\in U`$, with finite part $`x\bar x^{-1}`$. By Claim 4,

```math
\theta(x)=\mu(\delta(x))=\chi(\delta(x))=\iota_\ell^{-1}\bigl(\eta(x\bar x^{-1})\bigr).
```

Hence $`\psi_{\tau,\iota_\ell}(g)=\eta(x\bar x^{-1})=\psi(g)`$. Since $`g`$ was arbitrary, $`\psi=\psi_{\tau,\iota_\ell}`$ as maps $`G\to\overline{\mathbb Q}_\ell`$. $`\square`$

**Conclusion.** Claims 6 and 7 give a weight-zero tame character $`\tau`$ for $`D`$ with $`Q_\tau=I`$ and $`\psi=\psi_{\tau,\iota_\ell}`$. $`\blacksquare`$

## Formalization

```lean
lemma exists_tameChar_invAvatar_eq [PadicIso ℓ] {I} (hI : IsAuxiliary (badPlaces D ℓ) I) {ψ} (h :
  IsFromU1 (placesDividing _ ℓ) I ψ) : ∃ τ :
  D.TameChar, τ.Q = I ∧ ψ = τ.invAvatar :=
```
