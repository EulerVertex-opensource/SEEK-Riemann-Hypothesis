---
type: lemma
title: "A datum has only finitely many pairs"
status: draft
source:
  kind: note
depends_on: [grh_hilbert90_finite_idele, lib_norm_of_principal_ideal, lib_ideles_to_ideal_class_group, lib_class_group_finite_prime_to_ideal]
uses_definitions: [grh_parameters_2, grh_data_2, grh_data_pair, grh_aut_char, grh_has_weight, grh_is_chosen, grh_pi_g_bar, grh_data_e, grh_data_phi, grh_data_b, grh_data_t, grh_to_adele_2, grh_cm_type_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.finite_pair"
  module: "New.Exchange.LValueRatio"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/LValueRatio.lean"
  lines: "13-17"
---

## Statement

Fix [admissible parameters](../definitions/grh_parameters_2.md) $`P`$ and [admissible data](../definitions/grh_data_2.md) $`D`$ for $`P`$. The set $`\mathrm{Pair}`$ of [automorphic character and index pairs](../definitions/grh_data_pair.md) of $`D`$ is finite.

## Proof

We show that $`\mathrm{Pair}`$ injects into a product of three finite sets.

**Notation.** Let $`E`$ be the [CM field](../definitions/grh_data_e.md) of $`D`$, $`\mathcal O_E`$ its ring of integers and $`\Phi=V_E^\infty`$ its set of [infinite places](../definitions/grh_data_phi.md). Let $`b>0`$ be the [scale](../definitions/grh_data_b.md) and $`t`$ the [index bound](../definitions/grh_data_t.md). Write $`x\mapsto\bar x`$ for complex conjugation of $`E`$. It is a field automorphism of order exactly $`2`$, since $`E\supseteq\mathbb Q(i\sqrt d)`$ is totally imaginary.

For a finite place $`w`$, let $`\mathfrak p_w\subseteq\mathcal O_E`$ be its prime, $`\mathcal O_w`$ the integers of $`E_w`$ and $`k_w`$ the residue field. Let $`\mathbb A_E=\mathbb C^{\Phi}\times\mathbb A_{E,f}`$ and let $`\widehat{\mathcal O}_E=\prod_w\mathcal O_w\subseteq\mathbb A_{E,f}`$. For $`a\in\widehat{\mathcal O}_E`$, $`\mathrm{red}_w(a)\in k_w`$ is the residue class of its $`w`$-component, so $`\mathrm{red}_w\colon\widehat{\mathcal O}_E\to k_w`$ is a ring homomorphism. Let $`U=U(1)(\mathbb A_E)=\{u:u^*u=1\}`$ be the commutative group of norm-one adeles ($`\mathbb A_E`$ is commutative), and let $`\iota\colon E\to\mathbb A_E`$ be the [diagonal map](../definitions/grh_to_adele_2.md).

Put $`U_E=U\cap\iota(E)`$. For a finite set $`S`$ of finite places, put

```math
U_S=\{u\in U:\ u_f\in\widehat{\mathcal O}_E\text{ and }\mathrm{red}_w(u_f)=1\text{ for all }w\in S\},
```

a subgroup of $`U`$; the archimedean component is unrestricted. An element $`\nu`$ of $`\widehat{[U(1)]}`$ [↗](../definitions/grh_aut_char.md) is trivial on $`U_E`$ by definition.

A family $`\psi=(\psi_w)_w`$ of multiplicative characters $`\psi_w\colon k_w\to\mathbb C`$ is multiplied pointwise: $`(\psi\psi')_w(x)=\psi_w(x)\psi'_w(x)`$. The inverse is $`\psi_w^{-1}(x)=\psi_w(x)^{-1}`$ for $`x\ne0`$, with $`\psi^{-1}_w(0)=0`$. A multiplicative character vanishes at the nonunit $`0`$ and takes nonzero values on $`k_w^\times`$. Hence these families form an abelian group whose identity is the trivial family $`1`$ (value $`1`$ on $`k_w^\times`$ and $`0`$ at $`0`$), and $`\psi_w^{-1}\ne1`$ exactly when $`\psi_w\ne1`$. Characters in $`\widehat{[U(1)]}`$ form a group under pointwise multiplication. "Weight $`e`$ with tame part $`\psi`$" is meant in the sense of the [definition of weight and tame part](../definitions/grh_has_weight.md).

**Standing facts.**

(F1) On $`\mathbb A_E`$ the star acts on $`\mathbb C^\Phi`$ by complex conjugation in each coordinate. On $`\mathbb A_{E,f}`$ it is the map induced by the automorphism $`x\mapsto\bar x`$ of $`E`$. That map is a ring automorphism of $`\mathbb A_{E,f}`$, it is its own inverse, and it sends the diagonal image of $`x\in E`$ to the diagonal image of $`\bar x`$. It carries the $`w`$-component isomorphically onto the $`\bar w`$-component and maps $`\mathcal O_w`$ onto $`\mathcal O_{\bar w}`$. Hence it maps $`\widehat{\mathcal O}_E`$ and $`\widehat{\mathcal O}_E^\times`$ onto themselves.

(F2) Because $`E`$ is a CM field, $`\Phi_v(\bar a)=\overline{\Phi_v(a)}`$ for every $`a\in E`$ and every $`v\in\Phi`$. With (F1) this gives $`\iota(a)^*=\iota(\bar a)`$.

(F3) Let $`u\in U`$ with $`u_f\in\widehat{\mathcal O}_E`$. Then $`\bar u_f\in\widehat{\mathcal O}_E`$ by (F1), and $`u_f\bar u_f=1`$. So $`u_f\in\widehat{\mathcal O}_E^\times`$, and $`\mathrm{red}_w(u_f)\in k_w^\times`$ for every $`w`$. Also $`|u_v|=1`$ for every $`v\in\Phi`$, because $`\bar u_vu_v=1`$.

(F4) Let $`0\ne\alpha\in\mathcal O_E`$. By the [norm of a principal ideal](../library/neukirch_algebraic_number_theory/assets/lib_norm_of_principal_ideal.md), $`\mathcal O_E/\alpha\mathcal O_E`$ is finite, of order $`|N_{E/\mathbb Q}(\alpha)|`$. The ideals of $`\mathcal O_E`$ that contain $`\alpha`$ correspond injectively to ideals of this finite ring. So only finitely many prime ideals contain $`\alpha`$.

Every nonzero prime $`\mathfrak p_w`$ contains some nonzero $`\alpha`$, so $`\mathcal O_E/\mathfrak p_w`$ is a quotient of $`\mathcal O_E/\alpha\mathcal O_E`$ and is finite. The map $`\mathcal O_E/\mathfrak p_w\to k_w`$ is surjective, since $`\mathcal O_E`$ is dense in its $`\mathfrak p_w`$-adic completion $`\mathcal O_w`$ and the maximal ideal of $`\mathcal O_w`$ is open. Hence each $`k_w`$ is a finite field.

(F5) Let $`k`$ be a finite field with $`q`$ elements. Every multiplicative character $`\chi\colon k\to\mathbb C`$ satisfies $`\chi(0)=0`$ and $`\chi(x)^{q-1}=\chi(x^{q-1})=1`$ for $`x\in k^\times`$. So $`\chi`$ is determined by a map $`k^\times\to\mu_{q-1}`$, and there are at most $`(q-1)^{q-1}`$ of them.

**Claim 1 (the chosen places form a finite set).** Let $`S`$ be the set of [chosen](../definitions/grh_is_chosen.md) finite places. Then $`S`$ is finite.

*Proof.* In $`\mathcal O_K`$ we have $`\pi_G\overline{\pi_G}=g(0)g(1)`$, and $`g(0)`$ and $`g(1)`$ are primes, so $`g(0)g(1)\neq0`$. Hence $`\pi_G\neq0`$. The map $`\jmath\colon\mathcal O_K\to\mathcal O_E`$ is injective (it comes from the field extension $`K\subseteq E`$), and conjugation is injective. So the [element](../definitions/grh_pi_g_bar.md) $`\overline{\pi_G}=\overline{\jmath(\pi_G)}`$ is nonzero. A place $`w`$ is chosen exactly when $`\overline{\pi_G}\in\mathfrak p_w`$, and by (F4) only finitely many primes contain this element. $`\square`$

**Claim 2 (weights add under products and inverses).** Let $`\mu,\mu'\in\widehat{[U(1)]}`$, where $`\mu`$ has weight $`e`$ with tame part $`\psi`$ and $`\mu'`$ has weight $`e'`$ with tame part $`\psi'`$. Then:

1. $`\mu\mu'`$ has weight $`e+e'`$ with tame part $`\psi\psi'`$;
2. $`\mu^{-1}`$ has weight $`-e`$ with tame part $`\psi^{-1}`$.

*Proof.* We first check the finiteness conditions. If $`(\psi\psi')_w\ne1`$ then $`\psi_w\ne1`$ or $`\psi'_w\ne1`$. So $`\{w:(\psi\psi')_w\neq1\}`$ lies in the union of two finite sets and is finite. Also $`\{w:\psi^{-1}_w\ne1\}=\{w:\psi_w\ne1\}`$.

Let $`F`$ be a finite set of finite places outside which $`\psi_w=\psi'_w=1`$. Let $`u\in U`$ with $`u_f\in\widehat{\mathcal O}_E`$, and put $`x_w=\mathrm{red}_w(u_f)`$. By (F3), $`x_w\ne0`$. So for $`w\notin F`$ the factors $`\psi_w(x_w)`$, $`\psi'_w(x_w)`$, $`(\psi\psi')_w(x_w)`$ and $`\psi^{-1}_w(x_w)`$ all equal $`1`$. The set of indices where any of these factors differs from $`1`$ therefore lies in $`F`$, and each restricted product equals the ordinary product over $`F`$. For example, $`\prod^{\mathrm f}_w\psi_w(x_w)=\prod_{w\in F}\psi_w(x_w)`$.

By (F3), $`u_v\ne0`$, so $`u_v^{e(v)}u_v^{e'(v)}=u_v^{e(v)+e'(v)}`$ and $`(u_v^{e(v)})^{-1}=u_v^{-e(v)}`$. Hence

```math
(\mu\mu')(u)=\mu(u)\mu'(u)=\prod_{v}u_v^{e(v)+e'(v)}\prod_{w\in F}\psi_w(x_w)\psi'_w(x_w)=\prod_v u_v^{(e+e')(v)}\prod^{\mathrm f}_w(\psi\psi')_w(x_w).
```

Similarly,

```math
\mu^{-1}(u)=\mu(u)^{-1}=\prod_v u_v^{-e(v)}\prod_{w\in F}\psi_w(x_w)^{-1}=\prod_v u_v^{-e(v)}\prod^{\mathrm f}_w\psi^{-1}_w(x_w).
```

Here $`\psi_w(x_w)\ne0`$ because $`x_w\in k_w^\times`$. $`\square`$

**Claim 3 (the class group of $`U(1)`$ of tame level $`S`$ is finite).** Let $`S`$ be any finite set of finite places. Then the group $`G_S=U/U_EU_S`$ is finite.

*Proof.* Define $`\delta\colon\mathbb A_{E,f}^\times\to\mathbb A_E`$ by $`\delta(y)=(1,\,y\bar y^{-1})`$, with archimedean component $`1`$. By (F1), $`\overline{y\bar y^{-1}}=\bar y y^{-1}`$, so $`\delta(y)^*\delta(y)=1`$ and $`\delta(y)\in U`$. Since $`\mathbb A_{E,f}`$ is commutative, $`\delta`$ is a homomorphism. Let $`\varphi\colon\mathbb A_{E,f}^\times\to G_S`$ be $`\delta`$ followed by the quotient map.

*(a) $`\varphi`$ is surjective.* Let $`u\in U`$. Then $`u_f\bar u_f=1`$. Apply [Hilbert's Theorem 90 for finite ideles](../assets/grh_hilbert90_finite_idele.md) with $`K=\mathbb Q`$, $`L=E`$ and $`\sigma`$ the complex conjugation, which has order $`n=2`$. The hypothesis $`\prod_{i=0}^{1}\sigma^i_{\mathbb A_f}(u_f)=u_f\bar u_f=1`$ holds. It gives $`y\in\mathbb A_{E,f}^\times`$ with $`u_f\bar y=y`$, that is, $`u_f=y\bar y^{-1}`$.

Then $`u=(u_\infty,1)\cdot\delta(y)`$. The factor $`(u_\infty,1)`$ lies in $`U`$, because $`|u_v|=1`$ by (F3). It lies in $`U_S`$, because its finite part $`1`$ is integral and reduces to $`1`$ everywhere. Hence the class of $`u`$ equals $`\varphi(y)`$.

*(b) $`E^\times\subseteq\ker\varphi`$.* Let $`x\in E^\times`$, embedded diagonally in $`\mathbb A_{E,f}^\times`$, and put $`a=x/\bar x\in E`$. Then $`a\bar a=1`$, so by (F2), $`\iota(a)^*\iota(a)=\iota(\bar aa)=1`$. Hence $`\iota(a)\in U\cap\iota(E)=U_E`$. By (F1), $`\delta(x)`$ and $`\iota(a)`$ have the same finite part, the diagonal image of $`x\bar x^{-1}=a`$. So $`\delta(x)\iota(a)^{-1}\in U`$ has finite part $`1`$ and lies in $`U_S`$. Thus $`\delta(x)\in U_EU_S`$.

*(c) A subgroup of finite index of $`\widehat{\mathcal O}_E^\times`$ lies in $`\ker\varphi`$.* The map $`\rho\colon\widehat{\mathcal O}_E^\times\to\prod_{w\in S}k_w^\times`$, $`y\mapsto(\mathrm{red}_w(y))_{w\in S}`$, is a homomorphism into a finite group by (F4). So $`V_1=\ker\rho`$ has index at most $`\prod_{w\in S}|k_w^\times|`$. Let $`V_2=\{y\in\widehat{\mathcal O}_E^\times:\bar y\in V_1\}`$. By (F1), conjugation is an automorphism of $`\widehat{\mathcal O}_E^\times`$ mapping $`V_2`$ onto $`V_1`$, so $`[\widehat{\mathcal O}_E^\times:V_2]=[\widehat{\mathcal O}_E^\times:V_1]`$. Put $`V=V_1\cap V_2`$. Then $`\widehat{\mathcal O}_E^\times/V`$ embeds into $`\widehat{\mathcal O}_E^\times/V_1\times\widehat{\mathcal O}_E^\times/V_2`$, so $`V`$ has finite index.

Let $`y\in V`$. Then $`\bar y^{-1}\in\widehat{\mathcal O}_E^\times`$, so $`y\bar y^{-1}\in\widehat{\mathcal O}_E`$. For $`w\in S`$,

```math
\mathrm{red}_w(y\bar y^{-1})=\mathrm{red}_w(y)\mathrm{red}_w(\bar y)^{-1}=1\cdot1=1.
```

Hence $`\delta(y)\in U_S`$ and $`y\in\ker\varphi`$.

*(d) Counting.* First, $`\mathbb A_{E,f}^\times/E^\times\widehat{\mathcal O}_E^\times\cong\mathrm{Cl}_E`$. To see this, view $`y\in\mathbb A_{E,f}^\times`$ as the idele $`(1,y)`$. The homomorphism of [ideles and the ideal class group](../library/neukirch_algebraic_number_theory/assets/lib_ideles_to_ideal_class_group.md) depends only on finite components. So $`y\mapsto`$ (class of $`\prod_{\mathfrak p}\mathfrak p^{v_{\mathfrak p}(y_{\mathfrak p})}`$) is a surjection $`\mathbb A_{E,f}^\times\to\mathrm{Cl}_E`$. Its kernel is the set of $`y`$ with $`(1,y)\in I_E^{S_\infty}E^\times`$, and this is $`E^\times\widehat{\mathcal O}_E^\times`$. Indeed, $`(1,y)=\beta x`$ with $`\beta\in I_E^{S_\infty}`$ and $`x\in E^\times`$ gives $`y=\beta_fx`$ with $`\beta_f\in\widehat{\mathcal O}_E^\times`$. Conversely, $`y=\beta_fx`$ with $`\beta_f\in\widehat{\mathcal O}_E^\times`$ gives $`(1,y)=(x_\infty^{-1},\beta_f)\cdot x`$ with $`(x_\infty^{-1},\beta_f)\in I_E^{S_\infty}`$. The class group is finite by [finiteness of the class group](../library/neukirch_algebraic_number_theory/assets/lib_class_group_finite_prime_to_ideal.md); write $`h_E`$ for its order.

Second, $`\widehat{\mathcal O}_E^\times\to E^\times\widehat{\mathcal O}_E^\times/E^\times V`$ is surjective and kills $`V`$. So $`[E^\times\widehat{\mathcal O}_E^\times:E^\times V]\le[\widehat{\mathcal O}_E^\times:V]`$. Therefore

```math
[\mathbb A_{E,f}^\times:E^\times V]\le h_E\,[\widehat{\mathcal O}_E^\times:V]<\infty.
```

By (b) and (c), $`E^\times V\subseteq\ker\varphi`$. By (a), $`\varphi`$ is surjective, so $`|G_S|\le[\mathbb A_{E,f}^\times:E^\times V]<\infty`$. $`\square`$

**Claim 4 (finitely many tame characters of weight $`0`$).** Let $`S`$ be a finite set of finite places. Let $`T_S`$ be the set of pairs $`(\mu,\psi)`$ with $`\mu\in\widehat{[U(1)]}`$ of weight $`0`$ with tame part $`\psi`$ and $`\psi_w=1`$ for all $`w\notin S`$. Then $`T_S`$ is finite.

*Proof.* Let $`(\mu,\psi)\in T_S`$. Then $`\mu`$ is trivial on $`U_E`$. It is also trivial on $`U_S`$. Indeed, let $`u\in U_S`$ and $`x_w=\mathrm{red}_w(u_f)`$. For $`w\in S`$, $`x_w=1`$ and $`\psi_w(1)=1`$. For $`w\notin S`$, $`\psi_w=1`$ and $`x_w\neq0`$ by (F3), so $`\psi_w(x_w)=1`$. Every factor of the restricted product is $`1`$, so the product is $`1`$. With $`u_v^0=1`$, the weight formula gives $`\mu(u)=1`$.

Hence $`\mu=\bar\mu\circ\pi`$ for a unique homomorphism $`\bar\mu\colon G_S\to\mathbb S^1`$, where $`\pi\colon U\to G_S`$ is the quotient map. By Claim 3, $`N=|G_S|`$ is finite. Then $`\bar\mu(g)^N=\bar\mu(g^N)=1`$, so $`\bar\mu`$ is a map from $`G_S`$ to the $`N`$-th roots of unity. There are at most $`N^N`$ such maps.

For $`w\in S`$, $`\psi_w`$ is a multiplicative character of the finite field $`k_w`$ (by (F4)), and by (F5) there are finitely many choices. Since $`S`$ is finite, the target of

```math
(\mu,\psi)\longmapsto\bigl(\bar\mu,(\psi_w)_{w\in S}\bigr)
```

is finite. The map is injective: $`\bar\mu`$ determines $`\mu=\bar\mu\circ\pi`$, and $`\psi`$ is determined by $`(\psi_w)_{w\in S}`$, since $`\psi_w=1`$ for $`w\notin S`$. $`\square`$

**Main argument.** Let $`S`$ be the finite set of chosen places (Claim 1) and $`T_S`$ the finite set of Claim 4. Let $`C`$ be the set of functions $`c\colon\Phi\to\mathbb N`$ with $`c(v)\le\lfloor4b\rfloor`$ for all $`v`$. It is finite because $`\Phi`$ is finite. Write a pair as $`p=(\nu,c,\psi,z)`$, following the [definition of a pair](../definitions/grh_data_pair.md).

For each function $`c`$ that occurs as the $`c`$-component of some pair, fix one such pair $`p_c=(\nu_c,c,\psi_c,z_c)`$. Define

```math
F\colon\mathrm{Pair}\to C\times\{1,\dots,t\}\times T_S,\qquad F(\nu,c,\psi,z)=\bigl(c,\ z,\ (\nu\nu_c^{-1},\ \psi\psi_c^{-1})\bigr).
```

*$`F`$ is well defined.* Since $`c(v)\in\mathbb N`$ and $`c(v)\le4b`$, we have $`c(v)\le\lfloor4b\rfloor`$, so $`c\in C`$. The index condition gives $`1\le z\le t`$. The character $`\nu`$ has weight $`-c`$ with tame part $`\psi`$, and $`\nu_c`$ has weight $`-c`$ with tame part $`\psi_c`$. By Claim 2, $`\nu_c^{-1}`$ has weight $`c`$ with tame part $`\psi_c^{-1}`$, so $`\nu\nu_c^{-1}`$ has weight $`-c+c=0`$ with tame part $`\psi\psi_c^{-1}`$. If $`w`$ is not chosen, then $`\psi_w=1`$ and $`\psi_{c,w}=1`$ by the conditions on the two pairs, so $`(\psi\psi_c^{-1})_w=1`$. Hence $`(\nu\nu_c^{-1},\psi\psi_c^{-1})\in T_S`$.

*$`F`$ is injective.* Suppose $`F(\nu,c,\psi,z)=F(\nu',c',\psi',z')`$. Then $`c=c'`$ and $`z=z'`$, so both pairs use the same fixed pair $`p_c`$. From $`\nu\nu_c^{-1}=\nu'\nu_c^{-1}`$ in the group $`\widehat{[U(1)]}`$ we get $`\nu=\nu'`$. From $`\psi\psi_c^{-1}=\psi'\psi_c^{-1}`$ in the group of families of characters we get $`\psi=\psi'`$. The remaining components of a pair are conditions on $`(\nu,c,\psi,z)`$, not further data. So the two pairs are equal.

Thus $`\mathrm{Pair}`$ injects into the finite set $`C\times\{1,\dots,t\}\times T_S`$, and is therefore finite. $`\blacksquare`$

## Formalization

```lean
instance Data.finite_pair : Finite (@Pair P D) := .of_injective (β := Set.Iic (fun _ ↦ ⌊_⌋₊) ×
  Set.Icc 1 _ × AutChar.tameChars D.finite_isChosen.toFinset) (fun p ↦
  ⟨⟨_, id (Nat.le_floor <| p.9 ·)⟩, ⟨_, p.7⟩, (_, _),
  id ⟨by simpa [Set.apply_rangeSplitting Pair.c] using p.hasWeight.mul (Set.rangeSplitting
  Pair.c ⟨_, p, rfl⟩).hasWeight.inv, by simp_all [Pair.ψ_eq_one]⟩⟩) (by rintro ⟨⟩ ⟨⟩; aesop)
```
