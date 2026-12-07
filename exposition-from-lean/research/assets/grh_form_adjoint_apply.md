---
type: lemma
title: "Entrywise formula for the adelic form adjoint in graded coordinates"
status: draft
source:
  kind: note
depends_on: [grh_j_inv_eq_graded_gram, grh_map_graded_gram_mul_apply, grh_vec_mul_j_apply]
uses_definitions: [grh_graded_gram, grh_string_reversal, grh_to_adele_2, grh_space_2, grh_grading_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.formAdjoint_apply"
  module: "Lib.Weil.Periods.FiniteBesselGroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/FiniteBesselGroup.lean"
  lines: "91-94"
  statement_hash: "bb86d8dfa6c2"
  proof_hash: "3d948be26d96"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and let $`I,I',X,X'`$ be index sets with $`I,I'`$ finite. Write $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ for the adele ring with its involution $`z\mapsto\overline z`$, and write $`\iota\colon E\to\mathbb A_E`$ for the [diagonal embedding](../definitions/grh_to_adele_2.md), extended entrywise to matrices. Fix $`s,s'\in\mathbb N`$, sign functions $`\varepsilon:I\to\mathbb Z^\times`$ and $`\varepsilon':I'\to\mathbb Z^\times`$, and $`N\in E`$. Let $`V`$ be a [space](../definitions/grh_space_2.md) over $`E`$ with index set $`I`$ and signs $`\varepsilon`$, and let $`V'`$ be a space over $`E`$ with index set $`I'`$ and signs $`\varepsilon'`$. A space of this kind consists of a Gram matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ such that $`x^{\mathrm H}\iota(J)x`$ is diagonal with the prescribed signs at every infinite place and is the identity at the finite adeles. Here $`\mathrm H`$ denotes transpose followed by entrywise involution.

Let $`Y`$ be a [grading](../definitions/grh_grading_2.md) of $`V`$ with parameters $`(N,X,s)`$ and $`Y'`$ a grading of $`V'`$ with parameters $`(N,X',s')`$, and assume $`X`$ and $`X'`$ are finite. Write $`e:X\sqcup\{0,\dots,s-1\}\simeq I`$ and $`e':X'\sqcup\{0,\dots,s'-1\}\simeq I'`$ for the indexing bijections of the gradings. For such a bijection $`e`$ and $`M\in E`$, let $`J_{e,M}`$ denote the [graded Gram matrix](../definitions/grh_graded_gram.md) with parameter $`M`$. In the coordinates of $`e`$, it has the identity on $`X`$, zero mixed blocks, and a string block whose $`(i,j)`$ entry is $`0`$ if $`i+j\ne s-1`$, $`-M`$ if $`i+j=s-1`$ and $`i=j`$, and $`1`$ otherwise. A string of length zero contributes an empty block. The grading data identify $`J_V=J_{e,N}`$ and $`J_{V'}=J_{e',N}`$ and give $`N\ne0`$ and $`\overline N=N`$. Each grading also carries a nonzero scalar fixed by the involution. Write $`\mathrm{rev}_Y`$ and $`\mathrm{rev}_{Y'}`$ for the respective [string reversals](../definitions/grh_string_reversal.md), which fix the indices of $`X`$ and $`X'`$ and send a string index $`j`$ to $`s-1-j`$ and $`s'-1-j`$, respectively, via the corresponding bijections.

For every $`y\in\mathrm{Mat}_{I'\times I}(\mathbb A_E)`$, every $`a\in I`$, and every $`b\in I'`$, the form adjoint $`y^{\#}=\iota(J_V^{-1})\,y^{\mathrm H}\,\iota(J_{V'})`$ with respect to $`V`$ and $`V'`$ satisfies

```math
(y^{\#})_{a,b}
=\iota\bigl((J_{e,N^{-1}})_{a,\mathrm{rev}_Y(a)}\bigr)\,
\overline{y_{\mathrm{rev}_{Y'}(b),\mathrm{rev}_Y(a)}}\,
\iota\bigl((J_{e',N})_{\mathrm{rev}_{Y'}(b),b}\bigr).
```

## Proof

Each row and each column of a graded Gram matrix has at most one nonzero entry, at the reversed index. Since $`J_V^{-1}=J_{e,N^{-1}}`$, row $`a`$ of $`\iota(J_V^{-1})`$ is supported at $`\mathrm{rev}_Y(a)`$ and column $`b`$ of $`\iota(J_{V'})`$ at $`\mathrm{rev}_{Y'}(b)`$, so the entry $`(a,b)`$ of $`\iota(J_V^{-1})\,y^{\mathrm H}\,\iota(J_{V'})`$ reduces to the single stated term.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/FiniteBesselGroup.lean#L91-L94)

```lean
lemma Grading.formAdjoint_apply y a b : V.formAdjoint V' y a b = gradedGram Y.indexEquiv N⁻¹ a
  (Y.stringReversal a) * star (y (Y'.stringReversal b) (Y.stringReversal a))
  * gradedGram Y'.indexEquiv N (Y'.stringReversal b) b :=
  (Y'.vecMul_J_apply ..).trans (by simp [Y.J_inv_eq_gradedGram, map_gradedGram_mul_apply])
```
