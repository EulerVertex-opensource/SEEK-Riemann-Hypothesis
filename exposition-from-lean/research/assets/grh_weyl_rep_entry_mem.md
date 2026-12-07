---
type: lemma
title: "Weyl representation entries over a subring"
status: draft
source:
  kind: note
depends_on: [grh_weyl_rep_map]
uses_definitions: [grh_weyl_rep, grh_int_gl_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "weylRep_entry_mem"
  module: "Lib.GLn.SchurModule.WeightRepBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/WeightRepBasic.lean"
  lines: "99-100"
---

## Statement

Let $`R`$ be a commutative ring, $`A \subseteq R`$ a subring, $`T`$ and $`n`$ finite index types, and $`(\kappa, e)`$ a weight indexed by $`T`$. Let $`g : T \to \mathrm{GL}_n(R)`$ be a tuple of invertible matrices such that $`g_\tau`$ lies in the [integral general linear subgroup](../definitions/grh_int_gl_2.md) $`\mathrm{intGL}(n, A)`$ for every $`\tau \in T`$. Then every matrix entry $`(\mathrm{weylRep}(\kappa, e, g))_{ij}`$ of the [Weyl representation](../definitions/grh_weyl_rep.md) lies in $`A`$.

## Proof

By definition of $`\mathrm{intGL}(n, A)`$, each $`g_\tau`$ is the image under the subring inclusion $`A \hookrightarrow R`$ of an invertible matrix $`h_\tau \in \mathrm{GL}_n(A)`$. By [functoriality of the Weyl representation under ring homomorphisms](grh_weyl_rep_map.md), $`\mathrm{weylRep}(\kappa, e, g)`$ is the image of $`\mathrm{weylRep}(\kappa, e, h)`$ under $`A \hookrightarrow R`$, so every entry lies in $`A`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/WeightRepBasic.lean#L99-L100)

```lean
lemma weylRep_entry_mem A {g : T → GL n R} (h : ∀ τ, g τ ∈ intGL n A) i j :
    weylRep κ e g i j ∈ A := funext (h · |>.choose_spec) ▸ by simp [weylRep_map]
```
