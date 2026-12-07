---
type: lemma
title: "Every root of unity of E is a power of the chosen primitive root"
status: draft
source:
  kind: note
depends_on: [grh_is_primitive_root_zeta, grh_lt_d, grh_coprime_n1_d, lib_cyclotomic_galois_group, grh_finrank_eq_two_mul_card_infinite_place]
uses_definitions: [grh_parameters_2, grh_parameters_n1, grh_parameters_k, grh_parameters_e, grh_parameters_zeta, grh_to_cyclo_field, grh_place_mul_equiv]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Parameters.exists_zeta_pow_eq"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "239-247"
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](../definitions/grh_parameters_2.md), so $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ is prime, $`N_0\mid 2(d+1)`$ and $`N_0\nmid d+1`$. Let $`s\in\mathbb N`$, let $`N_1=N_1(P,s)`$ be the [natural number](../definitions/grh_parameters_n1.md) $`N_1`$, let $`K=\mathbb Q(i\sqrt d)`$ be the [imaginary quadratic field](../definitions/grh_parameters_k.md) of $`P`$, let $`E=E(P,s)`$ be the [cyclotomic extension](../definitions/grh_parameters_e.md) of $`K`$ of order $`N_1`$, and let $`\zeta=\zeta(P,s)\in E`$ be the [chosen primitive](../definitions/grh_parameters_zeta.md) $`N_1`$-th root of unity. Then for every $`y\in E`$ of finite multiplicative order (that is, $`y^m=1`$ for some integer $`m\ge1`$) there is $`k\in\mathbb N`$ with $`k< N_1`$ and

```math
\zeta^k=y .
```

## Proof

Fix $`P`$, $`s`$ and $`y`$ as in the statement, and write $`n=N_1=N_0\,3^{c}2^s`$ with $`c=\lfloor\log_3 s\rfloor+5`$. For an element $`x`$ of a group, the *order* of $`x`$ is the least integer $`m\ge1`$ with $`x^m=1`$, when one exists. Recall that $`x^k=1`$ if and only if the order divides $`k`$. An element $`\omega`$ of a field is a *primitive $`N`$-th root of unity* when its order is exactly $`N`$. Throughout, $`\varphi`$ is Euler's totient function. We use its standard elementary properties: $`\varphi(ab)=\varphi(a)\varphi(b)`$ for coprime $`a,b`$, $`\varphi(p)=p-1`$ for a prime $`p`$, $`\varphi(M)\ge1`$ for $`M\ge1`$, and $`\varphi(M)=M\prod_{p\mid M}(1-1/p)`$, the product running over the primes dividing $`M`$.

**Claim 0 (the parameters).** $`n>0`$, $`n`$ is even, $`\gcd(n,d)=1`$, and $`d`$ is a prime with $`d>64`$.

*Proof.* Since $`2(d+1)\ne0`$ and $`N_0\mid2(d+1)`$, we have $`N_0\ne0`$, so $`n=N_0\,3^c2^s>0`$. Since $`2\mid18480\mid N_0\mid n`$, $`n`$ is even. Coprimality is [the coprimality](grh_coprime_n1_d.md) of $`N_1`$ and $`d`$. The number $`d`$ is prime by hypothesis, and $`d>64`$ by [the lower bound](grh_lt_d.md) on $`d`$. $`\square`$

**Claim 1.** Let $`F`$ be a field, $`N\ge1`$, and $`\omega\in F`$ a primitive $`N`$-th root of unity. Then every $`x\in F`$ with $`x^N=1`$ equals $`\omega^k`$ for some $`k\in\mathbb N`$ with $`k< N`$.

*Proof.* The elements $`\omega^0,\omega^1,\ldots,\omega^{N-1}`$ are pairwise distinct. Indeed, if $`\omega^i=\omega^j`$ with $`0\le i< j< N`$, then $`\omega^{j-i}=1`$ with $`0< j-i< N`$, which contradicts the fact that $`\omega`$ has order $`N`$. Each of them is a root of $`X^N-1`$, since $`(\omega^k)^N=(\omega^N)^k=1`$. A nonzero polynomial of degree $`N`$ over a field has at most $`N`$ roots. So these $`N`$ distinct powers are all the roots of $`X^N-1`$ in $`F`$. Since $`x`$ is such a root, $`x=\omega^k`$ for some $`k< N`$. $`\square`$

**Claim 2.** Let $`F`$ be a field and let $`x,y\in F^\times`$ have finite orders $`a`$ and $`b`$.
(i) If $`\gcd(a,b)=1`$, then $`xy`$ has order $`ab`$.
(ii) In general, $`F^\times`$ contains an element of order $`\mathrm{lcm}(a,b)`$.

