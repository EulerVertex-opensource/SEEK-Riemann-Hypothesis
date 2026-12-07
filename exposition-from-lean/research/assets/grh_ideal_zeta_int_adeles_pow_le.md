---
type: lemma
title: "Power bound for the ideal zeta sum of the integral finite adeles"
status: draft
source:
  kind: note
depends_on: [lib_strong_approximation, lib_nonarchimedean_absolute_values_number_field, lib_ideal_theory_ring_of_integers]
uses_definitions: [grh_ideal_zeta]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "idealZeta_intAdeles_pow_le"
  module: "Lib.SiegelWeil.Mass.TorusMajorant"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/Mass/TorusMajorant.lean"
  lines: "111-125"
---

## Statement

Let $`E`$ be a number field with ring of integral finite adeles $`\widehat{\mathcal O}_E`$, and let $`\zeta_{\widehat{\mathcal O}_E}`$ be its [ideal zeta sum](../definitions/grh_ideal_zeta.md). Let $`u,v,n\in\mathbb N`$ with $`n\,[E:\mathbb Q]\le 2^v`$. Then

```math
\zeta_{\widehat{\mathcal O}_E}(u+v+4)^n\le 1+2^{-u}
```

in $`[0,\infty]`$.

## Proof

**Notation.** Put $`\mathcal O=\mathcal O_E`$, $`d=[E:\mathbb Q]`$ and $`\sigma=u+v+4`$, so $`\sigma\ge4`$. The finite adele ring $`\mathbb A_{E,f}`$ is the restricted product of the completions $`E_w`$ over the finite places $`w`$ of $`E`$ with respect to their valuation rings $`\mathcal O_w=\{z\in E_w:|z|_w\le1\}`$, with the restricted product topology. A basis of open sets is given by the products $`\prod_wU_w`$ with $`U_w\subseteq E_w`$ open and $`U_w=\mathcal O_w`$ for all but finitely many $`w`$. The ring $`R=\widehat{\mathcal O}_E=\prod_w\mathcal O_w`$ consists of the finite adeles integral at every finite place. Let $`\iota\colon E\to\mathbb A_{E,f}`$ be the diagonal embedding; it maps $`\mathcal O`$ into $`R`$. By [Nonarchimedean absolute values of a number field](../library/neukirch_algebraic_number_theory/assets/lib_nonarchimedean_absolute_values_number_field.md), each finite place $`w`$ is the $`\mathfrak p_w`$-adic place of a nonzero prime $`\mathfrak p_w`$ of $`\mathcal O`$, and every nonzero prime arises in this way. In particular, for $`b\in E^\times`$ we have $`|b|_w\le1`$ if and only if $`v_{\mathfrak p_w}(b)\ge0`$, and for $`b\in\mathcal O`$ we have $`|b|_w<1`$ if and only if $`b\in\mathfrak p_w`$. For a nonzero ideal $`J`$ of $`\mathcal O`$ write $`\mathfrak N(J)=(\mathcal O:J)`$. Below, [Ideal theory of the ring of integers](../library/neukirch_algebraic_number_theory/assets/lib_ideal_theory_ring_of_integers.md) is cited as (IT1), (IT2), (IT3) for its three items.

**Claim 1 (approximation modulo $`q`$).** Let $`q\ge1`$ be an integer and $`x\in R`$. Then there is $`a\in\mathcal O`$ with $`x-\iota(a)\in qR`$.

