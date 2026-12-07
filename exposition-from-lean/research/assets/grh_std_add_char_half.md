---
type: lemma
title: "The standard additive character sees only half the trace of x plus its conjugate"
status: draft
source:
  kind: note
depends_on: [lib_strong_approximation, lib_integral_finite_adeles_compact_open]
uses_definitions: [grh_cm_type_2, grh_a, grh_to_adele_2, grh_std_add_char, grh_place_embedding, lib_standard_additive_character_adeles]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "stdAddChar_half"
  module: "Lib.Adelic.Adeles.AdeleSelfDual"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/AdeleSelfDual.lean"
  lines: "20-22"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md), let $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ be [its adelic ring](../definitions/grh_a.md), let $`\iota\colon E\to\mathbb A_E`$ be the [diagonal embedding](../definitions/grh_to_adele_2.md), and let $`\psi_E`$ be the [standard additive character](../definitions/grh_std_add_char.md) of $`\mathbb A_E`$. Write $`x\mapsto\overline x`$ for the involution of $`\mathbb A_E`$: complex conjugation in each archimedean component, and on $`\mathbb A_{E,f}`$ the continuous extension of the CM involution of $`E`$. Then for every $`x\in\mathbb A_E`$,

```math
\psi_E\bigl(\iota(1/2)\,(x+\overline x)\bigr)=\psi_E(x).
```

## Proof

Throughout, $`c\colon E\to E`$ is the CM conjugation of $`E`$, a field automorphism of $`E`$. Let $`\iota_f\colon E\to\mathbb A_{E,f}`$ be the diagonal embedding into the finite adeles, and $`\widehat{\mathcal O}_E=\prod_v\mathcal O_v\subseteq\mathbb A_{E,f}`$ the integral finite adeles. Write $`\mathbf e(t)=\exp(2\pi i t)`$, and let $`\psi_{E,f}`$ be the [standard additive character of the finite adeles](../library/tate_fourier_analysis/definitions/lib_standard_additive_character_adeles.md). By that definition, $`\psi_{E,f}`$ is an additive character: $`\psi_{E,f}(u+v)=\psi_{E,f}(u)\psi_{E,f}(v)`$. Moreover, every $`x\in\mathbb A_{E,f}`$ can be written as $`x=\iota_f(a)+u`$ with $`a\in E`$ and $`u\in\widehat{\mathcal O}_E`$, and then $`\psi_{E,f}(x)=\mathbf e(\mathrm{Tr}_{E/\mathbb Q}a)`$, independently of the decomposition.

**Claim 1 (the finite involution).** The involution $`z\mapsto\overline z`$ on $`\mathbb A_{E,f}`$ has three properties: it is a ring homomorphism; $`\overline{\iota_f(a)}=\iota_f(c(a))`$ for all $`a\in E`$; and $`\overline{\widehat{\mathcal O}_E}\subseteq\widehat{\mathcal O}_E`$.

*Proof.* By [the structure of the integral finite adeles](../library/cassels_global_fields/assets/lib_integral_finite_adeles_compact_open.md), part 3 applied to $`\sigma=c`$, there is a ring automorphism $`c_{\mathbb A}`$ of $`\mathbb A_{E,f}`$. It is a homeomorphism, satisfies $`c_{\mathbb A}(\iota_f(a))=\iota_f(c(a))`$, and maps $`\widehat{\mathcal O}_E`$ onto $`\widehat{\mathcal O}_E`$. So $`c_{\mathbb A}`$ is a continuous extension of $`c`$ along $`\iota_f`$. By the statement, $`z\mapsto\overline z`$ is also a continuous extension of $`c`$ along $`\iota_f`$. Two continuous maps into $`\mathbb A_{E,f}`$ agree on a closed set, since $`\mathbb A_{E,f}`$ is Hausdorff (part 1 of the same result). These two maps agree on $`\iota_f(E)`$, which is dense in $`\mathbb A_{E,f}`$ by [strong approximation](../library/cassels_global_fields/assets/lib_strong_approximation.md). Hence $`\overline z=c_{\mathbb A}(z)`$ for all $`z`$, and the three properties are those of $`c_{\mathbb A}`$. $`\square`$

**Claim 2 (trace invariance).** For every $`a\in E`$, $`\mathrm{Tr}_{E/\mathbb Q}(c(a))=\mathrm{Tr}_{E/\mathbb Q}(a)`$.

*Proof.* The ring homomorphism $`c`$ fixes $`1`$, hence $`\mathbb Z`$, hence $`\mathbb Q`$. So $`c`$ is a bijective $`\mathbb Q`$-linear map $`E\to E`$. For $`b\in E`$ let $`m_b\colon E\to E`$, $`z\mapsto bz`$, be the $`\mathbb Q`$-linear multiplication map, so that $`\mathrm{Tr}_{E/\mathbb Q}(b)=\mathrm{tr}(m_b)`$. For $`z\in E`$,

