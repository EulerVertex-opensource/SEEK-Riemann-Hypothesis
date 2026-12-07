---
type: lemma
title: "The inclusion of integral finite adeles into finite adeles commutes with the star (complex conjugation) involution"
status: draft
source:
  kind: note
  location: "Appendix A, item A.86 of the paper"
depends_on: [grh_mem_ud4, grh_star_mem_ohat]
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "coe_star_Ô"
  module: "Lib.Adelic.Adeles.AdeleIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/AdeleIdempotent.lean"
  lines: "67-67"
---

## Statement

Let $`E`$ be a number field that is a CM field. Let $`\mathbb{A}_{f,E}`$ be the ring of finite adeles of $`E`$, with its star-ring structure $`\star`$. Let $`\widehat{\mathcal{O}}_E \subseteq \mathbb{A}_{f,E}`$ be the subring of integral finite adeles. It is closed under $`\star`$ by preservation of integrality under complex conjugation, and the restricted involution makes it a star ring. Let $`\iota:\widehat{\mathcal{O}}_E\to\mathbb{A}_{f,E}`$ be the inclusion, so $`\iota(x)=\text{the underlying element of }x`$. The variable $`x`$ ranges over $`\widehat{\mathcal{O}}_E`$. Then for every $`x\in\widehat{\mathcal{O}}_E`$, the following equality holds in $`\mathbb{A}_{f,E}`$:

```math
\iota(\star x)=\star\big(\iota(x)\big).
```

The left side is $`\star x`$ computed in $`\widehat{\mathcal{O}}_E`$ and then mapped by the inclusion to $`\mathbb{A}_{f,E}`$. The right side is $`\star`$ computed in $`\mathbb{A}_{f,E}`$ at $`\text{the underlying element of }x`$. The equality is in $`\mathbb{A}_{f,E}`$ because the right side $`\star(\text{the underlying element of }x)`$ is an element of $`\mathbb{A}_{f,E}`$, and there is no inclusion $`\mathbb{A}_{f,E}\to\widehat{\mathcal{O}}_E`$. So the left side is mapped into the ambient ring by the inclusion. This is also why the lemma allows the inclusion to be moved across the involution.

## Proof

Write $`R=\mathbb A_{f,E}`$ and $`T=\widehat{\mathcal O}_E`$, the subring defined in the statement of [the membership criterion for everywhere-integral finite adeles](grh_mem_ud4.md). Let $`c`$ be the nontrivial automorphism of $`E/E^+`$ and let $`\star_R`$ be its prescribed continuous extension to $`R`$. Since $`c`$ fixes $`\mathbb Z`$, it preserves $`\mathcal O_E`$. For each finite place $`w`$, let $`\mathfrak p_{\bar w}=c^{-1}(\mathfrak p_w)`$ and let $`\mathrm{ord}_w(b)`$ be the exponent of $`\mathfrak p_w`$ in the principal fractional ideal $`(b)`$ for $`b\in E^\times`$. Applying $`c`$ to the prime factorization gives

```math
\mathrm{ord}_w(c(b))=\mathrm{ord}_{\bar w}(b).
```

Hence $`c`$ extends to a valuation-preserving isomorphism $`c_w:E_{\bar w}\to E_w`$ carrying $`\mathcal O_{E_{\bar w}}`$ onto $`\mathcal O_{E_w}`$. Its inverse is $`c_{\bar w}`$, since the compositions extend $`c^2=\mathrm{id}_E`$ on the dense copies of $`E`$ in the completions.

Define $`C:R\to R`$ by

```math
(Ca)_w=c_w(a_{\bar w}).
```

The permutation $`w\mapsto\bar w`$ and preservation of the local valuation rings carry the finite set of nonintegral coordinates to its conjugate, so $`C`$ takes values in $`R`$. The maps $`c_w`$ are field isomorphisms and $`c_w\circ c_{\bar w}=\mathrm{id}_{E_w}`$, so $`C`$ is a ring involution. It acts as $`c`$ on diagonal $`E`$. For a restricted-product basic open set

