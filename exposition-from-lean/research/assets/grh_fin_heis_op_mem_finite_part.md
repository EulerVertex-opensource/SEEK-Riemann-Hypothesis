---
type: lemma
title: "Finite Heisenberg operators preserve the finite part"
status: draft
source:
  kind: note
depends_on: [grh_fin_heis_op_fin_heis_op]
uses_definitions: [grh_space_finite_part, grh_fin_heis_op, grh_weil_data, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.finHeisOp_mem_finitePart"
  module: "Lib.Weil.Construction.FinitePart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FinitePart.lean"
  lines: "22-23"
  statement_hash: "921b57f472e5"
  proof_hash: "b7805569a99a"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of type $`(E,n,s)`$. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$, $`\varphi^\circ_V`$ for the vacuum element of the complex Banach space $`\mathcal S(V)`$, and $`\varrho_f(x)`$ for the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) indexed by $`x\colon n\to\mathbb A_{E,f}`$. Define the finite part by
```math
\mathcal W_f(V)=\mathrm{span}_{\mathbb C}\{\varrho_f(y) \varphi^\circ_V\mid y\colon n\to\mathbb A_{E,f}\}.
```
For every $`f\in\mathcal S(V)`$ and every $`x\colon n\to\mathbb A_{E,f}`$, if $`f\in\mathcal W_f(V)`$, then $`\varrho_f(x) f\in\mathcal W_f(V)`$.

## Proof

By the composition law for finite Heisenberg operators, $`\varrho_f(x)\varrho_f(y)\varphi^\circ_V`$ is a scalar multiple of $`\varrho_f(x+y)\varphi^\circ_V`$, so $`\varrho_f(x)`$ maps the spanning set of $`\mathcal W_f(V)`$ into $`\mathcal W_f(V)`$. Since $`\varrho_f(x)`$ is linear, it maps the span into $`\mathcal W_f(V)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FinitePart.lean#L22-L23)

```lean
lemma finHeisOp_mem_finitePart : f ∈ V.finitePart → V.finHeisOp x f ∈ V.finitePart := by
  apply span_induction <;> aesop (add simp [finHeisOp_finHeisOp, finitePart])
```
