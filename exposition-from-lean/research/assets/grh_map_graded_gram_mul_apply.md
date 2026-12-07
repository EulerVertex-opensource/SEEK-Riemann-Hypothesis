---
type: lemma
title: "Entry formula for left multiplication by a mapped graded Gram matrix"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_graded_gram, grh_string_reversal, grh_space_2, grh_grading_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.map_gradedGram_mul_apply"
  module: "Lib.Weil.Periods.FiniteBesselGroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/FiniteBesselGroup.lean"
  lines: "79-82"
  statement_hash: "5e38f5bf8c2f"
  proof_hash: "f501d1b21cca"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each of its infinite places. Let $`\iota'`$ be a finite index set, let $`X'`$ be a set, and fix $`s'\in\mathbb N`$, $`\varepsilon'\colon\iota'\to\mathbb Z^\times`$, and $`N\in E`$. Let $`V'`$ be a [space](../definitions/grh_space_2.md) over $`E`$ indexed by $`\iota'`$ with signs $`\varepsilon'`$. Its data are a matrix $`J\in E^{\iota'\times\iota'}`$ and an invertible adelic matrix $`x`$ such that $`x^*J_{\mathbb A}x`$ is the standard adelic form, with diagonal $`\varepsilon'`$ at each infinite place and the identity at the finite places. Here $`J_{\mathbb A}`$ is the entrywise image of $`J`$ under the diagonal adelic embedding, and $`x^*`$ is the conjugate transpose.

Let $`Y'`$ be a [grading](../definitions/grh_grading_2.md) of $`V'`$ with parameters $`(N,X',s')`$. Its data consist of a bijection $`e\colon X'\sqcup\{0,\ldots,s'-1\}\to\iota'`$, the equality $`J=J_{e,N}`$, the conditions $`N\ne 0`$ and $`\overline N=N`$, and an element $`c\in E`$ with $`c\ne 0`$ and $`\overline c=c`$. Assume $`X'`$ is finite. Write $`\mathrm{rev}_{Y'}`$ for the [string reversal](../definitions/grh_string_reversal.md), the involution of $`\iota'`$ transported through $`e`$ from the identity on $`X'`$ and the reversal $`a\mapsto s'-1-a`$ on $`\{0,\ldots,s'-1\}`$. The [graded Gram matrix](../definitions/grh_graded_gram.md) $`J_{e,t}`$ is the transport through $`e`$ of the block diagonal matrix with identity block on $`X'`$ and string block whose $`(a,b)`$ entry is $`-t`$ if $`a=b=s'-1-b`$, is $`1`$ if $`a=s'-1-b`$ and $`a\ne b`$, and is $`0`$ otherwise.

Let $`R`$ be a commutative ring, let $`\kappa`$ be any index set, and let $`M\in E`$. Given a unital ring homomorphism $`f\colon E\to R`$ and a matrix $`A\in R^{\iota'\times\kappa}`$, set $`G=J_{e,M}`$ and let $`f[G]`$ denote the entrywise image of $`G`$. Then for every $`i\in\iota'`$ and every $`p\in\kappa`$,
```math
(f[G]A)_{i,p}=f\bigl(G_{i,\mathrm{rev}_{Y'}(i)}\bigr)\,A_{\mathrm{rev}_{Y'}(i),p}.
```

## Proof

Row $`i`$ of $`G=J_{e,M}`$ is supported in the single column $`\mathrm{rev}_{Y'}(i)`$, since the identity block, the zero mixed blocks and the antidiagonal string block all have this shape. Hence the sum $`\sum_jf(G_{i,j})A_{j,p}`$ reduces to its term at $`j=\mathrm{rev}_{Y'}(i)`$, as $`f(0)=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/FiniteBesselGroup.lean#L79-L82)

```lean
lemma Grading.map_gradedGram_mul_apply {R κ : Type} {M} [CommRing R] (f : E →+* R) (A :
  Matrix ι' κ R) : ∀ i p, ((gradedGram Y'.indexEquiv M).map f * A) i p =
  f (gradedGram Y'.indexEquiv M i (Y'.stringReversal i)) * A (Y'.stringReversal i) p := by
  simp [gradedGram, mul_apply, reindex_equiv Y'.indexEquiv, apply_ite f, ← Fin.rev_eq_iff]
```
