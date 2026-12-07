---
type: lemma
title: "Transfer of Selmer membership under weaker relations and additional inertia vanishing"
status: draft
source:
  kind: note
depends_on: [grh_mem_selmer_module_iff]
uses_definitions: [grh_selmer_module, grh_obeying]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "selmerModule_mono"
  module: "Lib.ClassField.GreenbergWiles.SelmerMembership"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GreenbergWiles/SelmerMembership.lean"
  lines: "23-25"
  statement_hash: "342153069dff"
  proof_hash: "6cfd8ba12a3a"
---

## Statement

Let $`E`$ be a number field with a chosen embedding into a fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$, and put $`G=\mathrm{Gal}(\Omega/E)`$. Let $`\Lambda`$ be a commutative ring, $`n`$ a finite indexing set, and $`B`$ a $`\Lambda`$-module. Fix a map $`\rho\colon G\to\mathrm{Mat}_{n\times n}(\Lambda)`$, sets $`S,T\subseteq\Sigma_f(E)`$ of finite places, sets $`L,K`$ of finitely supported functions $`G\to\mathrm{Mat}_{n\times n}(\Lambda)`$, and a function $`c\colon G\to B^n`$. For a set $`U`$ of finite places, write $`I(U)=\bigcup_{A\mid U}I_A`$ for the union of the inertia groups of all valuation subrings of $`\Omega`$ lying above places in $`U`$. Write $`\mathrm{Sel}(\rho,U,R;B)`$ for the [Selmer module](../definitions/grh_selmer_module.md) of $`\rho`$, $`U`$, $`R`$ and $`B`$, and $`R^\perp_B`$ for the [submodule of functions](../definitions/grh_obeying.md) $`G\to B^n`$ obeying every relation in $`R`$.

Suppose $`c\in\mathrm{Sel}(\rho,S,L;B)`$ and $`K\subseteq L`$. Suppose also that for every $`v\in S\setminus T`$ and every $`g\in I(\{v\})`$, one has $`c(g)=0`$ in $`B^n`$. Then $`c\in\mathrm{Sel}(\rho,T,K;B)`$.

## Proof

By the membership criterion for the Selmer module, $`c`$ is a locally constant cocycle obeying $`L`$, hence obeying $`K\subseteq L`$. A place outside $`T`$ lies either outside $`S`$, where $`c`$ vanishes on inertia by assumption on $`c`$, or in $`S\setminus T`$, where it vanishes by hypothesis. So $`c`$ vanishes on $`I(T^{\mathrm c})`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GreenbergWiles/SelmerMembership.lean#L23-L25)

```lean
/-- A member c of the Selmer module for (S, L) lies in that for (T, K) if K ⊆ L and c vanishes
on inertia at all places of S outside T. -/
lemma selmerModule_mono (k : c ∈ selmerModule ρ S L B) (l : K ⊆ L) (h : ∀ v ∈ S \ T,
  ∀ g ∈ inertiaAbove {v}, c g = 0 := by simp) :
  c ∈ selmerModule ρ T K B := by simp_all [mem_selmerModule_iff, obeying, inertiaAbove]; grind
```
