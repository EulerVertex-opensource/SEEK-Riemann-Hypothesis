---
type: lemma
title: "Weil data on the cyclotomic field of the parameters"
status: draft
source:
  kind: note
depends_on: [grh_is_primitive_root_zeta, grh_irreducible_cyclotomic, grh_exists_zeta_pow_eq, grh_prod_phi_eq_norm, grh_exists_norm_eq_ud4, grh_exists_eq_principal_idele_mul_norm, grh_star_sqrt_neg_d_in_e, grh_phi_algebra_map, grh_different_eq_span_rel_different_gen_mul, grh_v_alpha_mul_rel_different_gen, grh_rel_different_gen_ne_zero]
uses_definitions: [grh_parameters_2, grh_parameters_e, grh_weil_data, grh_sqrt_neg_d_in_e, grh_parameters_alpha, grh_parameters_n1, grh_tower_deg, grh_parameters_k, grh_parameters_zeta, grh_cm_type_2, grh_gal_of_place, grh_splitting_char, grh_stably_unram, grh_at_unif, grh_c0_in_e, grh_rel_different_gen]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Parameters.instWeilDataE"
  module: "New.Data.WeilDataOfE"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/WeilDataOfE.lean"
  lines: "225-243"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`s\in\mathbb N`$, and let $`E=E(P,s)`$ be the [cyclotomic splitting field](../definitions/grh_parameters_e.md). Then $`E`$ carries a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ whose distinguished element is

```math
j=-\bigl(\sqrt{-d}\bigr)^{-1}\in E,
```

with $`\sqrt{-d}`$ the [element](../definitions/grh_sqrt_neg_d_in_e.md) $`\sqrt{-d}`$ of $`\mathcal O_E`$, whose finite idele is $`\alpha(P,s)`$ (the [finite idele](../definitions/grh_parameters_alpha.md) of $`P`$ and $`s`$), and whose splitting character $`\upsilon`$ is some splitting character of $`E`$; such a character exists because every root of unity $`\zeta`$ of $`E`$ is of the form $`\delta/\bar\delta`$ for a unit $`\delta`$ of $`\mathcal O_E`$ whose norm to $`K`$ is $`1`$ (a power of $`\zeta_{N_1}^{N_1/4}(\zeta_{N_1}-1)`$).

## Proof

**Notation.** $`P=(N_0,d)`$, $`N_1=N_1(P,s)=N_0\,3^{\ell+5}2^s`$ with $`\ell=\lfloor\log_3s\rfloor`$ ($`\ell=0`$ for $`s=0`$), $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ with inclusion $`\iota_{\mathbb C}`$, and $`\zeta\in E`$ the [chosen root of unity](../definitions/grh_parameters_zeta.md). It is a [primitive](grh_is_primitive_root_zeta.md) $`N_1`$-th root of unity, and since $`\zeta^{N_1}=1`$ we have $`\zeta\in\mathcal O_E`$. Since $`16\mid18480\mid N_0\mid2(d+1)`$ and $`d`$ is prime, we have $`N_0>0`$, $`N_1>0`$, $`d\equiv7\pmod 8`$, and $`4\mid N_1`$. Also $`2\cdot3\mid N_1`$, so $`N_1>2`$ and $`N_1`$ is not a prime power.

