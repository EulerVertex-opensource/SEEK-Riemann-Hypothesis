---
type: lemma
title: "The determinant of the padded leading matrix equals the leading principal minor"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_padded_leading, grh_leading_minor]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.det_paddedLeading"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "320-323"
  statement_hash: "8e264869be7e"
  proof_hash: "17188f7ea43c"
---

## Statement

Let $`\mathfrak{s}`$ be a shape, consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Let $`R`$ be a commutative ring and put $`n=\varrho+1`$. For every $`j\in\{0,\ldots,n\}`$ and every matrix $`Z`$ over $`R`$ with rows and columns indexed by $`\{0,\ldots,n-1\}`$, let $`P=\mathrm{pad}_j(Z)`$ be the [padded leading matrix](../definitions/grh_padded_leading.md) on the same index set, given by

```math
P_{ab}=\begin{cases}
Z_{ab} & a< j,\\
\delta_{ab} & a\ge j,
\end{cases}
```

where $`\delta_{ab}`$ is $`1_R`$ when $`a=b`$ and $`0_R`$ otherwise. Then $`\det P`$ equals the leading principal minor $`\Delta_{< j}(Z)`$, the determinant of the submatrix of $`Z`$ with rows and columns indexed by $`\{0,\ldots,j-1\}`$. At $`j=0`$ this submatrix is empty and its determinant is $`1_R`$.

## Proof

Write $`I=\{0,\ldots,n-1\}`$ and $`A=\{a\in I:a< j\}`$. The row-indexed Leibniz formula gives

```math
\det P=\sum_{\sigma\in\mathrm{Sym}(I)}\mathrm{sgn}(\sigma)\prod_{a\in I}P_{a,\sigma(a)}.
```

If $`\sigma`$ moves any $`a\in I\setminus A`$, then $`P_{a,\sigma(a)}=\delta_{a,\sigma(a)}=0`$, so the corresponding term vanishes. A permutation fixing $`I\setminus A`$ pointwise restricts to a permutation of $`A`$, since each index outside $`A`$ already has itself as its unique preimage. Conversely, every permutation $`\tau`$ of $`A`$ extends uniquely to such a permutation $`\sigma`$ by fixing $`I\setminus A`$.

The inversions of $`\sigma`$ are exactly those of $`\tau`$. Pairs entirely outside $`A`$ are fixed, and if $`a\in A`$ and $`b\in I\setminus A`$, then both $`a< b`$ and $`\sigma(a)< j\le\sigma(b)`$. Thus $`\mathrm{sgn}(\sigma)=\mathrm{sgn}(\tau)`$. In the product for $`\sigma`$, each row outside $`A`$ contributes $`1_R`$ and each row $`a\in A`$ contributes $`Z_{a,\tau(a)}`$. Consequently,

```math
\det P=\sum_{\tau\in\mathrm{Sym}(A)}\mathrm{sgn}(\tau)\prod_{a\in A}Z_{a,\tau(a)}=\det(Z_{A,A}).
```

The order-preserving identification of $`\{0,\ldots,j-1\}`$ with $`A`$ sends each index to its underlying natural number, so it identifies this submatrix entry by entry with the one defining $`\Delta_{< j}(Z)`$. The same sum covers both endpoints. At $`j=0`$ the empty permutation contributes the empty product $`1_R`$, and at $`j=n`$ the restriction is the full matrix $`Z`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L320-L323)

```lean
@[simp] lemma det_paddedLeading {j Z} : (@paddedLeading 𝔰 R j Z _).det = leadingMinor Z j := by
  erw [paddedLeading, leadingMinor,
    (Z.submatrix (↑) (↑)).det_submatrix_equiv_self (castLEquiv j.is_le)]
  convert! Z.det_piecewise_one_eq_submatrix_det {a | a.1 < j} <;> aesop
```
