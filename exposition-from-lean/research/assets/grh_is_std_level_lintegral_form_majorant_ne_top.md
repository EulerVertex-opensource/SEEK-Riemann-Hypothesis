---
type: lemma
title: "The form majorant of the finite Bessel vector has finite integral"
status: draft
source:
  kind: note
depends_on: [grh_lintegral_shells_le, grh_is_std_level_gauge, grh_group_measure_ne_top, grh_is_cut_bessel_vector, grh_exists_ne_zero_of_ae, grh_exists_ne_zero_of_pivot_modulus, grh_mem_unitri_group_of_mem_bessel_u, grh_of_floor_group_mul, grh_weyl_elem_mul_left_comm, grh_minors_mem_of_size]
uses_definitions: [grh_semilocal_field, grh_integral_place, grh_integral_place_r, grh_shape_n, grh_shape_k, grh_shape_form, grh_split_gram, grh_level_2, grh_is_std_level, grh_integral_place_phase, grh_group_measure, grh_form_majorant, grh_place_2, grh_is_adelic, grh_is_lattice_level, grh_gauge, grh_size_2, grh_is_head, grh_head_density, grh_floor_modulus, grh_pivot_modulus, grh_floor_measure, grh_upper_measure, grh_stack_measure, grh_translate_pairing, grh_weyl_elem, grh_weyl_ratio, grh_is_near, grh_bessel_u, grh_floor_of]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IntegralPlace.IsStdLevel.lintegral_formMajorant_ne_top"
  module: "New.Filling.TopFloor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/TopFloor.lean"
  lines: "336-340"
---

## Statement

Let $`A`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with an involution and an [integral place](../definitions/grh_integral_place.md) structure $`P`$, with [integral subring](../definitions/grh_integral_place_r.md) $`R`$. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape with $`n=\varrho+1`$ ([frame length](../definitions/grh_shape_n.md)) and $`k=|\kappa|`$ ([number of indices](../definitions/grh_shape_k.md)), and $`T\in\mathrm{Mat}_{\kappa\sqcup\{*\}}(A)`$ a [square matrix](../definitions/grh_shape_form.md) whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is a Hermitian unit; write $`G=U(J_T)`$. Let $`F\in\mathcal L(\iota,T,m+1)`$ be a [level](../definitions/grh_level_2.md) that is a [standard level](../definitions/grh_is_std_level.md), with unit $`g`$ and [group measure](../definitions/grh_group_measure.md) $`\mathsf M`$. For $`a\in A^\times`$ let $`\Gamma_{J_T}(a)`$ be the principal congruence subgroup of the $`x\in G`$ whose matrix lies in $`\mathrm{GL}(R)`$ and for which every entry of $`a^{-1}(x-1)`$ lies in $`R`$. Write $`K_F(g)=\Gamma_{J_T}(g)`$, and let $`Z`$ be a subgroup of $`G`$ with $`K_F(g)\le Z\le\Gamma_{J_T}(1)`$. Let $`W_Z\colon G\to\mathbb C^{\mathcal C_Z}`$ be the finite Bessel vector of $`Z`$: $`\mathcal C_Z`$ is the finite set of right cosets $`K_F(g)a`$ with $`a\in Z`$, each coset $`c`$ has a fixed representative $`a_c\in Z`$, and $`W_Z(y)_c=\chi_g(ya_c^{-1})`$ with $`\chi_g`$ the [Bessel phase](../definitions/grh_integral_place_phase.md).

Let $`j\in\mathbb N`$ with $`j\le\varrho`$, let $`r\in\mathbb N`$ with $`r+10^8n^4\le k`$, and let $`p,q\colon\mathbb N\to A^\times`$. Then

```math
\int_G^-\mathcal Q^+_j(x)\,d\mathsf M(x)<\infty,
```

where $`\mathcal Q^+_j`$ is the [form majorant](../definitions/grh_form_majorant.md) of $`F`$ at $`(j,p,q)`$ for the pair $`W=W'=W_Z`$, and $`\int^-`$ is the lower Lebesgue integral.

## Proof

