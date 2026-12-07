---
type: lemma
title: "Non-orthogonal finite Bessel vectors give close boxed translates"
status: draft
source:
  kind: note
depends_on: [grh_mem_of_size_mono]
uses_definitions: [grh_semilocal_field, grh_integral_place, grh_integral_place_r, grh_shape_form, grh_split_gram, grh_level_2, grh_is_std_level, grh_integral_place_phase, grh_bessel_u, grh_gauge, grh_size_2, grh_has_mat_size, grh_is_lattice_level, grh_vecs_of_size]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IntegralPlace.IsStdLevel.exists_close_of_inner_ne_zero"
  module: "New.Filling.TopFloor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/TopFloor.lean"
  lines: "238-243"
---

## Statement

Let $`A`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with an involution and an [integral place](../definitions/grh_integral_place.md) structure $`P`$, with [integral subring](../definitions/grh_integral_place_r.md) $`R`$. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape, and $`T\in\mathrm{Mat}_{\kappa\sqcup\{*\}}(A)`$ a [square matrix](../definitions/grh_shape_form.md) whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is a Hermitian unit; write $`G=U(J_T)`$. Let $`F\in\mathcal L(\iota,T,m+1)`$ be a [level](../definitions/grh_level_2.md) that is a [standard level](../definitions/grh_is_std_level.md), with unit $`g`$ and box $`B_{\mathrm{box}}`$, and let $`\mathsf U\le G`$ be the [block unitriangular subgroup](../definitions/grh_bessel_u.md). For $`a\in A^\times`$ let $`\Gamma_{J_T}(a)`$ be the principal congruence subgroup of the $`x\in G`$ whose matrix lies in $`\mathrm{GL}(R)`$ and for which every entry of $`a^{-1}(x-1)`$ lies in $`R`$. Write $`K_F(g)=\Gamma_{J_T}(g)`$, and let $`Z`$ be a subgroup of $`G`$ with $`K_F(g)\le Z\le\Gamma_{J_T}(1)`$.

Let $`\chi_g`$ be the [Bessel phase](../definitions/grh_integral_place_phase.md), and let $`W_Z\colon G\to\mathbb C^{\mathcal C_Z}`$ be the finite Bessel vector of $`Z`$: $`\mathcal C_Z`$ is the finite set of right cosets $`K_F(g)a`$ with $`a\in Z`$, each coset $`c`$ has a fixed representative $`a_c\in Z`$, $`W_Z(y)_c=\chi_g(ya_c^{-1})`$, and $`\mathbb C^{\mathcal C_Z}`$ carries the standard Hermitian inner product. Let $`\Gamma`$ be any [gauge](../definitions/grh_gauge.md) for $`F`$, with [size](../definitions/grh_size_2.md) sets $`B_i`$. If $`x,y\in G`$ satisfy $`\langle W_Z(x),W_Z(y)\rangle\ne0`$, then there are $`u,v\in\mathsf U`$ with

```math
ux\in B_{\mathrm{box}},\qquad vy\in B_{\mathrm{box}},
```

and such that the matrix $`g^{-1}\bigl(vy-ux\bigr)`$ [has size](../definitions/grh_has_mat_size.md) $`2`$ for $`\Gamma`$, that is, all its entries lie in $`B_2`$.

## Proof

Throughout, $`I`$ is the full index set of $`J=J_T`$. Matrices in $`G`$ are $`I\times I`$ matrices over $`A`$. A matrix or vector is *integral* if all its entries lie in the subring $`R`$. Because $`R`$ is a ring, sums and products of integral matrices are integral, and $`-1`$ times an integral matrix is integral. For $`a\in A^\times`$, the definition gives $`\Gamma_J(a)=\{x\in G:\ x\text{ and }x^{-1}\text{ integral},\ a^{-1}(x-1)\text{ integral}\}`$. Scalars from $`A`$ commute with matrix multiplication because $`A`$ is commutative. Put $`K_F(g)=\Gamma_J(g)`$.

