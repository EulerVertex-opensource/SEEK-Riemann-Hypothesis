---
type: definition
title: "Schwartz–Bruhat functions above a set of finite places"
status: draft
depends_on: []
uses_definitions: [grh_af]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSchwartzBruhat"
  module: "Lib.Weil.MixedModel.AdelicSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/AdelicSum.lean"
  lines: "38-41"
  statement_hash: "184c51b60f40"
  proof_hash: "e3100b8968da"
---

## Statement

Let $`E`$ be a number field, let $`n`$ be an arbitrary index set, and let $`S`$ be a subset of the finite places of $`E`$, which correspond to the nonzero prime ideals of its ring of integers. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles and give $`X=\prod_{i\in n}\mathbb A_{E,f}`$ the product topology. Let $`e_S`$ be the finite adele whose component is $`1`$ at each place in $`S`$ and $`0`$ at every other finite place. For $`x=(x_i)_{i\in n}\in X`$, set $`P_S(x)=(e_Sx_i)_{i\in n}`$.

For a function $`\Psi\colon X\to\mathbb C`$, we say that $`\Psi`$ is Schwartz–Bruhat above $`S`$ if the following three conditions hold.

- (Invariance under $`P_S`$.) $`\Psi(P_S(x))=\Psi(x)`$ for every $`x\in X`$.
- (Local constancy.) Each $`x\in X`$ has an open neighborhood on which $`\Psi`$ is constant.
- (Compact support.) There exists a compact subset $`C\subseteq X`$ such that for every $`x\in X`$, if $`\Psi(x)\ne 0`$, then $`P_S(x)\in C`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/AdelicSum.lean#L38-L41)

```lean
/-- Ψ is Schwartz–Bruhat above S: it depends only on the components at S, is locally constant,
and the S-parts of its support lie in a compact set. -/
@[local grind] class IsSchwartzBruhat (Ψ : (n → 𝔸f E) → ℂ) where
  idem_smul x : Ψ (idem S • x) = Ψ x
  locally_constant : IsLocallyConstant Ψ
  compact_support : ∃ C, IsCompact C ∧ ∀ x, Ψ x ≠ 0 → idem S • x ∈ C
```
