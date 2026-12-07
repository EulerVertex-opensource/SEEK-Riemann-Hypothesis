---
type: lemma
title: "Restriction of integral finite adeles to a finite set of places"
status: draft
source:
  kind: note
  location: "Appendix A, item A.193 of the paper"
depends_on: []
uses_definitions: [grh_eval_places]
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "evalPlaces_mem_O"
  module: "Lib.ClassField.HeckeCharacter.LineParabolic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LineParabolic.lean"
  lines: "92-92"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`P`$ be a finite set of finite places of $`E`$. For each finite place $`w`$, write $`E_w`$ for the completion and $`\mathcal O_w`$ for its ring of integers. If $`x=(x_w)_w\in\mathbb A_{E,f}`$ satisfies $`x_w\in\mathcal O_w`$ at every finite place $`w`$, then its restriction $`(x_w)_{w\in P}\in\prod_{w\in P}E_w`$ belongs to the distinguished subring $`O=\prod_{w\in P}\mathcal O_w`$ of that product. The set $`P`$ may be empty.

## Proof

By definition, $`\widehat{\mathcal O}_E`$ is the intersection, over all finite places $`w`$, of the inverse images of $`\mathcal O_w`$ under the coordinate homomorphisms $`\mathrm{ev}_w\colon\mathbb A_{E,f}\to E_w`$. Thus $`x\in\widehat{\mathcal O}_E`$ implies $`\mathrm{ev}_w(x)=x_w\in\mathcal O_w`$ for every finite place $`w`$.

For each $`w\in P`$, let $`\mathrm{pr}_w`$ denote the coordinate projection from $`\prod_{u\in P}E_u`$ to $`E_w`$. The subring $`O`$ of the finite product of completions is the intersection of the inverse images of the local valuation rings under these projections. Membership in this intersection is determined by the projections, so a tuple $`y`$ lies in $`O`$ exactly when $`\mathrm{pr}_w(y)\in\mathcal O_w`$ for every $`w\in P`$. By [Definition A.175 on evaluation at a finite set of places](../definitions/grh_eval_places.md), the $`w`$-coordinate of $`\mathrm{eval\,places}_P(x)`$ is $`x_w`$, which belongs to $`\mathcal O_w`$ by the preceding argument. This proves membership in $`O`$. For $`P=\varnothing`$, the coordinate condition is vacuous and the unique tuple in the empty product belongs to $`O`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LineParabolic.lean#L92-L92)

```lean
lemma evalPlaces_mem_O : ∀ x ∈ Ô E, evalPlaces P x ∈ O := by aesop
```
