---
type: lemma
title: "Bounds for the product of archimedean operator norms"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_g_inf_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "le_prod_opNorm"
  module: "Lib.Adelic.CuspForms.RealConvolution"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/RealConvolution.lean"
  lines: "69-70"
  statement_hash: "95cc4365b7bb"
  proof_hash: "06265403a398"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`n`$ be a finite nonempty index set and let $`s\colon n\to\mathbb Z^\times=\{\pm1\}`$. Put $`J=\mathrm{diag}(s)`$ and let $`V_E^\infty`$ be the set of infinite places of $`E`$. For every family $`g=(g_w)_{w\in V_E^\infty}`$ with $`g_w\in U(J)=\{A\in\mathrm{GL}_n(\mathbb C):A^*JA=J\}`$, that is, for every element $`g`$ of the [archimedean unitary group](../definitions/grh_g_inf_2.md) $`G_\infty`$, one has

```math
1\leq\prod_{v\in V_E^\infty}\|g_v\|_{\mathrm{op}}
\quad\text{and}\quad
\forall w\in V_E^\infty,\qquad \|g_w\|_{\mathrm{op}}\leq\prod_{v\in V_E^\infty}\|g_v\|_{\mathrm{op}}.
```

Here $`A^*`$ denotes the conjugate transpose, and $`\|g_w\|_{\mathrm{op}}`$ is the operator norm of the underlying matrix on $`\mathbb C^n`$ with its standard Euclidean norm.

## Proof

For $`A=g_w`$ the identity $`A^*JA=J`$ gives $`|\det A|^2=1`$, so the $`|n|\ge1`$ singular values of $`A`$ have product $`1`$ and the largest of them, $`\|A\|_{\mathrm{op}}`$, is at least $`1`$. A finite product of factors that are at least $`1`$ is at least $`1`$ and at least each of its factors.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/RealConvolution.lean#L69-L70)

```lean
lemma le_prod_opNorm [Nonempty n] (g : GInf E s) : 1 ≤ ∏ w, ‖(g w).1.1‖ ∧ ∀ w, ‖(g w).1.1‖ ≤
    ∏ w, ‖(g w).1.1‖ := ⟨by simp [one_le_prod₀], (by grw [← Finset.subset_univ {·}] <;> simp)⟩
```
