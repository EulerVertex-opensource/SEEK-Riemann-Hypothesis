---
type: lemma
title: "Parity formula for the entry sign"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_entry_sign]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.entrySign_eq"
  module: "New.Exchange.GridParameters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridParameters.lean"
  lines: "32-33"
  statement_hash: "6de2c1c90f14"
  proof_hash: "bcf1d8acc8f4"
---

## Statement

For every $`o,j,a\in\mathbb N`$, let $`e=o+a+\min(\max(a-o,0),j)`$, where $`\max(a-o,0)`$ is natural-number subtraction truncated at zero. In the group of integer units $`\mathbb Z^\times`$, the [entry sign](../definitions/grh_entry_sign.md) $`\mathrm{sgn}_{o,j}(a)`$ equals $`-1`$ if $`e`$ is odd and $`1`$ if $`e`$ is even.

## Proof

Fix $`o,j,a\in\mathbb N`$. If $`j>0`$, the power clause of the definition gives $`\mathrm{sgn}_{o,j}(a)=(-1)^e`$. If $`j=0`$, then $`e=o+a`$. For this case, fix $`a`$ and induct on $`o`$. At $`o=0`$, the power clause gives $`\mathrm{sgn}_{0,0}(a)=(-1)^a`$. At a successor, the recursive clause and the induction hypothesis give

```math
\mathrm{sgn}_{o+1,0}(a)
=-\mathrm{sgn}_{o,0}(a)
=(-1)(-1)^{o+a}
=(-1)^{(o+1)+a}.
```

Thus the value is $`(-1)^e`$ in both cases. Write $`e=2q+r`$ with $`q\in\mathbb N`$ and $`r=e\bmod 2\in\{0,1\}`$. Since $`(-1)^2=1`$ in $`\mathbb Z^\times`$, we have $`(-1)^e=((-1)^2)^q(-1)^r=(-1)^r`$. This equals $`-1`$ when $`r=1`$ and $`1`$ when $`r=0`$, as claimed.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridParameters.lean#L32-L33)

```lean
/-- The sign `Data.entrySign` at (o, j, a) is −1 if o + a + min(a − o, j) is odd and 1 otherwise,
with truncated subtraction of natural numbers. -/
lemma entrySign_eq j a : entrySign o j a = ite ((o + a + min (a - o) j) % 2 = 1) (-1) 1 := by
  fun_induction entrySign <;> grind [neg_neg, neg_one_pow_eq_ite]
```
