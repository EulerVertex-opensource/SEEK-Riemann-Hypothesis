---
type: definition
title: "Endpoint Block Embedding with a Twist-Dependent Scalar"
status: draft
depends_on: [grh_grid_diag_equiv, grh_grid_modulus, grh_m_fold_twist, grh_grid_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.endBlockPoint"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "211-211"
  statement_hash: "ddf2442e44f5"
  proof_hash: "1730afe4e01e"
uses_definitions: [grh_flip_scalar, grh_modulus_generator, grh_parameters_alpha]
---

## Statement

Let $`P`$ be a parameter record, let $`D`$ be admissible data for $`P`$, let $`m`$ be the number of theta lifts of $`D`$, and let $`E`$ be the CM field of $`D`$. Take an $`m`$-fold [twist](grh_m_fold_twist.md) $`\vartheta_1\in\mathrm{Twist}^{(m)}(D)`$, meaning a twist whose tame characters satisfy $`\psi_w^n\ne 1`$ for every natural number $`1\le n\le m`$ and every $`w\in Q(\vartheta_1)`$.

Write $`A=I_{\mathrm{false}}(m,m)`$ and $`B=I_{\mathrm{true}}(m,m)`$ for the [index sets](grh_grid_index.md) of $`V_{m,m}`$ and $`Z_{m,m}`$, respectively. Let $`e=\sigma^{\mathrm{diag}}_m\colon A\sqcup\{*\}\to B`$ be the specified [bijection between the diagonal index sets](grh_grid_diag_equiv.md). The bijection is the identity at diagonal index zero. At positive diagonal index $`m`$, it is the fixed choice matching the grid signs at offset zero, with the added point assigned sign $`(-1)^m`$.

Let $`R=\mathbb A_{E,f}`$ be the ring of finite adeles, with the involution induced by CM conjugation. For a finite index set $`S`$, write $`U_S(R)=\{g\in\mathrm{GL}_S(R)\mid g^*g=I_S\}`$, where $`g^*`$ denotes conjugate transpose. Let $`\mathfrak m=\mathfrak m_{\vartheta_1}`$ be the [grid modulus](grh_grid_modulus.md) of $`\vartheta_1`$, the product of the chosen places above the primes $`g`$ of $`D`$ raised to the power $`b_1`$, the thick-place base weight of $`D`$, times the product of the places in $`Q(\vartheta_1)`$. Let $`s`$ be the exponent of $`D`$. For $`\mathfrak m`$ and the [Weil data](../assets/grh_gap_inst_weil_data_e.md) of $`P`$ at $`s`$, write $`u_{\vartheta_1}`$ for the unique matrix entry of the [rank-one flip scalar](grh_flip_scalar.md). Explicitly, $`u_{\vartheta_1}=\bar c/c`$ in $`R^\times`$, where $`c=a_{\mathfrak m}\alpha(P,s)`$, $`a_{\mathfrak m}`$ is the [fixed modulus generator](grh_modulus_generator.md) used in that flip scalar, and $`\alpha(P,s)`$ is the [finite idèle](grh_parameters_alpha.md) of these Weil data.

For each $`h\in U_A(R)`$, we write $`\mathrm{diag}(h,u_{\vartheta_1}^{m})\in U_B(R)`$ for the endpoint block embedding of $`h`$,

```math
\mathrm{diag}(h,u_{\vartheta_1}^{m})
=\mathrm{reindex}_e\!\begin{pmatrix}h&0\\0&u_{\vartheta_1}^{m}I_{\{*\}}\end{pmatrix}\in U_B(R).
```

Here $`\mathrm{reindex}_e`$ relabels both the rows and the columns along $`e`$. The entry at $`(x,y)\in B\times B`$ is the entry of the displayed block matrix at $`(e^{-1}(x),e^{-1}(y))`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L211-L211)

```lean
def endBlockPoint h := U.block (D.gridDiagEquiv D.m) (h, (gridModulus ϑ₁).flipScalar ^ D.m)
```
