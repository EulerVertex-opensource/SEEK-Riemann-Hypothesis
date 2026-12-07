---
type: lemma
title: "An automorphic character of prescribed weight and tame part"
status: draft
source:
  kind: note
depends_on: [grh_exists_has_weight_of_prod_eq_one, grh_irreducible_cyclotomic, grh_is_primitive_root_zeta, grh_n1_mul_d_dvd_m_omega, grh_pi_g_bar_ne_zero, lib_kronecker_roots_of_unity, grh_lt_d, grh_coprime_n1_d, lib_cyclotomic_galois_group, lib_cyclotomic_unramified_away_from_n, grh_exists_zeta_pow_eq, grh_prod_phi_eq_norm]
uses_definitions: [grh_parameters_2, grh_data_2, grh_data_e, grh_aut_char, grh_has_weight, grh_data_w, grh_data_omega, grh_is_chosen, grh_pi_g_bar, grh_data_n1, grh_round_up, grh_data_b1, grh_data_b2, grh_data_h2, grh_parameters_m_omega, grh_parameters_zeta, grh_parameters_k, grh_cm_type_2, grh_gal_of_place, grh_parameters_phi]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.exists_char_hasWeight"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "89-97"
---

## Statement

Fix [admissible parameters](../definitions/grh_parameters_2.md) $`P`$ and [admissible data](../definitions/grh_data_2.md) $`D`$ for $`P`$, with [attached CM field](../definitions/grh_data_e.md) $`E`$. Let $`a,n\in\mathbb N`$. Then there is a character $`\mu\in\widehat{[U(1)]}`$, a [continuous character of the norm-one adeles](../definitions/grh_aut_char.md) of $`E`$ trivial on diagonal field elements, that [has weight](../definitions/grh_has_weight.md) $`\sigma\mapsto-a\,w_0(\sigma)`$ with tame residue characters $`(\omega_w^{\,n})_w`$. Here $`w_0(\sigma)`$ is the [weight at the infinite place](../definitions/grh_data_w.md) $`\sigma`$ for $`j=0`$, and $`\omega=(\omega_w)_w`$ is the family of [residue characters at the finite places](../definitions/grh_data_omega.md) of $`D`$.

## Proof

**Step 0 (notation).** Let $`s`$ be the tower exponent of $`D`$, let $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ be the [quadratic field](../definitions/grh_parameters_k.md) of $`P`$ with inclusion $`\iota_{\mathbb C}`$, and let $`N_1`$ be the [natural number](../definitions/grh_data_n1.md) $`N_1`$ of $`D`$, so that $`E=E(P,s)`$ is the cyclotomic extension of $`K`$ of order $`N_1`$. Let $`\zeta\in E`$ be the [chosen primitive](../definitions/grh_parameters_zeta.md) $`N_1`$-th root of unity, let $`M=M_\omega`$ be the [residue-character order parameter](../definitions/grh_parameters_m_omega.md), and let $`\Phi_v\colon E\hookrightarrow\mathbb C`$ ($`v\in V_E^\infty`$) be the embeddings of the [CM type structure](../definitions/grh_cm_type_2.md) of $`E`$. Write $`u\mapsto\bar u`$ for complex conjugation on $`E`$, $`j_f\colon E\to\mathbb A_{E,f}`$ for the diagonal finite-adele map, and $`\mathrm{red}_w`$ for reduction at a finite place $`w`$, as in [the weight condition](../definitions/grh_has_weight.md). Put $`e(v)=-a\,w_0(v)\in\mathbb Z`$ and $`\psi_w=\omega_w^{\,n}`$; the tame part in the statement is the pointwise power $`(\omega^n)_w=\omega_w^{\,n}`$.

We use $`N_1>2`$. Indeed $`N_0\mid 2(d+1)`$ and $`2(d+1)\ne0`$ force $`N_0\ne0`$, so $`18480\mid N_0`$ gives $`N_0\ge18480`$. The second factor of $`N_1=N_0\,3^{\lfloor\log_3s\rfloor+5}2^s`$ is at least $`1`$, hence $`N_1\ge18480`$.

