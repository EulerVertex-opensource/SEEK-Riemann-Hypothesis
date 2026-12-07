---
type: lemma
title: "The finite integral adeles of a stably unramified CM field form an adelic subring"
status: draft
source:
  kind: note
depends_on: [grh_is_valuation_pair_ohat, grh_exists_i_c0, grh_star_norm_neg_one_mul_self]
uses_definitions: [grh_is_adelic, grh_stably_unram, grh_is_valuation_pair, grh_norm_neg_one]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "isAdelic_Ô"
  module: "Lib.General.Algebra.LatticeComplement"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/LatticeComplement.lean"
  lines: "13-16"
---

## Statement

Let $`E`$ be a number field which is a CM field and which is [stably unramified](../definitions/grh_stably_unram.md). Equip the ring $`\mathbb A_{E,f}`$ of finite adeles of $`E`$ with its restricted-product topology and with the ring involution $`a\mapsto a^*`$ induced by complex conjugation of $`E`$, and let $`\widehat{\mathcal O}_E\subseteq\mathbb A_{E,f}`$ be the subring of integral finite adeles. Then $`\widehat{\mathcal O}_E\subseteq\mathbb A_{E,f}`$ is [adelic](../definitions/grh_is_adelic.md): it is stable under the involution, open and compact, a [valuation pair](../definitions/grh_is_valuation_pair.md), contains elements $`i,\tau`$ with $`(-i)i=1`$, $`i^*=-i`$, $`\tau+\tau^*=1`$, and contains an element $`c`$ with $`c^*c=-1`$.

## Proof

Write $`\iota\colon E\to\mathbb A_{E,f}`$ for the diagonal embedding, a ring homomorphism, and $`x\mapsto\bar x`$ for complex conjugation of $`E`$. That the involution $`a\mapsto a^*`$ is induced by complex conjugation means in particular that

```math
\iota(x)^*=\iota(\bar x)\qquad(x\in E).
```

Recall that $`\widehat{\mathcal O}_E=\{a\in\mathbb A_{E,f}: a_w\in\mathcal O_w\text{ for every finite place }w\}`$, where $`\mathcal O_w`$ is the valuation ring of the completion $`E_w`$. We check the five conditions in the definition of an [adelic subring](../definitions/grh_is_adelic.md) one at a time.

**Step 1 (stability under the involution).** Let $`a\in\widehat{\mathcal O}_E`$. Then $`a^*\in\widehat{\mathcal O}_E`$ by Claim 1 below.

*Claim 1.* For every $`a\in\mathbb A_{E,f}`$, if $`a\in\widehat{\mathcal O}_E`$ then $`a^*\in\widehat{\mathcal O}_E`$.

*Proof of Claim 1.* Write $`\sigma\colon E\to E`$, $`\sigma(x)=\bar x`$; since $`E`$ is a CM field, $`\sigma`$ is a field automorphism of $`E`$ with $`\sigma^2=\mathrm{id}`$, and $`\sigma(\mathcal O_E)=\mathcal O_E`$. For a finite place $`w`$ of $`E`$ (with normalized absolute value $`|\cdot|_w`$, attached to the nonzero prime $`\mathfrak p`$ of $`\mathcal O_E`$) let $`\bar w`$ be the place with $`|y|_{\bar w}=|\sigma(y)|_w`$ for $`y\in E`$; it is the finite place attached to the prime $`\sigma(\mathfrak p)`$, and $`w\mapsto\bar w`$ is an involution of the set of finite places. By the definition of $`\bar w`$, the map $`\sigma\colon(E,|\cdot|_{\bar w})\to(E,|\cdot|_w)`$ is an isometric field isomorphism, so it extends uniquely to an isometric (in particular continuous) field isomorphism of completions

```math
\sigma_w\colon E_{\bar w}\to E_w,\qquad |\sigma_w(t)|_w=|t|_{\bar w}\quad(t\in E_{\bar w}),
```

because the identity $`|\sigma_w(t)|_w=|t|_{\bar w}`$ holds on the dense subfield $`E`$ and both sides are continuous in $`t`$. In particular $`\sigma_w(\mathcal O_{\bar w})=\mathcal O_w`$.

The involution of $`\mathbb A_{E,f}`$ induced by complex conjugation is the componentwise map

```math
(a^*)_w=\sigma_w\bigl(a_{\bar w}\bigr)\qquad(w\text{ a finite place}).
```

