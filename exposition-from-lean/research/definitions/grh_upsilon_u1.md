---
type: definition
title: "Restriction of the splitting character to the norm-one ideles"
status: draft
depends_on: [grh_aut_char, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "WeilData.upsilonU1"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "278-279"
  statement_hash: "6119b402a0f6"
  proof_hash: "bf2cef0b17b0"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$, and let $`\upsilon\colon (\mathbb A_E)^\times\to\mathbb T`$ be its splitting character, where $`\mathbb T=\{z\in\mathbb C:|z|=1\}`$. Write $`u^*`$ for the adelic involution and set $`U(1)(\mathbb A)=\{u\in\mathbb A_E:u^*u=uu^*=1\}`$. Let $`\eta\colon U(1)(\mathbb A)\to(\mathbb A_E)^\times`$ be the continuous homomorphism sending $`u`$ to the unit with value $`u`$ and inverse $`u^*`$. We write $`\upsilon_{U(1)}`$ for the restriction of $`\upsilon`$ to the norm-one ideles: the element of the group $`\widehat{[U(1)]}`$ of [continuous characters of the norm-one adeles trivial on diagonal field elements](grh_aut_char.md) given as follows.

- The continuous circle-valued character is $`\upsilon\circ\eta`$, so its value at each $`u\in U(1)(\mathbb A)`$ is $`\upsilon(\eta(u))`$.
- The required triviality on rational elements holds: for every $`u\in U(1)(\mathbb A)`$ whose underlying adele lies in the image of the diagonal embedding $`E\to\mathbb A_E`$, one has $`\upsilon(\eta(u))=1`$. This follows from the triviality of $`\upsilon`$ on principal ideles, applied to $`\eta(u)`$, whose underlying adele is the same $`u`$. The diagonal embedding uses the chosen complex embedding at each infinite place.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L278-L279)

```lean
/-- The restriction of υ to the norm-one ideles, as a character of U(1)(𝔸) trivial on rational
points. -/
def WeilData.upsilonU1 :
    AutChar E := ⟨υ.1.comp ⟨Unitary.toUnits, .of_coeHom_comp (by fun_prop)⟩, fun _ ↦ (υ.2 _ ·)⟩
```
