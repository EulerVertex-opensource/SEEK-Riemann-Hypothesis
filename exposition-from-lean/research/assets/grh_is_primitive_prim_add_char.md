---
type: lemma
title: "Primitivity of the chosen residue-ring additive character"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_prim_add_char, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Modulus.isPrimitive_primAddChar"
  module: "Lib.Weil.MixedModel.NameModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameModulus.lean"
  lines: "177-177"
  statement_hash: "599d04b8eac7"
  proof_hash: "3f1f6e502936"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`\mathfrak m`$ be a nonzero ideal of $`\mathcal O_E`$ such that, for each finite prime $`\mathfrak p`$, containment $`\mathfrak m\subseteq\mathfrak p`$ implies $`\mathfrak m\nsubseteq\overline{\mathfrak p}`$. Set $`R=\mathcal O_E/\mathfrak m`$. Then the chosen complex-valued [primitive additive character](../definitions/grh_prim_add_char.md) $`\psi_{\mathfrak m}`$ of $`R`$ is primitive. That is, for every $`a\in R`$ with $`a\ne 0`$, there exists $`b\in R`$ with $`\psi_{\mathfrak m}(ab)\ne 1`$. The unit ideal is allowed, in which case the assertion is vacuous.

## Proof

By definition, $`\psi_{\mathfrak m}`$ is chosen as a primitive additive character of $`R`$ with $`\psi_{\mathfrak m}(\mathrm{red}_{\mathfrak m}(x))=\psi_0(t_{\mathfrak m}^{-1}x)`$ for $`x\in\widehat{\mathcal O}_E`$, where $`\mathrm{red}_{\mathfrak m}`$ is the chosen reduction map, $`t_{\mathfrak m}`$ the chosen idele generator and $`\psi_0`$ the character of the Weil data; such a character exists by the surjectivity of reduction, the kernel criterion for $`t_{\mathfrak m}`$ and the self-duality of $`\widehat{\mathcal O}_E`$ under $`\psi_0`$. Primitivity is part of that choice.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameModulus.lean#L177-L177)

```lean
/-- The additive character `Modulus.primAddChar` of O_E/𝔪 is primitive: for every nonzero a in
O_E/𝔪, the character x ↦ ψ(ax) is nontrivial. -/
lemma isPrimitive_primAddChar : 𝔪.primAddChar.IsPrimitive := by grind [primAddChar]
```
