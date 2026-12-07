---
type: lemma
title: "Conjugate transpose preserves finite-place integrality and archimedean norm bounds"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_int_bounded]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Reduction.IsIntBounded.star"
  module: "Lib.Adelic.CuspForms.CuspStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/CuspStep.lean"
  lines: "47-48"
  statement_hash: "456cd1a5ea98"
  proof_hash: "9d7a85209227"
---

## Statement

Let $`I`$ be a finite index set and let $`E`$ be a CM number field equipped, for each infinite place $`w`$, with a complex embedding inducing $`w`$. Write $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$, where $`\mathbb A_{E,f}`$ is the ring of finite adeles. Equip $`\mathbb A_E`$ with coordinatewise complex conjugation on the infinite factor and the involution induced by CM conjugation on the finite factor. Let $`r\in\mathbb R`$ and $`A\in M_I(\mathbb A_E)`$. Suppose that every entry of the finite component of $`A`$ is integral at every finite place and that $`\|A_w\|_{2\to2}\le r`$ for every infinite place $`w`$, where $`A_w`$ is obtained by evaluating each entry at $`w`$. Then the same integrality and norm bounds hold for the conjugate transpose $`A^H`$.

## Proof

The finite entries of $`A^H`$ are conjugates of those of $`A`$, and conjugation preserves everywhere integral finite adeles. At each infinite place $`(A^H)_w=(A_w)^H`$, and a complex matrix and its adjoint have the same operator norm.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/CuspStep.lean#L47-L48)

```lean
lemma IsIntBounded.star (h : IsIntBounded r a) :
    IsIntBounded r aᴴ := ⟨fun _ _ ↦ star_mem_Ô (h.1 _ _), ((norm_star _).trans_le <| h.2 ·)⟩
```
