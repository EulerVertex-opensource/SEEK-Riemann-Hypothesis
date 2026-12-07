---
type: definition
title: "Injectivity and conjugate disjointness of a family of finite places"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsConjApart"
  module: "Lib.Adelic.Unitary.CongruenceLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/CongruenceLevel.lean"
  lines: "107-109"
  statement_hash: "9f8086932f8f"
  proof_hash: "28d7f4542010"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field, let $`\iota`$ be any index set, and let $`w\colon\iota\to\Sigma_f`$ be a family of finite places of $`E`$. Here $`\Sigma_f`$ is the set of finite places of $`E`$, that is, of nonzero prime ideals of the ring of integers of $`E`$, and $`\overline{v}`$ denotes the CM conjugate of a finite place $`v`$.

We say that the places $`w(i)`$ are conjugate-apart if the following two conditions hold:

- the family is injective: for every $`i,j\in\iota`$, if $`w(i)=w(j)`$, then $`i=j`$;
- no place is conjugate to a member of the family: for every $`i,j\in\iota`$, $`\overline{w(i)}\ne w(j)`$. This includes $`i=j`$, so no place in the family is fixed by conjugation.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/CongruenceLevel.lean#L107-L109)

```lean
/-- The family w of finite places of the CM field E is injective and no w j is the conjugate of
any w i; in particular no w i is its own conjugate. -/
class IsConjApart where
  injective : Injective w
  star_ne i j : star (w i) ≠ w j
```
