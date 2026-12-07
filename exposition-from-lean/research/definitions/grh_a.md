---
type: definition
title: "The ring ℂ^f × 𝔸_f attached to a number field E"
status: draft
depends_on: []
uses_definitions: [grh_af]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "𝔸"
  module: "Lib.Adelic.Adeles.CoprimeValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/CoprimeValuation.lean"
  lines: "39-39"
  statement_hash: "6f5ed8ccff4e"
  proof_hash: "b5287739a3cf"
---

## Statement

Let $`E`$ be a number field. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$ relative to $`\mathcal O_E`$, i.e. the restricted product of the completions $`E_v`$ over the finite places $`v`$ (maximal ideals of $`\mathcal O_E`$), restricted to the integers $`\mathcal O_v`$. We write $`\mathbb A_E`$ for the ring $`\mathbb A_E:=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$. Here $`V_E^\infty`$ is the finite set of infinite places of $`E`$, so the first factor is the product ring $`\mathbb C^{V_E^\infty}`$, one copy of $`\mathbb C`$ for each infinite place, with componentwise ring operations. The second factor is $`\mathbb A_{E,f}`$. The product carries the product ring structure (componentwise addition and multiplication). By definition $`\mathbb A_E`$ is this product ring. It is the adele ring of $`E`$ when $`E`$ is totally complex, because then each infinite place is complex and its completion is $`\mathbb C`$. For a general $`E`$ the true adele ring uses $`\mathbb R`$ at real places, so $`\mathbb A_E`$ is not the adele ring there.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/CoprimeValuation.lean#L39-L39)

```lean
/-- The ring ℂ^f × 𝔸_f, one copy of ℂ for each infinite place of E times the finite adeles: the
adele ring of E when E is totally complex. -/
abbrev 𝔸 (E : Type*) [Field E] [NumberField E] := (InfinitePlace E → ℂ) × 𝔸f E
```