**Step 1 (reduction to global units).** Let $`S`$ be the set of finite places $`w`$ of $`E`$ that are [chosen](../definitions/grh_is_chosen.md), that is, $`\overline{\pi_G}\in\mathfrak p_w`$ for the [conjugate level element](../definitions/grh_pi_g_bar.md) $`\overline{\pi_G}\in\mathcal O_E`$. By [the nonvanishing](grh_pi_g_bar_ne_zero.md) of $`\overline{\pi_G}`$, $`\overline{\pi_G}\ne0`$. A prime $`\mathfrak p_w`$ contains $`\overline{\pi_G}`$ exactly when $`\mathfrak p_w\supseteq\overline{\pi_G}\mathcal O_E`$, that is, when $`\mathfrak p_w`$ divides this nonzero ideal of the Dedekind domain $`\mathcal O_E`$. A nonzero ideal of a Dedekind domain has only finitely many prime divisors (unique factorization of ideals), so $`S`$ is finite. For $`w\notin S`$ the [definition](../definitions/grh_data_omega.md) of $`\omega`$ gives $`\omega_w=1`$, hence $`\psi_w=1^n=1`$.

So hypothesis 1 of [the existence criterion](grh_exists_has_weight_of_prod_eq_one.md) holds for $`(S,e,\psi)`$. That criterion then yields a $`\mu\in\widehat{[U(1)]}`$ of weight $`e=(\sigma\mapsto-a\,w_0(\sigma))`$ with tame residue characters $`(\omega_w^{\,n})_w`$, which is the claim, once we check its hypothesis 2: for every $`u\in E`$ with $`u\bar u=\bar uu=1`$ and $`j_f(u)\in\widehat{\mathcal O}_E`$,

```math
\left(\prod_{v\in V_E^\infty}\Phi_v(u)^{-a\,w_0(v)}\right)\prod_{w\in S}\omega_w^{\,n}\bigl(\mathrm{red}_w(j_f(u))\bigr)=1 .
```

Fix such a $`u`$ for the rest of the proof. Note $`u\ne0`$, since $`u\bar u=1`$.

**Step 2 ($`u^{N_1}=1`$).** (a) *$`u`$ is an algebraic integer.* The condition $`j_f(u)\in\widehat{\mathcal O}_E`$ says that $`u`$ lies in the ring of integers of $`E_w`$ for every finite place $`w`$, i.e. $`v_{\mathfrak p}(u)\ge0`$ for every nonzero prime $`\mathfrak p`$ of $`\mathcal O_E`$. Hence $`u`$ lies in every localization $`(\mathcal O_E)_{\mathfrak p}`$, the valuation ring of $`v_{\mathfrak p}`$ in $`E`$. An integral domain is the intersection of its localizations at all maximal ideals, so $`u\in\bigcap_{\mathfrak p}(\mathcal O_E)_{\mathfrak p}=\mathcal O_E`$.

(b) *All conjugates of $`u`$ have absolute value $`1`$.* Every root in $`\mathbb C`$ of the minimal polynomial of $`u`$ over $`\mathbb Q`$ is $`\tau(u)`$ for some field embedding $`\tau\colon E\hookrightarrow\mathbb C`$: the embedding $`\mathbb Q(u)\to\mathbb C`$ sending $`u`$ to that root extends to $`E`$, since $`\mathbb C`$ is algebraically closed. Because $`E`$ is a CM field, its complex conjugation commutes with every complex embedding: $`\tau(\bar x)=\overline{\tau(x)}`$ for all $`x\in E`$ and all $`\tau`$. Hence $`|\tau(u)|^2=\tau(u)\overline{\tau(u)}=\tau(u\bar u)=\tau(1)=1`$.

