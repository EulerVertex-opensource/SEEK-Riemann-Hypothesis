---
type: lemma
title: "Heisenberg operators at finite adelic vectors preserve the finite part"
status: draft
source:
  kind: note
depends_on: [grh_fin_heis_op_mem_finite_part]
uses_definitions: [grh_space_finite_part, grh_space_u3f1, grh_fin_vec_2, grh_weil_data, grh_space_2, grh_fin_heis_op]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.rho_finVec_mem_finitePart"
  module: "Lib.Weil.Construction.FinitePart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FinitePart.lean"
  lines: "28-29"
  statement_hash: "9a2778498671"
  proof_hash: "f07b09fe7225"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, given by a chosen complex embedding inducing each infinite place, and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_{E,f}`$ and $`\mathbb A_E`$ for its finite and full adele rings, and let $`\alpha\in\mathbb A_{E,f}^{\times}`$ be the finite idele in the Weil datum. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of type $`(E,n,s)`$. Its data are a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`g`$, both indexed by $`n`$, such that $`g^*J_{\mathbb A}g`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite places. Here $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$.

Let $`\mathcal S(V)`$ be the adelic Heisenberg model and let $`\mathcal W_f(V)`$ be the [finite part](../definitions/grh_space_finite_part.md), the complex linear span of the images of the vacuum under the [finite Heisenberg operators](../definitions/grh_fin_heis_op.md) $`\varrho_f(y)`$ for $`y\colon n\to\mathbb A_{E,f}`$. For every $`f\in\mathcal S(V)`$ and every $`x\colon n\to\mathbb A_{E,f}`$, let $`\lambda_f(x)`$ be the [vector](../definitions/grh_fin_vec_2.md) with $`\lambda_f(x)_i=(0,\alpha x_i)`$, with zero archimedean component. Then

```math
f\in \mathcal W_f(V)\quad\Longrightarrow\quad \varrho_V(\lambda_f(x))f\in \mathcal W_f(V).
```

## Proof

By definition $`\varrho_f(x)=\mathrm{sc}(x)\,\varrho_V(\lambda_f(x))`$, where the semicharacter value $`\mathrm{sc}(x)`$ is a nonzero complex number. Since $`\varrho_f(x)`$ preserves $`\mathcal W_f(V)`$, the vector $`\varrho_V(\lambda_f(x))f=\mathrm{sc}(x)^{-1}\varrho_f(x)f`$ lies in $`\mathcal W_f(V)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FinitePart.lean#L28-L29)

```lean
lemma rho_finVec_mem_finitePart : f ∈ V.finitePart → V.ϱ (finVec x) f ∈ V.finitePart :=
  (smul_mem_iff _ (semichar_ne_zero _)).1 ∘ finHeisOp_mem_finitePart x
```
