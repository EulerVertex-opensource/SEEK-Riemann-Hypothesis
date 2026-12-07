---
type: definition
title: "Unitary Hecke characters of a CM field"
status: draft
depends_on: [grh_chars_trivial_on_rat, grh_to_adele_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HeckeChar"
  module: "Lib.ClassField.HeckeCharacter.CharacterDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/CharacterDefs.lean"
  lines: "23-23"
  statement_hash: "86963f331d1d"
  proof_hash: "7ded4ebfb207"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding $`\Phi_w\colon E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$. Write $`\mathbb A_{E,f}`$ for its finite adele ring and set $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$. Let $`\iota\colon E\to\mathbb A_E`$ be the [diagonal ring map](grh_to_adele_2.md) given by $`\iota(a)=((\Phi_w(a))_w,a)`$, where the second component is the image of $`a`$ under the canonical map into the finite adeles.

A unitary Hecke character of $`E`$ is a continuous map $`\chi\colon\mathbb A_E^\times\to\mathbb S^1`$ satisfying $`\chi(1)=1`$ and $`\chi(uv)=\chi(u)\chi(v)`$ for all ideles $`u,v`$, where $`\mathbb S^1=\{z\in\mathbb C:|z|=1\}`$ is the multiplicative unit circle. It also satisfies

```math
\forall u\in\mathbb A_E^\times,\qquad
\bigl(\exists a\in E,\ u=\iota(a)\bigr)\ \Longrightarrow\ \chi(u)=1,
```

where $`u`$ is viewed as an adele. This condition says that $`\chi`$ is trivial on principal ideles. We write $`\widehat{C}_E`$ for the set of unitary Hecke characters of $`E`$. It is a subgroup of the continuous monoid homomorphisms, with pointwise multiplication and inversion and the constant character $`1`$ as identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/CharacterDefs.lean#L23-L23)

```lean
/-- The group of unitary Hecke characters of E: continuous circle-valued characters of the idele
group trivial on principal ideles. -/
abbrev HeckeChar := ↥(charsTrivialOnRat E _ Units.val)
```
