---
type: lemma
title: "Coefficient maps preserve central idempotents in complex group algebras"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_central_proj]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "IsCentralProj.map"
  module: "Lib.General.Groups.CentralProjections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/CentralProjections.lean"
  lines: "48-48"
---

## Statement

Let $`H`$ be a group, $`e \in \mathbb{C}[H]`$ a [central idempotent](../definitions/grh_is_central_proj.md), and $`\sigma : \mathbb{C} \to \mathbb{C}`$ a ring endomorphism. Then the element $`\mathrm{mapRingHom}_H(\sigma)(e) \in \mathbb{C}[H]`$ obtained by applying $`\sigma`$ to the coefficients of $`e`$ is also a [central idempotent](../definitions/grh_is_central_proj.md).

## Proof

Because $`\mathrm{mapRingHom}_H(\sigma)`$ is a ring homomorphism, it preserves idempotent elements. Moreover, its coefficient at $`g \in H`$ is $`\sigma(e(g))`$, which is conjugation-invariant since $`e`$ is a class function.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/CentralProjections.lean#L48-L48)

```lean
lemma map (h : IsCentralProj e) σ : IsCentralProj (mapRingHom H σ e) := h.imp (·.map _) (by aesop)
```