*Proof.* By (IT1) the ideal $`q\mathcal O`$ factors into finitely many primes, so $`q`$ lies in only finitely many primes $`\mathfrak p_w`$. Let $`W_q`$ be the finite set of finite places $`w`$ with $`q\in\mathfrak p_w`$, that is, with $`|q|_w<1`$. For $`w\notin W_q`$ we have $`|q|_w=1`$, so $`q\mathcal O_w=\mathcal O_w`$. For $`w\in W_q`$, the set $`q\mathcal O_w=\{z\in E_w:|z|_w\le|q|_w\}`$ is an open subgroup of $`E_w`$. Hence $`U=\prod_wq\mathcal O_w`$ is a basic open subset of $`\mathbb A_{E,f}`$. Moreover $`U=qR`$. Indeed, if $`z\in U`$ then $`z/q`$ (componentwise) is integral at every place, so $`z/q\in R`$ and $`z=q(z/q)`$; the reverse inclusion is clear. Thus $`x+qR`$ is an open neighbourhood of $`x`$ in $`\mathbb A_{E,f}`$. By the [Strong approximation theorem](../library/cassels_global_fields/assets/lib_strong_approximation.md), $`\iota(E)`$ is dense in $`\mathbb A_{E,f}`$, so some $`b\in E`$ has $`\iota(b)\in x+qR`$. Since $`x\in R`$ and $`qR\subseteq R`$, we get $`\iota(b)\in R`$, that is, $`|b|_w\le1`$ for every finite place $`w`$. Hence $`b=0`$ or $`v_{\mathfrak p}(b)\ge0`$ for every nonzero prime $`\mathfrak p`$, and $`b\in\mathcal O`$ by (IT3). Put $`a=b`$. Then $`x-\iota(a)\in-qR=qR`$. $`\square`$

**Claim 2 (contraction of a finite-index ideal).** Let $`I`$ be an ideal of $`R`$ with finite index $`q=|R/I|\ge1`$, and let $`J_I=\iota^{-1}(I)`$, an ideal of $`\mathcal O`$. Then:

- (a) $`q\cdot1_R\in I`$. Hence $`qR\subseteq I`$, $`q\in J_I`$, and $`J_I\ne0`$.
- (b) The ring map $`\mathcal O/J_I\to R/I`$ induced by $`\iota`$ is bijective. Hence $`\mathfrak N(J_I)=q`$.
- (c) For every integer $`Q\ge1`$ with $`Q\cdot1_R\in I`$ we have $`I=\iota(J_I)+QR`$.

*Proof.* (a) The additive group $`R/I`$ has order $`q`$. By Lagrange's theorem, $`q\cdot(1_R+I)=0`$, that is, $`q\cdot1_R\in I`$. For $`r\in R`$, $`qr=(q\cdot1_R)r\in I`$. Since $`\iota(q)=q\cdot1_R`$, we get $`q\in J_I`$, and $`q\ne0`$ in $`\mathcal O`$ because $`\mathcal O`$ has characteristic zero.

(b) The map $`\varphi\colon\mathcal O\to R/I`$, $`a\mapsto\iota(a)+I`$, is a ring homomorphism with kernel $`J_I`$ by definition, so it induces an injection $`\mathcal O/J_I\to R/I`$. For surjectivity let $`x\in R`$. Claim 1 gives $`a\in\mathcal O`$ with $`x-\iota(a)\in qR\subseteq I`$ by (a), so $`\varphi(a)=x+I`$. Thus $`|\mathcal O/J_I|=|R/I|=q`$. Since $`J_I\ne0`$, this says $`\mathfrak N(J_I)=q`$.

(c) Here $`QR=(Q\cdot1_R)R\subseteq I`$ and $`\iota(J_I)\subseteq I`$, so $`\iota(J_I)+QR\subseteq I`$. Conversely, let $`x\in I`$. Claim 1 with $`Q`$ gives $`a\in\mathcal O`$ and $`y\in R`$ with $`x=\iota(a)+Qy`$. Then $`\iota(a)=x-Qy\in I`$, so $`a\in J_I`$ and $`x\in\iota(J_I)+QR`$. $`\square`$

**Claim 3 (injectivity of contraction).** If $`I,I'`$ are ideals of finite index of $`R`$ with $`J_I=J_{I'}`$, then $`I=I'`$.

