---
type: definition
title: "Pointwise fixation of the Witt vector image in A-inf"
status: draft
depends_on: [lib_ainf]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.FixesLambda"
  module: "Lib.PadicHodge.WachKisin.HodgeFrame"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/HodgeFrame.lean"
  lines: "148-148"
  statement_hash: "c1596e4836ee"
  proof_hash: "b3232ebb5183"
---

## Statement

Let $`p`$ be a prime natural number and $`f`$ a positive integer. Write $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ and let $`W`$ denote the ring of $`p`$-typical Witt vectors. Let $`\mathcal O_C`$ be the ring of integers of $`C_p`$, and put $`\mathcal O^\flat=\varprojlim_{x\mapsto x^p}\mathcal O_C/p\mathcal O_C`$. Set $`\mathbb F_{p^f}=\{x\in\mathcal O^\flat\mid x^{p^f}=x\}`$, let $`W(\mathbb F_{p^f})=W(\mathbb F_{p^f})`$ be its ring of $`p`$-typical Witt vectors, and let $`A_{\inf}=W(\mathcal O^\flat)`$. Write $`\iota_f\colon W(\mathbb F_{p^f})\to A_{\inf}`$ for the algebra structure map induced by the inclusion $`\mathbb F_{p^f}\hookrightarrow\mathcal O^\flat`$. The action of $`G_p`$ on $`A_{\inf}`$ is induced by its action on $`\mathcal O_C`$ through the tilt and then the Witt vector construction. For $`g\in G_p`$, we say that $`g`$ fixes $`W(\mathbb F_{p^f})\subseteq A_{\inf}`$ pointwise if $`g`$ fixes the image of $`\iota_f`$ pointwise, that is,

```math
\forall a\in W(\mathbb F_{p^f}),\qquad g\cdot\iota_f(a)=\iota_f(a)\quad\text{in }A_{\inf}.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/HodgeFrame.lean#L148-L148)

```lean
/-- The element g of G_p fixes the image of Λ = W(F_{p^𝔣}) in A_inf pointwise. -/
abbrev FixesLambda f (g : Gp p) := ∀ a, g • algebraMap (WittFq f) Ainf a = algebraMap _ _ a
```