Write $`W=W_Z`$, $`\mathrm{mod}=\mathrm{mod}_A`$ for the modulus of the [place structure](../definitions/grh_place_2.md), $`B_{\mathrm{box}}`$ for the box of $`F`$, $`\mathsf U`$ for the [block unitriangular subgroup](../definitions/grh_bessel_u.md), $`H_\ell`$ for the floor subgroup of $`G`$ fixing the basis vectors of [floor](../definitions/grh_floor_of.md) below $`\ell`$, and $`Q_\ell`$ for the subgroup of elements unitriangular on the first $`\ell`$ frame vectors. Put $`w_p=w_{T,j}(p)`$ and $`w_q=w_{T,j}(q)`$ (the [Weyl elements](../definitions/grh_weyl_elem.md)) and $`d=w_q^{-1}w_p`$ (the [Weyl ratio](../definitions/grh_weyl_ratio.md)). By the definition of the [form majorant](../definitions/grh_form_majorant.md), with the [translate pairings](../definitions/grh_translate_pairing.md) $`k_0(u,v)=\langle W(u),W(v)\rangle`$ and $`k_1(u,v)=\langle W(u),W(dv)\rangle`$, the [pivot moduli](../definitions/grh_pivot_modulus.md) $`|\cdot|_j`$ and the [stack measure](../definitions/grh_stack_measure.md) $`\mathsf m_j`$,

```math
\mathcal Q^+_j(x)=\int_G^-|k_0|_j(h,hx)\,|k_1|_j(w_p^{-1}h,w_p^{-1}hx)\,d\mathsf m_j(h)\qquad(x\in G).
```

(We write $`h`$ for the integration variable, since $`g`$ denotes the unit of $`F`$.) The [standard level](../definitions/grh_is_std_level.md) hypothesis makes $`F`$ a [lattice level](../definitions/grh_is_lattice_level.md). So $`g\in R`$, $`\bar g=g`$, and $`B_{\mathrm{box}}=\Gamma_{J_T}(1)`$, whose elements have all matrix entries in $`R`$. The ring $`R`$ is [adelic](../definitions/grh_is_adelic.md) (part of the [integral place](../definitions/grh_integral_place.md) structure), so it is stable under the involution.

Suppose, for a contradiction, that $`\int_G^-\mathcal Q^+_j\,d\mathsf M=\infty`$.

**Claim 1 (moduli of units).** For every $`u\in A^\times`$, $`0<\mathrm{mod}(u)<\infty`$.

*Proof.* The modulus is a multiplicative monoid homomorphism $`A\to[0,\infty]`$ with $`\mathrm{mod}(1)=1`$. Hence $`\mathrm{mod}(u)\mathrm{mod}(u^{-1})=1`$, and this is impossible in $`[0,\infty]`$ if $`\mathrm{mod}(u)\in\{0,\infty\}`$, since $`0\cdot c=0`$ for every $`c`$ and $`\infty\cdot c\in\{0,\infty\}`$. $`\square`$

**Claim 2 (a nonzero point).** There are $`x,h\in G`$ with $`|k_0|_j(h,hx)\ne0`$ and $`|k_1|_j(w_p^{-1}h,w_p^{-1}hx)\ne0`$.

*Proof.* If $`\mathcal Q^+_j(x)=0`$ for every $`x`$, then $`\int^-_G\mathcal Q^+_j\,d\mathsf M=0\ne\infty`$. So there is $`x`$ with $`\mathcal Q^+_j(x)\ne0`$. Apply [the lemma on nonzero lower integrals](grh_exists_ne_zero_of_ae.md) to the measure $`\mathsf m_j`$, the integrand $`h\mapsto|k_0|_j(h,hx)\,|k_1|_j(w_p^{-1}h,w_p^{-1}hx)`$ and the predicate that is always true. It gives $`h`$ at which the integrand is nonzero. A product in $`[0,\infty]`$ is nonzero only if both factors are nonzero, because $`0\cdot\infty=\infty\cdot0=0`$. $`\square`$

**Claim 3 (nearness).** The four elements $`h`$, $`hx`$, $`w_p^{-1}h`$ and $`w_q^{-1}hx`$ are [near](../definitions/grh_is_near.md) at $`j`$.

*Proof.* (a) *Nonzero values give nearness.* Let $`z\in G`$ with $`W(z)\ne0`$. By [the cut property of the finite Bessel vector](grh_is_cut_bessel_vector.md), there is $`u\in\mathsf U`$ with $`uz\in B_{\mathrm{box}}`$. By [unitriangularity](grh_mem_unitri_group_of_mem_bessel_u.md) of $`\mathsf U`$, $`u\in Q_j`$. So $`z`$ is near at $`j`$.

(b) *The kernel $`k_0`$.* Apply [the nonzero pivot-modulus lemma](grh_exists_ne_zero_of_pivot_modulus.md) to $`k_0`$ at $`l=j`$ and the pair $`(h,hx)`$. It gives $`\sigma\in H_j`$ with $`\langle W(\sigma h),W(\sigma hx)\rangle\ne0`$. An inner product with a zero vector vanishes, so $`W(\sigma h)\ne0`$ and $`W(\sigma hx)\ne0`$. By (a), $`\sigma h`$ and $`\sigma hx`$ are near at $`j`$. Since $`\sigma\in H_j`$, [descent of nearness](grh_of_floor_group_mul.md) (with $`i=j`$) shows that $`h`$ and $`hx`$ are near at $`j`$.

