---
type: definition
title: "First-block embedding of a complex unitary group"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "U.inl"
  module: "Lib.Adelic.Witt.MaximalCompact"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/MaximalCompact.lean"
  lines: "14-15"
  statement_hash: "26c72dafc186"
  proof_hash: "ea631c56332f"
---

## Statement

Let $`n`$ and $`m`$ be finite index sets, and let $`\varepsilon\colon n\to\mathbb Z^\times`$ and $`\eta\colon m\to\mathbb Z^\times`$, where $`\mathbb Z^\times=\{-1,1\}`$. For a sign function $`s`$ on a finite index set $`S`$, let $`J_s`$ be the complex diagonal matrix with diagonal entries $`s(i)`$, viewed in $`\mathbb C`$. Write $`U(J_s)=\{g\in\mathrm{GL}_S(\mathbb C)\mid g^*J_sg=J_s\}`$, where $`g^*`$ denotes conjugate transpose. On the disjoint union $`n\sqcup m`$, let $`\varepsilon\sqcup\eta`$ restrict to $`\varepsilon`$ on the first summand and to $`\eta`$ on the second.

The first-block embedding attached to $`\varepsilon`$ and $`\eta`$ is the monoid homomorphism

```math
U(J_\varepsilon)\longrightarrow U(J_{\varepsilon\sqcup\eta}),
\qquad a\longmapsto\begin{pmatrix}a&0\\0&I_m\end{pmatrix},
```

where $`I_m`$ is the identity matrix indexed by $`m`$. The map is the composition of $`a\mapsto(a,I_m)`$ with the block-diagonal homomorphism $`(g,h)\mapsto\mathrm{diag}(g,h)`$. The block sum of sign matrices identifies the target form with $`\mathrm{diag}(J_\varepsilon,J_\eta)`$. The image matrix has inverse $`\mathrm{diag}(a^{-1},I_m)`$ and preserves that form because $`a^*J_\varepsilon a=J_\varepsilon`$. The homomorphism sends the identity to $`\mathrm{diag}(I_n,I_m)=I_{n\sqcup m}`$ and preserves multiplication because $`\mathrm{diag}(a,I_m)\mathrm{diag}(b,I_m)=\mathrm{diag}(ab,I_m)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/MaximalCompact.lean#L14-L15)

```lean
/-- The block embedding a ↦ diag(a, 1) of U(diag ε) into the unitary group of the concatenated
signs (ε, η). -/
@[simps! apply_coe_val] noncomputable def U.inl {n m} [Fintype n]
  [Fintype m] (ε : n → _) (η : m → _) := (sum (signMatrix_sum ε η)).comp (.inl ..)
```
