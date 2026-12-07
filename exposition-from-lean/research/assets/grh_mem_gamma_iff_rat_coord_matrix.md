---
type: lemma
title: "Entrywise criterion for membership in the rational unitary subgroup"
status: draft
source:
  kind: note
depends_on: [grh_mem_gamma_iff_range]
uses_definitions: [grh_space_gamma, grh_rat_coord_matrix, grh_to_adele_2, grh_space_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.mem_Gamma_iff_ratCoordMatrix"
  module: "Lib.Weil.Periods.DegreeAndUnipotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/DegreeAndUnipotent.lean"
  lines: "92-93"
  statement_hash: "4d620df56587"
  proof_hash: "9d3948c5f025"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`n`$ be a finite index set and let $`\varepsilon\colon n\to\mathbb Z^\times`$ be a sign vector. Write $`\iota\colon E\to\mathbb A_E`$ for the [diagonal embedding](../definitions/grh_to_adele_2.md), using the chosen embeddings at the infinite places and the canonical map at the finite places. Let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) with these parameters, so $`J\in\mathrm{Mat}_{n\times n}(E)`$ and $`x\in\mathrm{GL}_{n}(\mathbb A_E)`$ satisfy $`x^*\iota(J)x=J_{\varepsilon,\mathbb A}`$, where $`\iota`$ acts entrywise on matrices and $`*`$ denotes conjugate transpose. The [standard form](../definitions/grh_std_form_2.md) $`J_{\varepsilon,\mathbb A}`$ is $`\mathrm{diag}(\varepsilon)`$ at each infinite place and the identity at the finite places.

Let $`g\in G(E,\varepsilon)`$, the adelic unitary group for this standard form, and write $`M(g)`$ for its adelic matrix. Let $`\Gamma_V`$ be the [image](../definitions/grh_space_gamma.md) in $`G(E,\varepsilon)`$ of the unitary group of $`J`$ over $`E`$ under $`\gamma\mapsto x^{-1}\iota(\gamma)x`$. Then

```math
g\in\Gamma_V\quad\Longleftrightarrow\quad
\forall i,k\in n,\ \exists a\in E\text{ such that }(xM(g)x^{-1})_{ik}=\iota(a).
```

## Proof

By definition of the [matrix in rational coordinates](../definitions/grh_rat_coord_matrix.md), the rational-coordinate matrix of $`g`$ is $`xM(g)x^{-1}`$, where $`M(g)`$ is the adelic matrix of $`g`$. Since $`E`$, $`n`$, $`\varepsilon`$, $`\iota`$, $`V=(J,x)`$ (with $`x^*\iota(J)x=J_{\varepsilon,\mathbb A}`$), $`\Gamma_V`$, and $`g\in G(E,\varepsilon)`$ satisfy all hypotheses of the [entrywise rationality criterion](grh_mem_gamma_iff_range.md), applying it gives

```math
g\in\Gamma_V\quad\Longleftrightarrow\quad \forall i,k\in n,\ (xM(g)x^{-1})_{ik}\in\iota(E),
```

which holds if and only if for all $`i,k\in n`$ there exists $`a\in E`$ such that $`(xM(g)x^{-1})_{ik}=\iota(a)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/DegreeAndUnipotent.lean#L92-L93)

```lean
lemma Space.mem_Gamma_iff_ratCoordMatrix : g ∈ V.Γ ↔ ∀ i k,
  V.ratCoordMatrix g i k ∈ toAdele.range := mem_Γ_iff_range _
```