```math
U=\prod_{w\in S}U_w\times\prod_{w\notin S}\mathcal O_{E_w},
```

where $`S`$ is finite and $`U_w`$ is open in $`E_w`$, put $`\bar S=\{\bar w:w\in S\}`$. Then

```math
C^{-1}(U)=\prod_{v\in\bar S}c_{\bar v}^{-1}(U_{\bar v})
\times\prod_{v\notin\bar S}\mathcal O_{E_v}.
```

The exceptional factors are open by continuity of the local maps, and the other factors follow from preservation of the valuation rings. This is a basic open set, so $`C`$ is continuous.

To show that diagonal $`E`$ is dense, take a nonempty basic open set $`U`$ as above and $`a\in U`$. Set $`U_w=\mathcal O_{E_w}`$ for $`w\notin S`$. Choose a positive integer $`d`$ with $`d a_w\in\mathcal O_{E_w}`$ for all $`w`$. Such a $`d`$ can be chosen as a product of sufficiently high powers of the rational primes below the finitely many nonintegral coordinates of $`a`$. Put $`S'=S\cup\{w:\mathrm{ord}_w(d)>0\}`$. For each $`w\in S'`$, choose $`n_w\ge 1`$ with

```math
d a_w+\mathfrak p_w^{n_w}\mathcal O_{E_w}\subseteq dU_w.
```

Every class in $`\mathcal O_{E_w}/\mathfrak p_w^{n_w}\mathcal O_{E_w}`$ has a representative in $`\mathcal O_E`$. Indeed, density in the completion gives a representative in $`E`$ which is integral at $`w`$. Write it as $`b/s`$ with $`b,s\in\mathcal O_E`$ and $`s\notin\mathfrak p_w`$, using $`E\cap\mathcal O_{E_w}=(\mathcal O_E)_{\mathfrak p_w}`$. The class of $`s`$ is invertible modulo $`\mathfrak p_w^{n_w}`$, so replacing $`1/s`$ by a representative of that inverse gives the desired representative in $`\mathcal O_E`$. The Chinese remainder theorem for the pairwise comaximal ideals $`\mathfrak p_w^{n_w}`$ gives $`b_0\in\mathcal O_E`$ with $`b_0-d a_w\in\mathfrak p_w^{n_w}\mathcal O_{E_w}`$ for all $`w\in S'`$. Thus $`b_0/d\in U_w`$ for $`w\in S'`$. At every other place $`b_0`$ is integral and $`d`$ is a unit, so $`b_0/d\in\mathcal O_{E_w}=U_w`$. Hence the diagonal image of $`b_0/d`$ lies in $`U`$.

Each coordinate projection is continuous by the restricted-product basis. Distinct adeles differ in a Hausdorff local field, so $`R`$ is Hausdorff. The continuous maps $`C`$ and $`\star_R`$ agree on diagonal $`E`$, and their equalizer is closed in $`R`$. Density gives $`C=\star_R`$ on $`R`$.

For $`x\in T`$, the lemma [Complex conjugation preserves everywhere-integral finite adeles](grh_star_mem_ohat.md) gives $`\star_R(x)\in T`$. Thus $`T`$ inherits $`\star_T=\star_R|_T`$, with additivity, reversal of multiplication, and involutivity inherited from $`R`$. For the inclusion $`\iota:T\hookrightarrow R`$, the element $`\iota(x)`$ is the underlying element of $`x`$ in $`R`$. The restriction therefore gives the equality in $`R`$

```math
\iota(\star_T(x))=\star_R(\iota(x)).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/AdeleIdempotent.lean#L67-L67)

```lean
@[simp, norm_cast] lemma coe_star_Ô x : (star x : Ô E) = star x.1 := rfl
```
