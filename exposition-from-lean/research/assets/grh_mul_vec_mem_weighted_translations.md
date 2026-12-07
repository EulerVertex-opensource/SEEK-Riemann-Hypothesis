---
type: lemma
title: "Conjugate transpose preserves weighted translation groups under a valuation support condition"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_weighted_translations]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mulVec_mem_weightedTranslations"
  module: "New.Seesaw.AdmissibleEvaluation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/AdmissibleEvaluation.lean"
  lines: "22-26"
  statement_hash: "a33b5c61da51"
  proof_hash: "bbc58f499a16"
---

## Statement

Let $`E`$ be a CM number field, let $`I`$ be a finite index set and $`J`$ any index set, and let $`q\in\mathbb N`$. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$ and $`\widehat{\mathcal O}_E`$ for its subring of adeles integral at every finite place. For a finite place $`u`$, write $`\mathfrak p_u`$ for the corresponding nonzero prime ideal of $`\mathcal O_E`$, $`\bar u`$ for its conjugate place, and $`v_u`$ for the multiplicative valuation on the completion $`E_u`$. Write $`a(u)`$ for the $`u`$-component of a finite adele $`a`$.

Let $`M\in\mathrm{Mat}_{I\times J}(\mathbb A_{E,f})`$ have every entry in $`\widehat{\mathcal O}_E`$. For any index set $`K`$ and weights $`b\colon K\to\mathbb A_{E,f}`$, write $`\mathcal T_q(b)`$ for the group of [weighted finite adelic translations](../definitions/grh_weighted_translations.md). Its elements are the vectors $`x\colon K\to\mathbb A_{E,f}`$ such that $`v_u(b_k(u)x_k(u))\le 1`$ for every $`k\in K`$ and every finite place $`u`$ with $`q\notin\mathfrak p_u`$, where $`q`$ is viewed in $`\mathcal O_E`$.

For all $`d\colon I\to\mathbb A_{E,f}`$, $`d'\colon J\to\mathbb A_{E,f}`$, and $`y\colon I\to\mathbb A_{E,f}`$, assume $`y\in \mathcal T_q(d)`$ and assume that for every $`i\in I`$, $`j\in J`$, and finite place $`u`$,

```math
v_u(d_i(u))\ne v_u(d'_j(u))\quad\Longrightarrow\quad M_{ij}(\bar u)=0.
```

Then $`M^{\mathrm H}y\in \mathcal T_q(d')`$, where $`M^{\mathrm H}`$ is the conjugate transpose for the involution on finite adeles induced by complex conjugation on $`E`$.

## Proof

Write $`c`$ for complex conjugation on $`E`$. By definition, the adelic involution is the map on finite adeles $`c_{\mathbb A_f}`$ induced by $`c`$. At the target place $`u`$, the definition of $`c_{\mathbb A_f}`$ takes the component at the pullback place $`\bar u`$ and applies the completion map induced by $`c`$. Since $`\overline{\bar u}=u`$, this completion map is the complex conjugation between completions $`E_{\bar u}\to E_u`$, $`x\mapsto\bar x`$. Thus for every finite adele $`a`$,

```math
(a^*)(u)=\overline{a(\bar u)},\qquad v_u((a^*)(u))=v_{\bar u}(a(\bar u)),
```

where the valuation identity holds because conjugation preserves the valuation.

By the definitions of matrix-vector multiplication and of the conjugate transpose, $`M^{\mathrm H}y`$ is the sum over $`i\in I`$ of vectors $`z^{(i)}`$ with $`z^{(i)}_j=(M_{ij})^*y_i`$. Since $`\mathcal T_q(d')`$ is an additive subgroup, it suffices to show that each $`z^{(i)}`$ belongs to it.

Fix $`i\in I`$, $`j\in J`$, and a finite place $`u`$ with $`q\notin\mathfrak p_u`$. If $`v_u(d_i(u))\ne v_u(d'_j(u))`$, the support condition gives $`M_{ij}(\bar u)=0`$. The completion map sends zero to zero, so $`d'_j(u)z^{(i)}_j(u)=0`$, whose valuation is $`0\le 1`$.

If the valuations are equal, multiplicativity and the coordinatewise ring operations on finite adeles give

```math
\begin{aligned}
v_u\bigl(d'_j(u)z^{(i)}_j(u)\bigr)
&=v_{\bar u}\bigl(M_{ij}(\bar u)\bigr)\,v_u(d'_j(u))\,v_u(y_i(u))\\
&=v_{\bar u}\bigl(M_{ij}(\bar u)\bigr)\,v_u\bigl(d_i(u)y_i(u)\bigr)
\le 1.
\end{aligned}
```

The first factor in the last line is at most $`1`$ by entrywise integrality and the valuation criterion for integrality. The second is at most $`1`$ by $`y\in \mathcal T_q(d)`$ at the chosen place $`u`$. Multiplication is monotone in the ordered valuation monoid, so their product is at most $`1`$. This verifies the defining inequality at every required coordinate and place. Closure under finite sums now gives the claim, including the empty sum.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/AdmissibleEvaluation.lean#L22-L26)

```lean
lemma mulVec_mem_weightedTranslations {M : Matrix n n₀ _} (h : IsIntMatrix (Ô E) M) {d d' y} (hy :
  y ∈ weightedTranslations q d) (h' : ∀ i j u, v (d i u) ≠ v (d' j u) → M i j (star u) = 0) :
  Mᴴ *ᵥ y ∈ weightedTranslations q d' := mulVec_eq_sum y _ ▸ sum_mem fun i _ j ↦ by
  simp_all [mem_Ô, IsIntMatrix]
  grind +splitImp [mul_left_comm, mul_le_one', mul_eq_zero]
```
