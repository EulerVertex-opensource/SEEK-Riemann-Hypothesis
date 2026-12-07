---
type: definition
title: "Block unitriangular subgroup of the split unitary group"
status: draft
depends_on: [grh_fi_level, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.Form.besselU"
  module: "Lib.General.LinearAlgebra.ExtendColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExtendColumns.lean"
  lines: "163-163"
  statement_hash: "d8f20b8f14e5"
  proof_hash: "763610976daf"
uses_definitions: []
---

## Statement

Let $`R'`$ be a commutative ring with involution. A shape $`\mathfrak{s}`$ consists of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Put $`M=\kappa\sqcup\{\ast\}`$ and let $`T'`$ be any $`M\times M`$ matrix over $`R'`$. The full index set is $`I=\mathrm{Fin}(\varrho)\sqcup M\sqcup\mathrm{Fin}(\varrho)`$, where $`\mathrm{Fin}(\varrho)=\{i\in\mathbb N:i<\varrho\}`$. Let $`J_{T'}`$ be the [split Gram matrix](grh_split_gram.md) with middle block $`T'`$ and identity blocks pairing the two outer copies of $`\mathrm{Fin}(\varrho)`$. The ambient group is $`U(J_{T'})=\{g\in\mathrm{GL}_I(R'):g^*J_{T'}g=J_{T'}\}`$, where $`g^*`$ denotes conjugate transpose.

Define the [level](grh_fi_level.md) $`\ell:I\to\mathbb N`$ to be $`i`$ on index $`i`$ of the first copy, $`\varrho`$ on every index of $`M`$, and $`2\varrho-i`$ on index $`i`$ of the last copy. The last difference is nonnegative because $`i<\varrho`$. With the group operations inherited from $`U(J_{T'})`$, we write $`\mathsf U`$ for the block unitriangular subgroup

```math
\mathsf U=\{g\in U(J_{T'}):\ \forall a,b\in I,\ \ell(a)\ge\ell(b)\ \Longrightarrow\ g_{ab}=\delta_{ab}\}.
```

Here $`\delta_{ab}`$ is $`1`$ in $`R'`$ when $`a=b`$ and $`0`$ otherwise. In increasing level order, the entries below the diagonal blocks are zero and each diagonal block is the identity. When $`\varrho=0`$, both outer copies are empty and the subgroup consists only of the identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExtendColumns.lean#L163-L163)

```lean
/-- The unipotent group 𝖴: the elements of the unitary group of the whole space that are block
upper triangular for the levels `FI.level`, with identity diagonal blocks. -/
def Shape.Form.besselU := (unitriangular FI.level R').subgroupOf T'.G
```