**CM-type structure on $`E`$.** Let $`L\colon E\hookrightarrow\mathbb C`$ be the fixed $`K`$-algebra embedding used to define the [isomorphism](../definitions/grh_gal_of_place.md) $`w\mapsto\sigma_w`$ from $`V_E^\infty`$ to $`\mathrm{Gal}(E/K)`$. By definition, $`E`$ is a number field and the splitting field of $`\Phi_{N_1}`$ over $`K`$. Since $`\Phi_{N_1}(X)\mid X^{N_1}-1`$ and the $`N_1`$ distinct powers $`1,\zeta,\dots,\zeta^{N_1-1}`$ exhaust the roots of $`X^{N_1}-1`$ in $`E`$, every root of $`\Phi_{N_1}`$ in $`E`$ is a power of $`\zeta`$, so $`E=K(\zeta)`$. Under $`L`$, the image $`L(E)\subseteq\mathbb C`$ is the compositum $`K\cdot\mathbb Q(L(\zeta))`$ of $`K=\mathbb Q(i\sqrt d)`$ and the cyclotomic field $`\mathbb Q(L(\zeta))`$. Both $`K/\mathbb Q`$ and $`\mathbb Q(L(\zeta))/\mathbb Q`$ are finite abelian Galois extensions: $`K/\mathbb Q`$ is quadratic (the splitting field of $`X^2+d`$), and $`\mathbb Q(L(\zeta))/\mathbb Q`$ is the splitting field of the separable polynomial $`X^{N_1}-1`$ over $`\mathbb Q`$, with every automorphism determined by $`L(\zeta)\mapsto L(\zeta)^a`$ for some $`a\in(\mathbb Z/N_1)^\times`$, embedding $`\mathrm{Gal}(\mathbb Q(L(\zeta))/\mathbb Q)`$ into the abelian group $`(\mathbb Z/N_1)^\times`$. Hence $`L(E)`$ is the splitting field of $`(X^2+d)(X^{N_1}-1)`$ over $`\mathbb Q`$ in $`\mathbb C`$, so $`L(E)/\mathbb Q`$ is Galois, and restriction to $`K`$ and $`\mathbb Q(L(\zeta))`$ injects $`\mathrm{Gal}(L(E)/\mathbb Q)`$ into $`\mathrm{Gal}(K/\mathbb Q)\times\mathrm{Gal}(\mathbb Q(L(\zeta))/\mathbb Q)`$, which is abelian. Transporting via $`L\colon E\xrightarrow{\sim}L(E)`$, the extension $`E/\mathbb Q`$ is abelian Galois.

Complex conjugation on $`\mathbb C`$ fixes $`\mathbb Q`$ and permutes the roots of $`(X^2+d)(X^{N_1}-1)`$, so it preserves $`L(E)`$. Transporting it back via $`L`$ gives an automorphism $`c\in\mathrm{Gal}(E/\mathbb Q)`$ satisfying $`L(c(x))=\overline{L(x)}`$ for all $`x\in E`$ and $`c^2=\mathrm{id}_E`$. Because $`L`$ restricts to $`\iota_{\mathbb C}`$ on $`K`$ and $`\overline{i\sqrt d}=-i\sqrt d\ne i\sqrt d`$ (as $`d>0`$), $`c`$ is nontrivial on $`K`$ and hence has exact order $`2`$. Since $`E`$ is generated over $`\mathbb Q`$ by the image of $`i\sqrt d`$ (a root of $`X^2+d`$) and $`\zeta`$ (a root of $`X^{N_1}-1`$), any field embedding $`\phi\colon E\to\mathbb C`$ maps these generators into the roots of $`(X^2+d)(X^{N_1}-1)`$ in $`\mathbb C`$, all of which lie in $`L(E)`$; thus $`\phi(E)\subseteq L(E)`$, and comparing $`\mathbb Q`$-dimensions gives $`\phi(E)=L(E)`$, so $`\phi=L\circ\sigma`$ for some $`\sigma\in\mathrm{Gal}(E/\mathbb Q)`$. Because $`\mathrm{Gal}(E/\mathbb Q)`$ is abelian, $`\sigma`$ commutes with $`c`$, whence

```math
\phi(c(x))=L(\sigma(c(x)))=L(c(\sigma(x)))=\overline{L(\sigma(x))}=\overline{\phi(x)}
```

