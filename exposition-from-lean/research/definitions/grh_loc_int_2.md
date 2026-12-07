---
type: definition
title: "Valuation ring of the completion of a number field at a finite place"
status: draft
depends_on: []
uses_definitions: [grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "LocInt"
  module: "Lib.Adelic.Adeles.CoprimeValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/CoprimeValuation.lean"
  lines: "57-57"
  statement_hash: "31c63cc701ec"
  proof_hash: "0c8008b7326d"
---

## Statement

**Description.** For a finite place $`w`$ of a number field $`E`$, the local ring of integers at $`w`$ is the valuation subring of the completion $`E_w`$ for its canonical valuation.

**Definition.** Let $`E`$ be a number field with ring of integers $`\mathcal O_E`$, and let $`w`$ be a finite place of $`E`$, corresponding to a nonzero prime ideal $`\mathfrak p_w`$ of $`\mathcal O_E`$. Let $`E_w`$ be the completion of $`E`$ at the $`w`$-adic valuation, and write $`\hat v_w`$ for its canonical valuation. The ring of integers of $`E_w`$ is the valuation subring

```math
\mathcal O_{E_w} := \{x\in E_w : \hat v_w(x)\le 1\} \subseteq E_w.
```

**Conventions.** The canonical valuation $`\hat v_w`$ takes values in the ordered group with zero obtained from $`\mathbb Z`$ by writing it multiplicatively and adjoining an absorbing zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/CoprimeValuation.lean#L57-L57)

```lean
abbrev LocInt := w.adicCompletionIntegers E
```
