---
type: definition
title: "Entrywise ring homomorphism on the integral finite adelic unitary subgroup"
status: draft
depends_on: [lib_unitary_group_hermitian_adelic]
uses_definitions: [grh_int_gl_map, grh_kf]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Kf.map"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "165-166"
  statement_hash: "676220c87eff"
  proof_hash: "af7fe529de45"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, and let $`S`$ be a commutative ring. Write $`\mathbb A_{E,f}`$ for the finite adele ring of $`E`$ and $`\widehat{\mathcal O}_E`$ for its subring of adeles integral at every finite place. Let $`g^*`$ denote conjugate transpose for the involution on $`\mathbb A_{E,f}`$ induced by CM conjugation. The [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) $`K_0`$ consists of the matrices $`g\in\mathrm{GL}_n(\mathbb A_{E,f})`$ with $`g^*g=I_n`$ for which every entry of both $`g`$ and $`g^{-1}`$ lies in $`\widehat{\mathcal O}_E`$.

For a unital ring homomorphism $`f\colon\widehat{\mathcal O}_E\to S`$, we write $`\mathrm{GL}_n(f)\colon K_0\to\mathrm{GL}_n(S)`$ for the homomorphism given by entrywise application of $`f`$. It first sends $`g`$ to its underlying invertible matrix over $`\widehat{\mathcal O}_E`$, then applies $`f`$ entrywise, as in the entrywise map on the integral general linear group. For every $`g\in K_0`$ and every $`i,j\in n`$, its matrix and inverse have entries

```math
(\mathrm{GL}_n(f)(g))_{ij}=f(g_{ij}),\qquad (\mathrm{GL}_n(f)(g)^{-1})_{ij}=f((g^{-1})_{ij}).
```

The homomorphism property consists of $`\mathrm{GL}_n(f)(I_n)=I_n`$ and $`\mathrm{GL}_n(f)(gh)=\mathrm{GL}_n(f)(g)\,\mathrm{GL}_n(f)(h)`$ for all $`g,h\in K_0`$. These identities follow because $`f`$ preserves $`0`$, $`1`$, finite sums, and products. Applying the multiplication identity to $`g`$ and $`g^{-1}`$ in both orders gives the displayed inverse.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L165-L166)

```lean
/-- For a ring homomorphism f from the integral finite adeles to S, the homomorphism K_0 →
GL_n(S) applying f to each entry. -/
def Kf.map {S} [CommRing S] (f : Ô E →+* S) : Kf E n →* GL n S :=
  (intGL.map f).comp ((U 1).subtype.subgroupComap _)
```