for every $`x\in E`$. In particular, an element $`x\in E`$ satisfies $`\phi(x)\in\mathbb R`$ for every embedding $`\phi\colon E\to\mathbb C`$ if and only if $`\phi(c(x))=\phi(x)`$ for every $`\phi`$, which (by injectivity of $`L`$) holds if and only if $`c(x)=x`$. Thus the fixed field $`E^{\langle c\rangle}`$ coincides with $`E^+=\{x\in E:\forall\phi\colon E\to\mathbb C,\ \phi(x)\in\mathbb R\}`$. Since every field embedding $`E^+\to\mathbb C`$ extends to a field embedding $`\phi\colon E\to\mathbb C`$, the subfield $`E^+`$ is totally real and is the maximal totally real subfield of $`E`$, with $`[E:E^+]=[E:E^{\langle c\rangle}]=|\langle c\rangle|=2`$ by Galois theory. Moreover, $`E`$ is totally imaginary, because any real embedding $`\phi\colon E\to\mathbb R`$ would restrict to a real embedding of $`K=\mathbb Q(i\sqrt d)`$, impossible since $`-d<0`$. Therefore $`E`$ is a CM number field, with CM conjugation $`x\mapsto\bar x:=c(x)`$ satisfying $`\phi(\bar x)=\overline{\phi(x)}`$ for every complex embedding $`\phi\colon E\to\mathbb C`$. Write $`x\mapsto\bar x`$ also for the induced conjugation on $`\mathcal O_E`$, on finite places, and on (finite) ideles. By definition, the [isomorphism](../definitions/grh_gal_of_place.md) $`w\mapsto\sigma_w`$ is inverse to $`\sigma\mapsto w_{L\circ\sigma}`$, so $`\Phi_w:=L\circ\sigma_w\colon E\hookrightarrow\mathbb C`$ induces the infinite place $`w`$ for each $`w\in V_E^\infty`$. This equips $`E`$ with the [CM type structure](../definitions/grh_cm_type_2.md) $`(\Phi_w)_{w\in V_E^\infty}`$. The idele group is $`I=(\mathbb C^\times)^{V_E^\infty}\times\mathbb A_{E,f}^\times`$; a principal idele $`y\in E^\times`$ has infinite coordinates $`\Phi_w(y)`$, and conjugation acts on the infinite coordinates by complex conjugation.

We verify the conditions of the definition of a [Weil datum](../definitions/grh_weil_data.md) in order (Steps 1, 3, 4, 5, 6); Step 2 prepares Step 3.

**Step 1 (a root of unity of order $`5040`$).** We have $`18480=2^4\cdot3\cdot5\cdot7\cdot11`$ and $`5040=2^4\cdot3^2\cdot5\cdot7`$. Since $`2^4\cdot5\cdot7\mid N_0`$ and $`3^2\mid 3\cdot3^{\ell+5}\mid N_0\,3^{\ell+5}`$, we get $`5040\mid N_1`$. Hence $`\zeta^{N_1/5040}`$ has multiplicative order exactly $`5040`$, and $`E`$ is [stably unramified](../definitions/grh_stably_unram.md).

**Step 2 (units of relative norm one).** *Claim 2.* For every root of unity $`y\in E`$ there is $`\delta\in\mathcal O_E^\times`$ with

```math
\prod_{w\in V_E^\infty}\Phi_w(\delta)=1,\qquad y\,\bar\delta=\delta .
```

*Proof.* (a) *Galois group.* The field $`E`$ is the splitting field of $`\Phi_{N_1}`$ over $`K`$. The roots of $`\Phi_{N_1}`$ are the powers $`\zeta^a`$ with $`\gcd(a,N_1)=1`$, so $`E=K(\zeta)`$. By [irreducibility](grh_irreducible_cyclotomic.md) of $`\Phi_{N_1}`$ over $`K`$, $`\Phi_{N_1}`$ is the minimal polynomial of $`\zeta`$ over $`K`$, and $`[E:K]=\varphi(N_1)`$. The extension $`E/K`$ is Galois. An automorphism $`\sigma`$ is determined by $`\sigma(\zeta)=\zeta^{a_\sigma}`$ with $`a_\sigma\in(\mathbb Z/N_1)^\times`$. So $`\sigma\mapsto a_\sigma`$ is injective, and it is bijective by counting. For $`x\in E`$ we have $`\mathrm N_{E/K}(x)=\prod_\sigma\sigma(x)`$.

(b) *Two norms.* $`\mathrm N_{E/K}(\zeta)=\zeta^{\Sigma}`$ with $`\Sigma=\sum_{a\in(\mathbb Z/N_1)^\times}a`$. Since $`N_1>2`$, the involution $`a\mapsto-a`$ of $`(\mathbb Z/N_1)^\times`$ has no fixed point: $`2a\equiv0`$ with $`a`$ a unit would force $`N_1\mid2`$. Pairing $`a`$ with $`-a`$ gives $`\Sigma\equiv0\pmod{N_1}`$, hence $`\mathrm N_{E/K}(\zeta)=1`$. Next, $`\Phi_{N_1}(X)=\prod_a(X-\zeta^a)`$ and $`\varphi(N_1)`$ is even, so

