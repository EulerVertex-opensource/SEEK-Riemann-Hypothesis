---
type: lemma
title: "The signed space with all signs equal to one is standard"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_stably_unram, grh_signed_space, grh_space_is_std]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isStd_signedSpace"
  module: "Lib.Adelic.CuspForms.AlgebraicForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/AlgebraicForms.lean"
  lines: "17-17"
  statement_hash: "2e2795a66d4e"
  proof_hash: "3044d651d819"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, given by a choice of complex embedding inducing each infinite place of $`E`$. Assume that $`E`$ contains a primitive root of unity of order $`5040`$, that is, $`E`$ is [stably unramified](../definitions/grh_stably_unram.md). Let $`n`$ be a finite index set and let $`s\colon n\to\mathbb Z^\times`$. If $`s=1`$, where $`1`$ is the constant sign function with value $`1`$, then the [signed diagonal space](../definitions/grh_signed_space.md) $`I_s`$ is [standard](../definitions/grh_space_is_std.md). This means that its sign function is identically $`1`$ and its distinguished adelic point is the identity in $`\mathrm{GL}_n(\mathbb A_E)`$.

## Proof

The signs are $`1`$ by hypothesis, and since $`s(i)=1`$ for every $`i`$, each diagonal entry of the adelic point $`x=\mathrm{diag}_{i\in n}(a_i)`$ of $`I_s`$ is $`1`$, so this point is the identity in $`\mathrm{GL}_n(\mathbb A_E)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/AlgebraicForms.lean#L17-L17)

```lean
lemma isStd_signedSpace [StablyUnram E] (hs : s = 1) : (signedSpace E s).IsStd := ⟨hs, by aesop⟩
```
