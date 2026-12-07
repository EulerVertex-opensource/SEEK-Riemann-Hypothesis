---
type: definition
title: "Matching pairs for finite adelic unitary base change above a set of places"
status: draft
depends_on: [grh_is_matching_pair, grh_places_above, grh_norm_ker, lib_unitary_group_hermitian_adelic, grh_twisted_norm]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsMatchingPairAbove"
  module: "Lib.GaloisRep.BaseChange.BaseChangePlaces"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/BaseChangePlaces.lean"
  lines: "119-120"
  statement_hash: "1ad6cb00f36f"
  proof_hash: "bdd909799cd8"
uses_definitions: []
---

## Statement

Let $`E`$ and $`E'`$ be CM number fields, each equipped with a choice of complex embedding inducing each of its infinite places. Fix an $`E`$-algebra structure on $`E'`$, a finite matrix index set $`n`$, an $`E`$-automorphism $`\sigma`$ of $`E'`$, a multiplicative homomorphism $`\mu\colon (\mathbb A_{E,f})^\times\to\mathbb C^\times`$, and a subset $`S`$ of the finite places of $`E`$. Put $`R=\mathbb A_{E',f}`$ and $`q=[E':E]`$. Let $`s\colon R\to R`$ be the finite adelic map induced by $`\sigma`$, which commutes with the adelic involution induced by complex conjugation. For a matrix $`B`$, write $`B^H`$ for its conjugate transpose. Write $`G_0=G_f(E,n)`$ and $`G=G_f(E',n)`$ for the [groups](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) of invertible matrices over the respective finite adele rings satisfying $`B^H B=I`$. Let $`j\colon G_0\to G`$ be entrywise base change along $`\mathbb A_{E,f}\to R`$, and let $`T\colon G\to G`$ apply $`s`$ entrywise.

Let $`u=e_{(S\cup\overline S)_{E'}}\in R`$ be the idempotent with component $`1`$ at each finite place of $`E'`$ in the set $`(S\cup\overline S)_{E'}`$ of [places above](grh_places_above.md) $`S\cup\overline S`$ and component $`0`$ elsewhere, with $`\overline S`$ the set of conjugates of the places in $`S`$. Let $`D=\ker(\mu\circ N_{E'/E})\le R^\times`$ be the [kernel of the norm composed](grh_norm_ker.md) with $`\mu`$, where $`N_{E'/E}`$ on finite ideles is the map on units induced by the algebra norm $`R\to\mathbb A_{E,f}`$. Write $`D_R`$ for the image of $`D`$ under the inclusion $`R^\times\to R`$.

For a self-map $`F`$ of a monoid write $`\mathrm{N}_{F,q}(x)=\prod_{i=0}^{q-1}F^i(x)`$ for the [twisted norm](grh_twisted_norm.md), with factors ordered by increasing $`i`$, $`F^0`$ the identity map, and the empty product equal to the monoid identity. Let $`s_{\mathrm{pol}}\colon R[X]\to R[X]`$ apply $`s`$ to coefficients. For a matrix $`B`$, let $`z(B)`$ denote polynomial evaluation with coefficients acting as scalar matrices, and let $`\chi(B)`$ denote its characteristic polynomial. For a function $`h`$ with values in $`\mathbb C`$, write $`\mathrm{supp}h=\{x\mid h(x)\ne0\}`$.

For $`K\le G`$, $`f\colon G_0\to\mathbb C`$, and $`\varphi\colon G\to\mathbb C`$, we say that $`(f,\varphi)`$ is a matching pair above $`S`$ (for $`\sigma`$, $`\mu`$ and $`K`$) exactly when both of the following conditions hold.

1. For every $`k\in K`$ and every $`\delta\in G`$,

   $`\displaystyle \varphi(k^{-1}\delta T(k))=\varphi(\delta).`$

2. For every $`P`$ in the set

   $`\displaystyle \{\chi(j(g))\mid g\in\mathrm{supp}f\}\ \cup\ \{\chi(\mathrm{N}_{T,q}(\delta))\mid \delta\in\mathrm{supp}\varphi\}`$

   with $`s_{\mathrm{pol}}(P)=P`$, there exists $`z\in R[X]`$ satisfying all of the following requirements.

   - In $`R[X]`$, $`(1-u)z=(1-u)\cdot 1`$.
   - For every $`\gamma\in G`$ with $`\chi(\gamma)=P`$, both of the following hold. For every $`m\in\mathbb N`$ and every $`m\times m`$ matrix $`A`$ over $`R`$, with rows and columns indexed by $`\{0,\ldots,m-1\}`$ (the empty set when $`m=0`$), the implication $`P(A)=0\implies\det(z(A))\in D_R`$ holds. Also,

   $`\displaystyle \bigl(I+u(\gamma-I)\bigr)\bigl(\mathrm{N}_{s_{\mathrm{pol}},q}(z)(\gamma)\bigr)^H=\mathrm{N}_{s_{\mathrm{pol}},q}(z)(\gamma).`$

   - For every $`\gamma,a\in G`$ with $`\chi(\gamma)=P`$ and $`a\bigl((uz)(\gamma)\bigr)^H=(uz)(\gamma)`$, both of the following hold. For every $`g\in G_0`$, if $`j(g)=\gamma`$ and $`\mathrm{N}_{T,q}(a)=\gamma`$, then $`f(g)=\varphi(a)`$. For every $`\delta\in G`$, if $`\mathrm{N}_{T,q}(\delta)=\gamma`$ and $`\varphi(\delta)\ne0`$, then $`a^{-1}\delta\in K`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/BaseChangePlaces.lean#L119-L120)

```lean
/-- The condition `IsMatchingPair` for σ on the finite adeles of E', degree [E':E], the idempotent
of the places above S ∪ S̄, and the ideles killed by μ∘Nm. -/
abbrev IsMatchingPairAbove := IsMatchingPair (adeleMap_star σ) (finrank E E')
  (idem (placesAbove _ S)) (normKer E' μ) (baseChangeGf : Gf E n → _)
```
