---
type: lemma
title: "Lifting a unitary element at T to a finite adelic element integral off T"
status: draft
source:
  kind: note
depends_on: [grh_map_split_gram_lat_middle, grh_mem_bessel_u, grh_mem_floor_group]
uses_definitions: [grh_cm_type_2, grh_filling_2, grh_filling_g_fin, grh_lat_middle, grh_split_gram, grh_bessel_u, grh_lat_middle_gram, grh_bessel_index, grh_fi_level, grh_floor_of, grh_eval_places, grh_is_integral_off]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Filling.exists_toPlaces_eq"
  module: "New.Filling.GlobalToLocal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/GlobalToLocal.lean"
  lines: "78-89"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md), let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) for $`E`$ and a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, and let $`T`$ be a finite set of finite places of $`E`$, stable under conjugation. Put $`A_T=\prod_{w\in T}E_w`$. Let $`G^{\mathrm{lat}}_f`$ be the [finite adelic unitary group](../definitions/grh_filling_g_fin.md) of the [split Gram matrix](../definitions/grh_split_gram.md) $`J`$ of the [lattice middle Gram matrix](../definitions/grh_lat_middle.md), and $`G_T`$ the unitary group of the corresponding split Gram matrix over $`A_T`$; write $`x\mapsto x_T`$ for the homomorphism $`G^{\mathrm{lat}}_f\to G_T`$ evaluating the entries at the places of $`T`$. In each group let $`\mathsf U`$ be the [Bessel unipotent subgroup](../definitions/grh_bessel_u.md) and $`\mathsf H`$ the Bessel middle subgroup (fixing all $`e_a`$, $`e_a^*`$ and $`z`$).

For every $`y\in G_T`$ there is $`x\in G^{\mathrm{lat}}_f`$ such that $`x_T=y`$, the entries of $`x`$ and of $`x^{-1}`$ are integral at every finite place outside $`T`$, $`x\in\mathsf U(\mathbb A_{E,f})`$ if $`y\in\mathsf U(A_T)`$, and $`x\in\mathsf H(\mathbb A_{E,f})`$ if $`y\in\mathsf H(A_T)`$.

## Proof

**Notation.** Write $`\mathbb A=\mathbb A_{E,f}`$. It is the restricted product of the completions $`E_w`$ over the finite places $`w`$ of $`E`$, with respect to the rings of integers $`\mathcal O_w`$, and $`a_w`$ denotes the component of $`a\in\mathbb A`$ at $`w`$. For each finite place $`w`$ let $`\bar w`$ be the conjugate place, and let $`c_w\colon E_{\bar w}\to E_w`$ be the continuous ring isomorphism extending complex conjugation of $`E`$. It maps $`\mathcal O_{\bar w}`$ onto $`\mathcal O_w`$. The involution of $`\mathbb A`$ is $`(a^\star)_w=c_w(a_{\bar w})`$. Since $`T`$ is stable under conjugation, the same formula $`(b^\star)_w=c_w(b_{\bar w})`$ for $`w\in T`$ defines the involution of $`A_T`$.

Let $`p\colon\mathbb A\to A_T`$, $`p(a)=(a_w)_{w\in T}`$, be the unital ring homomorphism taking components at $`T`$. Then $`p(a^\star)=p(a)^\star`$, and the homomorphism $`x\mapsto x_T`$ is $`p`$ applied entrywise. Let $`I`$ be the [Bessel index set](../definitions/grh_bessel_index.md), and write $`J_{\mathbb A}`$ and $`J_T`$ for the split Gram matrices of the [lattice middle Gram matrix](../definitions/grh_lat_middle.md) over $`\mathbb A`$ and over $`A_T`$. For a matrix $`M`$ over a ring with involution, $`M^\dagger`$ denotes its conjugate transpose.

**Claim 1 (extension by zero).** For $`b\in A_T`$ let $`\iota(b)`$ be the family with $`\iota(b)_w=b_w`$ for $`w\in T`$ and $`\iota(b)_w=0`$ for $`w\notin T`$. Then $`\iota(b)\in\mathbb A`$, and $`\iota(b)`$ is integral at every $`w\notin T`$. The map $`\iota\colon A_T\to\mathbb A`$ is additive and multiplicative, so $`\iota(0)=0`$, though $`\iota(1)\neq1`$ in general.