*Proof.* (i) Since $`F^\times`$ is commutative, $`(xy)^{ab}=(x^a)^b(y^b)^a=1`$. Conversely, suppose $`(xy)^k=1`$. Then $`1=(xy)^{kb}=x^{kb}(y^b)^k=x^{kb}`$, so $`a\mid kb`$, and $`a\mid k`$ because $`\gcd(a,b)=1`$. Symmetrically, $`b\mid k`$. Hence $`ab\mid k`$, again because $`\gcd(a,b)=1`$. So the order of $`xy`$ is $`ab`$.

(ii) For a prime $`p`$, let $`v_p`$ be the $`p`$-adic valuation. Put $`a'=\prod p^{v_p(a)}`$ over the primes $`p`$ with $`v_p(a)\ge v_p(b)`$, and $`b'=\prod p^{v_p(b)}`$ over the primes with $`v_p(a)< v_p(b)`$. (Both products are finite, since only primes dividing $`ab`$ contribute nontrivially.) Then $`a'\mid a`$, $`b'\mid b`$, $`\gcd(a',b')=1`$ and $`a'b'=\prod_p p^{\max(v_p(a),v_p(b))}=\mathrm{lcm}(a,b)`$. The element $`x^{a/a'}`$ has order $`a'`$, because $`(x^{a/a'})^k=1`$ if and only if $`a\mid k\,a/a'`$, that is, if and only if $`a'\mid k`$. Likewise $`y^{b/b'}`$ has order $`b'`$. By (i), $`x^{a/a'}y^{b/b'}`$ has order $`a'b'=\mathrm{lcm}(a,b)`$. $`\square`$

**Claim 3.** Let $`F`$ be a number field and let $`\omega\in F`$ have finite order $`M`$. Then $`[\mathbb Q(\omega):\mathbb Q]=\varphi(M)`$, and $`\varphi(M)\le[F:\mathbb Q]`$.

*Proof.* The element $`\omega`$ is a primitive $`M`$-th root of unity in the characteristic-zero field $`F`$. By the [Galois group of a cyclotomic field](../library/washington_cyclotomic_fields/assets/lib_cyclotomic_galois_group.md), the $`M`$-th cyclotomic polynomial is irreducible over $`\mathbb Q`$ and $`[\mathbb Q(\omega):\mathbb Q]=\varphi(M)`$. The subfield $`\mathbb Q(\omega)\subseteq F`$ is a $`\mathbb Q`$-subspace of $`F`$, so its dimension is at most $`[F:\mathbb Q]`$. $`\square`$

**Claim 4.** $`[E:\mathbb Q]\le2\varphi(n)`$.

*Proof.* By definition, $`E`$ is the splitting field of $`\Phi_n`$ over $`K`$, so $`E`$ is generated over $`K`$ by the roots of $`\Phi_n`$ in $`E`$. Since $`X^n-1=\prod_{e\mid n}\Phi_e`$, the polynomial $`\Phi_n`$ divides $`X^n-1`$. So every root $`r`$ of $`\Phi_n`$ in $`E`$ satisfies $`r^n=1`$. The element $`\zeta`$ is a [primitive](grh_is_primitive_root_zeta.md) $`n`$-th root of unity, so by Claim 1 (with $`F=E`$, $`\omega=\zeta`$, $`N=n`$) each such $`r`$ is a power of $`\zeta`$. Hence $`E=K(\zeta)`$.

Let $`f\in\mathbb Q[X]`$ be the minimal polynomial of $`\zeta`$ over $`\mathbb Q`$. By Claim 3 (with $`F=E`$, $`M=n`$), $`\deg f=[\mathbb Q(\zeta):\mathbb Q]=\varphi(n)`$. The minimal polynomial of $`\zeta`$ over $`K`$ divides $`f`$, viewed in $`K[X]`$, so $`[E:K]=[K(\zeta):K]\le\varphi(n)`$. The field $`K=\mathbb Q(i\sqrt d)`$ is generated over $`\mathbb Q`$ by a root of $`X^2+d`$, so $`[K:\mathbb Q]\le2`$. By the tower law, $`[E:\mathbb Q]=[E:K]\,[K:\mathbb Q]\le2\varphi(n)`$. $`\square`$

**Claim 5.** Let $`N\ge1`$ be even, let $`L`$ be a field of characteristic zero generated over $`\mathbb Q`$ by a primitive $`N`$-th root of unity $`\xi`$, so $`L=\mathbb Q(\xi)`$, and let $`\omega\in L`$ have finite order $`m`$. Then $`m\mid N`$.

