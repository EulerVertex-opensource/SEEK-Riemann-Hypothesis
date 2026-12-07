---
type: lemma
title: "Every finite adele differs from a diagonal field element by an everywhere integral adele"
status: draft
source:
  kind: note
depends_on: [lib_strong_approximation]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "exists_sub_mem_Ô"
  module: "Lib.Adelic.Adeles.AdeleTopology"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/AdeleTopology.lean"
  lines: "138-139"
  statement_hash: "db5f6a56444b"
  proof_hash: "3f2f58608445"
---

## Statement

Let $`E`$ be a number field, let $`\mathbb A_{E,f}`$ be its ring of finite adeles, and let $`\iota\colon E\to\mathbb A_{E,f}`$ be the diagonal algebra map. For every $`x\in\mathbb A_{E,f}`$ there exists $`a\in E`$ such that $`x-\iota(a)\in\widehat{\mathcal O}_E`$, where $`\widehat{\mathcal O}_E`$ is the subring of finite adeles whose component at every finite place $`w`$ belongs to the ring of integers of the completion $`E_w`$.

## Proof

By the [strong approximation theorem](../library/cassels_global_fields/assets/lib_strong_approximation.md), applied with $`v_0`$ an archimedean place, $`\iota(E)`$ is dense in $`\mathbb A_{E,f}`$. This is the only form of the theorem needed; the restriction to finite adeles is the special case recorded in the cited statement. By openness of the everywhere integral adeles, $`\widehat{\mathcal O}_E`$ is open, so $`x-\widehat{\mathcal O}_E`$ is an open set, and it is nonempty since it contains $`x`$. It therefore contains some $`\iota(a)`$ with $`a\in E`$, that is, $`x-\iota(a)\in\widehat{\mathcal O}_E`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/AdeleTopology.lean#L138-L139)

```lean
lemma exists_sub_mem_Ô : ∃ a : E, x - a ∈ Ô E :=
  denseRange_algebraMap_finAdele.exists_mem_open (isOpen_Ô.preimage (by fun_prop)) ⟨x, by simp⟩
```