(c) *The kernel $`k_1`$.* Apply the same lemma to $`k_1`$ at $`l=j`$ and the pair $`(w_p^{-1}h,w_p^{-1}hx)`$. It gives $`\tau\in H_j`$ with $`\langle W(\tau w_p^{-1}h),W(d\tau w_p^{-1}hx)\rangle\ne0`$, so $`W(\tau w_p^{-1}h)\ne0`$ and $`W(d\tau w_p^{-1}hx)\ne0`$. Since $`\tau\in H_j`$, [Weyl commutation](grh_weyl_elem_mul_left_comm.md) (with $`l=j`$) gives $`w_p(\tau y)=\tau(w_py)`$ and $`w_q^{-1}(\tau y)=\tau(w_q^{-1}y)`$ for all $`y\in G`$. With $`y=w_p^{-1}hx`$ and then $`y=hx`$,

```math
d\tau w_p^{-1}hx=w_q^{-1}\bigl(w_p\tau w_p^{-1}hx\bigr)=w_q^{-1}(\tau hx)=\tau\,w_q^{-1}hx .
```

So $`W(\tau w_p^{-1}h)\ne0`$ and $`W(\tau w_q^{-1}hx)\ne0`$. By (a) and descent of nearness as in (b), $`w_p^{-1}h`$ and $`w_q^{-1}hx`$ are near at $`j`$. $`\square`$

**Claim 4 (integral partial products).** For every $`\ell\le j`$, the elements $`P_\ell=\prod_{a<\ell}p(a)`$ and $`\Pi_\ell=\prod_{a<\ell}q(a)`$ of $`A^\times`$ lie in $`R`$.

*Proof.* By [the gauge of a standard level](grh_is_std_level_gauge.md) with the depth $`1`$, the family $`B_i=\{y:1\cdot y\in R\}=R`$ ($`i\in\mathbb N`$) is a [size](../definitions/grh_size_2.md) for $`T`$. Take $`K=B_{\mathrm{box}}`$; every entry of every element of $`K`$ lies in $`R=B_1`$. By Claim 3 there are $`s\in Q_j`$ with $`sh\in K`$ and $`\eta\in Q_j`$ with $`\eta(w_p^{-1}h)\in K`$. Since $`j\le\varrho`$ and $`J_T`$ is a Hermitian unit, [the minors lemma](grh_minors_mem_of_size.md) applied to $`p`$ and the element $`h`$ gives $`P_\ell\in B_{9n}=R`$ for $`\ell\le j`$. In the same way, Claim 3 gives $`s'\in Q_j`$ with $`s'(hx)\in K`$ and $`\eta'\in Q_j`$ with $`\eta'(w_q^{-1}hx)\in K`$. The minors lemma applied to $`q`$ and the element $`hx`$ gives $`\Pi_\ell\in R`$ for $`\ell\le j`$. $`\square`$

**Claim 5 (the depth).** Put

```math
\beta=\prod_{\ell=0}^{j}P_\ell,\qquad\gamma=\prod_{\ell=0}^{j}\Pi_\ell,\qquad\alpha=g\,\bar\beta\,\bar\gamma\,\beta\,\gamma .
```

Then $`\alpha\in A^\times`$, $`\alpha\in R`$ and $`\bar\alpha=\alpha`$. Let $`\Gamma`$ be the [gauge](../definitions/grh_gauge.md) of depth $`\alpha`$ given by [the gauge of a standard level](grh_is_std_level_gauge.md), with size sets $`B_i=\{y\in A:\alpha^iy\in R\}`$ and constant $`\Lambda=2/\mathrm{mod}(\alpha)`$. Then $`p`$ and $`q`$ are [heads of length](../definitions/grh_is_head.md) $`j`$ for $`\Gamma`$, and $`g^{-1}\in B_1`$.

*Proof.* The elements $`g,\beta,\gamma`$ are units, and so are $`\bar\beta,\bar\gamma`$: the involution is a ring automorphism of the commutative ring $`A`$, so $`\bar u\,\overline{u^{-1}}=\bar1=1`$. Hence $`\alpha\in A^\times`$. By Claim 4, $`\beta,\gamma\in R`$, so $`\bar\beta,\bar\gamma\in R`$ because $`R`$ is stable under the involution. With $`g\in R`$ this gives $`\alpha\in R`$. Since $`A`$ is commutative and $`\bar g=g`$, we get $`\bar\alpha=\bar g\,\beta\,\gamma\,\bar\beta\,\bar\gamma=\alpha`$.

