---
type: lemma
title: "Commutation of a Weyl exchange with the floor subgroup"
status: draft
source:
  kind: note
depends_on: [grh_floor_group_apply]
uses_definitions: [grh_weyl_on, grh_floor_of, grh_opposite_index, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "commute_weylOn"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "195-198"
  statement_hash: "b89d2715e3d5"
  proof_hash: "d84857a28ed4"
---

## Statement

Let $`A`$ be a commutative ring with involution $`c\mapsto\bar c`$, and let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Write the basis index set in three blocks, with $`e_a`$ in the first block and $`e_a^*`$ in the last block for $`0\le a<\varrho`$, and with middle block $`\kappa\sqcup\{z\}`$. Let $`T`$ be any matrix over $`A`$ indexed by the middle block. Let $`J_T`$ be the full [split Gram matrix](../definitions/grh_split_gram.md) with middle block $`T`$, identity blocks pairing $`e_a`$ with $`e_a^*`$ in both directions, and zeros elsewhere. Write $`U(J_T)=\{g\in\mathrm{GL}_{I}(A):g^*J_Tg=J_T\}`$, where $`I`$ is the full basis index set and $`g^*`$ is the conjugate transpose.

The [floor](../definitions/grh_floor_of.md) $`\mathrm{fl}`$ takes value $`a`$ on $`e_a`$ and $`e_a^*`$, value $`\varrho+1`$ on the indices in $`\kappa`$, and value $`\varrho`$ on $`z`$. For $`l\in\mathbb N`$, let $`H_l`$ be the subgroup of $`U(J_T)`$ whose columns at indices $`j`$ with $`\mathrm{fl}(j)< l`$ are the corresponding identity columns.

For every $`l\in\mathbb N`$, $`s\in U(J_T)`$, predicate $`P`$ on $`\mathbb N`$, and function $`p\colon\mathbb N\to A`$, suppose that $`P(a)`$ implies $`a< l`$ for every $`a\in\mathbb N`$ and that $`s\in H_l`$. Let $`W=w_P(p)\in U(J_T)`$ be the [Weyl isometry on the pairs selected](../definitions/grh_weyl_on.md) by $`P`$; it acts on each pair with $`P(a)`$, $`a<\varrho`$, and $`p(a)\in A^\times`$ by

```math
W e_a=p(a)e_a^*,\qquad W e_a^*=\overline{p(a)}^{-1}e_a,
```

where the inverse is the inverse of the unit $`\overline{p(a)}`$. The map $`W`$ fixes every other basis vector. Then $`Ws=sW`$ in $`U(J_T)`$.

## Proof

Let $`D`$ be the set of indices of the exchanged pairs; they have floor below $`l`$ and below $`\varrho`$. Since $`s\in H_l`$, its columns at $`D`$ are identity columns. Its rows at $`D`$ are identity rows as well, because $`s`$ fixes the opposite basis vectors and preserves the form. Set $`C=I\setminus D`$. In $`A^I=A^D\oplus A^C`$ we have $`s=\mathrm{diag}(I_D,S_C)`$ and $`W=\mathrm{diag}(W_D,I_C)`$, which commute.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L195-L198)

```lean
lemma commute_weylOn {p} (h : ∀ a, P a → a < l) (hs : s ∈ GT l) : Commute (weylOn P p) s := by
  ext i; have := floorGroup_apply hs; simp [-Sum.forall] at *; rw [sum_eq_single
    (ite (P (floorOf i) ∧ floorOf i < 𝔰.ϱ ∧ IsUnit (p (floorOf i))) (oppositeIndex i) i)] <;> grind
    (splits := 20) only [oppositeIndex_spec]
```
