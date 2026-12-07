---
type: lemma
title: "The chosen finite idèle of a modulus and the kernel of reduction"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_modulus_generator, grh_modulus_2, grh_modulus_places, grh_modulus_reduction]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Modulus.generator_spec"
  module: "Lib.Weil.MixedModel.NameModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameModulus.lean"
  lines: "99-100"
  statement_hash: "353353dd0354"
  proof_hash: "31675a9484d4"
---

## Statement

Let $`E`$ be a CM number field and let $`\mathfrak m`$ be a [modulus](../definitions/grh_modulus_2.md), with underlying nonzero ideal also written $`\mathfrak m\subseteq\mathcal O_E`$. Thus, for every finite place $`w`$ with corresponding prime ideal $`\mathfrak p_w`$, if $`\mathfrak m\subseteq\mathfrak p_w`$ then $`\mathfrak m\nsubseteq\mathfrak p_{\bar w}`$, where $`\bar w`$ is the conjugate place. Write $`\widehat{\mathcal O}_E`$ for the subring of finite adèles that are integral at every finite place. Let $`t_{\mathfrak m}`$ be the [chosen idele generator](../definitions/grh_modulus_generator.md) of $`\mathfrak m`$, a unit of the finite adèle ring, and let $`\mathrm{red}_{\mathfrak m}\colon\widehat{\mathcal O}_E\to\mathcal O_E/\mathfrak m`$ be the chosen reduction homomorphism. Then $`t_{\mathfrak m}\in\widehat{\mathcal O}_E`$, and $`(t_{\mathfrak m})_w=1`$ for every finite place $`w`$ such that $`\mathfrak m\nsubseteq\mathfrak p_w`$. Moreover, for every $`x\in\widehat{\mathcal O}_E`$,

```math
\mathrm{red}_{\mathfrak m}(x)=0\quad\Longleftrightarrow\quad t_{\mathfrak m}^{-1}x\in\widehat{\mathcal O}_E,
```

where the product is taken in the finite adèle ring.

## Proof

By definition, $`\mathrm{red}_{\mathfrak m}`$ and $`t_{\mathfrak m}`$ are chosen together from the existence of a reduction homomorphism for the nonzero ideal $`\mathfrak m`$ together with a finite idele generating its kernel, and the three assertions are exactly the specification of that choice.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameModulus.lean#L99-L100)

```lean
/-- The chosen idele 𝗆 of the modulus 𝔪 is integral, has component 1 at every place not dividing
𝔪, and x in Ô reduces to 0 modulo 𝔪 if and only if 𝗆⁻¹x lies in Ô. -/
lemma generator_spec : ↑𝔪.generator ∈ Ô E ∧ (∀ w ∉ 𝔪.places, 𝔪.generator.1 w = 1) ∧
    ∀ x, 𝔪.reduction x = 0 ↔ 𝔪.generator⁻¹.1 * x ∈ Ô E := by grind
```
