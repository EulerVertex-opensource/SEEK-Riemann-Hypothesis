---
type: lemma
title: "Finite-adelic embedding for the standard space is entrywise base change"
status: draft
source:
  kind: note
depends_on: [grh_coe_emb_fin]
uses_definitions: [grh_std_space_2, grh_emb_fin]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "stdSpace_embFin"
  module: "Lib.Adelic.Adeles.RationalPoints"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/RationalPoints.lean"
  lines: "190-191"
  statement_hash: "70a3e44019bd"
  proof_hash: "655f33bdc811"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type (so a number field with a chosen complex embedding for each infinite place), and let $`n`$ be a finite index set. Let $`V=I_n`$ be the [standard definite space](../definitions/grh_std_space_2.md), with $`J=I_n`$ and $`x_V=1`$. Let $`\gamma`$ be an element of $`U(J)(E)`$. Equivalently, $`\gamma\in\mathrm{GL}_n(E)`$ and $`\gamma^H\cdot 1\cdot\gamma=1`$. Let $`\iota_f\colon E\to\mathbb A_{E,f}`$ be the canonical map, and write $`(\iota_f)_*`$ for its entrywise application to matrices. Then the image of $`\gamma`$ under the [finite adelic component of the rational embedding](../definitions/grh_emb_fin.md), viewed as an element of $`\mathrm{GL}_n(\mathbb A_{E,f})`$, equals the matrix obtained from $`\gamma`$ by applying $`\iota_f`$ to each entry:
```math
(x_V^{-1}\gamma x_V)_f=(\iota_f)_*(\gamma).
```

## Proof

By the [matrix formula for the finite adelic embedding](./grh_coe_emb_fin.md), $`(x_V^{-1}\gamma x_V)_f=x_{V,f}^{-1}(\iota_f)_*(\gamma)\,x_{V,f}`$, and for the standard space $`x_V=1`$, so its finite component $`x_{V,f}`$ is $`1`$ as well.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/RationalPoints.lean#L190-L191)

```lean
@[simp] lemma stdSpace_embFin γ : ((stdSpace E n).embFin γ).1 =
  .map (algebraMap E _) γ := by simp [Space.coe_embFin]
```
