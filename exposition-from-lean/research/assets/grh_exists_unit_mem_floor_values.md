---
type: lemma
title: "Non-orthogonal finite Bessel vectors give an integral unit among the floor values"
status: draft
source:
  kind: note
depends_on: [grh_gap_exists_is_primitive_matrix_mul]
uses_definitions: [grh_semilocal_field, grh_integral_place, grh_integral_place_r, grh_shape_form, grh_split_gram, grh_level_2, grh_is_std_level, grh_integral_place_phase, grh_floor_values, grh_is_lattice_level, grh_bessel_u, grh_fi_level, grh_e_star, grh_close_pairs, grh_is_valuation_pair, grh_place_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IntegralPlace.IsStdLevel.exists_unit_mem_floorValues"
  module: "New.Filling.TopFloor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/TopFloor.lean"
  lines: "218-234"
---

## Statement

Let $`A`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with an involution and an [integral place](../definitions/grh_integral_place.md) structure $`P`$, with [integral subring](../definitions/grh_integral_place_r.md) $`R`$, modulus $`\mathrm{mod}_A`$ and Haar volume $`\mathrm{vol}`$. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape, and $`T\in\mathrm{Mat}_{\kappa\sqcup\{*\}}(A)`$ a [square matrix](../definitions/grh_shape_form.md) whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is a Hermitian unit; write $`G=U(J_T)`$. Let $`F\in\mathcal L(\iota,T,m+1)`$ be a [level](../definitions/grh_level_2.md) that is a [standard level](../definitions/grh_is_std_level.md), with unit $`g`$. For $`a\in A^\times`$ let $`\Gamma_{J_T}(a)`$ be the principal congruence subgroup of the $`x\in G`$ whose matrix lies in $`\mathrm{GL}(R)`$ and for which every entry of $`a^{-1}(x-1)`$ lies in $`R`$. Write $`K_F(g)=\Gamma_{J_T}(g)`$, and let $`Z`$ be a subgroup of $`G`$ with $`K_F(g)\le Z\le\Gamma_{J_T}(1)`$.

Let $`\chi_g`$ be the [Bessel phase](../definitions/grh_integral_place_phase.md), and let $`W_Z\colon G\to\mathbb C^{\mathcal C_Z}`$ be the finite Bessel vector of $`Z`$: $`\mathcal C_Z`$ is the finite set of right cosets $`K_F(g)a`$ with $`a\in Z`$, each coset $`c`$ has a fixed representative $`a_c\in Z`$, $`W_Z(y)_c=\chi_g(ya_c^{-1})`$, and $`\mathbb C^{\mathcal C_Z}`$ carries the standard Hermitian inner product. Let $`a\in\{0,\ldots,\varrho-1\}`$ and $`x,y,z\in G`$ with $`\langle W_Z(x),W_Z(z)\rangle\ne0`$. Then there is a unit $`c\in A^\times`$ with

```math
c\in R,\qquad c\in\mathfrak g_a(x,xy),\qquad \mathrm{vol}\bigl(\mathfrak g_a(x,xy)\bigr)\le\mathrm{mod}_A(c),
```

where $`\mathfrak g_a(x,xy)\subseteq A`$ is the set of [floor values](../definitions/grh_floor_values.md) of $`F`$.

## Proof

Notation. $`I=\{0,\ldots,\varrho-1\}\sqcup M\sqcup\{0,\ldots,\varrho-1\}`$ is the full index set, $`M=\kappa\sqcup\{*\}`$, and elements of $`G`$ are identified with their matrices in $`\mathrm{GL}_I(A)`$, acting on column vectors in $`A^I`$. Write $`\ell\colon I\to\mathbb N`$ for the [level function](../definitions/grh_fi_level.md): $`\ell=c`$ on index $`c`$ of the first block, $`\ell=\varrho`$ on $`M`$, and $`\ell(e_c^*)=2\varrho-c`$ on the [last block](../definitions/grh_e_star.md). $`\mathsf U`$ is the [Bessel unipotent subgroup](../definitions/grh_bessel_u.md): $`u\in\mathsf U`$ iff $`u\in G`$ and $`u_{pq}=\delta_{pq}`$ whenever $`\ell(p)\ge\ell(q)`$. Since $`F`$ is a standard level, it is in particular a [lattice level](../definitions/grh_is_lattice_level.md). So its ball is $`\mathcal B_F=R^I`$, and by the definition of [close pairs](../definitions/grh_close_pairs.md) and of the [floor values](../definitions/grh_floor_values.md),

```math
\mathfrak g_a(x,xy)=\bigl\{w(e_a^*)\ :\ w\in A^I,\ x^{-1}w\in R^I,\ g^{-1}(x^{-1}w-(xy)^{-1}w)\in R^I,\ w(e_c^*)=0\ \text{for all}\ c< a\bigr\}.
```

Throughout, $`i:=e_a^*`$ (here $`0\le a<\varrho`$). The ring $`A`$ is commutative.

**Claim 1.** There is $`u\in\mathsf U`$ with $`ux\in\Gamma_{J_T}(1)`$; in particular $`ux`$ has all its entries in $`R`$.

*Proof.* The standard Hermitian inner product is $`\langle W_Z(x),W_Z(z)\rangle=\sum_{c\in\mathcal C_Z}\overline{W_Z(x)_c}\,W_Z(z)_c`$. Since it is nonzero, some term is nonzero, so $`W_Z(x)_c=\chi_g(xa_c^{-1})\ne0`$ for some coset $`c`$. By the definition of the [Bessel phase](../definitions/grh_integral_place_phase.md), $`\chi_g`$ vanishes at $`xa_c^{-1}`$ unless the set $`S_{g,xa_c^{-1}}`$ is nonempty. So there is $`v\in\mathsf U`$ with $`v^{-1}xa_c^{-1}\in\Gamma_{J_T}(g)`$. Now $`\Gamma_{J_T}(g)\subseteq\Gamma_{J_T}(1)`$: an element $`k`$ of $`\Gamma_{J_T}(g)`$ lies in $`G\cap\mathrm{GL}_I(R)`$, so $`k-1`$ has entries in $`R`$. Also $`a_c\in Z\le\Gamma_{J_T}(1)`$, and $`\Gamma_{J_T}(1)`$ is a subgroup. Put $`u=v^{-1}\in\mathsf U`$ ($`\mathsf U`$ is a subgroup). Then $`ux=(v^{-1}xa_c^{-1})\,a_c\in\Gamma_{J_T}(1)\subseteq\mathrm{GL}_I(R)`$. $`\square`$

**Claim 2.** Let $`n`$ be a finite index set, $`\mathrm{wt}\colon n\to\mathbb N`$, and $`b\in\mathrm{GL}_n(A)`$ block upper triangular for $`\mathrm{wt}`$, that is, $`b_{pq}=0`$ whenever $`\mathrm{wt}(q)<\mathrm{wt}(p)`$. Then $`b^{-1}`$ is block upper triangular for $`\mathrm{wt}`$.

*Proof.* Let $`p,q`$ with $`\mathrm{wt}(q)<\mathrm{wt}(p)`$. Put $`s=\mathrm{wt}(q)`$, $`S=\{r:\mathrm{wt}(r)\le s\}`$ and $`S'=n\setminus S`$, so $`q\in S`$ and $`p\in S'`$. For $`r\in S'`$ and $`r'\in S`$ we have $`\mathrm{wt}(r')\le s<\mathrm{wt}(r)`$, so $`b_{rr'}=0`$. In block form along $`n=S\sqcup S'`$ this reads $`b=\begin{pmatrix}b_{SS}&b_{SS'}\\0&b_{S'S'}\end{pmatrix}`$. Write $`d=b^{-1}=\begin{pmatrix}d_{SS}&d_{SS'}\\d_{S'S}&d_{S'S'}\end{pmatrix}`$. The $`(S,S)`$ and $`(S',S)`$ blocks of $`db=1`$ give $`d_{SS}b_{SS}=1`$ and $`d_{S'S}b_{SS}=0`$. By multiplicativity of the determinant over the commutative ring $`A`$, $`\det d_{SS}\det b_{SS}=1`$, so $`b_{SS}`$ is invertible and its left inverse $`d_{SS}`$ is also a right inverse: $`b_{SS}d_{SS}=1`$. Hence $`d_{S'S}=d_{S'S}(b_{SS}d_{SS})=(d_{S'S}b_{SS})d_{SS}=0`$, and in particular $`d_{pq}=0`$. $`\square`$

**Claim 3.** If $`j\in I`$ satisfies $`\ell(j)\ge\ell(i)=2\varrho-a`$, then $`j=e_c^*`$ for some $`c\le a`$; and $`j=i`$ iff $`c=a`$.

*Proof.* Since $`a\le\varrho-1`$, $`2\varrho-a\ge\varrho+1`$. Indices of the first block have level $`<\varrho`$, and indices of $`M`$ have level $`\varrho`$, so $`j=e_c^*`$ is in the last block. Then $`2\varrho-c\ge2\varrho-a`$ gives $`c\le a`$. $`\square`$

**Claim 4 (primitive basis change).** Let $`X`$ be the $`(I\sqcup I)\times I`$ matrix whose upper block is $`x^{-1}`$ and whose lower block is $`g^{-1}\bigl(x^{-1}-(xy)^{-1}\bigr)`$. There are $`b\in\mathrm{GL}_I(A)`$ and an $`I\times(I\sqcup I)`$ matrix $`L`$ with entries in $`R`$ such that:

- (a) $`b_{pq}=0`$ whenever $`\ell(q)<\ell(p)`$, and likewise $`(b^{-1})_{pq}=0`$ whenever $`\ell(q)<\ell(p)`$;
- (b) $`Xb`$ has all entries in $`R`$; that is, $`x^{-1}b`$ and $`g^{-1}(x^{-1}-(xy)^{-1})b`$ have entries in $`R`$;
- (c) $`LX=b^{-1}`$;
- (d) $`b_{e_c^*,i}=0`$ for every $`c< a`$.

*Proof.* The matrix $`X`$ has the left inverse $`(x\mid0)`$ over $`A`$, since $`(x\mid 0)X=xx^{-1}=1`$. The subring $`R=O`$ of the semilocal field $`A`$ is a [valuation pair](../definitions/grh_is_valuation_pair.md) (an axiom of a [semilocal field](../definitions/grh_semilocal_field.md); $`R`$ is the [integral subring](../definitions/grh_integral_place_r.md)). By [making a left-invertible matrix primitive by a block triangular change of basis](grh_gap_exists_is_primitive_matrix_mul.md), applied with weight $`\mathrm{wt}=\ell`$, there is $`b\in\mathrm{GL}_I(A)`$, block upper triangular for $`\ell`$, such that $`Xb`$ has entries in $`R`$ and has a left inverse $`L`$ with entries in $`R`$, so $`LXb=1`$. Claim 2 gives the second half of (a). Multiplying $`LXb=1`$ on the right by $`b^{-1}`$ gives (c). For (d): if $`c< a`$ then $`\ell(i)=2\varrho-a<2\varrho-c=\ell(e_c^*)`$, so $`b_{e_c^*,i}=0`$ by (a). $`\square`$

**Claim 5.** Let $`w\in A^I`$ with $`w(e_c^*)=0`$ for all $`c< a`$. Then $`(b^{-1}w)_i=(b^{-1})_{ii}\,w_i`$. Moreover $`b_{ii}`$ is a unit of $`A`$ with inverse $`(b^{-1})_{ii}`$.

*Proof.* $`(b^{-1}w)_i=\sum_j(b^{-1})_{ij}w_j`$. Let $`j\ne i`$. If $`\ell(j)<\ell(i)`$, then $`(b^{-1})_{ij}=0`$ by Claim 4(a). Otherwise $`\ell(j)\ge\ell(i)`$, so by Claim 3 $`j=e_c^*`$ with $`c< a`$, and then $`w_j=0`$. Only the term $`j=i`$ survives. For the second assertion take $`w=be_i`$, the $`i`$-th column of $`b`$. It satisfies the hypothesis by Claim 4(d), and $`b^{-1}w=e_i`$. So $`1=(b^{-1})_{ii}b_{ii}`$, and $`A`$ is commutative. $`\square`$

**Claim 6.** $`b_{ii}\in R`$.

*Proof.* Take $`u`$ from Claim 1. The matrices $`ux`$ and $`x^{-1}b`$ have entries in $`R`$ (Claim 1 and Claim 4(b)), so $`ub=(ux)(x^{-1}b)`$ has entries in $`R`$. Now $`(ub)_{ii}=\sum_j u_{ij}b_{ji}`$. For $`\ell(j)\le\ell(i)`$ we have $`u_{ij}=\delta_{ij}`$ because $`u\in\mathsf U`$. For $`\ell(j)>\ell(i)`$, Claim 3 gives $`j=e_c^*`$ with $`c< a`$, so $`b_{ji}=0`$ by Claim 4(d). Hence $`(ub)_{ii}=b_{ii}`$, and $`b_{ii}\in R`$. $`\square`$

**Claim 7.** $`b_{ii}\in\mathfrak g_a(x,xy)`$.

*Proof.* Let $`w=be_i`$. Then $`x^{-1}w=(x^{-1}b)e_i`$ and $`g^{-1}(x^{-1}w-(xy)^{-1}w)=\bigl(g^{-1}(x^{-1}-(xy)^{-1})b\bigr)e_i`$ are the $`i`$-th columns of the two blocks of $`Xb`$. By Claim 4(b) both lie in $`R^I=\mathcal B_F`$. By Claim 4(d), $`w(e_c^*)=b_{e_c^*,i}=0`$ for $`c< a`$. So $`w(e_a^*)=w_i=b_{ii}`$ is a floor value. $`\square`$

**Claim 8.** $`\mathrm{vol}\bigl(\mathfrak g_a(x,xy)\bigr)\le\mathrm{mod}_A(b_{ii})`$.

*Proof.* Put $`d=(b^{-1})_{ii}=b_{ii}^{-1}\in A^\times`$ (Claim 5). Let $`t\in\mathfrak g_a(x,xy)`$, say $`t=w(e_a^*)`$ with $`w`$ as in the description above. Then $`Xw`$ has upper block $`x^{-1}w\in R^I`$ and lower block $`g^{-1}(x^{-1}w-(xy)^{-1}w)\in R^I`$, so $`Xw\in R^{I\sqcup I}`$. By Claim 4(c), $`b^{-1}w=L(Xw)\in R^I`$, since $`L`$ has entries in $`R`$. By Claim 5, $`dt=(b^{-1})_{ii}w_i=(b^{-1}w)_i\in R`$. Hence $`\mathfrak g_a(x,xy)\subseteq\{t\in A:dt\in R\}=m_d^{-1}(R)`$, where $`m_d(t)=dt`$.

Apply the modulus axiom of the [place structure](../definitions/grh_place_2.md) to the one-point index set, with the $`1\times1`$ matrix $`(d)`$, whose determinant $`d`$ is a unit. It gives $`(m_d)_*\mathrm{vol}=\mathrm{mod}_A(d)^{-1}\mathrm{vol}`$. The set $`R`$ is open, hence Borel, and $`\mathrm{vol}(R)=1`$ by the semilocal field axioms. So $`\mathrm{vol}(m_d^{-1}(R))=\mathrm{mod}_A(d)^{-1}`$. Since $`\mathrm{mod}_A`$ is a multiplicative monoid homomorphism to $`[0,\infty]`$, $`\mathrm{mod}_A(d)\mathrm{mod}_A(b_{ii})=\mathrm{mod}_A(1)=1`$. This forces $`\mathrm{mod}_A(d)\notin\{0,\infty\}`$ and $`\mathrm{mod}_A(d)^{-1}=\mathrm{mod}_A(b_{ii})`$. By monotonicity of the (outer) measure, $`\mathrm{vol}(\mathfrak g_a(x,xy))\le\mathrm{vol}(m_d^{-1}(R))=\mathrm{mod}_A(b_{ii})`$. $`\square`$

**Conclusion.** Let $`c:=b_{ii}`$. It is a unit of $`A`$ by Claim 5. We have $`c\in R`$ by Claim 6, $`c\in\mathfrak g_a(x,xy)`$ by Claim 7, and $`\mathrm{vol}(\mathfrak g_a(x,xy))\le\mathrm{mod}_A(c)`$ by Claim 8. $`\blacksquare`$

## Formalization

```lean
lemma exists_unit_mem_floorValues a {z} y (e : ⟪Z.besselVector x, Z.besselVector z⟫_ℂ ≠ 0) : ∃ c :
    Aˣ, c.1 ∈ R ∧ ↑c ∈ F.floorValues a x y ∧ volume (F.floorValues a x y) ≤ P.md c :=
```
