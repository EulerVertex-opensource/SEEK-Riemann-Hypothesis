---
type: definition
title: "Matched finite places"
status: draft
depends_on: []
uses_definitions: [grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsMatched"
  module: "Lib.GaloisRep.BaseChange.BaseChangePlaces"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/BaseChangePlaces.lean"
  lines: "79-80"
  statement_hash: "cf3ed2f249b8"
  proof_hash: "6258b7589c6a"
---

## Statement

Let $`E`$ and $`E'`$ be number fields with a specified $`E`$-algebra structure on $`E'`$, and let $`\mu\colon(\mathbb A_{E,f})^\times\to\mathbb C^\times`$ be a multiplicative homomorphism, where $`\mathbb A_{E,f}`$ is the ring of finite adeles of $`E`$. We say that a finite place $`w`$ of $`E`$ is **matched** for $`(E',\mu)`$ if both of the following conditions hold.

1. For every $`x\in E_w^\times`$, where $`E_w`$ is the completion of $`E`$ at $`w`$, one has $`\mu([x]_w)=1`$. Here $`[x]_w`$ is the finite idele with component $`x`$ at $`w`$ and component $`1`$ at every other finite place.
2. For every finite place $`u`$ of $`E'`$ whose prime ideal contracts to the prime ideal of $`w`$ in $`\mathcal O_E`$, one has $`q(u)=q(w)`$ and, for every $`E`$-algebra automorphism $`\sigma`$ of $`E'`$ with $`\sigma\ne\mathrm{id}_{E'}`$, one has $`\sigma^{-1}(\mathfrak p_u)\ne\mathfrak p_u`$. Here $`\mathfrak p_u`$ is the nonzero prime ideal of $`\mathcal O_{E'}`$ corresponding to $`u`$, the inverse image is taken on $`\mathcal O_{E'}`$, and $`q(v)`$ is the absolute norm of the prime ideal corresponding to $`v`$, equivalently the cardinality of its residue field.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/BaseChangePlaces.lean#L79-L80)

```lean
/-- Matched place: μ is trivial on E_w^×, and every place of E' above w has the norm of w and is
moved by every σ ≠ 1. -/
def IsMatched w := (∀ x, μ (locIdele w x) = 1) ∧ ∀ u :
    FinPlace E', u.below E = w → u.q = w.q ∧ ∀ σ ≠ (1 : Gal(E'/E)), u.comap σ ≠ u
```
