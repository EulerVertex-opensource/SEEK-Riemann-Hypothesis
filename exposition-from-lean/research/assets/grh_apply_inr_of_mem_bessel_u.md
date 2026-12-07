---
type: lemma
title: "Identity entries outside the first row block and the last column block"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_e_star, grh_fi_level, grh_bessel_u]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "apply_inr_of_mem_besselU"
  module: "Lib.Adelic.Witt.FrameAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/FrameAction.lean"
  lines: "169-170"
  statement_hash: "2fcc2fd5e9c7"
  proof_hash: "af0a944da563"
---

## Statement

Let $`A`$ be a commutative ring with involution, and let $`(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Put $`\mu=\kappa\sqcup\{\ast\}`$ and $`I=\mathrm{Fin}(\varrho)\sqcup(\mu\sqcup\mathrm{Fin}(\varrho))`$, where $`\mathrm{Fin}(\varrho)=\{a\in\mathbb N:a<\varrho\}`$. Write $`\mathrm{inr}`$ for the outer right injection and $`e_a^*=\mathrm{inr}(\mathrm{inr}(a))`$ for the [last-block index](../definitions/grh_e_star.md) corresponding to $`a`$.

Let $`T`$ be any $`\mu\times\mu`$ matrix over $`A`$. Let $`J_T`$ be the split Gram matrix with middle block $`T`$ and identity blocks pairing the first and last blocks, with all other blocks zero. Set $`G=\{g\in\mathrm{GL}_I(A):g^*J_Tg=J_T\}`$, where $`g^*`$ denotes conjugate transpose. The [level function](../definitions/grh_fi_level.md) $`\ell`$ on $`I`$ assigns level $`a`$ to the first-block index $`a`$, level $`\varrho`$ to each middle index, and level $`2\varrho-a`$ to $`e_a^*`$. The last subtraction is natural-number subtraction and agrees with ordinary subtraction because $`a<\varrho`$. Let $`\mathsf U`$ be the [block unitriangular subgroup](../definitions/grh_bessel_u.md) of $`G`$ consisting of matrices that are block upper triangular in increasing order of level and have identity diagonal blocks.

Let $`x'\in G`$ and assume $`x'\in\mathsf U`$. For every $`i\in\mu\sqcup\mathrm{Fin}(\varrho)`$ and every $`j\in I`$ such that $`j\ne e_a^*`$ for all $`a\in\mathrm{Fin}(\varrho)`$, the underlying matrix of $`x'`$ satisfies

```math
x'_{\mathrm{inr}(i),j}=\begin{cases}
1 & \text{if }\mathrm{inr}(i)=j,\\
0 & \text{otherwise}.
\end{cases}
```

## Proof

Every row index $`\mathrm{inr}(i)`$ lies in the middle or last block and so has level at least $`\varrho`$, while every column index $`j`$ outside the last block has level at most $`\varrho`$. Thus $`\ell(j)\le\ell(\mathrm{inr}(i))`$, and the defining condition of $`\mathsf U`$ says that such entries of $`x'`$ agree with the identity matrix.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/FrameAction.lean#L169-L170)

```lean
/-- For x' in 𝖴, the entries in rows outside the first block and columns outside the last block
are those of the identity: x' keeps the span X of the e_a and is trivial on X^⊥/X. -/
lemma apply_inr_of_mem_besselU i j : (∀ a, j ≠ eStar a) → x'.1 (inr i) j = ite (inr i = j) 1 0 := by
  simp_all; grind
```
