---
type: lemma
title: "Reduction modulo a principal ideal preserves the relations of a submodule"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_obeying, grh_relations_on]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "comp_mem_obeying"
  module: "Lib.General.Algebra.FittingDuality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/FittingDuality.lean"
  lines: "89-90"
  statement_hash: "2fecb046ea8d"
  proof_hash: "33359a275b3a"
---

## Statement

Let $`O`$ be a commutative ring, let $`\Gamma`$ be any index set, and let $`n`$ be a finite index set. Let $`Z\subseteq O^{\Gamma\times n}`$ be an $`O`$-submodule, let $`a\in O`$, and write $`q\colon O\to O/(a)`$ for the quotient map. For every $`z\colon\Gamma\to O^n`$, if $`z\in Z`$, then the family $`\bar z`$ defined by $`\bar z(\gamma)_j=q(z(\gamma)_j)`$ belongs to $`(Z^\perp)^\perp_{O/(a)}`$, the [submodule of families obeying](../definitions/grh_obeying.md) every relation in the set $`Z^\perp`$ of [relations](../definitions/grh_relations_on.md) on $`Z`$. Explicitly, for every finitely supported family $`F\colon\Gamma\to\mathrm{Mat}_{n\times n}(O)`$ satisfying
```math
\sum_{\gamma\in\mathrm{supp}F}F(\gamma)w(\gamma)=0\quad\text{in }O^n\quad\text{for every }w\in Z,
```
one has
```math
\sum_{\gamma\in\mathrm{supp}F}F(\gamma)\bar z(\gamma)=0\quad\text{in }(O/(a))^n,
```
where the matrix entries act through the natural $`O`$-module structure on $`O/(a)`$.

## Proof

Reduction modulo $`a`$ is $`O`$-linear, so applying it to $`\sum_{\gamma}F(\gamma)z(\gamma)=0`$ gives $`\sum_{\gamma}F(\gamma)\bar z(\gamma)=0`$ in $`(O/(a))^n`$ for every $`F\in Z^\perp`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/FittingDuality.lean#L89-L90)

```lean
lemma comp_mem_obeying z : z ∈ Z → ((span {a}).mkQ <| z · ·) ∈ obeying (relationsOn Z) _ := by
  simp_all [relationsOn, ↓comp_mem_obeying_iff]
```
