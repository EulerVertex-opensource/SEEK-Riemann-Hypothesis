---
type: lemma
title: "The space character of an even-rank twist is base change"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [lib_base_change_u1_gl1, grh_weil_data, grh_aut_char, grh_rank_twist, grh_space_char, grh_upsilon_u1]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "spaceChar_rankTwist"
  module: "Lib.ClassField.HeckeCharacter.LocalCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LocalCharacters.lean"
  lines: "16-18"
  statement_hash: "c7f0da20303c"
  proof_hash: "6db9c28c4e93"
---

## Statement

Let $`E`$ be a CM field equipped with a CM type and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\upsilon`$ for its splitting Hecke character and $`\upsilon_{U(1)}`$ for the [restriction](../definitions/grh_upsilon_u1.md) of $`\upsilon`$ to the norm-one ideles. Let $`I`$ be a finite index set, put $`d=|I|`$, and let $`\nu`$ be a continuous circle-valued character of the norm-one ideles that is trivial on the principal norm-one ideles.

For such a character $`a`$, its [base change](../library/rogawski_automorphic_representations_unitary/definitions/lib_base_change_u1_gl1.md) is the unitary Hecke character $`\mathrm{BC}(a)(x)=a(x/\bar x)`$ on the ideles of $`E`$, where the bar denotes CM conjugation. Consider the [rank twist](../definitions/grh_rank_twist.md) $`a\,\upsilon_{U(1)}^{\lfloor d/2\rfloor}`$ and the [twisted base change](../definitions/grh_space_char.md) $`\chi_{a,k}=\mathrm{BC}(a)(\upsilon^{-1})^k`$ for $`k\in\mathbb N`$, with pointwise character operations. If $`2\mid d`$, including when $`I`$ is empty, then the following equality holds in the group of unitary Hecke characters of $`E`$:

```math
\chi_{\nu\,\upsilon_{U(1)}^{\lfloor d/2\rfloor},\,d}=\mathrm{BC}(\nu).
```

## Proof

Write $`d=2m`$. Since the splitting character satisfies $`\upsilon(\bar x)=\upsilon(x)^{-1}`$, we get $`\mathrm{BC}(\upsilon_{U(1)})(x)=\upsilon(x)\upsilon(\bar x)^{-1}=\upsilon(x)^2`$. As $`\mathrm{BC}`$ is multiplicative, $`\chi_{\nu\upsilon_{U(1)}^m,d}=\mathrm{BC}(\nu)\,\upsilon^{2m}(\upsilon^{-1})^d=\mathrm{BC}(\nu)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LocalCharacters.lean#L16-L18)

```lean
lemma spaceChar_rankTwist [WeilData E]
    {ν : AutChar E} : 2 ∣ card n → (rankTwist ν n).spaceChar (card n) =
  ν.baseChange := by simp_all [dvd_def, AutChar.spaceChar, rankTwist, pow_mul]
```