```math
(c\circ m_a\circ c^{-1})(z)=c\bigl(a\,c^{-1}(z)\bigr)=c(a)\,z=m_{c(a)}(z).
```

So $`m_{c(a)}=c\,m_a\,c^{-1}`$. Conjugate linear endomorphisms of a finite-dimensional vector space have the same trace, so $`\mathrm{tr}(m_{c(a)})=\mathrm{tr}(m_a)`$. $`\square`$

**Claim 3 (the finite character is involution-invariant).** For every $`x\in\mathbb A_{E,f}`$, $`\psi_{E,f}(\overline x)=\psi_{E,f}(x)`$.

*Proof.* Write $`x=\iota_f(a)+u`$ with $`a\in E`$ and $`u\in\widehat{\mathcal O}_E`$. By Claim 1, $`\overline x=\overline{\iota_f(a)}+\overline u=\iota_f(c(a))+\overline u`$, with $`c(a)\in E`$ and $`\overline u\in\widehat{\mathcal O}_E`$. This is an admissible decomposition of $`\overline x`$. The trace formula for $`\psi_{E,f}`$ and Claim 2 give

```math
\psi_{E,f}(\overline x)=\mathbf e\bigl(\mathrm{Tr}_{E/\mathbb Q}c(a)\bigr)=\mathbf e\bigl(\mathrm{Tr}_{E/\mathbb Q}a\bigr)=\psi_{E,f}(x).\qquad\square
```

**Claim 4 (the finite half-average).** For every $`x\in\mathbb A_{E,f}`$, $`\psi_{E,f}\bigl(\iota_f(2^{-1})(x+\overline x)\bigr)=\psi_{E,f}(x)`$.

*Proof.* Put $`h=\iota_f(2^{-1})`$. Since $`c`$ is a ring homomorphism, $`c(2)=2`$, and so $`c(2^{-1})=c(2)^{-1}=2^{-1}`$. Claim 1 gives $`\overline h=\iota_f(c(2^{-1}))=h`$, and then $`\overline{hx}=\overline h\,\overline x=h\overline x`$. Also $`h+h=\iota_f(2^{-1}+2^{-1})=\iota_f(1)=1`$, so $`hx+hx=x`$. Using the character law, then Claim 3 applied to $`hx`$, and the character law again:

```math
\psi_{E,f}\bigl(h(x+\overline x)\bigr)=\psi_{E,f}(hx)\,\psi_{E,f}(\overline{hx})=\psi_{E,f}(hx)\,\psi_{E,f}(hx)=\psi_{E,f}(hx+hx)=\psi_{E,f}(x).\qquad\square
```

**Step 5 (the archimedean coordinates).** Write $`x=((x_w)_{w\in V_E^\infty},x_f)`$ and $`y=\iota(1/2)(x+\overline x)`$. In $`\mathbb A_E`$ the ring operations and the involution act componentwise. By the definition of the [diagonal embedding](../definitions/grh_to_adele_2.md), $`\iota(1/2)=((\Phi_w(2^{-1}))_w,\iota_f(2^{-1}))`$. Hence

```math
y_w=\Phi_w(2^{-1})\,(x_w+\overline{x_w})\quad(w\in V_E^\infty),\qquad y_f=\iota_f(2^{-1})\,(x_f+\overline{x_f}).
```

Each $`\Phi_w\colon E\to\mathbb C`$ is a unital ring homomorphism, so $`\Phi_w(2)=2`$. Applying $`\Phi_w`$ to $`2\cdot2^{-1}=1`$ then gives $`\Phi_w(2^{-1})=1/2`$. Since $`x_w+\overline{x_w}=2\mathrm{Re}x_w`$, we get $`y_w=\mathrm{Re}x_w`$, a real number, and so $`\mathrm{Re}y_w=\mathrm{Re}x_w`$ for every $`w`$.

**Step 6 (conclusion).** By the definition of the [standard additive character](../definitions/grh_std_add_char.md),

```math
\psi_E(y)=\mathbf e\Bigl(-\sum_{w\in V_E^\infty}2\mathrm{Re}y_w\Bigr)\,\psi_{E,f}(y_f).
```

By Step 5, the archimedean sum equals $`\sum_w2\mathrm{Re}x_w`$, term by term. By Claim 4 applied to $`x_f`$, $`\psi_{E,f}(y_f)=\psi_{E,f}(x_f)`$. Hence

```math
\psi_E(y)=\mathbf e\Bigl(-\sum_{w\in V_E^\infty}2\mathrm{Re}x_w\Bigr)\,\psi_{E,f}(x_f)=\psi_E(x).\qquad\blacksquare
```

## Formalization

```lean
lemma stdAddChar_half {E : Type _} [Field E] [CMType E]
    x : stdAddChar E (toAdele 2⁻¹ * (x + star x)) =
  stdAddChar E x :=
```
