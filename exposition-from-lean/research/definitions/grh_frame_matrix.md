---
type: definition
title: "Submatrix on the Bessel frame"
status: draft
depends_on: [grh_bessel_frame, grh_shape_2, grh_middle_index, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "frameMatrix"
  module: "Lib.General.LinearAlgebra.ExtendColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExtendColumns.lean"
  lines: "159-159"
  statement_hash: "59b6c9d30b0c"
  proof_hash: "87a73415c251"
uses_definitions: []
---

## Statement

Let $`R'`$ be a commutative ring with involution $`a\mapsto a^*`$. Let $`\mathfrak{s}`$ be a [shape](grh_shape_2.md) consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Set $`\mathrm{Fin}\,m=\{0,\ldots,m-1\}`$, with $`\mathrm{Fin}\,0=\varnothing`$. The [middle index set](grh_middle_index.md) is $`I_{\mathrm{mid}}=\kappa\sqcup\{z\}`$, where $`z`$ denotes the index in the singleton summand. The full index set is $`I_{\mathrm{Bessel}}=\mathrm{Fin}\,\varrho\sqcup(I_{\mathrm{mid}}\sqcup\mathrm{Fin}\,\varrho)`$. For $`0\le i<\varrho`$, write $`e_{i+1}`$ for the index $`i`$ in the first summand of $`I_{\mathrm{Bessel}}`$.

Let $`T'`$ be any $`I_{\mathrm{mid}}\times I_{\mathrm{mid}}`$ matrix over $`R'`$. Write $`J_{T'}`$ for the [split Gram matrix](grh_split_gram.md), with middle block $`T'`$ and identity blocks pairing the first and last summands of $`I_{\mathrm{Bessel}}`$. An input $`\gamma`$ belongs to the unitary group $`U(J_{T'})`$, a subgroup of $`\mathrm{GL}_{I_{\mathrm{Bessel}}}(R')`$. Its underlying invertible matrix $`g`$ satisfies $`g^{\mathrm H}J_{T'}g=J_{T'}`$, where $`g^{\mathrm H}`$ denotes the conjugate transpose.

Let $`f\colon \mathrm{Fin}(\varrho+1)\to I_{\mathrm{Bessel}}`$ be the [Bessel frame](grh_bessel_frame.md), given by $`f(i)=e_{i+1}`$ for $`0\le i<\varrho`$ and $`f(\varrho)=z`$, using the middle-summand inclusion for $`z`$. We write $`\gamma[f,f]`$ for the $`\mathrm{Fin}(\varrho+1)\times \mathrm{Fin}(\varrho+1)`$ matrix over $`R'`$ defined entrywise by

```math
\gamma[f,f]_{ij}=g_{f(i),f(j)}
\qquad (i,j\in \mathrm{Fin}(\varrho+1)).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExtendColumns.lean#L159-L159)

```lean
/-- The square submatrix of γ on the rows and columns of the frame (e₁, …, e_ϱ, z). -/
def frameMatrix (γ : T'.G) := γ.1.1.submatrix 𝔰.besselFrame 𝔰.besselFrame
```
