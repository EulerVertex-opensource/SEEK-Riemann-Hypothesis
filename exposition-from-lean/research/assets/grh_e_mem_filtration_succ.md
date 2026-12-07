---
type: lemma
title: "Elementary matrix actions raise the filtration index by one"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_filtration]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "GlModule.E_mem_filtration_succ"
  module: "Lib.DiscreteSeries.Rigidity.CasimirBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Rigidity/CasimirBound.lean"
  lines: "79-80"
  statement_hash: "ef9c3c925008"
  proof_hash: "03d4f43a020d"
---

## Statement

Let $`I`$ be a finite index set, let $`M`$ be a complex vector space, and let $`\rho`$ be a $`\mathfrak{gl}_I(\mathbb C)`$-module structure on $`M`$. Write $`E_{ab}=\rho(e_{ab})`$ for the action of the elementary matrix $`e_{ab}`$ with entry $`1`$ at $`(a,b)`$ and all other entries zero. Let $`\varepsilon:I\to\mathbb Z^\times`$, let $`x,y\in M`$, and let $`s\in\mathbb N`$. Write $`(M_s)_{s\in\mathbb N}`$ for the [filtration](../definitions/grh_filtration.md) associated with $`(\rho,\varepsilon,x)`$. Its zeroth term is the least complex subspace containing $`x`$ and invariant under $`E_{ab}`$ whenever $`\varepsilon(a)=\varepsilon(b)`$. Its successor terms are given by
```math
M_{s+1}=M_s+\sum_{(i,j)\in I\times I}E_{ij}(M_s),
```
where each summand is the image subspace of $`M_s`$ under the indicated endomorphism. If $`y\in M_s`$, then $`E_{ab}y\in M_{s+1}`$ for every $`a,b\in I`$.

## Proof

By definition $`E_{ab}y\in E_{ab}(M_s)`$, which is one of the summands of $`M_{s+1}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Rigidity/CasimirBound.lean#L79-L80)

```lean
@[local simp] lemma E_mem_filtration_succ : ρ.E a b y ∈ ρ.filtration ε x (s + 1) :=
  mem_sup_right (by grw [← le_iSup₂]; tauto)
```