(c) By (a), (b) and [Kronecker's theorem](../library/washington_cyclotomic_fields/assets/lib_kronecker_roots_of_unity.md), $`u`$ is a root of unity, so $`u`$ has finite multiplicative order, and Claim A below applies to it.

**Claim A (roots of unity of $`E`$).** If $`y\in E`$ satisfies $`y^m=1`$ for some integer $`m\ge1`$, then $`y=\zeta^k`$ for some $`k\in\mathbb N`$ with $`k< N_1`$.

*Proof of Claim A.* (i) *Degrees.* $`[K:\mathbb Q]=2`$, since $`i\sqrt d`$ is a root of $`X^2+d`$, which has no rational root because $`-d<0`$. By [irreducibility of the cyclotomic polynomial](grh_irreducible_cyclotomic.md), $`\Phi_{N_1}`$ is irreducible in $`K[X]`$; it is monic with root $`\zeta`$, so it is the minimal polynomial of $`\zeta`$ over $`K`$. Its roots in $`E`$ are the powers $`\zeta^j`$ with $`\gcd(j,N_1)=1`$, all in $`K(\zeta)`$, and $`E`$ is the splitting field of $`\Phi_{N_1}`$ over $`K`$, so $`E=K(\zeta)`$ and $`[E:K]=\varphi(N_1)`$. By the tower law $`[E:\mathbb Q]=2\varphi(N_1)`$.

(ii) *A cyclotomic subfield.* Let $`G\subseteq E^\times`$ be the subgroup generated by $`\zeta`$ and $`y`$. It is abelian and generated by two elements of finite order, hence finite, and a finite subgroup of the multiplicative group of a field is cyclic (Lang, *Algebra*, Ch. IV, Theorem 1.9). Let $`L=|G|`$ and let $`\eta`$ generate $`G`$; then $`\eta`$ is a primitive $`L`$-th root of unity, and the orders $`N_1`$ of $`\zeta`$ and $`o`$ of $`y`$ divide $`L`$. By [the Galois group of a cyclotomic field](../library/washington_cyclotomic_fields/assets/lib_cyclotomic_galois_group.md), $`[\mathbb Q(\eta):\mathbb Q]=\varphi(L)`$, and $`\mathbb Q(\eta)\subseteq E`$, so by the tower law $`\varphi(L)\le[E:\mathbb Q]=2\varphi(N_1)`$.

(iii) *$`L\in\{N_1,2N_1\}`$.* Write $`L=N_1t`$ and $`t=t_1t_2`$, where every prime factor of $`t_1`$ divides $`N_1`$ and $`\gcd(t_2,N_1)=1`$. From $`\varphi(n)=n\prod_{p\mid n}(1-1/p)`$ we get $`\varphi(N_1t_1)=t_1\varphi(N_1)`$, and multiplicativity of $`\varphi`$ on coprime arguments gives $`\varphi(L)=\varphi(N_1t_1)\varphi(t_2)=t_1\varphi(N_1)\varphi(t_2)`$. Since $`\varphi(N_1)>0`$, (ii) gives $`t_1\varphi(t_2)\le2`$. Now $`6\mid18480\mid N_0\mid N_1`$, so $`t_2`$ is prime to $`6`$; if $`t_2>1`$ it has a prime factor $`p\ge5`$, and $`\varphi(t_2)\ge\varphi(p^{v_p(t_2)})\ge p-1\ge4`$, which is impossible. Hence $`t_2=1`$ and $`t=t_1\le2`$.

(iv) *$`L\ne2N_1`$.* Suppose $`L=2N_1`$. Then $`[\mathbb Q(\eta):\mathbb Q]=\varphi(2N_1)=2\varphi(N_1)=[E:\mathbb Q]`$ (as $`2\mid N_1`$), so $`\mathbb Q(\eta)=E`$ and $`K\subseteq E=\mathbb Q(\eta)`$, a cyclotomic field of level $`2N_1`$. The prime $`d`$ is odd, since $`d>64`$ [↗](grh_lt_d.md), and $`\gcd(N_1,d)=1`$ by [coprimality](grh_coprime_n1_d.md) of $`N_1`$ and $`d`$; hence $`d\nmid2N_1`$, and $`d`$ is [unramified](../library/washington_cyclotomic_fields/assets/lib_cyclotomic_unramified_away_from_n.md) in $`\mathbb Q(\eta)`$. Ramification indices are multiplicative in the tower $`\mathbb Q\subseteq K\subseteq\mathbb Q(\eta)`$, so $`d`$ is unramified in $`K`$. But $`\alpha=i\sqrt d`$ is an algebraic integer of $`K`$ with $`\mathrm{N}_{K/\mathbb Q}(\alpha)=\alpha\cdot(-\alpha)=d`$; the ideal $`\alpha\mathcal O_K`$ has absolute norm $`d`$, a prime, so it is a prime ideal $`\mathfrak p`$, and $`\mathfrak p^2=\alpha^2\mathcal O_K=d\,\mathcal O_K`$. Thus $`d`$ ramifies in $`K`$, a contradiction.

(v) *Conclusion.* By (iii) and (iv), $`L=N_1`$, so $`o\mid N_1`$ and $`y^{N_1}=1`$. The powers $`\zeta^0,\dots,\zeta^{N_1-1}`$ are pairwise distinct, since $`\zeta`$ has order $`N_1`$, and are roots of $`X^{N_1}-1`$, which has at most $`N_1`$ roots in the field $`E`$. So they are all its roots, and $`y=\zeta^k`$ for some $`k< N_1`$. This proves Claim A.

Applying Claim A to $`y=u`$ gives $`k< N_1`$ with $`u=\zeta^k`$. Since $`\zeta`$ is a [primitive](grh_is_primitive_root_zeta.md) $`N_1`$-th root of unity, $`\zeta^{N_1}=1`$, and therefore

```math
u^{N_1}=\bigl(\zeta^{N_1}\bigr)^k=1 .
```

**Step 3 (the tame factors are $`1`$).** Let $`w\in S`$ and put $`x=\mathrm{red}_w(j_f(u))\in k_w`$. Since $`j_f`$ and $`\mathrm{red}_w`$ are ring homomorphisms (and $`j_f(u)^{N_1}=j_f(u^{N_1})\in\widehat{\mathcal O}_E`$), Step 2 gives $`x^{N_1}=\mathrm{red}_w(j_f(u^{N_1}))=\mathrm{red}_w(1)=1`$. By [the divisibility](grh_n1_mul_d_dvd_m_omega.md) $`N_1d\mid M_\omega`$, $`N_1\mid M`$, so $`x^M=1`$. The place $`w`$ is chosen, so $`\omega_w=T_w^{M}`$ for the multiplicative character $`T_w`$ of $`k_w`$ in the definition of $`\omega`$. Powers of multiplicative characters are pointwise, and $`T_w`$ is multiplicative with $`T_w(1)=1`$, so

```math
\omega_w^{\,n}(x)=\bigl(T_w(x)^M\bigr)^n=T_w(x^M)^n=T_w(1)^n=1 .
```

Hence $`\prod_{w\in S}\omega_w^{\,n}(\mathrm{red}_w(j_f(u)))=1`$.

**Step 4 (the archimedean factor is a power of the norm).** For $`v\in V_E^\infty`$ put $`z_v=\Phi_v(u)\in\mathbb C`$. Then $`z_v\ne0`$ and $`z_v^{N_1}=\Phi_v(u^{N_1})=1`$ by Step 2. By the [definition](../definitions/grh_data_w.md) of $`w_j`$ at $`j=0`$,

```math
w_0(v)=\beta_v+h_2,\qquad \beta_v=\begin{cases}b_1,&v\text{ thick},\\ b_2,&v\text{ not thick},\end{cases}
```

with $`h_2`$ the [half-gap](../definitions/grh_data_h2.md) (the term $`jh`$ vanishes at $`j=0`$). Both $`b_1`$ [↗](../definitions/grh_data_b1.md) and $`b_2`$ [↗](../definitions/grh_data_b2.md) are values of [rounding up](../definitions/grh_round_up.md), hence of the form $`N_1c_v`$ with $`c_v\in\mathbb N`$. Therefore, computing with integer powers of the nonzero complex number $`z_v`$,

```math
z_v^{-a\,w_0(v)}=\bigl(z_v^{N_1}\bigr)^{-a c_v}\,z_v^{-a h_2}=z_v^{-ah_2},
```

and

```math
\prod_{v\in V_E^\infty}\Phi_v(u)^{-a\,w_0(v)}=\Bigl(\prod_{v\in V_E^\infty}\Phi_v(u)\Bigr)^{-ah_2}=\iota_{\mathbb C}\bigl(\mathrm{N}_{E/K}(u)\bigr)^{-ah_2},
```

where the last equality is Claim B below, applied to $`y=u`$.

**Claim B (the relative norm as a product over the CM type).** For every $`y\in E`$,

```math
\prod_{v\in V_E^\infty}\Phi_v(y)=\iota_{\mathbb C}\bigl(\mathrm{N}_{E/K}(y)\bigr).
```

*Proof of Claim B.* For $`E=E(P,s)`$ the CM type structure chooses $`\Phi_v=\lambda\circ\sigma_v`$, where $`\lambda\colon E\hookrightarrow\mathbb C`$ is the fixed $`K`$-algebra embedding and $`v\mapsto\sigma_v`$ is the [isomorphism from places to Galois elements](../definitions/grh_gal_of_place.md), a bijection from the [set of infinite places](../definitions/grh_parameters_phi.md) $`V_E^\infty`$ onto $`\mathrm{Gal}(E/K)`$. The extension $`E/K`$ is finite Galois: $`E`$ is the splitting field over $`K`$ of $`\Phi_{N_1}`$, which is separable in characteristic $`0`$. For a finite Galois extension the norm is the product of the conjugates, $`\mathrm{N}_{E/K}(y)=\prod_{\sigma\in\mathrm{Gal}(E/K)}\sigma(y)`$ in $`E`$ (Lang, *Algebra*, Ch. VI, §5). Since $`\lambda`$ is a $`K`$-algebra homomorphism, it restricts to $`\iota_{\mathbb C}`$ on $`K`$, so applying $`\lambda`$ gives

```math
\iota_{\mathbb C}\bigl(\mathrm{N}_{E/K}(y)\bigr)=\prod_{\sigma\in\mathrm{Gal}(E/K)}\lambda(\sigma(y))=\prod_{v\in V_E^\infty}\lambda(\sigma_v(y))=\prod_{v\in V_E^\infty}\Phi_v(y),
```

where the middle equality reindexes the product along the bijection $`v\mapsto\sigma_v`$. This proves Claim B.

**Step 5 ($`\mathrm{N}_{E/K}(u)=1`$).** By [irreducibility of the cyclotomic polynomial](grh_irreducible_cyclotomic.md), $`\Phi_{N_1}`$ is irreducible in $`K[X]`$. It is monic and has $`\zeta`$ as a root (Step 2(c)), so it is the minimal polynomial of $`\zeta`$ over $`K`$. Its $`\varphi(N_1)`$ roots in $`E`$ are the powers $`\zeta^j`$ with $`\gcd(j,N_1)=1`$, all in $`K(\zeta)`$; since $`E`$ is the splitting field of $`\Phi_{N_1}`$ over $`K`$, $`E=K(\zeta)`$ and $`[E:K]=\varphi(N_1)`$. The norm of an element of a finite separable extension equals the product of its images under all $`K`$-embeddings into an algebraically closed field containing $`K`$ (here $`\mathbb C`$ via $`\iota_{\mathbb C}`$). The $`K`$-embeddings of $`E=K(\zeta)`$ into $`\mathbb C`$ correspond bijectively to the roots of $`\Phi_{N_1}`$ in $`\mathbb C`$, the primitive $`N_1`$-th roots of unity, via $`\tau\mapsto\tau(\zeta)`$. Hence

```math
\iota_{\mathbb C}\bigl(\mathrm{N}_{E/K}(\zeta)\bigr)=\prod_{\xi\in\mu_{N_1}^{\mathrm{prim}}(\mathbb C)}\xi .
```

The map $`\xi\mapsto\xi^{-1}`$ permutes the primitive $`N_1`$-th roots of unity, and it has no fixed point: $`\xi=\xi^{-1}`$ would give $`\xi^2=1`$, so the order $`N_1`$ of $`\xi`$ would divide $`2`$, contradicting $`N_1>2`$ (Step 0). Grouping the roots into the pairs $`\{\xi,\xi^{-1}\}`$, each of product $`1`$, the product is $`1`$. As $`\iota_{\mathbb C}`$ is injective, $`\mathrm{N}_{E/K}(\zeta)=1`$, and by multiplicativity of the norm $`\mathrm{N}_{E/K}(u)=\mathrm{N}_{E/K}(\zeta)^k=1`$.

**Conclusion.** By Steps 4 and 5 the archimedean factor equals $`1^{-ah_2}=1`$, and by Step 3 the tame factor equals $`1`$. So hypothesis 2 of [the existence criterion](grh_exists_has_weight_of_prod_eq_one.md) holds, and together with Step 1 the criterion gives a character $`\mu\in\widehat{[U(1)]}`$ that has weight $`\sigma\mapsto-a\,w_0(\sigma)`$ with tame residue characters $`(\omega_w^{\,n})_w`$. $`\square`$

## Formalization

```lean
lemma exists_char_hasWeight : ∃ μ, HasWeight μ (-a * D.w 0 ·) (D.ω ^ n) :=
```
