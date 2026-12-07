---
type: definition
title: "Determinant idele supported on $S$"
status: draft
depends_on: [grh_a, grh_cut_gl]
uses_definitions: [grh_af]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "detOn"
  module: "Lib.Weil.MixedModel.AdelicSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/AdelicSum.lean"
  lines: "45-46"
  statement_hash: "2d80babe360a"
  proof_hash: "a4b2629812d3"
---

## Statement

Let $`E`$ be a number field, $`n`$ a finite index set, and $`S`$ a set of finite places of $`E`$ (nonzero primes of $`\mathcal O_E`$). No CM hypothesis is imposed. Let $`\mathbb A_{E,f}`$ be the finite adele ring and $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ the [ring](grh_a.md) attached to $`E`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$. Let $`e=e_S`$ be the finite adele with component $`1`$ at places in $`S`$ and $`0`$ elsewhere. It is idempotent. The [cut map](grh_cut_gl.md) sends $`g\in\mathrm{GL}_n(\mathbb A_{E,f})`$ to $`eg+(1-e)\cdot 1`$, which is $`g`$ at places in $`S`$ and the identity elsewhere. It is a monoid homomorphism $`\mathrm{GL}_n(\mathbb A_{E,f})\to\mathrm{GL}_n(\mathbb A_{E,f})`$. We write $`\det_S\colon\mathrm{GL}_n(\mathbb A_{E,f})\to\mathbb A_E^\times`$ for the determinant idele supported on $`S`$, the monoid homomorphism obtained by composing the cut map, the determinant, and the inclusion $`a\mapsto(1,a)`$ of the finite ideles. Explicitly,

```math
\det_S(g)=(1,d).
```

Here $`1`$ is the unit at every infinite place, and $`d\in\mathbb A_{E,f}^\times`$ has component $`\det(g_v)`$ at each finite place $`v\in S`$ and $`1`$ at each $`v\notin S`$. In particular the infinite part of $`\det_S(g)`$ is the constant function $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/AdelicSum.lean#L45-L46)

```lean
/-- The homomorphism sending g in GL_n of the finite adeles to the idele equal to det g at the
places of S and 1 elsewhere. -/
@[simps! apply_val_fst] def detOn : GL n (𝔸f E) →* (𝔸 E)ˣ := finIdeleIncl.comp
  (GeneralLinearGroup.det.comp (cutGL (idem_mul_self S)))
```
