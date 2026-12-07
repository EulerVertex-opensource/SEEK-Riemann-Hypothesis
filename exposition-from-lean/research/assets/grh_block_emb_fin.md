---
type: lemma
title: "Adjoining a one-dimensional identity block commutes with the finite adelic embedding"
status: draft
source:
  kind: note
depends_on: [grh_std_space_emb_fin]
uses_definitions: [grh_cm_type_2, grh_std_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "block_embFin"
  module: "Lib.Adelic.CuspForms.SmoothFormPairing"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/SmoothFormPairing.lean"
  lines: "28-30"
  statement_hash: "054a8591e933"
  proof_hash: "04bdce0c2a42"
---

## Statement

Let $`n`$ and $`n'`$ be finite index sets, and let $`E`$ be a CM number field equipped with a [CM type](../definitions/grh_cm_type_2.md). Write $`\mathbb A_{E,f}`$ for its ring of finite adeles. For a finite index set $`m`$ and $`R=E`$ or $`R=\mathbb A_{E,f}`$, write $`U_m(R)=\{g\in\mathrm{GL}_m(R):g^*g=I_m\}`$, where $`g^*`$ is conjugate transpose for the CM involution on $`R`$. Let $`\gamma\mapsto\gamma_f`$, $`U_m(E)\to U_m(\mathbb A_{E,f})`$, be the finite adelic embedding for the standard space, induced by the diagonal map $`E\to\mathbb A_{E,f}`$.

For every bijection $`\varepsilon\colon n\sqcup\{\bullet\}\to n'`$ and every $`\gamma\in U_n(E)`$, let $`\mathrm{diag}_\varepsilon(A,1)`$ denote the block-diagonal matrix with blocks $`A`$ and $`1`$, with both rows and columns relabelled along $`\varepsilon`$, over $`R=E`$ or $`R=\mathbb A_{E,f}`$. Then the following equality holds in $`U_{n'}(\mathbb A_{E,f})`$:

```math
\mathrm{diag}_\varepsilon(\gamma_f,1)
=\bigl(\mathrm{diag}_\varepsilon(\gamma,1)\bigr)_f.
```

## Proof

The finite adelic embedding for the standard space is entrywise application of the diagonal map $`j\colon E\to\mathbb A_{E,f}`$. Hence both sides have entries $`j(\gamma_{ik})`$ in the block indexed by $`n`$, $`1`$ at the remaining diagonal position and $`0`$ elsewhere (relabelled along $`\varepsilon`$), because $`j(1)=1`$ and $`j(0)=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/SmoothFormPairing.lean#L28-L30)

```lean
lemma block_embFin {E : Type} [Field E] [CMType E]
    (ε : _ ⊕ Unit ≃ n') γ : U.block ε ((stdSpace E n).embFin γ, 1) =
  stdEmbFin (U.block ε (γ, 1)) := by ext : 2; erw [stdSpace_embFin]; simp [← submatrix_map]
```