*Proof.* Let $`q=|R/I|`$, $`q'=|R/I'|`$ and $`Q=qq'`$. By Claim 2(a), $`Q\cdot1_R=q'(q\cdot1_R)\in I`$ and $`Q\cdot1_R=q(q'\cdot1_R)\in I'`$. By Claim 2(c), $`I=\iota(J_I)+QR=\iota(J_{I'})+QR=I'`$. $`\square`$

**Claim 4 (finite Euler bound).** For every finite set $`S`$ of nonzero ideals of $`\mathcal O`$,

```math
\sum_{J\in S}\mathfrak N(J)^{-\sigma}\le\exp\bigl(d\,2^{2-\sigma}\bigr).
```

*Proof.* We first record two elementary inequalities.

- (i) For $`0\le y\le\tfrac12`$, $`\frac1{1-y}\le e^{2y}`$. Indeed, $`g(y)=(1-y)e^{2y}`$ has $`g(0)=1`$ and $`g'(y)=e^{2y}(1-2y)\ge0`$ on $`[0,\tfrac12]`$, so $`g\ge1`$ there.
- (ii) For real $`\sigma\ge3`$, $`\sum_{m\ge2}m^{-\sigma}\le2^{1-\sigma}`$. Indeed, $`x\mapsto x^{-\sigma}`$ is decreasing, so $`m^{-\sigma}\le\int_{m-1}^mx^{-\sigma}\,dx`$ for $`m\ge3`$. Hence $`\sum_{m\ge2}m^{-\sigma}\le2^{-\sigma}+\int_2^\infty x^{-\sigma}\,dx=2^{-\sigma}+\frac{2^{1-\sigma}}{\sigma-1}\le2^{-\sigma}+2^{-\sigma}=2^{1-\sigma}`$, using $`\sigma-1\ge2`$.

If $`S`$ is empty the sum is $`0\le\exp(d\,2^{2-\sigma})`$. Otherwise, let $`P`$ be the finite set of nonzero primes that occur with positive exponent in the factorization (IT1) of some $`J\in S`$. If $`P`$ is empty, then by unique factorization (IT1) every $`J\in S`$ equals the unit ideal $`\mathcal O`$; since $`S`$ is nonempty, $`S=\{\mathcal O\}`$, and the sum is $`\mathfrak N(\mathcal O)^{-\sigma}=1\le\exp(d\,2^{2-\sigma})`$ because $`d\,2^{2-\sigma}\ge0`$. Assume now that $`P`$ is nonempty. Each $`J\in S`$ is $`J=\prod_{\mathfrak p\in P}\mathfrak p^{k_{\mathfrak p}(J)}`$ with uniquely determined exponents $`k_{\mathfrak p}(J)\ge0`$ (IT1). Since $`S`$ and $`P`$ are finite and nonempty, we may let $`K=\max\{k_{\mathfrak p}(J):J\in S,\,\mathfrak p\in P\}`$ be the largest exponent occurring. By multiplicativity of the norm (IT1),

```math
\mathfrak N(J)^{-\sigma}=\prod_{\mathfrak p\in P}y_{\mathfrak p}^{\,k_{\mathfrak p}(J)},\qquad y_{\mathfrak p}=\mathfrak N(\mathfrak p)^{-\sigma}.
```

By (IT2), $`\mathfrak N(\mathfrak p)=p^{f_{\mathfrak p}}\ge2`$, where $`p`$ is the rational prime in $`\mathfrak p`$; hence $`0< y_{\mathfrak p}\le2^{-\sigma}\le\tfrac12`$. Expanding the finite product,

```math
\prod_{\mathfrak p\in P}\sum_{k=0}^{K}y_{\mathfrak p}^{\,k}=\sum_{(k_{\mathfrak p})\in\{0,\dots,K\}^P}\ \prod_{\mathfrak p\in P}y_{\mathfrak p}^{\,k_{\mathfrak p}}.
```