*Proof.* All components outside the finite set $`T`$ are $`0\in\mathcal O_w`$, so the family lies in the restricted product. For the same reason it is integral off $`T`$. Addition and multiplication in both rings are componentwise. On $`T`$ the identities $`\iota(b+b')_w=\iota(b)_w+\iota(b')_w`$ and $`\iota(bb')_w=\iota(b)_w\iota(b')_w`$ hold by definition, and off $`T`$ they read $`0=0+0`$ and $`0=0\cdot0`$. $`\square`$

**Claim 2.** For $`b\in A_T`$ and $`m\in\mathbb A`$:

- $`p(\iota(b))=b`$;
- $`\iota(p(m)\,b)=m\,\iota(b)`$;
- $`\iota(b\,p(m))=\iota(b)\,m`$.

*Proof.* The first holds because the components at $`T`$ are unchanged. For the second, at $`w\in T`$ both sides have component $`m_wb_w`$, and at $`w\notin T`$ both are $`0=m_w\cdot0`$. The third follows from the second by commutativity. $`\square`$

**Claim 3.** $`\iota(b^\star)=\iota(b)^\star`$ for $`b\in A_T`$.

*Proof.* Let $`w\in T`$. Then $`\bar w\in T`$, and

```math
(\iota(b)^\star)_w=c_w(\iota(b)_{\bar w})=c_w(b_{\bar w})=(b^\star)_w=\iota(b^\star)_w.
```

Let $`w\notin T`$. Then $`\bar w\notin T`$ because $`T`$ is stable under conjugation, so $`(\iota(b)^\star)_w=c_w(0)=0=\iota(b^\star)_w`$. $`\square`$

Apply $`p`$ and $`\iota`$ to matrices entrywise, keeping the same symbols.

**Claim 4.** For $`I\times I`$ matrices $`B,C`$ over $`A_T`$ and $`M`$ over $`\mathbb A`$:

- $`\iota(B+C)=\iota(B)+\iota(C)`$;
- $`\iota(B)\iota(C)=\iota(BC)`$;
- $`M\iota(B)=\iota(p(M)B)`$ and $`\iota(B)M=\iota(Bp(M))`$;
- $`\iota(B)^\dagger=\iota(B^\dagger)`$ and $`p(\iota(B))=B`$.

Moreover $`p(J_{\mathbb A})=J_T`$.

*Proof.* Each entry of a sum or product of matrices is a finite sum of sums or products of entries. By Claim 1, $`\iota`$ preserves finite sums and products, which gives the first two identities. For the third, $`(M\iota(B))_{ij}=\sum_kM_{ik}\iota(B_{kj})=\sum_k\iota(p(M_{ik})B_{kj})=\iota((p(M)B)_{ij})`$ by Claim 2, and the identity $`\iota(B)M=\iota(Bp(M))`$ is proved the same way. The last line holds entrywise by Claims 3 and 2. Finally, $`p`$ is a unital ring homomorphism between commutative rings, so [the change-of-rings lemma for the split lattice Gram matrix](grh_map_split_gram_lat_middle.md) with $`f=p`$ gives $`p(J_{\mathbb A})=J_T`$. $`\square`$

Now fix $`y\in G_T`$ with matrix $`Y\in\mathrm{GL}_I(A_T)`$, so that $`Y^\dagger J_TY=J_T`$. Put $`Z=Y-1`$ and $`Z'=Y^{-1}-1`$, and set

```math
X=1+\iota(Z),\qquad X'=1+\iota(Z').
```

**Claim 5.** $`XX'=X'X=1`$. Hence $`X\in\mathrm{GL}_I(\mathbb A)`$ with $`X^{-1}=X'`$.

*Proof.* By Claim 4, $`XX'=1+\iota(Z)+\iota(Z')+\iota(ZZ')=1+\iota(Z+Z'+ZZ')`$. Here $`Z+Z'+ZZ'=(1+Z)(1+Z')-1=YY^{-1}-1=0`$, so $`XX'=1+\iota(0)=1`$. In the same way $`X'X=1+\iota(Z'+Z+Z'Z)`$ and $`Z'+Z+Z'Z=Y^{-1}Y-1=0`$. $`\square`$

**Claim 6.** $`X^\dagger J_{\mathbb A}X=J_{\mathbb A}`$.

*Proof.* We have $`X^\dagger=1+\iota(Z)^\dagger=1+\iota(Z^\dagger)`$ by Claim 4. Expanding,

