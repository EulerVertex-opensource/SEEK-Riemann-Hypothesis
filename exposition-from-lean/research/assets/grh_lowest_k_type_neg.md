---
type: lemma
title: "Negating a Harish–Chandra parameter negates its lowest K-type weight"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_lowest_k_type]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "lowestKType_neg"
  module: "Lib.DiscreteSeries.Rigidity.CasimirBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Rigidity/CasimirBound.lean"
  lines: "141-141"
  statement_hash: "46c81432ae2c"
  proof_hash: "85a5ebfda27c"
---

## Statement

Let $`I`$ be a finite set, let $`\varepsilon\colon I\to\mathbb Z^\times=\{1,-1\}`$, let $`l\colon I\to\mathbb Z`$, and let $`h\in\mathbb R`$. Assume that $`l`$ is injective, that $`l_i+|I|-1`$ is even for every $`i\in I`$, and that $`2h\le |l_i-l_j|`$ for all $`i,j\in I`$ with $`\varepsilon_i\ne\varepsilon_j`$, with the absolute value viewed as a real number.

For an integer vector $`v`$ on $`I`$ and a relation $`r`$ on $`I`$, let $`2\rho^{v}_r(i)`$ be the signed count for the level function $`v`$,
```math
2\rho^{v}_r(i)=\#\{j\in I:r(i,j)\ \text{and}\ v_j< v_i\}-\#\{j\in I:r(i,j)\ \text{and}\ v_i< v_j\}.
```
Write $`\top`$ for the relation that holds for every pair and $`r_\varepsilon`$ for the relation $`\varepsilon_i=\varepsilon_j`$. The [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type of $`v`$ is the integer vector $`\Lambda(v)`$ with coordinates
```math
\Lambda(v)_i=\left\lfloor\frac{v_i+2\rho^{v}_{\top}(i)}{2}\right\rfloor-2\rho^{v}_{r_\varepsilon}(i).
```
Then $`\Lambda(-l)=-\Lambda(l)`$, with negation taken pointwise.

## Proof

Replacing $`l`$ by $`-l`$ exchanges the two counted sets in each signed count, so $`2\rho^{-l}_r(i)=-2\rho^{l}_r(i)`$ for every relation $`r`$. By injectivity, $`2\rho^{l}_{\top}(i)=a-b`$ with $`a+b=|I|-1`$, so $`l_i+2\rho^{l}_{\top}(i)`$ has the parity of $`l_i+|I|-1`$ and is even; the floor is therefore an exact half, and it changes sign together with the numerator, giving $`\Lambda(-l)_i=-\Lambda(l)_i`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Rigidity/CasimirBound.lean#L141-L141)

```lean
@[simp] lemma lowestKType_neg : (-l).lowestKType = -l.lowestKType := by grind [hg.neg, twoRho_neg]
```
