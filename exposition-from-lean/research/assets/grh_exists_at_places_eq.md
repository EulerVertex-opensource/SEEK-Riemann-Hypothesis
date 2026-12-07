---
type: lemma
title: "Lifting local matrices to finite adelic unitary elements with prescribed support"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_split_tame_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "SplitTameChar.exists_atPlaces_eq"
  module: "Lib.ClassField.HeckeCharacter.LocalCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LocalCharacters.lean"
  lines: "32-34"
  statement_hash: "ad4c136ee044"
  proof_hash: "ac3393837c68"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, let $`n`$ be a finite matrix index set, and let $`\mu`$ be an integer-valued function on the infinite places of $`E`$. Let $`\mathfrak c`$ be a [split tame character](../definitions/grh_split_tame_char.md) of $`E`$ of weight $`\mu`$, and write $`S`$ for its finite set of finite places. For each finite place $`w`$, let $`E_w`$ be the completion of $`E`$ at $`w`$, and write $`\bar w`$ for the conjugate place. Let $`G_f(E,n)`$ be the group of matrices $`k\in\mathrm{GL}_n(\mathbb A_{E,f})`$ satisfying $`k^\dagger k=I_n`$, where $`\dagger`$ is conjugate transpose for the CM involution on the finite adeles. Write $`k\mapsto k_S`$ for the map that evaluates each matrix entry at all places in $`S`$. For every $`g\in\mathrm{GL}_n(\prod_{w\in S}E_w)`$, there exists $`k\in G_f(E,n)`$ whose component is $`I_n`$ at every finite place $`w`$ with $`w\notin S`$ and $`\bar w\notin S`$, and such that $`k_S=g`$.

## Proof

Let $`g_w`$ be the component of $`g`$ at $`w\in S`$. Since $`\bar w\notin S`$ for $`w\in S`$, we may take $`k`$ with component $`g_w`$ at each $`w\in S`$, the conjugate inverse transpose of $`g_w`$, transported to $`E_{\bar w}`$ by conjugation, at $`\bar w`$, and $`I_n`$ elsewhere. Then $`k^\dagger k=I_n`$ holds componentwise, $`k`$ is the identity outside $`S\cup\bar S`$, and $`k_S=g`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LocalCharacters.lean#L32-L34)

```lean
lemma SplitTameChar.exists_atPlaces_eq g : ∃ k ∈ supportedOn n 𝔠.S, atPlaces 𝔠.S k = g :=
  ⟨_, atSplits_mem_supportedOn 𝔠.star_notMem
  (g.map <| Pi.evalRingHom _ ·), by ext : 3; apply congr($(atPlace_atSplits ..) _ _)⟩
```