```math
X^\dagger J_{\mathbb A}X-J_{\mathbb A}=\iota(Z^\dagger)J_{\mathbb A}+J_{\mathbb A}\iota(Z)+\iota(Z^\dagger)J_{\mathbb A}\iota(Z).
```

Claim 4 and $`p(J_{\mathbb A})=J_T`$ give $`\iota(Z^\dagger)J_{\mathbb A}=\iota(Z^\dagger J_T)`$ and $`J_{\mathbb A}\iota(Z)=\iota(J_TZ)`$. They also give

```math
\iota(Z^\dagger)J_{\mathbb A}\iota(Z)=\iota(Z^\dagger)\iota(J_TZ)=\iota(Z^\dagger J_TZ).
```

Hence, by additivity of $`\iota`$,

```math
X^\dagger J_{\mathbb A}X-J_{\mathbb A}=\iota\bigl(Z^\dagger J_T+J_TZ+Z^\dagger J_TZ\bigr)=\iota\bigl((1+Z)^\dagger J_T(1+Z)-J_T\bigr)=\iota\bigl(Y^\dagger J_TY-J_T\bigr)=\iota(0)=0.
```

The second equality uses $`(1+Z)^\dagger=1+Z^\dagger`$. $`\square`$

**Conclusion.** By Claims 5 and 6, $`X`$ is the matrix of an element $`x`$ of the [finite adelic unitary group](../definitions/grh_filling_g_fin.md) $`G^{\mathrm{lat}}_f=\{g\in\mathrm{GL}_I(\mathbb A):g^\dagger J_{\mathbb A}g=J_{\mathbb A}\}`$, and $`x^{-1}`$ has matrix $`X'`$. We check the four properties.

1. *Projection.* $`p(X)=p(1)+p(\iota(Z))=1+Z=Y`$ by Claim 4, so $`x_T=y`$.
2. *Integrality off $`T`$.* Let $`w\notin T`$. Every entry of $`\iota(Z)`$ and of $`\iota(Z')`$ has component $`0`$ at $`w`$. So the entries of $`X`$ and of $`X^{-1}=X'`$ have components at $`w`$ equal to $`0`$ or $`1`$, which lie in $`\mathcal O_w`$.
3. *The subgroup $`\mathsf U`$.* Let $`\ell`$ be the [level function](../definitions/grh_fi_level.md) on $`I`$. Suppose $`y\in\mathsf U(A_T)`$. By [the entrywise criterion](grh_mem_bessel_u.md) for $`\mathsf U`$ over the commutative ring with involution $`A_T`$, applied with middle block the lattice middle Gram matrix over $`A_T`$, we have $`Y_{ij}=\delta_{ij}`$, that is $`Z_{ij}=0`$, whenever $`\ell(j)\le\ell(i)`$. For these pairs $`X_{ij}=\delta_{ij}+\iota(0)=\delta_{ij}`$. The same criterion over $`\mathbb A`$ then gives $`x\in\mathsf U(\mathbb A)`$.
4. *The subgroup $`\mathsf H`$.* The Bessel middle subgroup is the floor subgroup $`H_{\varrho+1}`$. Let $`\mathrm{fl}`$ be the [floor function](../definitions/grh_floor_of.md). Its value is $`a<\varrho`$ at index $`a`$ of either outer block, $`\varrho`$ at $`z`$, and $`\varrho+1`$ on $`\kappa`$. So $`\mathrm{fl}(j)<\varrho+1`$ exactly for the columns $`j`$ of $`e_a`$, $`e_a^*`$ and $`z`$, matching the description "fixing all $`e_a`$, $`e_a^*`$ and $`z`$". Suppose $`y\in\mathsf H(A_T)`$. By [the entrywise criterion for floor subgroups](grh_mem_floor_group.md) with $`l=\varrho+1`$ over $`A_T`$, $`Z_{ij}=0`$ for all $`i`$ and all $`j`$ with $`\mathrm{fl}(j)<\varrho+1`$. For these pairs $`X_{ij}=\delta_{ij}`$, and the same criterion over $`\mathbb A`$ gives $`x\in\mathsf H(\mathbb A)`$.

This proves the statement. $`\blacksquare`$

## Formalization

```lean
lemma exists_toPlaces_eq y : ∃ x, S.toPlaces T x = y ∧ S.IsIntegralOff T x ∧
  (y ∈ besselU → x ∈ besselU) ∧ (y ∈ besselH →
  x ∈ besselH)
```
