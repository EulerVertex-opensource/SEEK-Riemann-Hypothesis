---
type: lemma
title: "Positive-coordinate projection in terms of the sign matrix"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "posProj_eq"
  module: "New.Exchange.DeterminantVectors"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/DeterminantVectors.lean"
  lines: "53-54"
  statement_hash: "c1b4ef1e319a"
  proof_hash: "02ed8280ad79"
---

## Statement

Let $`n`$ be any index set and let $`s\colon n\to\mathbb Z^\times`$ be a family of integer units. Let $`P_+(s)`$ be the diagonal complex matrix whose $`i`$th diagonal entry is $`1`$ if $`s(i)=1`$ and $`0`$ otherwise. Let $`S(s)`$ be the diagonal complex matrix whose $`i`$th diagonal entry is the image of $`s(i)`$ in $`\mathbb C`$, and let $`I`$ be the identity matrix indexed by $`n`$. Then

```math
P_+(s)=\frac12\bigl(I+S(s)\bigr).
```

## Proof

Fix indices $`i,j\in n`$. If $`i\ne j`$, the $`(i,j)`$ entries of $`P_+(s)`$, $`I`$, and $`S(s)`$ are all zero by diagonality, so the two sides agree there. If $`i=j`$, the integer underlying $`s(i)`$ divides $`1`$ because $`s(i)`$ has an integer inverse. The only integer divisors of $`1`$ are $`1`$ and $`-1`$. For $`s(i)=1`$, the right-hand diagonal entry is $`(1+1)/2=1`$, which is the corresponding entry of $`P_+(s)`$. For $`s(i)=-1`$, it is $`(1-1)/2=0`$, again the corresponding entry of $`P_+(s)`$. Thus the matrices agree entrywise. This argument uses no finiteness assumption.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/DeterminantVectors.lean#L53-L54)

```lean
lemma posProj_eq : posProj s =
  (2⁻¹ : ℂ) • (1 + signMatrix s) := by rw [signMatrix_eq_posProj_sub]; module
```
