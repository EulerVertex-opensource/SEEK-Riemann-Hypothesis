---
type: lemma
title: "The split Gram matrix is preserved by entrywise ring maps"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_rat_middle, grh_filling_2, grh_split_gram, grh_middle_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.map_splitGram_ratMiddle"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "138-139"
  statement_hash: "28b50ba31b77"
  proof_hash: "482e94b9bfbb"
---

## Statement

Let $`E`$ be a CM number field equipped, for each infinite place, with a chosen complex embedding inducing that place. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) for $`(E,\mathfrak s)`$ and write $`N\in\mathbb N`$ for its prime. Let $`R`$ and $`R'`$ be commutative rings and $`f\colon R\to R'`$ a unital ring homomorphism.

Put $`L=\{i\in\mathbb N:i<\varrho\}`$ and $`M=\kappa\sqcup\{z\}`$, where $`z`$ labels the singleton summand. For a commutative ring $`A`$, let $`N_A`$ be the image of $`N`$ in $`A`$. The [split Gram matrix](../definitions/grh_split_gram.md) $`J_{T_{S,A}}`$ of the [standard Gram matrix of the middle summand](../definitions/grh_rat_middle.md) $`T_{S,A}`$ has rows and columns indexed by $`L\sqcup(M\sqcup L)`$ and is given in that block order by

```math
J_{T_{S,A}}=\begin{pmatrix}
0 & 0 & I_L\\
0 & \mathrm{diag}(I_\kappa,[-N_A]) & 0\\
I_L & 0 & 0
\end{pmatrix}.
```

Applying $`f`$ entrywise to $`J_{T_{S,R}}`$ gives $`J_{T_{S,R'}}`$.

## Proof

By the definitions of $`T_{S,A}`$ and of the [block-diagonal middle Gram matrix](../definitions/grh_middle_gram.md) $`T_N`$, the middle Gram matrix has the identity block on $`\kappa`$, the single entry $`-N_A`$ on the singleton summand, and zero entries between these summands. By the definitions of the split Gram matrix and the hyperbolic Gram matrix, it occupies the middle diagonal block of $`J_{T_{S,A}}`$. The two identity blocks pair the copies of $`L`$ by their common labels, and all other blocks are zero.

Fix a row and a column. If both lie in the singleton summand, the entry of $`J_{T_{S,R}}`$ is $`-N_R`$. Since $`f`$ preserves negation and natural-number casts, its image is $`-N_{R'}`$, the corresponding entry of $`J_{T_{S,R'}}`$. Every other entry is determined by the block positions and the index labels. It is $`1`$ if the two indices are equal labels in the $`\kappa`$ block or equal labels in opposite copies of $`L`$, and $`0`$ otherwise. The same rule gives the corresponding entry over $`R'`$, and $`f`$ preserves both $`0`$ and $`1`$. Thus every entry of the entrywise image agrees with that of $`J_{T_{S,R'}}`$, and the matrices are equal.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L138-L139)

```lean
lemma map_splitGram_ratMiddle {R'} [CommRing R'] (f : R →+* R') : (S.ratMiddle R).splitGram.map f =
  (S.ratMiddle _).splitGram := by aesop
```
