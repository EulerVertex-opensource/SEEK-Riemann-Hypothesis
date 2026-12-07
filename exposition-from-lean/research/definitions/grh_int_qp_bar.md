---
type: definition
title: "Valuation ring of integers of the algebraic closure of Q_p"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "intQpBar"
  module: "Lib.PadicHodge.PeriodRings.CpIntegers"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/PeriodRings/CpIntegers.lean"
  lines: "80-80"
  statement_hash: "756acd0388d2"
  proof_hash: "1f9ea43ffb71"
---

## Statement

**Description.** For a prime $`p`$, $`\mathcal{O}_{\overline{\mathbb{Q}}_p}`$ is the ring of integers of $`\overline{\mathbb{Q}}_p`$, the algebraic closure of $`\mathbb{Q}_p`$, taken with respect to its $`p`$-adic valuation.

**Definition.** Let $`p`$ be a natural number satisfying the condition that $`p`$ is prime. Let $`K=\overline{\mathbb{Q}}_p`$. Let $`v=|\cdot|_p\colon K\to\mathbb{R}_{\ge 0}`$ be the extension of the $`p`$-adic absolute value normalized by $`|p|_p=p^{-1}`$. Its nonzero values form the group $`p^{\mathbb{Q}}`$, and $`v(0)=0`$. Then

```math
\mathcal{O}_{\overline{\mathbb{Q}}_p}\;:=\;\{x\in K \mid v(x)\le 1\}.
```

This is a subring of $`K`$, namely the valuation subring of $`v`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/PeriodRings/CpIntegers.lean#L80-L80)

```lean
noncomputable abbrev intQpBar (p : ℕ) [Fact p.Prime] := (PadicAlgCl.valued p).v.valuationSubring
```
