---
type: lemma
title: "Invariance of the string map under adelic unitary actions on the complementary summands"
status: draft
source:
  kind: note
depends_on: [grh_rat_coord_matrix_incl_x]
uses_definitions: [grh_rat_coord_matrix, grh_string_map, grh_space_2, grh_grading_2, grh_graded_blocks]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "inclX_mul_stringMap_mul_inclX_inv"
  module: "New.Seesaw.EdgePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/EdgePair.lean"
  lines: "133-135"
  statement_hash: "0e72aea14c21"
  proof_hash: "47a3c534ef75"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place $`w`$. Write $`R=\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$ for its adele ring and $`\jmath:E\to R`$ for the diagonal embedding using these choices. For a finite set $`I`$ and a sign function $`\eta:I\to\mathbb Z^\times`$, let $`G_I(\eta)`$ be the product of $`U(\mathrm{diag}\eta)`$ over the infinite places and $`U(1_I)`$ over the finite adele ring. Here $`U(H)`$ consists of the invertible matrices $`A`$ satisfying $`A^*HA=H`$, where $`*`$ denotes conjugate transpose. Write $`h_{\mathbb A}`$ for the adelic matrix formed from the components of $`h\in G_I(\eta)`$.

Let $`\iota,\iota',X,X'`$ be finite sets, let $`\varepsilon:\iota\to\mathbb Z^\times`$ and $`\varepsilon':\iota'\to\mathbb Z^\times`$ be sign functions, and let $`s,s'\in\mathbb N`$. Take [spaces](../definitions/grh_space_2.md) $`V`$ and $`V'`$ over $`E`$ with indices and signs $`(\iota,\varepsilon)`$ and $`(\iota',\varepsilon')`$. Such a space $`W`$ on $`(I,\eta)`$ consists of a matrix $`J_W`$ over $`E`$ and a matrix $`x_W\in\mathrm{GL}_I(R)`$ such that $`x_W^*\jmath(J_W)x_W`$ is $`\mathrm{diag}\eta`$ at each infinite place and the identity at the finite places. Here $`\jmath`$ is applied to matrices entrywise. Write $`M_W(h)=x_Wh_{\mathbb A}x_W^{-1}`$ for the [matrix](../definitions/grh_rat_coord_matrix.md) of $`h`$ in rational coordinates.

Fix $`N\in E`$ and [gradings](../definitions/grh_grading_2.md) $`Y`$ of $`V`$ on $`X`$ with length $`s`$ and $`Y'`$ of $`V'`$ on $`X'`$ with length $`s'`$, both with parameter $`N`$. Write $`[t]=\{a\in\mathbb N:a< t\}`$. A grading of $`W`$ on $`Z`$ with length $`t`$ consists of a bijection $`Z\sqcup[t]\simeq I`$ under which $`J_W`$ has diagonal blocks $`1_Z`$ and $`H_t(N)`$ and zero mixed blocks. The $`(a,b)`$ entry of $`H_t(N)`$ is zero unless $`a+b+1=t`$, in which case it is $`-N`$ if $`a=b`$ and $`1`$ otherwise. The grading requires $`N\ne 0`$ and $`\overline N=N`$, and supplies a scalar $`c\in E`$ with $`c\ne 0`$ and $`\overline c=c`$. Denote the two grading bijections by $`e_Y`$ and $`e_{Y'}`$ and the scalar of $`Y`$ by $`c_Y`$.

The inclusion of the definite factor $`i_Y:G_X(1)\to G_\iota(\varepsilon)`$ is the map whose rational-coordinate matrix $`M_V(i_Y(h))`$, in the indexing supplied by $`e_Y`$, is $`\mathrm{diag}(h_{\mathbb A},1_{[s]})`$. Define $`i_{Y'}`$ using $`e_{Y'}`$ in the same way. Let $`T=\mathsf T_{Y,Y'}`$ be the [string map](../definitions/grh_string_map.md) from $`Y`$ to $`Y'`$, a matrix over $`R`$ with rows indexed by $`\iota'`$ and columns by $`\iota`$. In the indexing supplied by $`e_{Y'}`$ on rows and $`e_Y`$ on columns, its only possibly nonzero block is the string-to-string block. For $`b\in[s']`$ and $`a\in[s]`$, that block has entry zero if $`b\ne a`$ as natural numbers and entry $`\jmath(u_av_a)`$ if $`b=a`$. Here $`u_a=1`$ if $`(s\text{ is odd})\Longleftrightarrow(2a+1< s)`$ and $`u_a=c_Y`$ otherwise, while $`v_a=-N`$ if $`2a+1=s`$ and $`v_a=1`$ otherwise.

Then for every $`g\in G_X(1)`$ and $`g'\in G_{X'}(1)`$,

```math
M_{V'}(i_{Y'}(g'))\,T\,M_V\bigl((i_Y(g))^{-1}\bigr)=T.
```

## Proof

The map $`i_Y`$ is a group homomorphism, so $`(i_Y(g))^{-1}=i_Y(g^{-1})`$. By [the rational-coordinate matrix of the inclusion](grh_rat_coord_matrix_incl_x.md), the two outside factors, in the gradings' respective indexings, are therefore $`\mathrm{diag}(g'_{\mathbb A},1_{[s']})`$ and $`\mathrm{diag}((g^{-1})_{\mathbb A},1_{[s]})`$. By the definitions of the string map and of the [reindexed block-diagonal matrix](../definitions/grh_graded_blocks.md), the middle factor in these indexings is $`\begin{pmatrix}0&0\\0&B\end{pmatrix}`$, where $`B`$ is the $`[s']`$-by-$`[s]`$ block in the statement. Applying $`\jmath`$ entrywise preserves each zero block.

In a matrix product, the entry at a fixed row and column is a finite sum over the shared index. Reindexing that sum by $`e_{Y'}`$ in the first multiplication and by $`e_Y`$ in the second preserves it. Thus the reindexed product can be computed as

```math
\begin{pmatrix}g'_{\mathbb A}&0\\0&1_{[s']}\end{pmatrix}
\begin{pmatrix}0&0\\0&B\end{pmatrix}
\begin{pmatrix}(g^{-1})_{\mathbb A}&0\\0&1_{[s]}\end{pmatrix}
=
\begin{pmatrix}0&0\\0&B\end{pmatrix}.
```

Indeed, the zero mixed blocks of the outside factors keep all contributions in the string-to-string block, where left multiplication by $`1_{[s']}`$ and right multiplication by $`1_{[s]}`$ leave each entry of $`B`$ unchanged. The same computation allows empty index sets, with empty sums equal to zero. Relabelling the rows and columns back by the grading bijections gives the asserted equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/EdgePair.lean#L133-L135)

```lean
lemma inclX_mul_stringMap_mul_inclX_inv g g' : V'.ratCoordMatrix (Y'.inclX g') * Y.stringMap Y' *
  V.ratCoordMatrix (Y.inclX g)⁻¹ = Y.stringMap Y' := by
  simp [← map_inv, stringMap, reindex_equiv Y.indexEquiv, reindex_equiv Y'.indexEquiv]
```
