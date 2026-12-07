---
type: lemma
title: "Continuity of the p-adic avatar of an algebraic Hecke character"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_avatar, grh_padic_iso, grh_embedded_number_field]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "AlgHeckeChar.continuous_avatar"
  module: "Lib.ClassField.Global.Avatars"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Global/Avatars.lean"
  lines: "258-258"
---

## Statement

Let $`K'`$ be a totally complex [embedded number field](../definitions/grh_embedded_number_field.md), let $`p`$ be a prime, and fix an arbitrary [field isomorphism](../definitions/grh_padic_iso.md) $`\iota_p \colon \mathbb{C} \xrightarrow{\sim} \overline{\mathbb{Q}}_p`$. Let $`\theta=(\chi,n)`$ be an algebraic Hecke character of $`K'`$. Thus $`\chi`$ is a homomorphism from the finite ideles of $`K'`$ to $`\mathbb C^\times`$ with open kernel, and $`n`$ assigns an integer $`n_\sigma`$ to each embedding $`\sigma\colon K'\hookrightarrow\mathbb C`$. For every $`a\in K'^\times`$, the diagonal finite idele $`a_f`$ satisfies $`\chi(a_f)=\prod_\sigma \sigma(a)^{-n_\sigma}`$. The $`p`$-adic [avatar](../definitions/grh_avatar.md) $`\mathrm{av}(\theta) \colon \mathrm{Gal}(\Omega/K') \to \overline{\mathbb{Q}}_p^\times`$ formed using $`\iota_p`$ is continuous.

## Proof

The [definition of the avatar homomorphism](../definitions/grh_avatar.md) for $`\iota_p`$ specifies that its value at each algebraic Hecke character is continuous. In particular, its value at $`\theta`$ is continuous.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Global/Avatars.lean#L258-L258)

```lean
@[fun_prop] lemma AlgHeckeChar.continuous_avatar : Continuous (avatar θ) := by grind [avatar]
```