*Proof.* $`L`$ is a number field, and by Claim 3, $`[L:\mathbb Q]=\varphi(N)`$. By Claim 2(ii) applied to $`\omega`$ and $`\xi`$, $`L`$ contains an element of order $`M=\mathrm{lcm}(m,N)`$. Claim 3 then gives $`\varphi(M)\le[L:\mathbb Q]=\varphi(N)`$.

Write $`M=Nt`$ with $`t\ge1`$. The primes dividing $`M`$ are the primes dividing $`N`$ together with the primes dividing $`t`$ but not $`N`$. The product formula for $`\varphi`$ therefore gives
```math
\frac{\varphi(M)}{\varphi(N)}=t\prod_{p\mid t,\ p\nmid N}\Bigl(1-\frac1p\Bigr)=\prod_{p\mid t,\ p\mid N}p^{a_p}\cdot\prod_{p\mid t,\ p\nmid N}p^{a_p-1}(p-1),
```
where $`a_p=v_p(t)\ge1`$. Every factor on the right is at least $`2`$. For $`p\mid N`$ this holds because $`p^{a_p}\ge p\ge2`$. For $`p\nmid N`$, the prime $`p`$ is odd because $`N`$ is even, so $`p\ge3`$ and $`p^{a_p-1}(p-1)\ge2`$. Hence, if $`t>1`$, then $`\varphi(M)\ge2\varphi(N)>\varphi(N)`$, since $`\varphi(N)\ge1`$. This contradicts $`\varphi(M)\le\varphi(N)`$. Therefore $`t=1`$, so $`M=N`$ and $`m\mid\mathrm{lcm}(m,N)=N`$. $`\square`$

**Claim 6.** $`y^{nd}=1`$.

*Proof.* Let $`m\ge1`$ be the order of $`y`$, which exists by hypothesis. Let $`\iota\colon E\to L`$ be [the chosen rational embedding](../definitions/grh_to_cyclo_field.md) into the cyclotomic field $`L=\mathbb Q(\zeta_{nd})`$ of order $`nd`$, with distinguished primitive $`nd`$-th root of unity $`\xi`$. Note $`nd\ge1`$ by Claim 0 and $`d\ge2`$. As a cyclotomic extension of $`\mathbb Q`$ of order $`nd`$, $`L`$ is generated over $`\mathbb Q`$ by $`nd`$-th roots of unity. By Claim 1 (with $`F=L`$, $`\omega=\xi`$) each of them is a power of $`\xi`$, so $`L=\mathbb Q(\xi)`$.

The map $`\iota`$ is a ring homomorphism between fields, hence injective. For every $`k`$, $`\iota(y)^k=\iota(y^k)`$, and this equals $`1=\iota(1)`$ if and only if $`y^k=1`$. So $`\iota(y)`$ has order $`m`$ in $`L`$. The number $`nd`$ is even because $`n`$ is (Claim 0). Claim 5 (with $`N=nd`$, $`\omega=\iota(y)`$) therefore gives $`m\mid nd`$, and hence $`y^{nd}=1`$. $`\square`$

**Claim 7.** $`y^n=1`$.

*Proof.* Suppose $`y^n\ne1`$ and put $`z=y^n`$. By Claim 6, $`z^d=y^{nd}=1`$, so the order of $`z`$ divides the prime $`d`$. It is not $`1`$ since $`z\ne1`$, so $`z`$ has order $`d`$. The element $`\zeta`$ has order $`n`$ ([primitivity](grh_is_primitive_root_zeta.md) of $`\zeta`$), and $`\gcd(n,d)=1`$ (Claim 0). By Claim 2(i), $`\zeta z\in E`$ has order $`nd`$. By Claim 3 (with $`F=E`$), multiplicativity of $`\varphi`$ on coprime arguments, $`\varphi(d)=d-1`$ and Claim 4,
```math
\varphi(n)\,(d-1)=\varphi(n)\varphi(d)=\varphi(nd)\le[E:\mathbb Q]\le2\varphi(n).
```
Since $`n\ge1`$, $`\varphi(n)\ge1`$, and cancelling gives $`d-1\le2`$, that is, $`d\le3`$. This contradicts $`d>64`$ (Claim 0). Hence $`y^n=1`$. $`\square`$

**Conclusion.** By Claim 7, $`y^n=1`$. Since $`\zeta`$ is a primitive $`n`$-th root of unity in $`E`$, Claim 1 (with $`F=E`$, $`\omega=\zeta`$, $`N=n`$, $`x=y`$) gives $`k\in\mathbb N`$ with $`k< n=N_1`$ and $`\zeta^k=y`$. $`\blacksquare`$

## Formalization

```lean
lemma Parameters.exists_zeta_pow_eq (h : IsOfFinOrder y) : ∃ k < P.N₁ s, ζ P s ^ k = y :=
```
