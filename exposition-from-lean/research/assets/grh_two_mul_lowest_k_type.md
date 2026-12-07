---
type: lemma
title: "Coordinate formula for twice the lowest K-type weight"
status: draft
source:
  kind: note
depends_on: [grh_two_mul_param_add_rho]
uses_definitions: [grh_lowest_k_type]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "two_mul_lowestKType"
  module: "Lib.DiscreteSeries.Rigidity.CasimirBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Rigidity/CasimirBound.lean"
  lines: "123-126"
  statement_hash: "460c962cdb2c"
  proof_hash: "d9c22cf16609"
---

## Statement

Let $`I`$ be a finite index set, let $`\varepsilon:I\to\mathbb Z^\times`$ and $`l:I\to\mathbb Z`$, and let $`h\in\mathbb R`$. Assume that $`l`$ is injective, that $`l(i)+|I|-1`$ is even for every $`i\in I`$, and that $`2h\le |l(i)-l(j)|`$ whenever $`i,j\in I`$ satisfy $`\varepsilon(i)\ne\varepsilon(j)`$. The gap inequality is taken in $`\mathbb R`$.

For a relation $`r`$ on $`I`$, let $`2\rho_r(i)`$ be the signed count, the integer

```math
2\rho_r(i)=\#\{j\in I:r(i,j),\ l(j)< l(i)\}-\#\{j\in I:r(i,j),\ l(i)< l(j)\}.
```

Write $`2\rho_{\top}`$, $`2\rho_{=}`$, and $`2\rho_{\ne}`$ for the signed counts of the universal relation, equality of signs, and inequality of signs, respectively. The [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type $`\Lambda=\Lambda(l)`$ has coordinates

```math
\Lambda_i=\left\lfloor\frac{l(i)+2\rho_{\top}(i)}{2}\right\rfloor-2\rho_{=}(i).
```

Then for every $`i\in I`$,

```math
2\Lambda_i=l(i)+2\rho_{\ne}(i)-2\rho_{=}(i).
```

## Proof

By injectivity of $`l`$, $`2\rho_\top(i)=|I|-1-2\,\#\{j\in I:l(i)< l(j)\}`$, so $`l(i)+2\rho_\top(i)`$ is even by the parity hypothesis and the floor in $`\Lambda_i`$ is exact. Splitting each count according to whether $`\varepsilon(j)=\varepsilon(i)`$ gives $`2\rho_\top=2\rho_=+2\rho_{\ne}`$, hence $`2\Lambda_i=l(i)+2\rho_\top(i)-2\cdot2\rho_=(i)=l(i)+2\rho_{\ne}(i)-2\rho_=(i)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Rigidity/CasimirBound.lean#L123-L126)

```lean
@[local grind .] lemma two_mul_lowestKType : 2 * l.lowestKType i =
  l i + twoRho l (ε · ≠ ε ·) i - twoRho l (ε · = ε ·)
  i := by simp [lowestKType, twoRho, filter_and, filter_not,
  sdiff_inter_right_comm]; grind [two_mul_paramAddRho]
```