**Claim 1.** For every $`a\in A^\times`$, $`\Gamma_J(a)`$ is a subgroup of $`G`$, and $`\Gamma_J(a)\subseteq\Gamma_J(1)`$.

*Proof.* The identity $`1`$ is integral with integral inverse, and $`a^{-1}(1-1)=0`$. Let $`x,y\in\Gamma_J(a)`$. Then $`xy`$ and $`(xy)^{-1}=y^{-1}x^{-1}`$ are integral, and
```math
a^{-1}(xy-1)=a^{-1}(x-1)\,y+a^{-1}(y-1)
```
is integral, being a product and sum of integral matrices. Next, $`x^{-1}`$ and $`(x^{-1})^{-1}=x`$ are integral, and
```math
a^{-1}(x^{-1}-1)=-x^{-1}\,a^{-1}(x-1)
```
is integral. Since $`G`$ is a group, $`xy`$ and $`x^{-1}`$ lie in $`G`$, so $`\Gamma_J(a)`$ is a subgroup. For the inclusion, take $`x\in\Gamma_J(a)`$. Then $`x\in G`$, both $`x`$ and $`x^{-1}`$ are integral, and $`1^{-1}(x-1)=x-1`$ is integral as a difference of integral matrices. Hence $`x\in\Gamma_J(1)`$. $`\square`$

**Claim 2.** If $`a\in A^\times`$, $`w\in\Gamma_J(1)`$ and $`x\in\Gamma_J(a)`$, then $`wxw^{-1}\in\Gamma_J(a)`$.

*Proof.* We have $`wxw^{-1}\in G`$. The matrices $`w,w^{-1},x,x^{-1}`$ are integral, so $`wxw^{-1}`$ and its inverse $`wx^{-1}w^{-1}`$ are integral. Also
```math
a^{-1}(wxw^{-1}-1)=w\,\bigl(a^{-1}(x-1)\bigr)\,w^{-1}
```
is a product of integral matrices. $`\square`$

**Claim 3.** If $`z\in G`$ and $`\chi_g(z)\neq0`$, then there is $`u_0\in\mathsf U`$ with $`u_0^{-1}z\in\Gamma_J(g)`$.

*Proof.* By the [definition of the Bessel phase](../definitions/grh_integral_place_phase.md), $`\chi_g(z)=0`$ whenever $`S_{g,z}=\{u\in\mathsf U:u^{-1}z\in\Gamma_J(g)\}`$ is empty. So $`\chi_g(z)\neq0`$ forces $`S_{g,z}\neq\varnothing`$, and any element of $`S_{g,z}`$ is a valid $`u_0`$. $`\square`$

**Claim 4.** There are $`u,v\in\mathsf U`$ with $`ux\in\Gamma_J(1)`$ and $`k:=(ux)^{-1}(vy)\in\Gamma_J(g)`$.

*Proof.* The standard Hermitian inner product is
```math
\langle W_Z(x),W_Z(y)\rangle=\sum_{c\in\mathcal C_Z}\overline{W_Z(x)_c}\,W_Z(y)_c=\sum_{c\in\mathcal C_Z}\overline{\chi_g(xa_c^{-1})}\,\chi_g(ya_c^{-1}).
```
If the conjugation is put on the other slot instead, the argument below is unchanged. The sum is finite and nonzero, so some term is nonzero. Fix such a coset $`c`$ and write $`a=a_c\in Z`$. A product of complex numbers is nonzero only if both factors are, and $`\overline w\neq0`$ iff $`w\neq0`$. Hence $`\chi_g(xa^{-1})\neq0`$ and $`\chi_g(ya^{-1})\neq0`$. Claim 3 gives $`u_0,v_0\in\mathsf U`$ with
```math
p_1:=u_0^{-1}xa^{-1}\in\Gamma_J(g),\qquad q_1:=v_0^{-1}ya^{-1}\in\Gamma_J(g).
```
Put $`u=u_0^{-1}`$ and $`v=v_0^{-1}`$. Both lie in $`\mathsf U`$ because $`\mathsf U`$ is a subgroup of $`G`$. First, $`ux=u_0^{-1}x=p_1a`$. Here $`p_1\in\Gamma_J(g)\subseteq\Gamma_J(1)`$ by Claim 1, and $`a\in Z\subseteq\Gamma_J(1)`$ by hypothesis. Since $`\Gamma_J(1)`$ is a subgroup (Claim 1), $`ux\in\Gamma_J(1)`$. Second, $`p_1^{-1}q_1\in\Gamma_J(g)`$ by Claim 1, and $`a^{-1}\in\Gamma_J(1)`$. Claim 2 with $`w=a^{-1}`$ gives $`a^{-1}(p_1^{-1}q_1)a\in\Gamma_J(g)`$. Now
```math
a^{-1}(p_1^{-1}q_1)a=a^{-1}\bigl(a\,x^{-1}u_0\bigr)\bigl(v_0^{-1}y\,a^{-1}\bigr)a=x^{-1}u_0v_0^{-1}y=(u_0^{-1}x)^{-1}(v_0^{-1}y)=(ux)^{-1}(vy).
```
Hence $`k=(ux)^{-1}(vy)\in\Gamma_J(g)`$. $`\square`$

