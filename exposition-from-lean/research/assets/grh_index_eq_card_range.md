---
type: lemma
title: "The index of a completion group equals the cardinality of the associated complex embedding range"
status: draft
source:
  kind: note
depends_on: [grh_complex_emb_of_eq_iff]
uses_definitions: [grh_is_completion_group, grh_complex_emb_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsCompletionGroup.index_eq_card_range"
  module: "New.Selmer.DeterminantBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/DeterminantBound.lean"
  lines: "98-100"
  statement_hash: "3b97a3c3e826"
  proof_hash: "91a2deff65be"
---

## Statement

Let $`\ell`$ be a prime, let $`G_\ell=\mathrm{Gal}(\overline{\mathbb Q}_\ell/\mathbb Q_\ell)`$, and fix a ring isomorphism $`\iota_\ell\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_\ell`$. Let $`E'`$ be a field and let $`\Gamma`$ be a group equipped with a topology. Let $`e\colon E'\to\overline{\mathbb Q}_\ell`$ be a ring homomorphism and $`j\colon\Gamma\to G_\ell`$ a group homomorphism. Put $`H=j(\Gamma)`$. Assume that $`j`$ is an open embedding and that, for every $`g\in G_\ell`$, membership $`g\in H`$ is equivalent to $`g(e(x))=e(x)`$ for every $`x\in E'`$. Define $`f\colon G_\ell\to\mathrm{Hom}_{\mathrm{Ring}}(E',\mathbb C)`$ by $`f(g)=\iota_\ell^{-1}\circ g^{-1}\circ e`$. Then
```math
[G_\ell:H]=\#\mathrm{im} f.
```
The index is the cardinality of the set of left cosets. Here both sides use the convention that the cardinality of an infinite set is $`0`$; for a finite set $`\#`$ is the ordinary cardinality.

## Proof

By [the equality criterion for these complex embeddings](grh_complex_emb_of_eq_iff.md), for all $`g,g'\in G_\ell`$ one has $`f(g)=f(g')`$ if and only if $`g(g')^{-1}\in H`$. For arbitrary $`a,b\in G_\ell`$, applying this with $`g=a^{-1}`$ and $`g'=b^{-1}`$ gives
```math
f(a^{-1})=f(b^{-1})\quad\Longleftrightarrow\quad a^{-1}b\in H\quad\Longleftrightarrow\quad aH=bH.
```
The last equivalence holds because $`a^{-1}b\in H`$ means $`b=ah`$ for some $`h\in H`$, in which case $`bH=ahH=aH`$. Conversely, if $`aH=bH`$, then $`b\in aH`$ and hence $`a^{-1}b\in H`$. Thus $`aH\mapsto f(a^{-1})`$ is well defined and injective as a map from the set of left cosets to $`\mathrm{im} f`$. It is surjective because any element $`f(g)`$ of the range is the image of $`g^{-1}H`$. This bijection gives the asserted equality, since the index $`[G_\ell:H]`$ is the cardinality of the coset quotient.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/DeterminantBound.lean#L98-L100)

```lean
lemma IsCompletionGroup.index_eq_card_range (hj : IsCompletionGroup e j) : j.range.index =
  .card (Set.range (complexEmbOf e)) := Nat.card_congr ((Quotient.congr (.inv _) (by
  simp [hj.complexEmbOf_eq_iff, QuotientGroup.leftRel_eq])).trans (Setoid.quotientKerEquivRange _))
```
