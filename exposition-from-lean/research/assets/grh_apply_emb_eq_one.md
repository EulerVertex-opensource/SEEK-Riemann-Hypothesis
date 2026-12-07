---
type: lemma
title: "The root-choice embedding has image in the kernel"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_root_choice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsRootChoice.apply_emb_eq_one"
  module: "Lib.LocalGL.Shintani.LabelCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/LabelCharacters.lean"
  lines: "118-118"
  statement_hash: "ad2000bad5c3"
  proof_hash: "f66acb1b7bd4"
---

## Statement

Let $`E`$, $`\Gamma`$, and $`G`$ be groups, let $`\pi:E\to\Gamma`$ and $`j:G\to E`$ be group homomorphisms, let $`\sigma\in\Gamma`$, and let $`r:G\to E`$ be a function. Assume that $`r`$ is a [root choice](../definitions/grh_is_root_choice.md) for $`(\pi,\sigma,j)`$. Then for every $`\gamma\in G`$, $`\pi(j(\gamma))=1_\Gamma`$.

## Proof

With $`n=\mathrm{ord}(\sigma)`$, the root-choice axioms give $`\pi(j(\gamma))=\pi(r(\gamma)^n)=\sigma^n=1_\Gamma`$, also when $`n=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Shintani/LabelCharacters.lean#L118-L118)

```lean
lemma IsRootChoice.apply_emb_eq_one γ : π (j γ) = 1 := by grind [pow_orderOf_eq_one]
```
