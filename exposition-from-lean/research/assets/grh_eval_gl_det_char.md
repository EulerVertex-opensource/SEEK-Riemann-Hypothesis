---
type: lemma
title: "Evaluation of the determinant character on an invertible matrix"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_hall]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "evalGL_detChar"
  module: "Lib.LocalGL.Shintani.ShintaniLifting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/ShintaniLifting.lean"
  lines: "45-46"
---

## Statement

Let $`k`$ be an arbitrary field, let $`n`$ be a finite index set, let $`\chi : k \to \mathbb{C}`$ be a multiplicative character of $`k`$, and let $`g \in \mathrm{GL}_n(k)`$. The determinant character $`\mathrm{detChar}(\chi)`$ belongs to the [Hall class-function space](../definitions/grh_hall.md). For a similarity class $`c`$, it is defined by

```math
\mathrm{detChar}(\chi)(c) = \chi\bigl((-1)^{\dim c}[X^0]\mathrm{charpoly}(c)\bigr),
```

where $`[X^0]\mathrm{charpoly}(c)`$ is the constant coefficient of the characteristic polynomial of a representative of $`c`$. For a Hall class function $`F`$, evaluation on $`\mathrm{GL}_n(k)`$ is defined by

```math
F.\mathrm{evalGL}(g) = F([g]),
```

where $`[g]`$ is the similarity class of the endomorphism underlying $`g`$. Then

```math
(\mathrm{detChar}(\chi)).\mathrm{evalGL}(g) = \chi(\det g).
```

## Proof

By definition, $`(\mathrm{detChar}(\chi)).\mathrm{evalGL}(g) = \chi\bigl((-1)^{|n|} \cdot [X^0]\mathrm{charpoly}(g)\bigr)`$, and the constant term of the characteristic polynomial satisfies $`(-1)^{|n|} [X^0]\mathrm{charpoly}(g) = \det g`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Shintani/ShintaniLifting.lean#L45-L46)

```lean
omit [Finite k] in
@[simp] lemma evalGL_detChar χ (g : GL n k) : (detChar χ).evalGL g = χ g.1.det := by
  simp [Hall.evalGL, detChar, Matrix.det_eq_sign_charpoly_coeff]
```
