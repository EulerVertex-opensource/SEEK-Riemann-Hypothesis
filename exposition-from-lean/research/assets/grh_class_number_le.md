---
type: lemma
title: "A class number bound in terms of degree and discriminant"
status: draft
source:
  kind: note
depends_on: [lib_minkowski_bound]
uses_definitions: [grh_num_inf_places]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "classNumber_le"
  module: "Lib.General.NumberTheory.ClassNumberBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/ClassNumberBound.lean"
  lines: "10-24"
  statement_hash: "ba71f177e41b"
  proof_hash: "4947f3bb54ef"
---

## Statement

For every number field $`F`$ (a field of characteristic zero that is finite-dimensional over $`\mathbb Q`$), let $`n=[F:\mathbb Q]`$, let $`d_F\in\mathbb Z`$ be the discriminant of its ring of integers $`\mathcal O_F`$, and let $`h_F=|\mathrm{Cl}(\mathcal O_F)|`$ be its ideal class number. Then

```math
h_F\le \bigl(2^n|d_F|\bigr)^{n+1}.
```

Here $`|d_F|`$ is the nonnegative integer absolute value of $`d_F`$. The bound is an inequality of natural numbers.

## Proof

Put $`R=\mathcal O_F`$, $`D=|d_F|\in\mathbb N`$, and $`B=2^nD`$. Since $`F`$ is a number field, $`n\ge1`$. Write $`r_1`$ and $`r_2`$ for its numbers of real and complex places.

Let $`\mathcal E`$ be the set of $`\mathbb Q`$-embeddings $`F\hookrightarrow\mathbb C`$.
By [Definition A.35](../definitions/grh_num_inf_places.md), every infinite place
is of the form $`w_\varphi(x)=|\varphi(x)|`$ for a ring homomorphism
$`\varphi\colon F\to\mathbb C`$. Since $`|\varphi(1)|=w_\varphi(1)=1`$, the
idempotent $`\varphi(1)`$ equals $`1`$. Thus $`\varphi`$ is injective and fixes
$`\mathbb Q`$, so $`\varphi\in\mathcal E`$. Conversely, pulling back the complex
modulus along an embedding gives an absolute value on $`F`$ and hence an
infinite place by the definition. Thus $`\Phi\colon\mathcal E\to V^\infty(F)`$,
$`\varphi\mapsto w_\varphi`$, is well-defined and surjective.

The extension $`F/\mathbb Q`$ is finite and separable because $`\mathbb Q`$ has
characteristic zero. By the primitive element theorem, $`F=\mathbb Q(\alpha)`$
for some $`\alpha\in F`$. If $`f`$ is the minimal polynomial of $`\alpha`$, then
$`F\simeq\mathbb Q[X]/(f)`$ and $`\deg f=n`$. The map
$`\varphi\mapsto\varphi(\alpha)`$ identifies $`\mathcal E`$ with the roots of $`f`$
in $`\mathbb C`$. Each root gives an embedding by evaluation on
$`\mathbb Q[X]/(f)`$, and every embedding is determined by the image of
$`\alpha`$. Since $`f`$ is separable, the fundamental theorem of algebra gives
$`n`$ distinct roots. Hence $`|\mathcal E|=n`$, and surjectivity of $`\Phi`$ makes
$`V^\infty(F)`$ finite.

Write $`\bar\varphi`$ for the composite of $`\varphi`$ with complex conjugation.
It fixes $`\mathbb Q`$ and satisfies $`w_{\bar\varphi}=w_\varphi`$. To determine
the fiber, suppose $`w_\psi=w_\varphi`$ and put $`z=\varphi(\alpha)`$ and
$`u=\psi(\alpha)`$. Evaluating the absolute values at $`\alpha`$ and $`\alpha+1`$
gives $`|z|=|u|`$ and $`|z+1|=|u+1|`$. The identity

```math
2\mathrm{Re}(z)=|z+1|^2-|z|^2-1
```