```math
\mathrm N_{E/K}(\zeta-1)=\prod_a(\zeta^a-1)=(-1)^{\varphi(N_1)}\prod_a(1-\zeta^a)=\Phi_{N_1}(1).
```

We have $`\Phi_n(1)=1`$ for every $`n>1`$ that is not a prime power. Indeed, $`(X^n-1)/(X-1)=\prod_{1< e\mid n}\Phi_e(X)`$, so evaluating at $`1`$ gives $`n=\prod_{1< e\mid n}\Phi_e(1)`$. For a prime power $`p^k`$ we have $`\Phi_{p^k}(X)=1+Y+\dots+Y^{p-1}`$ with $`Y=X^{p^{k-1}}`$, so $`\Phi_{p^k}(1)=p`$. The prime-power divisors $`e>1`$ of $`n`$ therefore contribute $`\prod_pp^{v_p(n)}=n`$. By strong induction on $`n`$, every non-prime-power divisor $`1< e< n`$ has $`\Phi_e(1)=1`$, so $`n=n\,\Phi_n(1)`$ and $`\Phi_n(1)=1`$. Since $`N_1`$ is not a prime power, $`\mathrm N_{E/K}(\zeta-1)=1`$.

(c) *The unit $`\varepsilon`$.* Put $`m=N_1/4`$ and $`\varepsilon=\zeta^m(\zeta-1)\in\mathcal O_E`$. By (b) and multiplicativity, $`\mathrm N_{E/K}(\varepsilon)=1`$. Thus $`\varepsilon\cdot\prod_{\sigma\ne1}\sigma(\varepsilon)=1`$, and the cofactor lies in $`\mathcal O_E`$, so $`\varepsilon\in\mathcal O_E^\times`$. By [the product formula for the CM-type embeddings](grh_prod_phi_eq_norm.md), $`\prod_w\Phi_w(\varepsilon^k)=\iota_{\mathbb C}(\mathrm N_{E/K}(\varepsilon)^k)=1`$ for every $`k\in\mathbb N`$.

(d) *Conjugation.* For every embedding $`\phi`$, $`\phi(\bar\zeta)=\overline{\phi(\zeta)}=\phi(\zeta)^{-1}`$, since $`\phi(\zeta)`$ is a root of unity. Hence $`\bar\zeta=\zeta^{-1}`$. Also $`\zeta^{2m}=\zeta^{N_1/2}=-1`$, because it is a square root of $`1`$ different from $`1`$. Therefore

```math
\zeta\,\bar\varepsilon=\zeta\cdot\zeta^{-m}(\zeta^{-1}-1)=\zeta^{-m}(1-\zeta)=-\zeta^{-m}(\zeta-1)=\zeta^{2m}\zeta^{-m}(\zeta-1)=\varepsilon .
```

(e) *Conclusion.* Let $`y\in E`$ be a root of unity. By [the description of the roots of unity](grh_exists_zeta_pow_eq.md) of $`E`$, $`y=\zeta^k`$ for some $`k< N_1`$. Take $`\delta=\varepsilon^k\in\mathcal O_E^\times`$. Then $`\prod_w\Phi_w(\delta)=1`$ by (c), and $`y\bar\delta=(\zeta\bar\varepsilon)^k=\varepsilon^k=\delta`$ by (d). $`\square`$

**Step 3 (a splitting character).** *Claim 3.* $`E`$ has a [splitting character](../definitions/grh_splitting_char.md) $`\upsilon`$.

*Proof.* Let $`S\colon I\to\mathrm U(1)`$, $`S(x)=\prod_wx_w/|x_w|`$. It is a continuous homomorphism. Let $`U\le I`$ be the subgroup of ideles whose finite part lies in $`\widehat{\mathcal O}_E^\times`$. It is open, since $`\widehat{\mathcal O}_E^\times`$ is open in $`\mathbb A_{E,f}^\times`$. Let $`H=\{y\,b\,\bar b: y\in E^\times,\ b\in I\}`$, a subgroup since $`I`$ is commutative.

