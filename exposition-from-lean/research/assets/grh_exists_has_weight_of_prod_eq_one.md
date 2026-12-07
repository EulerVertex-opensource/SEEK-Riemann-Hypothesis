---
type: lemma
title: "A norm-one adelic character with prescribed weight and tame part exists when the global units are compatible"
status: draft
source:
  kind: note
depends_on: [grh_hilbert90_finite_idele, lib_norm_of_principal_ideal, lib_ideles_to_ideal_class_group, lib_class_group_finite_prime_to_ideal, lib_divisible_group_injective]
uses_definitions: [grh_cm_type_2, grh_aut_char, grh_has_weight, grh_to_adele_2, grh_a, grh_place_embedding, grh_reduce_at_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "AutChar.exists_hasWeight_of_prod_eq_one"
  module: "Lib.ClassField.HeckeCharacter.CharacterConjugates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/CharacterConjugates.lean"
  lines: "82-88"
---

## Statement

Let $`E`$ be a field with a [CM type structure](../definitions/grh_cm_type_2.md), so $`E`$ is a CM number field with a chosen complex embedding $`\Phi_v\colon E\hookrightarrow\mathbb C`$ inducing each infinite place $`v\in V_E^\infty`$. Write $`u\mapsto\bar u`$ for the complex conjugation of $`E`$, $`j_f\colon E\to\mathbb A_{E,f}`$ for the diagonal map into the finite adeles, and $`\widehat{\mathcal O}_E\subseteq\mathbb A_{E,f}`$ for the subring of finite adeles integral at every finite place. For each finite place $`w`$ of $`E`$ let $`k_w`$ be the residue field of the ring of integers of the completion $`E_w`$, and let $`\mathrm{red}_w\colon\widehat{\mathcal O}_E\to k_w`$ be the ring homomorphism taking the $`w`$-component and then its residue class.

Let $`S`$ be a finite set of finite places of $`E`$, let $`e\colon V_E^\infty\to\mathbb Z`$, and for each finite place $`w`$ let $`\psi_w\colon k_w\to\mathbb C`$ be a multiplicative character (multiplicative, $`\psi_w(1)=1`$, and vanishing at $`0`$; the trivial character $`1`$ is $`1`$ on $`k_w^\times`$ and $`0`$ at $`0`$). Assume:

1. $`\psi_w=1`$ for every finite place $`w\notin S`$;
2. for every $`u\in E`$ with $`u\bar u=\bar u u=1`$ and $`j_f(u)\in\widehat{\mathcal O}_E`$,

```math
\left(\prod_{v\in V_E^\infty}\Phi_v(u)^{e(v)}\right)\prod_{w\in S}\psi_w\bigl(\mathrm{red}_w(j_f(u))\bigr)=1 .
```

Then there is a character $`\mu\in\widehat{[U(1)]}`$, a [continuous character of the norm-one adeles](../definitions/grh_aut_char.md) of $`E`$ trivial on diagonal field elements, that [has weight](../definitions/grh_has_weight.md) $`e`$ with tame residue characters $`\psi=(\psi_w)_w`$.

## Proof

We extend the character $`\theta`$ given by the prescribed formula on the integral norm-one adeles to all of $`U(1)(\mathbb A_E)`$, killing the rational points; the hypothesis says exactly that $`\theta`$ is trivial on the integral rational points. Then we check that the extension is circle-valued and continuous.

**Notation.** Let $`\mathcal O_E`$ be the ring of integers of $`E`$, let $`E^+`$ be its maximal totally real subfield, and let $`c\colon u\mapsto\bar u`$ be the complex conjugation of $`E`$. This is the nontrivial automorphism of $`E`$ over $`E^+`$, so $`c\ne\mathrm{id}`$ and $`c^2=\mathrm{id}`$. Write $`V=V_E^\infty`$, a finite set. For a finite place $`w`$ let $`\mathfrak p_w`$ be its prime ideal, $`E_w`$ the completion, $`\mathcal O_w`$ its ring of integers, and $`k_w=\mathcal O_w/\mathfrak p_w\mathcal O_w`$. Then $`\widehat{\mathcal O}_E=\prod_w\mathcal O_w\subseteq\mathbb A_{E,f}`$, and $`\mathrm{red}_w(y)`$ is the class of $`y_w`$ in $`k_w`$. By [the definition](../definitions/grh_a.md) of $`\mathbb A_E`$, $`\mathbb A_E=\mathbb C^{V}\times\mathbb A_{E,f}`$. Its star acts on $`\mathbb C^V`$ by complex conjugation in each coordinate, and on $`\mathbb A_{E,f}`$ by the map $`y\mapsto\bar y`$ induced by $`c`$. Let

```math
U=U(1)(\mathbb A_E)=\{u\in\mathbb A_E:u^*u=uu^*=1\}.
```

Since $`\mathbb A_E`$ is commutative, $`U`$ is a commutative group with $`u^{-1}=u^*`$. Write $`u=(u_\infty,u_f)`$ and let $`u_v`$ be the $`v`$-coordinate of $`u_\infty`$. Let $`\iota`$ be the [diagonal map](../definitions/grh_to_adele_2.md), $`\iota(a)=((\Phi_v(a))_v,j_f(a))`$. Put

```math
U_E=U\cap\iota(E),\qquad U_T=\{u\in U:\ u_f\in\widehat{\mathcal O}_E\ \text{and}\ \mathrm{red}_w(u_f)=1\ \text{for all}\ w\in T\}
```

for a finite set $`T`$ of finite places, and put $`K=U_\varnothing=\{u\in U:u_f\in\widehat{\mathcal O}_E\}`$. Note that $`U_T\subseteq K`$ for every $`T`$.

**Standing facts.**

(F1) The map $`y\mapsto\bar y`$ on $`\mathbb A_{E,f}`$ is the map induced by the field automorphism $`c`$. It is a ring automorphism, it is its own inverse, and it sends $`j_f(x)`$ to $`j_f(\bar x)`$. Its $`w`$-component is the image of the $`\bar w`$-component under the isomorphism $`E_{\bar w}\to E_w`$ induced by $`c`$, and this isomorphism maps $`\mathcal O_{\bar w}`$ onto $`\mathcal O_w`$. Hence the map preserves $`\widehat{\mathcal O}_E`$ and $`\widehat{\mathcal O}_E^\times`$.

(F2) For every $`a\in E`$ and $`v\in V`$ we have $`\Phi_v(\bar a)=\overline{\Phi_v(a)}`$, and hence $`\iota(a)^*=\iota(\bar a)`$. *Proof.* Put $`\sigma=\Phi_v`$ and $`\tau=\sigma|_{E^+}`$. Then $`\tau(E^+)\subseteq\mathbb R`$ because $`E^+`$ is totally real. Since $`[E:E^+]=2`$, at most two ring homomorphisms $`E\to\mathbb C`$ extend $`\tau`$. The maps $`\sigma`$ and $`\sigma\circ c`$ both extend $`\tau`$, and they are distinct because $`c\ne\mathrm{id}`$ and $`\sigma`$ is injective. So they are the only two extensions. The map $`\overline{\quad}\circ\sigma`$ also extends $`\tau`$, because $`\tau`$ is real-valued. It differs from $`\sigma`$ because $`E`$ is totally complex, so $`\sigma(E)\not\subseteq\mathbb R`$. Hence $`\overline{\quad}\circ\sigma=\sigma\circ c`$. With (F1) this gives $`\iota(a)^*=\iota(\bar a)`$.

(F3) Let $`u\in K`$. Then $`\bar u_f\in\widehat{\mathcal O}_E`$ by (F1), and $`u_f\bar u_f=1`$. So $`u_f\in\widehat{\mathcal O}_E^\times`$, and $`\mathrm{red}_w(u_f)\in k_w^\times`$ for every $`w`$, with inverse $`\mathrm{red}_w(\bar u_f)`$ since $`\mathrm{red}_w`$ is a ring homomorphism. Also $`\overline{u_v}u_v=1`$, so $`|u_v|=1`$ and $`u_v\ne0`$ for every $`v\in V`$; this holds for every $`u\in U`$.

(F4) Each $`k_w`$ is finite. *Proof.* Pick $`0\ne\alpha\in\mathfrak p_w`$. By the [norm of a principal ideal](../library/neukirch_algebraic_number_theory/assets/lib_norm_of_principal_ideal.md), $`\mathcal O_E/\alpha\mathcal O_E`$ is finite of order $`|N_{E/\mathbb Q}(\alpha)|`$, so its quotient $`\mathcal O_E/\mathfrak p_w`$ is finite. The map $`\mathcal O_E/\mathfrak p_w\to k_w`$ is surjective, because $`\mathcal O_E`$ is dense in its $`\mathfrak p_w`$-adic completion $`\mathcal O_w`$ and $`\mathfrak p_w\mathcal O_w`$ is open.

(F5) Let $`\psi\colon k\to\mathbb C`$ be a multiplicative character of a field. For $`a\in k^\times`$ we have $`\psi(a)\psi(a^{-1})=\psi(1)=1`$. So $`\psi`$ maps $`k^\times`$ into $`\mathbb C^\times`$, and its restriction is a homomorphism $`k^\times\to\mathbb C^\times`$. In particular the trivial character $`1`$ takes the value $`1`$ on $`k^\times`$.

(T) Topology. $`\mathbb C^V`$ carries the product topology. $`\mathbb A_{E,f}`$ is a topological ring, and by the definition of the restricted product topology $`\widehat{\mathcal O}_E=\prod_w\mathcal O_w`$ is an open subring of $`\mathbb A_{E,f}`$ that carries the product topology. So $`\mathbb A_E`$ is a topological ring and $`U`$ carries the subspace topology. Characters in $`\widehat{[U(1)]}`$ are continuous for this topology.

**Claim 1 (subgroups; $`U_T`$ is open).** $`U_E`$ and every $`U_T`$ are subgroups of $`U`$, and $`U_T`$ is open in $`U`$.

*Proof.* $`\iota(E)`$ is a subring, and for $`u=\iota(x)\in U_E`$ we have $`u^{-1}=u^*=\iota(\bar x)\in\iota(E)`$ by (F2). So $`U_E`$ is a subgroup. Clearly $`1\in U_T`$. Let $`u,u'\in U_T`$. Then $`(uu'^{-1})_f=u_f\bar u'_f\in\widehat{\mathcal O}_E`$ by (F1). For $`w\in T`$, using (F3) for $`u'`$,

```math
\mathrm{red}_w(u_f\bar u'_f)=\mathrm{red}_w(u_f)\mathrm{red}_w(u'_f)^{-1}=1\cdot1=1 .
```

So $`uu'^{-1}\in U_T`$.

For openness, $`\mathrm{red}_w(y)=1`$ means $`y_w\in1+\mathfrak p_w\mathcal O_w`$, which is an open subset of $`\mathcal O_w`$. The set $`O_T=\{y\in\widehat{\mathcal O}_E:y_w\in1+\mathfrak p_w\mathcal O_w\ \forall w\in T\}`$ is a finite intersection of preimages of open sets under coordinate projections. By (T) it is open in $`\widehat{\mathcal O}_E`$, hence open in $`\mathbb A_{E,f}`$. Therefore $`U_T=U\cap(\mathbb C^V\times O_T)`$ is open in $`U`$. $`\square`$

**Claim 2 (the class group of $`U(1)`$ of tame level $`T`$ is finite).** For every finite set $`T`$ of finite places, $`G_T=U/U_EU_T`$ is finite.

*Proof.* $`U_EU_T`$ is a subgroup because $`U`$ is commutative. Define $`\delta\colon\mathbb A_{E,f}^\times\to\mathbb A_E`$ by $`\delta(y)=(1,y\bar y^{-1})`$. By (F1), $`\overline{y\bar y^{-1}}=\bar yy^{-1}`$, so $`\delta(y)^*\delta(y)=1`$ and $`\delta(y)\in U`$. Moreover $`\delta`$ is a homomorphism. Let $`\varphi\colon\mathbb A_{E,f}^\times\to G_T`$ be $`\delta`$ followed by the quotient map.

*(a) $`\varphi`$ is surjective.* Let $`u\in U`$. Then $`u_f\bar u_f=1`$. Apply [Hilbert's Theorem 90 for finite ideles](grh_hilbert90_finite_idele.md) with base field $`\mathbb Q`$, $`L=E`$ and $`\sigma=c`$, which has order $`2`$. The induced map on finite adeles is $`y\mapsto\bar y`$, and the hypothesis $`\prod_{i=0}^{1}\sigma^i_{\mathbb A_f}(u_f)=u_f\bar u_f=1`$ holds. So there is $`y\in\mathbb A_{E,f}^\times`$ with $`u_f\bar y=y`$, that is, $`u_f=y\bar y^{-1}`$. Hence $`u=(u_\infty,1)\cdot\delta(y)`$. The factor $`(u_\infty,1)`$ lies in $`U`$ by (F3), and it lies in $`U_T`$ because its finite part $`1`$ is integral with all reductions $`1`$. So the class of $`u`$ is $`\varphi(y)`$.

*(b) $`E^\times\subseteq\ker\varphi`$.* Let $`x\in E^\times`$, embedded diagonally, and put $`a=x/\bar x`$. Then $`a\bar a=1`$, so $`\iota(a)^*\iota(a)=\iota(\bar aa)=1`$ by (F2), and $`\iota(a)\in U_E`$. By (F1), $`\delta(x)`$ and $`\iota(a)`$ have the same finite part $`j_f(a)`$. So $`\delta(x)\iota(a)^{-1}`$ has finite part $`1`$ and lies in $`U_T`$. Hence $`\delta(x)\in U_EU_T`$.

*(c) A subgroup $`H`$ of finite index in $`\widehat{\mathcal O}_E^\times`$ lies in $`\ker\varphi`$.* The homomorphism $`\rho\colon\widehat{\mathcal O}_E^\times\to\prod_{w\in T}k_w^\times`$, $`y\mapsto(\mathrm{red}_w(y))_{w\in T}`$, has finite target by (F4). So $`V_1=\ker\rho`$ has finite index. Put $`V_2=\{y\in\widehat{\mathcal O}_E^\times:\bar y\in V_1\}`$. Conjugation is an automorphism of $`\widehat{\mathcal O}_E^\times`$ by (F1), and it maps $`V_2`$ onto $`V_1`$, so $`V_2`$ has the same finite index. Then $`H=V_1\cap V_2`$ has finite index, because $`\widehat{\mathcal O}_E^\times/H`$ embeds into $`\widehat{\mathcal O}_E^\times/V_1\times\widehat{\mathcal O}_E^\times/V_2`$. Let $`y\in H`$. Then $`y\bar y^{-1}\in\widehat{\mathcal O}_E`$, and for $`w\in T`$ we have $`\mathrm{red}_w(y\bar y^{-1})=\mathrm{red}_w(y)\mathrm{red}_w(\bar y)^{-1}=1`$. So $`\delta(y)\in U_T`$.

*(d) Counting.* View $`y\in\mathbb A_{E,f}^\times`$ as the idele $`(1,y)`$; since $`E`$ is totally complex, $`I_E=(\mathbb C^\times)^V\times\mathbb A_{E,f}^\times`$. By [ideles and the ideal class group](../library/neukirch_algebraic_number_theory/assets/lib_ideles_to_ideal_class_group.md), whose map depends only on finite components, $`y\mapsto`$ (class of $`\prod_{\mathfrak p}\mathfrak p^{v_{\mathfrak p}(y_{\mathfrak p})}`$) is a surjection $`\mathbb A_{E,f}^\times\to\mathrm{Cl}_E`$. Its kernel is $`\{y:(1,y)\in I_E^{S_\infty}E^\times\}=E^\times\widehat{\mathcal O}_E^\times`$. Indeed, $`(1,y)=\beta x`$ with $`\beta\in I_E^{S_\infty}`$ and $`x\in E^\times`$ gives $`y=\beta_fx`$ with $`\beta_f\in\widehat{\mathcal O}_E^\times`$. Conversely, $`y=\beta_fx`$ gives $`(1,y)=(x_\infty^{-1},\beta_f)\cdot x`$. By [finiteness of the class group](../library/neukirch_algebraic_number_theory/assets/lib_class_group_finite_prime_to_ideal.md), $`h_E=|\mathrm{Cl}_E|<\infty`$. The map $`\widehat{\mathcal O}_E^\times\to E^\times\widehat{\mathcal O}_E^\times/E^\times H`$ is surjective and kills $`H`$. Hence

```math
[\mathbb A_{E,f}^\times:E^\times H]=[\mathbb A_{E,f}^\times:E^\times\widehat{\mathcal O}_E^\times]\,[E^\times\widehat{\mathcal O}_E^\times:E^\times H]\le h_E\,[\widehat{\mathcal O}_E^\times:H]<\infty .
```

By (b) and (c), $`E^\times H\subseteq\ker\varphi`$. Since $`\varphi`$ is surjective by (a), $`|G_T|\le[\mathbb A_{E,f}^\times:E^\times H]<\infty`$. $`\square`$

**Claim 3 (the prescribed character on integral elements).** For $`x\in K`$ put

```math
\theta(x)=\left(\prod_{v\in V}x_v^{e(v)}\right)\prod_{w\in S}\psi_w\bigl(\mathrm{red}_w(x_f)\bigr).
```

Then $`\theta\colon K\to\mathbb C^\times`$ is a group homomorphism, and $`\theta(x)=1`$ for every $`x\in K\cap U_E`$.

*Proof.* By (F3) and (F5), every factor is a nonzero complex number, so $`\theta(x)\in\mathbb C^\times`$. For $`x,y\in K`$ we have $`(xy)_v=x_vy_v`$ and $`(x_vy_v)^{n}=x_v^ny_v^n`$ for $`n\in\mathbb Z`$, since the factors are nonzero. Also $`\mathrm{red}_w((xy)_f)=\mathrm{red}_w(x_f)\mathrm{red}_w(y_f)`$, because $`\mathrm{red}_w`$ is a ring homomorphism, and $`\psi_w`$ is multiplicative. So $`\theta(xy)=\theta(x)\theta(y)`$, and $`\theta(1)=1`$.

Let $`x\in K\cap U_E`$, say $`x=\iota(u)`$ with $`u\in E`$. By (F2), $`\iota(u\bar u)=\iota(u)\iota(u)^*=xx^*=1=\iota(1)`$. Now $`\iota`$ is injective, being a ring homomorphism out of a field into a nonzero ring. So $`u\bar u=\bar uu=1`$. Moreover $`j_f(u)=x_f\in\widehat{\mathcal O}_E`$, since $`x\in K`$. Also $`x_v=\Phi_v(u)`$. So $`\theta(x)`$ is exactly the left side of hypothesis 2 for this $`u`$, and $`\theta(x)=1`$. $`\square`$

**Claim 4 (extension).** There is a homomorphism $`\tilde\chi\colon U\to\mathbb C^\times`$ with $`\tilde\chi(u)=1`$ for $`u\in U_E`$ and $`\tilde\chi|_K=\theta`$.

*Proof.* Let $`\pi\colon U\to U/U_E`$ be the quotient map and let $`B=\pi(K)`$. Define $`\bar\theta\colon B\to\mathbb C^\times`$ by $`\bar\theta(\pi(x))=\theta(x)`$ for $`x\in K`$. This is well defined: if $`x,x'\in K`$ and $`\pi(x)=\pi(x')`$, then $`x'^{-1}x\in K\cap U_E`$, so $`\theta(x)\theta(x')^{-1}=\theta(x'^{-1}x)=1`$ by Claim 3. It is a homomorphism because $`\theta`$ and $`\pi`$ are. The group $`\mathbb C^\times`$ is abelian and divisible: for $`z\in\mathbb C^\times`$ and $`n\ge1`$, write $`z=re^{it}`$ with $`r>0`$; then $`r^{1/n}e^{it/n}`$ is an $`n`$-th root of $`z`$ in $`\mathbb C^\times`$. By [divisible abelian groups are injective](../library/lang_algebra/assets/lib_divisible_group_injective.md), applied to $`B\le U/U_E`$ in multiplicative notation, $`\bar\theta`$ extends to a homomorphism $`\Theta\colon U/U_E\to\mathbb C^\times`$. Put $`\tilde\chi=\Theta\circ\pi`$. Then $`\tilde\chi`$ is trivial on $`U_E=\ker\pi`$, and $`\tilde\chi(x)=\bar\theta(\pi(x))=\theta(x)`$ for $`x\in K`$. $`\square`$

**Claim 5 (value formula).** Let $`u\in U`$ with $`u_f\in\widehat{\mathcal O}_E`$. Then the set $`M_u=\{w:\psi_w(\mathrm{red}_w(u_f))\ne1\}`$ is contained in $`S`$, and

```math
\tilde\chi(u)=\left(\prod_{v\in V}u_v^{e(v)}\right)\prod_{w\in S}\psi_w\bigl(\mathrm{red}_w(u_f)\bigr)=\left(\prod_{v\in V}u_v^{e(v)}\right)\prod_{w}^{\mathrm{fin}}\psi_w\bigl(\mathrm{red}_w(u_f)\bigr).
```

*Proof.* Here $`u\in K`$, so the first equality is $`\tilde\chi(u)=\theta(u)`$ from Claim 4. If $`w\notin S`$, then $`\psi_w=1`$ by hypothesis 1 and $`\mathrm{red}_w(u_f)\in k_w^\times`$ by (F3), so $`\psi_w(\mathrm{red}_w(u_f))=1`$ by (F5). Hence $`M_u\subseteq S`$ is finite, and $`\prod^{\mathrm{fin}}_w`$ is the product over $`M_u`$. This equals the product over $`S`$, because the factors indexed by $`S\setminus M_u`$ are $`1`$. $`\square`$

**Claim 6 ($`\tilde\chi`$ is circle-valued).** $`|\tilde\chi(u)|=1`$ for every $`u\in U`$.

*Proof.* The map $`u\mapsto|\tilde\chi(u)|`$ is a homomorphism $`U\to\mathbb R_{>0}`$. It is trivial on $`U_E`$ by Claim 4. It is trivial on $`U_S`$: for $`u\in U_S`$ we have $`u_f\in\widehat{\mathcal O}_E`$ and $`\mathrm{red}_w(u_f)=1`$ for $`w\in S`$, so Claim 5 and $`\psi_w(1)=1`$ give $`\tilde\chi(u)=\prod_vu_v^{e(v)}`$, of modulus $`\prod_v|u_v|^{e(v)}=1`$ by (F3). Hence it factors through $`G_S=U/U_EU_S`$, which is finite by Claim 2; let $`N=|G_S|`$. For $`u\in U`$ the class of $`u^N`$ in $`G_S`$ is trivial by Lagrange's theorem, so $`|\tilde\chi(u)|^N=1`$. Since $`|\tilde\chi(u)|`$ is a positive real number, $`|\tilde\chi(u)|=1`$. $`\square`$

**Claim 7 ($`\tilde\chi`$ is continuous).** $`\tilde\chi\colon U\to\mathbb C`$ is continuous.

*Proof.* Let $`g(u)=\prod_{v\in V}u_v^{e(v)}`$ for $`u\in U`$. Each map $`u\mapsto u_v`$ is continuous with values in $`\mathbb C^\times`$ by (F3), and $`z\mapsto z^n`$ is continuous on $`\mathbb C^\times`$ for $`n\in\mathbb Z`$. So $`g`$ is continuous on $`U`$. By Claim 6's computation, $`\tilde\chi=g`$ on $`U_S`$, which is an open neighbourhood of $`1`$ in $`U`$ by Claim 1. Hence $`\tilde\chi`$ is continuous at $`1`$. Now let $`u_0\in U`$. The map $`\lambda(u)=u_0^{-1}u`$ is the restriction of multiplication by the fixed adele $`u_0^*`$, which is continuous on the topological ring $`\mathbb A_E`$. It maps $`U`$ into $`U`$ and sends $`u_0`$ to $`1`$. Since $`\tilde\chi(u)=\tilde\chi(u_0)\,\tilde\chi(\lambda(u))`$, the map $`\tilde\chi`$ is continuous at $`u_0`$. $`\square`$

**Conclusion.** By Claim 6, $`\tilde\chi`$ takes values in the unit circle $`\mathbb S^1`$. Let $`\mu\colon U\to\mathbb S^1`$ be $`\tilde\chi`$ with this codomain. It is multiplicative with $`\mu(1)=1`$. It is continuous by Claim 7, since $`\mathbb S^1`$ carries the subspace topology of $`\mathbb C`$. It equals $`1`$ on every $`u\in U`$ that lies in $`\iota(E)`$, by Claim 4. So $`\mu\in\widehat{[U(1)]}`$. Now check that $`\mu`$ has weight $`e`$ with tame residue characters $`\psi`$. First, $`\{w:\psi_w\ne1\}\subseteq S`$ by hypothesis 1, so it is finite. Second, for every $`u\in U`$ with $`u_f\in\widehat{\mathcal O}_E`$, Claim 5 gives

```math
\mu(u)=\left(\prod_{v\in V}u_v^{e(v)}\right)\prod_w^{\mathrm{fin}}\psi_w\bigl(\mathrm{red}_w(u_f)\bigr).
```

This is the required formula. $`\blacksquare`$

## Formalization

```lean
lemma exists_hasWeight_of_prod_eq_one (hS : ∀ w ∉ S, ψ w = 1) (h : ∀ (u : unitary E) a,
  (∏ v, Φ v ↑u ^ e v) * ∏ w ∈ S, ψ w (reduceAt w ⟨u, a⟩) = 1) : ∃ μ, HasWeight μ e ψ :=
```