**Claim 5.** $`ux\in B_{\mathrm{box}}`$ and $`vy\in B_{\mathrm{box}}`$.

*Proof.* A standard level is in particular a [lattice level](../definitions/grh_is_lattice_level.md) ([definition](../definitions/grh_is_std_level.md)), so $`B_{\mathrm{box}}=\Gamma_J(1)`$. By Claim 4, $`ux\in\Gamma_J(1)`$. Also $`vy=(ux)k`$ with $`k\in\Gamma_J(g)\subseteq\Gamma_J(1)`$ by Claim 1. As $`\Gamma_J(1)`$ is a subgroup, $`vy\in\Gamma_J(1)=B_{\mathrm{box}}`$. $`\square`$

**Claim 6.** Every entry of $`g^{-1}(vy-ux)`$ lies in $`B_2`$.

*Proof.* Write $`p=ux`$, so that $`vy=pk`$. Then
```math
g^{-1}(vy-ux)=g^{-1}(pk-p\cdot 1)=p\,\bigl(g^{-1}(k-1)\bigr).
```
The matrix $`p`$ is integral because $`p\in\Gamma_J(1)`$. The matrix $`g^{-1}(k-1)`$ is integral because $`k\in\Gamma_J(g)`$. So their product $`N:=g^{-1}(vy-ux)`$ is integral. Fix a column index $`j\in I`$. The column $`N_{\cdot j}\in A^I`$ then lies in $`R^I`$. The lattice-level conditions give $`\mathcal B=R^I`$, so $`N_{\cdot j}\in\mathcal B`$. The [gauge](../definitions/grh_gauge.md) axiom $`\mathcal B\subseteq B_1^I`$ ([vectors of size](../definitions/grh_vecs_of_size.md) $`1`$) gives $`N_{ij}\in B_1`$ for every $`i\in I`$. By [monotonicity of size sets](grh_mem_of_size_mono.md), applied to the size underlying $`\Gamma`$ with $`1\le2`$, we get $`N_{ij}\in B_2`$. $`\square`$

**Conclusion.** The elements $`u,v\in\mathsf U`$ of Claim 4 satisfy $`ux\in B_{\mathrm{box}}`$ and $`vy\in B_{\mathrm{box}}`$ by Claim 5. By Claim 6, every entry of $`g^{-1}(vy-ux)`$ lies in $`B_2`$, so this matrix [has size](../definitions/grh_has_mat_size.md) $`2`$ for $`\Gamma`$. $`\blacksquare`$

## Formalization

```lean
lemma exists_close_of_inner_ne_zero (e : ⟪Z.besselVector x, Z.besselVector y⟫_ℂ ≠ 0) :
  ∃ u ∈ besselU, ∃ v ∈ besselU, u * x ∈ F.boxSet ∧ v * y ∈ F.boxSet ∧ Γ.HasMatSize 2
  (F.g⁻¹.1 • ((v * y).1.1 - (u * x).1.1)) :=
```
