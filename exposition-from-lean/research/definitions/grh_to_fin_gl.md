---
type: definition
title: "Diagonal embedding of the general linear group into the finite adeles"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_af]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "toFinGL"
  module: "Lib.Shimura.Uniformisation.Frames"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/Uniformisation/Frames.lean"
  lines: "77-78"
---

## Statement

Let $`E`$ be a number field and let $`n`$ be a finite index set. The map $`\mathrm{toFinGL} : \mathrm{GL}_n(E) \to \mathrm{GL}_n(\mathbb{A}_f(E))`$ is the group homomorphism induced entrywise by the diagonal algebra embedding $`E \hookrightarrow \mathbb{A}_f(E)`$ into the [finite adeles of E](../definitions/grh_af.md).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/Uniformisation/Frames.lean#L77-L78)

```lean
abbrev toFinGL {E : Type} [Field.{0} E] [NumberField E] {n : Type} [Fintype.{0} n] :
    GL n E →* GL n (𝔸f E) := map (algebraMap ..)
```
