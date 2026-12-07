---
type: lemma
title: "Local retractions and the integral level at a split place with a unique place above it"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_local_retraction, grh_places_above, grh_local_level, grh_gf_at_place, grh_int_gl_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isLocalRetraction_atSplit"
  module: "Lib.GaloisRep.BaseChange.TwistedTraceSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/TwistedTraceSum.lean"
  lines: "62-66"
  statement_hash: "aed6b31f3d51"
  proof_hash: "f8c1818e2a6b"
---

## Statement

Let $`E`$ and $`E'`$ be CM number fields, each equipped with a choice of complex embedding inducing each of its infinite places, and equip $`E'`$ with an $`E`$-algebra structure. Let $`n`$ be a finite matrix index set. Write $`\bar v`$ for the conjugate of a finite place $`v`$, and $`b(v)=v|_E`$ for the place of $`E`$ below a finite place $`v`$ of $`E'`$. Fix finite places $`w`$ of $`E`$ and $`u`$ of $`E'`$ and assume that for every finite place $`v`$ of $`E'`$, $`b(v)=w`$ if and only if $`v=u`$. Assume that $`\bar u\ne u`$ and $`\bar w\ne w`$.

For $`F=E`$ or $`E'`$, let $`G_f(F,n)`$ be the group of invertible matrices over the finite adeles of $`F`$ satisfying $`g^*g=1`$, where $`*`$ is conjugate transpose. For a finite place $`p`$ of $`F`$, write $`r_p:G_f(F,n)\to\mathrm{GL}_n(F_p)`$, $`g\mapsto g_p`$, for the projection to the component at $`p`$. At a split place $`p`$, write $`\iota_p:\mathrm{GL}_n(F_p)\to G_f(F,n)`$ for the split-place homomorphism, which has component $`x`$ at $`p`$ on input $`x`$ and identity components outside $`\{p,\bar p\}`$.

For a set $`S`$ of finite places of $`F`$, write $`\bar S=\{\bar p:p\in S\}`$. A pair of homomorphisms $`a:A\to G_f(F,n)`$ and $`r:G_f(F,n)\to A`$ is a [local retraction](../definitions/grh_is_local_retraction.md) at $`S`$ if every $`a(x)`$ has identity components outside $`S\cup\bar S`$, $`r(a(x))=x`$ for every $`x\in A`$, and $`\ker r`$ consists exactly of the elements with identity components at every place in $`S`$. Let $`K_S`$ be the [local level subgroup](../definitions/grh_local_level.md) of $`G_f(F,n)`$ consisting of the elements whose components at every $`p\in S`$ lie in $`\mathrm{GL}_n(\mathcal O_{F_p})`$, viewed inside $`\mathrm{GL}_n(F_p)`$, where $`\mathcal O_{F_p}`$ is the valuation ring of the completion $`F_p`$.

Set $`P=b^{-1}(\{w,\bar w\})`$, the set of [places](../definitions/grh_places_above.md) of $`E'`$ above $`w`$ and its conjugate. Then $`(\iota_w,r_w)`$ is a local retraction at $`\{w\}`$, $`(\iota_u,r_u)`$ is a local retraction at $`P`$, and, for $`F=E'`$,

```math
K_P=r_u^{-1}\bigl(\mathrm{GL}_n(\mathcal O_{E'_u})\bigr).
```

## Proof

Since contraction commutes with conjugation and $`u`$ is the only place above $`w`$, the only place above $`\bar w`$ is $`\bar u`$, so $`P=\{u,\bar u\}`$. The map $`\iota_p`$ has identity components outside $`\{p,\bar p\}`$ and $`r_p\circ\iota_p=\mathrm{id}`$, and $`\ker r_w`$ is the set of elements trivial at $`w`$. For $`g\in G_f(E',n)`$, the relation $`g^*g=1`$ makes $`g_{\bar u}`$ the conjugate inverse transpose of $`g_u`$, so $`g_{\bar u}=1`$ if and only if $`g_u=1`$, and $`g_{\bar u}`$ is integral if and only if $`g_u`$ is; this gives the kernel condition at $`P`$ and $`K_P=r_u^{-1}(\mathrm{GL}_n(\mathcal O_{E'_u}))`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/TwistedTraceSum.lean#L62-L66)

```lean
lemma isLocalRetraction_atSplit n [Fintype n] {w u} (h : ∀ v, .below E v = w ↔ v = u) hu hw :
    IsLocalRetraction (n := n) (atSplit hw) (atPlace w) {w} ∧ IsLocalRetraction (n :=
  n) (atSplit hu) (atPlace u) (placesAbove E' {w}) ∧ localLevel n (placesAbove _ {w}) =
  .comap (atPlace u) (intGL n Valued.v.integer) := by simp_all [IsLocalRetraction, ← below_star,
  star_eq_iff_star_eq, atPlace_star_eq_one_iff, atPlace_atSplit_of_ne]; tauto
```