(a) *$`S`$ is trivial on $`U\cap H`$.* Let $`g=y\,b\,\bar b\in U`$, with $`y\in E^\times`$ and $`b\in I`$. For a finite place $`w`$, the $`w`$-component of $`\bar b`$ is the image of $`b_{\bar w}`$ under the completed conjugation $`E_{\bar w}\to E_w`$, which preserves valuations. Writing $`c_w=v_w(b_w)\,v_{\bar w}(b_{\bar w})`$, we get $`c_w=c_{\bar w}`$ and $`1=v_w(g_w)=v_w(y)\,c_w`$ for every $`w`$. Comparing $`w`$ and $`\bar w`$ gives $`v_w(y)=v_{\bar w}(y)=v_w(\bar y)`$. Hence $`r=\bar y/y`$ has $`v_w(r)=1`$ at every finite place, so $`r\in\mathcal O_E`$. Also $`|\phi(r)|=|\overline{\phi(y)}|/|\phi(y)|=1`$ for every embedding $`\phi\colon E\to\mathbb C`$. By Kronecker's theorem (an algebraic integer all of whose conjugates have absolute value $`1`$ is a root of unity; Washington, *Introduction to Cyclotomic Fields*, Lemma 1.6), $`r`$ is a root of unity. Claim 2 gives $`\delta\in\mathcal O_E^\times`$ with $`\prod_w\Phi_w(\delta)=1`$ and $`r\bar\delta=\delta`$, i.e. $`\bar y\bar\delta=y\delta`$. So $`a=y\delta\in E^\times`$ satisfies $`\bar a=a`$.

Let $`u\in\mathbb A_{E,f}`$ be the finite part of $`a\,b\,\bar b=g\,\delta`$. Then $`\bar u=u`$ because $`\bar a=a`$. Moreover $`v_w(u_w)=v_w(g_w)\,v_w(\delta)=1`$ for every finite $`w`$, because $`g\in U`$ and $`\delta`$ is a unit. By Step 1 and [norms of conjugation-invariant integral adelic units](grh_exists_norm_eq_ud4.md), there is $`x\in\widehat{\mathcal O}_E^\times`$ with $`\bar x\,x=u`$. Put $`z=b_f\,x^{-1}\in\mathbb A_{E,f}^\times`$, with $`b_f`$ the finite part of $`b`$. Then $`a_f\,z\bar z=a_fb_f\bar b_f/(x\bar x)=u/u=1`$. The second assertion of [finite idele norm factorizations](grh_exists_eq_principal_idele_mul_norm.md) now gives $`\prod_w\Phi_w(a)>0`$. Since $`\prod_w\Phi_w(\delta)=1`$, it follows that $`\pi=\prod_w\Phi_w(y)`$ is a positive real number. Finally $`g_w=\Phi_w(y)\,b_w\overline{b_w}=\Phi_w(y)|b_w|^2`$, so

```math
S(g)=\prod_w\frac{\Phi_w(y)}{|\Phi_w(y)|}=\frac{\pi}{|\pi|}=1 .
```