Let $`\ell\le j`$. Then $`\beta P_\ell^{-1}=\prod_{0\le\ell'\le j,\ \ell'\ne\ell}P_{\ell'}\in R`$ by Claim 4, and so

```math
\alpha\,P_\ell^{-1}=g\,\bar\beta\,\bar\gamma\,\gamma\,\bigl(\beta P_\ell^{-1}\bigr)\in R .
```

That is, $`(\prod_{a<\ell}p(a))^{-1}\in B_1`$ for every $`\ell\le j`$, which says that $`p`$ is a head of length $`j`$ for $`\Gamma`$. The same computation with $`\gamma \Pi_\ell^{-1}=\prod_{\ell'\ne\ell}\Pi_{\ell'}\in R`$ shows that $`q`$ is a head of length $`j`$. Finally $`\alpha g^{-1}=\bar\beta\bar\gamma\beta\gamma\in R`$, so $`g^{-1}\in B_1`$. $`\square`$

**Claim 6 (the constants are finite).** With $`v=\prod_{l=0}^{\varrho-1}\mathrm{mod}^{(l)}(g)`$ (the [floor moduli](../definitions/grh_floor_modulus.md) at $`g`$) and $`\kappa_j(p,q)`$ the [head density](../definitions/grh_head_density.md):

```math
\frac{\mathsf M(Z)\,\mathsf M(K_F(g))}{v^2}<\infty,\qquad\Lambda<\infty,\qquad\kappa_j(p,q)\ne0 .
```

*Proof.* Since $`K_F(g)\le Z\le\Gamma_{J_T}(1)`$, both $`Z`$ and $`K_F(g)`$ are subgroups of $`\Gamma_{J_T}(1)`$. So $`\mathsf M(Z)<\infty`$ and $`\mathsf M(K_F(g))<\infty`$ by [finiteness of the group measure](grh_group_measure_ne_top.md). By Claim 1, $`0<\mathrm{mod}(g)<\infty`$. So each $`\mathrm{mod}^{(l)}(g)=\mathrm{mod}(g)^{N_l}\mathrm{mod}(g)^{1/2}`$ (with $`N_l\in\mathbb N`$) lies in $`(0,\infty)`$, and hence $`v\in(0,\infty)`$ and $`(v^2)^{-1}<\infty`$. A product of three finite elements of $`[0,\infty]`$ is finite. Next, $`\Lambda<\infty`$ is part of the definition of a gauge (directly: $`\mathrm{mod}(\alpha)>0`$ by Claim 1). Finally, each $`p(a)q(a)`$ is a unit, so $`0<\mathrm{mod}(p(a)q(a))<\infty`$ by Claim 1. Every factor $`\bigl(\mathrm{mod}(p(a)q(a))^{1/2}\bigr)^{k+1+2\max\{\varrho-(a+1),0\}}`$ of $`\kappa_j(p,q)`$ is therefore nonzero and finite, and so is their finite product. $`\square`$

**Conclusion.** Apply [the shell bound](grh_lintegral_shells_le.md) with $`t=r`$ (so $`t+10^8n^4\le k`$), with $`j\le\varrho`$, the depth $`\alpha`$ and the gauge $`\Gamma`$ of Claim 5, $`f=\mathcal Q^+_j`$ and $`e=1`$. Its hypotheses hold: $`\alpha\in A^\times\cap R`$ and $`\bar\alpha=\alpha`$; $`p,q`$ are heads of length $`j`$ for $`\Gamma`$ and $`g^{-1}\in B_1`$ (Claim 5); hypothesis 1 holds with equality; hypothesis 2 is vacuous because $`e<1`$ is false. It gives

```math
\kappa_j(p,q)\int_G^-\mathcal Q^+_j\,d\mathsf M\le\min(1,1)^r\cdot\frac{\mathsf M(Z)\,\mathsf M(K_F(g))}{v^2}\cdot\Lambda^{10^9n^4}.
```

By the assumption and Claim 6, the left side is $`\kappa_j(p,q)\cdot\infty=\infty`$, because $`\kappa_j(p,q)\ne0`$. By Claim 6 the right side is a product of finite elements of $`[0,\infty]`$, hence finite. This is a contradiction. Therefore

```math
\int_G^-\mathcal Q^+_j(x)\,d\mathsf M(x)<\infty .\qquad\blacksquare
```

## Formalization

```lean
lemma lintegral_formMajorant_ne_top : ∫⁻ x,
  F.formMajorant j p q Z.besselVector Z.besselVector x ∂F.groupMeasure ≠ ∞ :=
```
