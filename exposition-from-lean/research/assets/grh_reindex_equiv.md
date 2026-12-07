---
type: lemma
title: "Reindexing quantifiers, finite sums, and finite products along a bijection"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "reindex_equiv"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "30-34"
---

## Statement

Let $`e : \alpha \xrightarrow{\sim} \beta`$ be a bijection (`EquivLike`). Then:
1. for every predicate $`p`$ on $`\beta`$, $`(\forall y \in \beta,\, p(y)) \iff (\forall x \in \alpha,\, p(e(x)))`$;
2. for every predicate $`p`$ on $`\beta`$, $`(\exists y \in \beta,\, p(y)) \iff (\exists x \in \alpha,\, p(e(x)))`$;
3. when $`\alpha`$ and $`\beta`$ are finite and $`f : \beta \to M`$, we have $`\sum_{i \in \beta} f(i) = \sum_{i \in \alpha} f(e(i))`$ for every additive commutative monoid $`M`$, and $`\prod_{i \in \beta} f(i) = \prod_{i \in \alpha} f(e(i))`$ for every commutative monoid $`M`$.

## Proof

Since $`e`$ is bijective (and in particular surjective), universal and existential quantification over $`\beta`$ reduce to quantification over $`\alpha`$ via $`e`$, and finite sums and products are invariant under reindexing along a bijection (`Function.Bijective.sum_comp`, `Function.Bijective.prod_comp`).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L30-L34)

```lean
lemma reindex_equiv {F α β} [EquivLike F α β] (e : F) : (∀ {p : β → _}, (∀ y, p y) ↔ ∀ x, p (e x)) ∧
    (∀ {p : β → _}, (∃ y, p y) ↔ ∃ x, p (e x)) ∧ ∀ [Fintype α] [Fintype β] {M : Type} (f : β → M),
    (∀ [AddCommMonoid M], ∑ i, f i = ∑ i, f (e i)) ∧ ∀ [CommMonoid M], ∏ i, f i = ∏ i, f (e i) :=
  have b := EquivLike.bijective e
  ⟨b.2.forall, b.2.exists, fun _ ↦ by simp [b.sum_comp, b.prod_comp]⟩
```
