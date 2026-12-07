---
type: lemma
title: "Membership in the Selmer module: cocycle, unramified outside S, obeys L, locally constant"
status: draft
source:
  kind: note
depends_on: [grh_mem_obeying_cocycle_rels]
uses_definitions: [grh_selmer_module, grh_obeying]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mem_selmerModule_iff"
  module: "Lib.ClassField.GreenbergWiles.SelmerMembership"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GreenbergWiles/SelmerMembership.lean"
  lines: "17-19"
  statement_hash: "f9993c4a2f95"
  proof_hash: "017ee2872142"
---

## Statement

Let $`E`$ be a number field with a fixed embedding into $`\Omega`$, the algebraic closure of $`\mathbb Q`$, and put $`G=\mathrm{Gal}(\Omega/E)`$. Let $`\Lambda`$ be a commutative ring, $`n`$ a finite index set, and $`B`$ a $`\Lambda`$-module. Let $`\rho\colon G\to\mathrm{Mat}_{n\times n}(\Lambda)`$ be any function. Let $`S`$ be a set of finite places of $`E`$, and let $`L`$ be a set of finitely supported functions $`G\to\mathrm{Mat}_{n\times n}(\Lambda)`$, which we treat as relations. Let $`c\colon G\to B^n`$. Then $`c`$ lies in the [Selmer module](../definitions/grh_selmer_module.md) $`\mathrm{Sel}(\rho,S,L;B)`$ if and only if all four conditions hold.

1. For all $`g,h\in G`$, $`c(gh)=c(g)+\rho(g)c(h)`$, where the matrix $`\rho(g)`$ acts on $`B^n`$ by the usual matrix-vector action.
2. For every $`g`$ in $`\bigcup_{A\mid S^{\mathrm c}}I_A`$, the union of the inertia groups of valuation subrings of $`\Omega`$ over places outside $`S`$, one has $`c(g)=0`$.
3. $`c`$ obeys every relation in $`L`$. That is, $`c`$ lies in $`L^\perp_B`$, so $`\sum_\gamma f(\gamma)c(\gamma)=0`$ for each $`f\in L`$.
4. $`c`$ is locally constant.

## Proof

By definition, $`\mathrm{Sel}(\rho,S,L;B)`$ consists of the locally constant functions obeying the cocycle relations of $`\rho`$, the relations with value the identity matrix at a single $`g\in\bigcup_{A\mid S^{\mathrm c}}I_A`$ and $`0`$ elsewhere, and the relations in $`L`$. Obeying these three families means conditions 1, 2 and 3, respectively.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GreenbergWiles/SelmerMembership.lean#L17-L19)

```lean
lemma mem_selmerModule_iff : c ∈ selmerModule ρ S L B ↔ (∀ g h, c (g * h) = c g + ρ g • c h) ∧
  (∀ g ∈ inertiaAbove Sᶜ, c g = 0) ∧ c ∈ obeying L B ∧ IsLocallyConstant
  c := by simp [selmerModule, obeying, ↓iInf_union, ← mem_obeying_cocycleRels]; tauto
```
