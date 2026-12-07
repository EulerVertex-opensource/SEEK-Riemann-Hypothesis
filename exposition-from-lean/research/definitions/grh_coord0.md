---
type: definition
title: "The chosen chart coordinate that restricts to the identity"
status: draft
depends_on: [grh_adic_basis, grh_one_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.Chart.coord₀"
  module: "Lib.PadicHodge.WachKisin.HodgeFrame"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/HodgeFrame.lean"
  lines: "243-243"
  statement_hash: "dddf40c6e26c"
  proof_hash: "e9b4fe245a32"
---

## Statement

Let $`p\in\mathbb N`$ be prime and let $`c`$ be a chart. Write $`A_{\inf}=W(O^\flat)`$, where $`W`$ denotes the ring of $`p`$-typical Witt vectors and $`O^\flat`$ is the inverse limit of $`O_C/pO_C`$ under Frobenius, with $`O_C`$ the ring of integers of $`\mathbb C_p`$. Let $`S=\mathrm{im}(\alpha)\subseteq A_{\inf}`$ be the image of the chart map $`\alpha\colon W(\mathbb F_{p^f})[[X]]\to A_{\inf}`$, and write $`\iota:S\hookrightarrow A_{\inf}`$ for the inclusion. The $`S`$-module structure on $`A_{\inf}`$ is multiplication through $`\iota`$.

Let $`z=\alpha(X)\in S`$. By the existence of an adic basis of $`A_{\inf}`$ with a coordinate that fixes the chart subalgebra, there are a $`(p,z)`$-adic basis of $`A_{\inf}`$ over $`S`$ and an index $`i`$ of it whose coordinate $`\lambda_i`$ satisfies $`\lambda_i(\iota(s))=s`$ for every $`s\in S`$. The definition first takes the [chosen basis](grh_adic_basis.md) $`(b_i,\lambda_i)_{i\in J}`$ from this existence theorem, then takes the [chosen index](grh_one_index.md) $`i_0\in J`$ from the resulting existence statement for that basis. We write $`\lambda_0`$ for the coordinate at $`i_0`$, the $`S`$-linear map $`A_{\inf}\to S`$ defined by

```math
\lambda_0(a)=\lambda_{i_0}(a)\qquad(a\in A_{\inf}).
```

It preserves addition and satisfies $`\lambda_0(\iota(s)a)=s\lambda_0(a)`$ for $`s\in S`$ and $`a\in A_{\inf}`$. The choice of $`i_0`$ gives $`\lambda_0(\iota(s))=s`$ for every $`s\in S`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/HodgeFrame.lean#L243-L243)

```lean
/-- The chosen coordinate λ₀ of A_inf over S: an S-linear map A_inf → S that is the identity on
S. -/
abbrev coord₀ := c.adicBasis.coord c.oneIndex
```
