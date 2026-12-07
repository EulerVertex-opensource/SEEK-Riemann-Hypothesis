---
type: definition
title: "A chosen embedding of the one-point set into a nonempty index set"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "chosenIndexEmb"
  module: "New.Exchange.AlgebraicPartDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/AlgebraicPartDefs.lean"
  lines: "86-86"
  statement_hash: "47d1c13f8967"
  proof_hash: "2c96392715d9"
---

## Statement

Definition. Let $`n`$ be a nonempty set. We write $`u_n\colon\{\ast\}\hookrightarrow n`$ for the chosen embedding of the one-point set $`\{\ast\}`$ into $`n`$: by the axiom of choice, one element $`b\in n`$ (one basis index) is fixed, and $`u_n`$ sends the unique point $`\ast`$ to $`b`$. Thus $`u_n`$ is a map $`\{\ast\}\to n`$ together with the fact that it is injective, which holds because $`\{\ast\}`$ has one element. The definition does not determine which element is chosen. It needs no finiteness hypothesis on $`n`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/AlgebraicPartDefs.lean#L86-L86)

```lean
/-- For a non-empty index set n, an embedding of the one-point set into n, chosen once: a choice
of one basis index. -/
noncomputable def chosenIndexEmb [h : Nonempty n] : Unit ↪ n := (h.map .punit).some
```