gives $`\mathrm{Re}(z)=\mathrm{Re}(u)`$. Equality of moduli then
gives $`(\mathrm{Im}z)^2=(\mathrm{Im}u)^2`$, so $`u=z`$ or
$`u=\bar z`$. Since the embeddings are determined by the image of $`\alpha`$,
we have $`\psi=\varphi`$ or $`\psi=\bar\varphi`$. Thus
$`\Phi^{-1}(w_\varphi)=\{\varphi,\bar\varphi\}`$.

An embedding is fixed by conjugation exactly when its image lies in
$`\mathbb R`$. Hence a fiber containing a real embedding is a singleton,
and every other fiber consists of two nonreal embeddings. The type of
a place is therefore independent of its representative. With
$`\mathrm{mult}(w)=1`$ for a real place and $`\mathrm{mult}(w)=2`$
for a complex place, we have $`|\Phi^{-1}(w)|=\mathrm{mult}(w)`$ for
every infinite place $`w`$. Summing the fiber sizes and grouping by type gives

```math
[F:\mathbb Q]=|\mathcal E|=\sum_{w\in V^\infty(F)}|\Phi^{-1}(w)|
=\sum_{w\text{ infinite}}\mathrm{mult}(w)=r_1+2r_2.
```

In particular, $`r_2\le n`$.

By Minkowski's bound, every ideal class $`C`$ contains a nonzero integral ideal $`I`$ whose absolute norm $`k=N(I)`$ satisfies

```math
k\le \left(\frac4\pi\right)^{r_2}\frac{n!}{n^n}\sqrt D.
```

The norm $`k`$ is a positive integer because it counts the elements of the finite quotient by the ideal. We have $`n!\le n^n`$ since each factor of the factorial is at most the degree, and $`n^n>0`$. Also $`\pi\ge2`$ by the elementary lower bound on pi. Finally, $`\sqrt D\le D`$: if $`D=0`$ this is equality, and otherwise $`D\ge1`$, so the square root of a real number at least one is at most the number itself. Consequently, interpreting these quantities in $`\mathbb R`$,

```math
k\le 2^{r_2}D\le 2^nD=B.
```

Thus every class has such a representative with $`1\le k\le B`$.

For this ideal $`I`$, the principal ideal $`(k)`$ is contained in $`I`$ because $`R/I`$ is an additive group of order $`k`$. Multiplication by $`k`$ annihilates this group, so $`k\in I`$. Since $`F`$ has characteristic zero and $`k>0`$, the image of $`k`$ in $`R=\mathcal O_F`$ is nonzero. Thus $`(k)\ne0`$.