The map $`J\mapsto(k_{\mathfrak p}(J))_{\mathfrak p\in P}`$ from $`S`$ to $`\{0,\dots,K\}^P`$ is injective, because an ideal is determined by its exponents. It sends $`J`$ to an index whose term equals $`\mathfrak N(J)^{-\sigma}`$. All terms are nonnegative, so using (i),

```math
\sum_{J\in S}\mathfrak N(J)^{-\sigma}\le\prod_{\mathfrak p\in P}\sum_{k=0}^{K}y_{\mathfrak p}^{\,k}\le\prod_{\mathfrak p\in P}\frac1{1-y_{\mathfrak p}}\le\exp\Bigl(2\sum_{\mathfrak p\in P}y_{\mathfrak p}\Bigr).
```

To bound $`\sum_{\mathfrak p\in P}y_{\mathfrak p}`$, group the primes by the rational prime they contain (IT2). Let $`P_0`$ be the finite set of rational primes contained in some $`\mathfrak p\in P`$. For $`\mathfrak p\ni p`$ we have $`y_{\mathfrak p}=p^{-f_{\mathfrak p}\sigma}\le p^{-\sigma}`$, and by (IT2) at most $`d`$ primes contain $`p`$. Using (ii) and $`\sigma\ge3`$,

```math
\sum_{\mathfrak p\in P}y_{\mathfrak p}\le d\sum_{p\in P_0}p^{-\sigma}\le d\sum_{m\ge2}m^{-\sigma}\le d\,2^{1-\sigma}.
```

Hence the sum over $`S`$ is at most $`\exp(2d\,2^{1-\sigma})=\exp(d\,2^{2-\sigma})`$. $`\square`$

**Claim 5.** $`\zeta_R(\sigma)\le\exp(d\,2^{2-\sigma})`$ in $`[0,\infty]`$.

*Proof.* By the definition of the [ideal zeta sum](../definitions/grh_ideal_zeta.md), $`\zeta_R(\sigma)`$ is the supremum, over finite sets $`T`$ of ideals of finite index of $`R`$, of $`\sum_{I\in T}|R/I|^{-\sigma}`$. Fix such a $`T`$ and let $`S=\{J_I:I\in T\}`$. By Claim 2(a), $`S`$ consists of nonzero ideals of $`\mathcal O`$. By Claim 3, $`I\mapsto J_I`$ is a bijection $`T\to S`$. By Claim 2(b), $`|R/I|=\mathfrak N(J_I)`$. Hence $`\sum_{I\in T}|R/I|^{-\sigma}=\sum_{J\in S}\mathfrak N(J)^{-\sigma}\le\exp(d\,2^{2-\sigma})`$ by Claim 4. Taking the supremum over $`T`$ proves the claim. $`\square`$

**Conclusion.** Put $`C=d\,2^{2-\sigma}=d\,2^{-u-v-2}`$. The map $`t\mapsto t^n`$ is monotone on $`[0,\infty]`$, so Claim 5 gives $`\zeta_R(\sigma)^n\le e^{nC}`$; for $`n=0`$ both sides equal $`1`$. The hypothesis $`nd\le2^v`$ gives

```math
nC=nd\,2^{-u-v-2}\le2^{-u-2}=:y,\qquad 0< y\le\tfrac14.
```

By convexity of the exponential, $`e^t\le(1-t)e^0+te^1=1+(e-1)t\le1+2t`$ for $`0\le t\le1`$. Therefore

```math
\zeta_R(\sigma)^n\le e^{nC}\le e^{y}\le1+2y=1+2^{-u-1}\le1+2^{-u}.
```

Since $`\sigma=u+v+4`$, this is the claim. $`\blacksquare`$

## Formalization

```lean
lemma idealZeta_intAdeles_pow_le u {v n} (h : n * Module.finrank ℚ E ≤ 2 ^ v) :
    idealZeta (Ô E) (u + v + 4) ^ n ≤ .ofReal (1 + 2⁻¹ ^ u)
```