(b) *Extension.* By (a), $`uH\mapsto S(u)`$ is a well-defined homomorphism $`UH/H\to\mathrm U(1)`$. The group $`\mathrm U(1)`$ is divisible, hence an injective abelian group (Baer's criterion; Fuchs, *Infinite Abelian Groups* I, §21). So this homomorphism extends to $`I/H`$. Composing with $`I\to I/H`$ gives a homomorphism $`\upsilon\colon I\to\mathrm U(1)`$ with $`\upsilon|_U=S|_U`$ and $`\upsilon|_H=1`$.

(c) *Axioms.* $`\upsilon`$ agrees with the continuous $`S`$ on the open subgroup $`U`$, so it is continuous at $`1`$ and hence continuous. For $`y\in E^\times`$ we have $`y=y\cdot1\cdot\bar1\in H`$, so $`\upsilon(y)=1`$. For $`x\in I`$ we have $`x\bar x=1\cdot x\cdot\bar x\in H`$, so $`\upsilon(\bar x)=\upsilon(x)^{-1}`$. If the finite part of $`x`$ lies in $`\widehat{\mathcal O}_E^\times`$, then $`x\in U`$ and $`\upsilon(x)=S(x)=\prod_wx_w/|x_w|`$. Thus $`\upsilon`$ is a splitting character. $`\square`$

Fix such a $`\upsilon`$ as the splitting character of $`\mathcal W_E`$.

**Step 4 (the element $`j`$).** Write $`\theta\in\mathcal O_E`$ for the [element](../definitions/grh_sqrt_neg_d_in_e.md) $`\sqrt{-d}`$, the image of $`i\sqrt d=2c_0-1\in\mathcal O_K`$. It is nonzero, and $`j=-\theta^{-1}`$.
- By [the conjugate](grh_star_sqrt_neg_d_in_e.md) of $`\sqrt{-d}`$, $`\bar\theta=-\theta`$, so $`\bar j=-(\bar\theta)^{-1}=\theta^{-1}=-j`$.
- By [the restriction of the chosen embeddings](grh_phi_algebra_map.md) to $`K`$, $`\Phi_w(\theta)=\iota_{\mathbb C}(i\sqrt d)=i\sqrt d`$ for every infinite place $`w`$. Hence $`\Phi_w(j)=-1/(i\sqrt d)=i/\sqrt d`$ and $`\mathrm{Im}\Phi_w(j)=1/\sqrt d>0`$.
- $`j^{-1}=-\theta`$, so $`(1-j^{-1})/2=(1+\theta)/2`$ is the image in $`\mathcal O_E`$ of $`c_0=(1+i\sqrt d)/2\in\mathcal O_K`$, the [element](../definitions/grh_c0_in_e.md) $`c_0`$. It is a root of the monic integral polynomial $`X^2-X+(d+1)/4`$ ($`d\equiv3\pmod4`$), hence integral over $`\mathbb Z`$.

**Step 5 (the finite idele $`\alpha`$).** Let $`\delta_0=\Phi_{N_1}'(\zeta)`$ be the [generator of the relative different](../definitions/grh_rel_different_gen.md). It is nonzero by [nonvanishing of the relative different generator](grh_rel_different_gen_ne_zero.md), so $`\delta_0\theta\ne0`$. By [the generator of the absolute different](grh_different_eq_span_rel_different_gen_mul.md), $`\mathfrak D_{E/\mathbb Q}=(\delta_0\theta)`$. So for each finite place $`w`$, the exponent $`m_w`$ of $`\mathfrak p_w`$ in $`\mathfrak D_{E/\mathbb Q}`$ is the exponent of $`\mathfrak p_w`$ in the principal ideal $`(\delta_0\theta)`$. Since a uniformizer has valuation $`\exp(-1)`$, this means $`v_w(\delta_0\theta)=\exp(-m_w)`$. By [the unit property](grh_v_alpha_mul_rel_different_gen.md) of $`\alpha\bar\alpha\delta_0`$, $`v_w((\alpha\bar\alpha\delta_0)_w)=1`$. Since $`j\alpha\bar\alpha=-\alpha\bar\alpha\delta_0\cdot(\delta_0\theta)^{-1}`$ and $`v_w(-1)=1`$,

```math
v_w\bigl((j\alpha\bar\alpha)_w\bigr)=1\cdot v_w(\delta_0\theta)^{-1}=\exp(m_w).
```

**Step 6 (value $`-1`$ at self-conjugate places).** Let $`w`$ be a finite place with $`\bar w=w`$. Since $`\upsilon`$ is a splitting character, the third assertion of [finite idele norm factorizations](grh_exists_eq_principal_idele_mul_norm.md) gives $`\upsilon(\varpi_w)=-1`$, the [value at the chosen uniformizer](../definitions/grh_at_unif.md).

**Conclusion.** Steps 1, 3, 4, 5 and 6 verify every condition of a Weil datum for the data $`j=-(\sqrt{-d})^{-1}`$, $`\alpha=\alpha(P,s)`$, and the splitting character $`\upsilon`$ of Claim 3. $`\blacksquare`$

## Formalization

```lean
noncomputable instance Parameters.instWeilDataE : WeilData (P.E s) :=
```