Indeed, this formula defines a map $`\mathbb A_{E,f}\to\mathbb A_{E,f}`$: if $`a_{\bar w}\in\mathcal O_{\bar w}`$ for all but finitely many $`w`$, then $`\sigma_w(a_{\bar w})\in\mathcal O_w`$ for all but finitely many $`w`$, since $`w\mapsto\bar w`$ is a bijection. It is a ring homomorphism (each $`\sigma_w`$ is one), it is continuous for the restricted-product topology (it maps the basic open set $`\prod_{w\in S}U_w\times\prod_{w\notin S}\mathcal O_w`$ onto $`\prod_{w\in\bar S}\sigma_w(U_{\bar w})\times\prod_{w\notin\bar S}\mathcal O_w`$, where $`\bar S=\{\bar w:w\in S\}`$, and the same holds for its inverse, which is the map itself), and on the diagonal it gives $`\iota(x)\mapsto(\sigma(x))_w=\iota(\bar x)`$. Since $`\iota(E)`$ is dense in $`\mathbb A_{E,f}`$ (strong approximation for the finite adeles; Cassels–Fröhlich, *Algebraic Number Theory*, Ch. II, §15), a continuous ring map $`\mathbb A_{E,f}\to\mathbb A_{E,f}`$ restricting to $`\iota(x)\mapsto\iota(\bar x)`$ is unique, so this componentwise map is the involution $`a\mapsto a^*`$.

Now let $`a\in\widehat{\mathcal O}_E`$, so $`|a_u|_u\le1`$ for every finite place $`u`$. For every finite place $`w`$,

```math
|(a^*)_w|_w=|\sigma_w(a_{\bar w})|_w=|a_{\bar w}|_{\bar w}\le1 ,
```

so $`a^*\in\widehat{\mathcal O}_E`$. This proves Claim 1.

**Step 2 (open and compact).** This is the standard structure of the restricted product $`\mathbb A_{E,f}=\prod'_w(E_w,\mathcal O_w)`$ over the finite places $`w`$; see Cassels–Fröhlich, *Algebraic Number Theory*, Ch. II (Cassels, *Global Fields*), the sections on the restricted topological product and the adele ring. The sets

```math
\prod_{w\in S}U_w\times\prod_{w\notin S}\mathcal O_w ,
```

with $`S`$ a finite set of finite places and $`U_w\subseteq E_w`$ open, form a basis of the restricted-product topology. Taking $`S=\varnothing`$ shows that $`\widehat{\mathcal O}_E=\prod_w\mathcal O_w`$ is open. The subspace topology on $`\prod_w\mathcal O_w`$ is the product topology, and each $`\mathcal O_w`$ is compact because $`E_w`$ is a nonarchimedean local field with finite residue field. So $`\widehat{\mathcal O}_E`$ is compact by Tychonoff's theorem.

**Step 3 ([valuation pair](../definitions/grh_is_valuation_pair.md)).** By [the valuation-pair property of the integral finite adeles](grh_is_valuation_pair_ohat.md), applied to the number field $`E`$, the subring $`\widehat{\mathcal O}_E\subseteq\mathbb A_{E,f}`$ is a [valuation pair](../definitions/grh_is_valuation_pair.md). This is exactly condition 3 of the definition.

**Step 4 (the elements $`i`$ and $`\tau`$).** $`E`$ is a CM number field and is [stably unramified](../definitions/grh_stably_unram.md). By [the existence](grh_exists_i_c0.md) of $`i`$ and $`\omega`$ in $`\mathcal O_E`$ there are $`i_0,\omega\in\mathcal O_E`$ with

```math
i_0^2=-1,\qquad \bar i_0=-i_0,\qquad \omega+\bar\omega=1
```

(the fourth property there, $`\omega\bar\omega=2`$, is not needed). Put $`i=\iota(i_0)`$ and $`\tau=\iota(\omega)`$. Every element of $`\mathcal O_E`$ is integral at every finite place: if $`x\in\mathcal O_E`$ and $`w`$ is a finite place, then $`|x|_w\le1`$, because $`\mathcal O_E`$ is contained in the valuation ring of $`w`$ (the finite places of $`E`$ correspond to the nonzero primes $`\mathfrak p`$ of $`\mathcal O_E`$ and $`\mathcal O_E\subseteq\mathcal O_{E,\mathfrak p}`$). Hence $`\iota(\mathcal O_E)\subseteq\widehat{\mathcal O}_E`$, and $`i,\tau\in\widehat{\mathcal O}_E`$. Since $`\iota`$ is a ring homomorphism compatible with the involutions,

```math
(-i)\,i=\iota(-i_0^2)=\iota(1)=1,\qquad i^*=\iota(\bar i_0)=\iota(-i_0)=-i,\qquad \tau+\tau^*=\iota(\omega+\bar\omega)=\iota(1)=1 .
```

This is condition 4.

**Step 5 (an element of norm $`-1`$).** Let $`c=\varepsilon\in\widehat{\mathcal O}_E`$ be the underlying integral finite adele of the [chosen integral finite adele unit of norm](../definitions/grh_norm_neg_one.md) $`-1`$; this definition applies because $`E`$ is a stably unramified CM number field. By [the norm identity](grh_star_norm_neg_one_mul_self.md) for $`\varepsilon`$, $`c^*c=-1`$ in $`\mathbb A_{E,f}`$. This is condition 5.

Steps 1 to 5 give all five conditions, so $`\widehat{\mathcal O}_E\subseteq\mathbb A_{E,f}`$ is adelic. $`\blacksquare`$

## Formalization

```lean
instance isAdelic_Ô {E} [Field E] [NumberField E] [NumberField.IsCMField E] [StablyUnram E] :
    IsAdelic (Ô E) :=
```
