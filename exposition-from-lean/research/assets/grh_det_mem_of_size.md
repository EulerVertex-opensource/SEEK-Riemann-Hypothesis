---
type: lemma
title: "Size bound for the determinant of a matrix of size 7"
status: draft
source:
  kind: note
depends_on: [grh_mem_of_size_mono]
uses_definitions: [grh_has_mat_size, grh_size_2, grh_shape_r]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Size.det_mem_ofSize"
  module: "New.RealPlace.Size"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/Size.lean"
  lines: "85-88"
  statement_hash: "d44bf6c6c8e9"
  proof_hash: "d8d1c9386917"
---

## Statement

Let $`A`$ be a commutative ring with involution, let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set and $`k_0\in\kappa`$, and let $`T`$ be an $`A`$-valued square matrix indexed by $`\kappa\sqcup\{\ast\}`$. Fix $`j\in\mathbb N`$ and a [size](../definitions/grh_size_2.md) $`S`$ for $`T`$, with size sets $`B_i`$. For every $`A`$-valued matrix $`Z`$ whose rows and columns are both indexed by $`\{0,\ldots,j-1\}`$, if $`j\le\varrho`$ and every entry of $`Z`$ belongs to $`B_7`$, then $`\det Z\in B_{8j}`$.

## Proof

Induct on $`j`$, with the induction hypothesis applying to every matrix of the given dimension. For $`j=0`$, the determinant of the empty matrix is the empty product $`1`$. The size axioms give $`1\in B_0`$.

Suppose $`j=k+1`$. For each $`b\in\{0,\ldots,k\}`$, let $`Z_b`$ be the $`k\times k`$ submatrix obtained by deleting row $`0`$ and column $`b`$ and keeping the remaining indices in order. Every entry of $`Z_b`$ is an entry of $`Z`$, so it belongs to $`B_7`$. Since $`k\le k+1\le\varrho`$, the induction hypothesis gives $`\det Z_b\in B_{8k}`$. The signed entry $`(-1)^bZ_{0b}`$ is $`Z_{0b}`$ for even $`b`$ and $`-Z_{0b}`$ for odd $`b`$, so it lies in $`B_7`$ because $`B_7`$ is closed under negation. Thus the product axiom $`B_iB_j\subseteq B_{i+j}`$ gives

```math
(-1)^bZ_{0b}\det Z_b\in B_{7+8k}.
```

The expansion of the determinant along row zero gives

```math
\det Z=\sum_{b=0}^{k}(-1)^bZ_{0b}\det Z_b.
```

The [rank](../definitions/grh_shape_r.md) $`r`$ of $`\mathfrak{s}`$ is the cardinality of the full basis index set, which contains a block of $`\varrho`$ indices. Hence the sum has $`k+1\le\varrho\le r`$ terms, within the allowance of $`r+1`$ terms in the sum axiom of a size. Applying that axiom puts the determinant in $`B_{(7+8k)+1}=B_{8(k+1)}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/Size.lean#L85-L88)

```lean
lemma det_mem_ofSize : ∀ Z : Matrix (Fin j) _ A, j ≤ 𝔰.ϱ → S.HasMatSize 7 Z →
  Z.det ∈ S.ofSize (8 * j) := j.rec (by simp) fun _ k Z _ h ↦
  det_succ_row_zero' Z ▸ mem_ofSize_mono (S.sum_mem_ofSize (by simp; lia) fun _ ↦
  S.mul_mem_ofSize (i := 7) (by simp_all [neg_one_pow_eq_ite]) (k _ (by lia) (by tauto)))
```
