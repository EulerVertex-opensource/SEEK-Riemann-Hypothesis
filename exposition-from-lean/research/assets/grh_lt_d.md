---
type: lemma
title: "The prime parameter exceeds 64"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.lt_d"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "52-52"
  statement_hash: "d9bf4d64b55f"
  proof_hash: "9db0cade917b"
---

## Statement

Let $`P`$ be a parameter tuple consisting of natural numbers $`N_0`$ and $`d`$ satisfying $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Then $`64< d`$.

## Proof

By transitivity of divisibility, $`18480\mid N_0`$ and $`N_0\mid 2(d+1)`$ imply $`18480\mid 2(d+1)`$. Thus $`2(d+1)=18480k`$ for some $`k\in\mathbb N`$. Since $`d+1\ge 1`$, the left-hand side is positive, so $`k\ge 1`$. It follows that $`2(d+1)\ge 18480`$, hence $`d+1\ge 9240`$ and $`d\ge 9239>64`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L52-L52)

```lean
lemma lt_d : 64 < P.d := by grind [→ dvd_trans]
```