The ring $`R`$ is a Dedekind domain by
[Sharifi's Corollary 2.2.7](https://www.math.ucla.edu/~sharifi/notes/algnum-ch02.html#heading-statement-2.2.7).
By [Definition 2.2.1 of the same notes](https://www.math.ucla.edu/~sharifi/notes/algnum-ch02.html#heading-def:Dedekind_dom),
each nonzero prime ideal of $`R`$ is maximal. By
[Sharifi's Theorem 2.2.11](https://www.math.ucla.edu/~sharifi/notes/algnum-ch02.html#heading-thm:uniq_fact_prim_ideals_Ded_dom),
each nonzero ideal of $`R`$ factors uniquely into nonzero prime ideals with nonnegative exponents, only finitely many of which are nonzero. The empty product is $`R`$.

We first show that for nonzero ideals $`A_0\subseteq B_0`$ there is a nonzero integral ideal $`C_0`$ with $`A_0=B_0C_0`$. Write

```math
A_0=\prod_{\mathfrak p}\mathfrak p^{e_{\mathfrak p}},
\qquad B_0=\prod_{\mathfrak p}\mathfrak p^{f_{\mathfrak p}},
```

where the products range over the nonzero prime ideals of $`R`$.
For each such prime $`\mathfrak p`$, the localization $`R_{\mathfrak p}`$ is a discrete valuation ring by
[Sharifi's Theorem 2.3.5](https://www.math.ucla.edu/~sharifi/notes/algnum-ch02.html#heading-Noeth_dom_Ded_iff_localiz_DVR).
Its maximal ideal $`\mathfrak pR_{\mathfrak p}`$ is nonzero and principal, say generated by $`\pi`$. Indeed, the fractions with numerator in $`\mathfrak p`$ form the proper ideal $`\mathfrak pR_{\mathfrak p}`$, and all other fractions are units.

Every other nonzero prime $`\mathfrak q`$ contains an element outside $`\mathfrak p`$ by maximality, so $`\mathfrak qR_{\mathfrak p}=R_{\mathfrak p}`$. Extending the factorizations and the inclusion to $`R_{\mathfrak p}`$ gives

```math
\pi^{e_{\mathfrak p}}R_{\mathfrak p}
=A_0R_{\mathfrak p}\subseteq B_0R_{\mathfrak p}
=\pi^{f_{\mathfrak p}}R_{\mathfrak p}.
```

If $`e_{\mathfrak p}<f_{\mathfrak p}`$, cancellation gives $`1\in\pi R_{\mathfrak p}`$, a contradiction. Thus $`C_0=\prod_{\mathfrak p}\mathfrak p^{e_{\mathfrak p}-f_{\mathfrak p}}`$ is a nonzero integral ideal and $`A_0=B_0C_0`$.

Apply this to $`(k)\subseteq I`$ to obtain $`(k)=I\mathfrak b`$. Factor $`\mathfrak b=\prod_{i=1}^{r}\mathfrak p_i^{m_i}`$ with distinct $`\mathfrak p_i`$ and $`m_i\ge1`$. If $`r=0`$, then $`I=(k)`$ and $`a=0`$ works. Suppose $`r\ge1`$, and set

```math
\mathfrak p=\prod_{j=1}^{r}\mathfrak p_j,\qquad
\mathfrak q_i=\prod_{j\ne i}\mathfrak p_j.
```

The inclusion $`I\mathfrak p\subseteq I\mathfrak q_i`$ is strict because the exponent of $`\mathfrak p_i`$ in the former factorization is greater by one. Choose $`a_i\in I\mathfrak q_i\setminus I\mathfrak p`$ and set $`a=\sum_i a_i\in I`$.

Fix $`i`$ and suppose $`a\in I\mathfrak p_i`$. For every $`j\ne i`$, the product defining $`\mathfrak q_j`$ contains $`\mathfrak p_i`$ as a factor, so $`a_j\in I\mathfrak p_i`$. Subtracting these summands gives $`a_i\in I\mathfrak p_i`$. By distinctness and maximality, each $`\mathfrak p_j`$ with $`j\ne i`$ contains an element outside $`\mathfrak p_i`$. Their product belongs to $`\mathfrak q_i`$ and lies outside $`\mathfrak p_i`$ by primality. For $`r=1`$ this product is $`1`$. Maximality gives $`\mathfrak p_i+\mathfrak q_i=R`$. Write $`1=u+v`$ with $`u\in\mathfrak p_i`$ and $`v\in\mathfrak q_i`$. Since $`a_i`$ belongs to both $`I\mathfrak p_i`$ and $`I\mathfrak q_i`$, both terms in $`a_i=ua_i+va_i`$ belong to $`I\mathfrak p_i\mathfrak q_i=I\mathfrak p`$, contrary to the choice of $`a_i`$. Hence $`a\notin I\mathfrak p_i`$ for every $`i`$, so $`a\ne0`$.

Apply the divisibility argument to $`(a)\subseteq I`$ to obtain $`(a)=I\mathfrak c`$. For every $`i`$, an inclusion $`\mathfrak c\subseteq\mathfrak p_i`$ would force $`a\in I\mathfrak p_i`$. Thus $`\mathfrak c\not\subseteq\mathfrak p_i`$ for every $`i`$. If $`\mathfrak b+\mathfrak c`$ were proper, it would be nonzero and a prime factor $`\mathfrak q`$ would contain it. The inclusion $`\prod_i\mathfrak p_i^{m_i}\subseteq\mathfrak q`$ and primality imply $`\mathfrak p_i\subseteq\mathfrak q`$ for some $`i`$. Maximality gives $`\mathfrak p_i=\mathfrak q`$, contradicting $`\mathfrak c\not\subseteq\mathfrak p_i`$. Therefore $`\mathfrak b+\mathfrak c=R`$, and

```math
(k,a)=(k)+(a)=I\mathfrak b+I\mathfrak c=I(\mathfrak b+\mathfrak c)=I.
```

Consider the finite set

```math
S=\coprod_{k=1}^{B}R/(k).
```

Send a pair $`(k,\bar a)`$ to the ideal class of $`(k,a)`$, where $`a`$ is any representative of $`\bar a`$. This is well-defined: if $`a'=a+kb`$, then $`a'\in(k,a)`$ and $`a=a'-kb\in(k,a')`$, giving $`(k,a')=(k,a)`$. Moreover, $`(k,a)`$ is nonzero because it contains the nonzero element $`k`$. The preceding construction of $`I=(k,a)`$ shows that this map onto $`\mathrm{Cl}(R)`$ is surjective. By the cardinality bound for surjections from finite sets,

```math
h_F\le |S|=\sum_{k=1}^{B}|R/(k)|.
```

We now show that $`R=\mathcal O_F`$ is a free $`\mathbb Z`$-module of rank $`n=[F:\mathbb Q]`$. The characteristic-zero embeddings identify $`\mathbb Z\subseteq\mathbb Q\subseteq F`$. The ring of integers $`\mathcal O_F`$ is the integral closure of $`\mathbb Z`$ in $`F`$, consisting of the elements that satisfy a monic polynomial of positive degree in $`\mathbb Z[X]`$.

First, an element $`\alpha\in F`$ belongs to $`\mathcal O_F`$ if and only if there is a finitely generated nonzero $`\mathbb Z`$-submodule $`M\subseteq F`$ with $`\alpha M\subseteq M`$.

- If $`\alpha^k+\sum_{j=0}^{k-1}a_j\alpha^j=0`$ with $`k\ge1`$ and $`a_j\in\mathbb Z`$, take $`M=\sum_{j=0}^{k-1}\mathbb Z\alpha^j`$. This module is finitely generated and contains $`1=\alpha^0`$. It satisfies $`\alpha M\subseteq M`$ because $`\alpha^k=-\sum_{j=0}^{k-1}a_j\alpha^j\in M`$.
- Conversely, suppose that $`M=\sum_{i=1}^m\mathbb Z u_i`$ is nonzero and $`\alpha M\subseteq M`$. For each $`1\le i\le m`$, write $`\alpha u_i=\sum_{j=1}^m c_{ij}u_j`$ with $`c_{ij}\in\mathbb Z`$. Put $`C=(c_{ij})\in M_m(\mathbb Z)`$ and $`u=(u_1,\dots,u_m)^T\in F^m`$. Then $`(\alpha I_m-C)u=0`$. Left multiplication by the adjugate $`\mathrm{adj}(\alpha I_m-C)\in M_m(F)`$ gives $`\det(\alpha I_m-C)u_i=0`$ for each $`i`$. Some $`u_i`$ is nonzero, so $`\det(\alpha I_m-C)=0`$ in the field $`F`$. Expanding $`\det(XI_m-C)`$ gives a monic polynomial of degree $`m\ge1`$ in $`\mathbb Z[X]`$ that annihilates $`\alpha`$. Hence $`\alpha\in\mathcal O_F`$.

Every $`a\in\mathbb Z`$ is a root of $`X-a`$, so $`\mathbb Z\subseteq\mathcal O_F`$. If $`\alpha,\beta\in\mathcal O_F`$ satisfy monic integer polynomials of degrees $`k,\ell\ge1`$, then the finitely generated $`\mathbb Z`$-submodule

```math
M=\sum_{i=0}^{k-1}\sum_{j=0}^{\ell-1}\mathbb Z\alpha^i\beta^j\subseteq F
```

contains $`1\ne0`$ and is stable under multiplication by $`\alpha`$ and by $`\beta`$. It is therefore stable under multiplication by $`\alpha-\beta`$, $`\alpha+\beta`$, and $`\alpha\beta`$. The characterization gives $`\alpha-\beta,\alpha+\beta,\alpha\beta\in\mathcal O_F`$. Thus $`\mathcal O_F`$ is a subring of $`F`$ containing $`\mathbb Z`$, and in particular a $`\mathbb Z`$-submodule of $`F`$.

Next, let $`\gamma\in F`$. Since $`\dim_{\mathbb Q}F=n<\infty`$, the elements $`1,\gamma,\dots,\gamma^n`$ are linearly dependent over $`\mathbb Q`$. Hence $`\gamma`$ satisfies a monic polynomial

```math
f(X)=X^k+c_{k-1}X^{k-1}+\cdots+c_0\in\mathbb Q[X]
\qquad(k\ge1).
```

Choose $`m\in\mathbb Z_{>0}`$ such that $`mc_j\in\mathbb Z`$ for every $`0\le j\le k-1`$, for example the product of the positive denominators of the $`c_j`$. Multiplying $`f(\gamma)=0`$ by $`m^k`$ gives

```math
(m\gamma)^k+(mc_{k-1})(m\gamma)^{k-1}+\cdots+(m^k c_0)=0.
```

The coefficients $`m^{k-j}c_j=m^{k-j-1}(mc_j)`$ belong to $`\mathbb Z`$, so $`m\gamma\in\mathcal O_F`$. Starting from any $`\mathbb Q`$-basis $`(e_1,\dots,e_n)`$ of $`F`$, choose $`m_j\in\mathbb Z_{>0}`$ with $`b_j=m_je_j\in\mathcal O_F`$. The resulting $`(b_1,\dots,b_n)`$ is a $`\mathbb Q`$-basis of $`F`$ contained in $`\mathcal O_F`$.

For $`x\in F`$, write $`\mathrm{Tr}_{F/\mathbb Q}(x)\in\mathbb Q`$ for the trace of the $`\mathbb Q`$-linear map $`\mu_x:F\to F`$ given by $`y\mapsto xy`$. We show that this trace takes integer values on $`\mathcal O_F`$. Let $`\alpha\in\mathcal O_F`$ satisfy $`f(\alpha)=0`$ for some monic $`f\in\mathbb Z[X]`$, and let

```math
p(X)=X^k+c_{k-1}X^{k-1}+\cdots+c_0\in\mathbb Q[X]
\qquad(k\ge1)
```

be its monic minimal polynomial over $`\mathbb Q`$. Division in $`\mathbb Q[X]`$ gives $`f=pg`$ for some monic $`g\in\mathbb Q[X]`$.

Let $`a,b\in\mathbb Z_{>0}`$ be minimal such that $`p_0=ap=\sum_{i=0}^k r_iX^i`$ and $`g_0=bg=\sum_{j=0}^{\ell}s_jX^j`$ belong to $`\mathbb Z[X]`$. Since $`r_k=a`$ and $`s_\ell=b`$, a prime dividing all the coefficients of either polynomial would divide its clearing denominator, contradicting minimality. If $`ab>1`$, choose a prime $`q\mid ab`$. Then $`q`$ divides every coefficient of $`p_0g_0=abf`$. Let $`i_0`$ and $`j_0`$ be the smallest indices with $`q\nmid r_{i_0}`$ and $`q\nmid s_{j_0}`$, respectively. The coefficient of $`X^{i_0+j_0}`$ satisfies

```math
\sum_{i+j=i_0+j_0}r_is_j\equiv r_{i_0}s_{j_0}\not\equiv0\pmod q,
```

a contradiction. Hence $`ab=1`$, so $`a=1`$ and $`p=p_0\in\mathbb Z[X]`$. In particular, $`c_{k-1}\in\mathbb Z`$.

Put $`E=\mathbb Q(\alpha)\subseteq F`$. The family $`(1,\alpha,\dots,\alpha^{k-1})`$ is a $`\mathbb Q`$-basis of $`E`$, so $`[E:\mathbb Q]=k`$. Multiplicativity of degrees in the tower $`\mathbb Q\subseteq E\subseteq F`$ gives $`d=[F:E]=n/k\in\mathbb Z_{>0}`$. For an $`E`$-basis $`(z_1,\dots,z_d)`$ of $`F`$, the family $`(\alpha^i z_t : 0\le i\le k-1,\,1\le t\le d)`$ is a $`\mathbb Q`$-basis of $`F`$. For each $`t`$,

```math
\mu_\alpha(\alpha^i z_t)=\alpha^{i+1}z_t\quad(0\le i\le k-2),
\qquad
\mu_\alpha(\alpha^{k-1}z_t)=-\sum_{i=0}^{k-1}c_i(\alpha^i z_t).
```

Thus the matrix of $`\mu_\alpha`$ in this basis is block diagonal with $`d`$ identical $`k\times k`$ blocks, each of trace $`-c_{k-1}`$. Therefore

```math
\mathrm{Tr}_{F/\mathbb Q}(\alpha)=-dc_{k-1}\in\mathbb Z.
```

Define the $`\mathbb Q`$-linear map $`T:F\to\mathrm{Hom}_{\mathbb Q}(F,\mathbb Q)`$ by $`T(x)(y)=\mathrm{Tr}_{F/\mathbb Q}(xy)`$. If $`x\in\ker T`$ were nonzero, taking $`y=x^{-1}`$ would give

```math
0=T(x)(x^{-1})=\mathrm{Tr}_{F/\mathbb Q}(1_F)
=\mathrm{tr}(\mathrm{id}_F)=n.
```

This contradicts $`n\ge1`$ and $`\mathrm{char}\mathbb Q=0`$. Since $`F`$ and $`\mathrm{Hom}_{\mathbb Q}(F,\mathbb Q)`$ both have dimension $`n`$ over $`\mathbb Q`$, the map $`T`$ is an isomorphism. Let $`(\varphi_1,\dots,\varphi_n)`$ be the dual basis to $`(b_1,\dots,b_n)`$, so $`\varphi_i(b_j)=\delta_{ij}`$. Put $`b_i^*=T^{-1}(\varphi_i)\in F`$ for $`1\le i\le n`$. Since $`T^{-1}`$ is an isomorphism, $`(b_1^*,\dots,b_n^*)`$ is a $`\mathbb Q`$-basis of $`F`$ and satisfies

```math
\mathrm{Tr}_{F/\mathbb Q}(b_i^*b_j)=\varphi_i(b_j)=\delta_{ij}
\qquad(1\le i,j\le n).
```

Set

```math
L_0=\sum_{j=1}^n\mathbb Z b_j,\qquad L_1=\sum_{i=1}^n\mathbb Z b_i^*.
```

The two bases are linearly independent over $`\mathbb Q`$ and hence over $`\mathbb Z`$. Thus $`L_0\cong\mathbb Z^n`$ and $`L_1\cong\mathbb Z^n`$ are free $`\mathbb Z`$-modules of rank $`n`$. Since each $`b_j`$ belongs to the $`\mathbb Z`$-submodule $`\mathcal O_F`$, we have $`L_0\subseteq\mathcal O_F`$. For $`x\in\mathcal O_F`$, write $`x=\sum_{i=1}^n q_i b_i^*`$ with unique $`q_i\in\mathbb Q`$. Each $`xb_j`$ belongs to $`\mathcal O_F`$ because $`\mathcal O_F`$ is a subring. By linearity of the trace, the dual basis identity, and the integrality of the trace on $`\mathcal O_F`$,

```math
q_j=\sum_{i=1}^n q_i\mathrm{Tr}_{F/\mathbb Q}(b_i^*b_j)
=\mathrm{Tr}_{F/\mathbb Q}(xb_j)\in\mathbb Z
\qquad(1\le j\le n).
```

Hence $`x\in L_1`$, giving

```math
L_0\subseteq\mathcal O_F\subseteq L_1.
```

Since $`\mathbb Z`$ is a principal ideal domain and $`L_1`$ is free of rank $`n`$, its submodule $`\mathcal O_F`$ is free of some finite rank $`r\le n`$ [Lang, *Algebra*, Ch. III, §7, Theorem 7.1 and Corollary 7.2, pp. 146–147]. Let $`(w_1,\dots,w_r)`$ be a $`\mathbb Z`$-basis of $`\mathcal O_F`$.

- If $`\sum_{i=1}^r\lambda_iw_i=0`$ with $`\lambda_i\in\mathbb Q`$, multiplying by a positive common denominator $`D\in\mathbb Z_{>0}`$ gives $`\sum_{i=1}^r(D\lambda_i)w_i=0`$ with $`D\lambda_i\in\mathbb Z`$. The basis property forces $`D\lambda_i=0`$, hence $`\lambda_i=0`$, for all $`i`$. Thus the $`w_i`$ are linearly independent over $`\mathbb Q`$.
- Each $`b_j\in L_0\subseteq\mathcal O_F`$ is a $`\mathbb Z`$-linear combination of the $`w_i`$, and hence a $`\mathbb Q`$-linear combination. Since the $`b_j`$ span $`F`$ over $`\mathbb Q`$, the $`w_i`$ do as well.

Thus $`(w_1,\dots,w_r)`$ is a $`\mathbb Q`$-basis of $`F`$, so $`r=\dim_{\mathbb Q}F=[F:\mathbb Q]`$. This proves that $`\mathcal O_F`$ is a free $`\mathbb Z`$-module of rank $`[F:\mathbb Q]`$.

An integral basis identifies $`R/kR`$ additively with $`(\mathbb Z/k\mathbb Z)^n`$, so for every positive $`k`$ its cardinality is $`k^n`$. This is also the formula for the absolute norm of a principal ideal generated by a positive integer, since the absolute norm of $`(k)`$ is the cardinality of its quotient. Using the disjoint-union cardinality formula, we obtain

```math
h_F\le\sum_{k=1}^{B}k^n
\le\sum_{k=1}^{B}B^n
=B\,B^n
=B^{n+1}.
```

The middle inequality follows from $`k\le B`$ for each index, and the last equality follows from the definition of natural powers. Substituting $`B=2^nD`$ proves the asserted bound.

*Results from the literature on which this result depends:* Minkowski bound for ideal classes [Neukirch, *Algebraic Number Theory*, Ch. I, §5, Exercise 3, p. 34, with the proof of Thm. (6.3), p. 36].

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/ClassNumberBound.lean#L10-L24)

```lean
lemma classNumber_le F [Field F] [NumberField F] :
    classNumber F ≤ (2 ^ finrank ℚ F * (discr F).natAbs) ^ (finrank ℚ F + 1) := by
  have {B} (n : Ioc 0 B) := (span {(n : 𝓞 F)}).absNorm_ne_zero_iff.1 (by aesop)
  grw [classNumber, ← card_eq_fintype_card, (card_le_card_of_surjective (fun x ↦ .mk0
    ⟨span {↑x.1, x.2.out}, by simp; grind⟩) fun C ↦ ?_).trans_eq (@card_sigma _ _ _ this),
    Finset.sum_le_sum fun n _ ↦ (absNorm_span_natCast n.1).trans_le (by grw [n.2.2])]
  simpa [RingOfIntegers.rank] using pow_succ'.ge
  obtain ⟨I, rfl, hI⟩ := exists_ideal_in_class_of_norm_le C
  have := absNorm_pos_of_nonZeroDivisors I
  cases IsDedekindDomain.exists_sup_span_eq I.1.span_singleton_absNorm_le (by aesop)
  use ⟨⟨_, this, ?_⟩, ‹𝓞 F›⟩
  simp_all [← comap_map_quotientMk, span_insert]
  rify
  grw [hI, factorial_le_pow, ← two_le_pi, sqrt_le_self_iff.2 (mod_cast by grind)]; ring
  bound [InfinitePlace.card_add_two_mul_card_eq_rank F]
```
