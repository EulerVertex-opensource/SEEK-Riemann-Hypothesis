---
type: lemma
title: "Integral boundedness under natural-number scaling"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_int_bounded]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Reduction.IsIntBounded.nsmul"
  module: "Lib.Adelic.CuspForms.CuspStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/CuspStep.lean"
  lines: "50-51"
  statement_hash: "2e8ac346e165"
  proof_hash: "60187efbae89"
---

## Statement

Let $`n`$ be a finite index set, let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, let $`r\in\mathbb R`$, and let $`a\in\mathrm{Mat}_{n\times n}(\mathbb A_E)`$. Suppose that at every finite place the entries of $`a`$ lie in the ring of integers of the local completion, and that at each infinite place $`w`$ the complex component matrix $`a_w`$ has $`\ell^2`$ operator norm at most $`r`$. Then for every $`M\in\mathbb N`$, the matrix $`M\cdot a`$, formed by adding $`M`$ copies of $`a`$, has integral entries at every finite place and $`\ell^2`$ operator norm at most $`Mr`$ at each infinite place. Here $`M`$ is viewed as a real number in the bound, and $`0\cdot a`$ is the zero matrix.

## Proof

Integral matrices are closed under addition, and the triangle inequality gives $`\|(M\cdot a)_w\|_{\mathrm{op}}=\|M\cdot a_w\|_{\mathrm{op}}\le M\|a_w\|_{\mathrm{op}}\le Mr`$ at each infinite place, with $`M=0`$ giving the zero matrix.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/CuspStep.lean#L50-L51)

```lean
lemma IsIntBounded.nsmul (h : IsIntBounded r a) (M : ℕ) :
    IsIntBounded (M * r) (M • a) := ⟨nsmul_mem h.1 M, (by grw [map_nsmul, norm_nsmul_le, h.2 ·])⟩
```
